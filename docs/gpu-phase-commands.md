# GPU phase — complete command sequence

Two A10G nodes joined to the hybrid cluster, with device plugin, DCGM metrics, NCCL
benchmarking, and vLLM serving.

**Conventions:**

- `[CP]` = EC2 control plane, as root
- `[GPU]` = a GPU node, as root
- `[CONSOLE]` = AWS web console
- **STOP** = check something before continuing

Prerequisite: hybrid cluster + monitoring stack. See `hybrid-k8s-build-commands.md` and
`observability-chaos-commands.md`.

This phase had more bugs than the other two combined, and a later stop/start exposed
four more that had been dormant. Every correction is applied below; Part 10 lists them
all with symptoms.

---

# Part 0 — Decisions and constraints

## What was built

| | |
|---|---|
| Instance type | `g5.xlarge` × 2, **on-demand** |
| GPU | 1× NVIDIA A10G, 23028 MiB, Ampere |
| vCPU / RAM | 4 / 16 GB per node |
| AZ | `us-east-1f` (both nodes together) |
| Cost | **~$2.01/hour for the pair, ~$48/day** |
| AMI | Amazon Linux 2023 (standard, not DLAMI) |
| Root volume | 100 GB gp3 |
| Instance store | 232 GB NVMe → `/mnt/models` |

## Things worth knowing before spending money

**Quota.** New accounts often have zero quota for G-series. Request by vCPU count, not
instance count — 2 × `g5.xlarge` = 8 vCPU. Spot quota is a separate request from
on-demand. Approval can take a day.

**A10G is Ampere, so no FP8.** You get bf16 at ~600 GB/s memory bandwidth. (L4 on `g6`
is Ada and does have FP8, at roughly half the bandwidth — cheaper on spot, slower at
decode.)

**`g5.xlarge` and `g4dn.xlarge` do not support EFA.** EFA starts at the 8xlarge sizes.
So inter-node NCCL runs over TCP sockets. That's fine — arguably better for fault
injection, since TCP transport is far more sensitive to the latency and loss you'll be
injecting.

**AZ rule, corrected.** Both GPU nodes must be in the *same AZ as each other* — that's
where NCCL's high-volume traffic goes. They do **not** need to match the control plane's
AZ; that traffic is kubelet heartbeats and metric scrapes, a few KB every 30s. Crossing
AZs for that costs pennies a month.

**Skip the cluster placement group** on spot — it constrains capacity, and with no EFA
there's nothing to gain.

**Storage: S3, not MinIO on instance store.** Instance-store NVMe is *wiped* on
stop/start and on spot reclaim. MinIO backed by it would lose the model repository on
every routine event. S3 with a gateway endpoint costs nothing for transfer and is
durable. Use instance store as a *cache*, not a store. (MinIO on EBS is a fine chaos
target later — different goal.)

---

# Part 1 — AWS prep

## 1.1 Self-referencing security group

**The single most common cause of "NCCL hangs at bootstrap with no error."** NCCL opens
ephemeral TCP ports across the whole range between ranks; per-port rules cannot cover it.

```
[CONSOLE] EC2 → Security Groups → Create security group
          Name: k8s-lab-sg
          Inbound rule:
            Type:   All traffic
            Source: Custom → this security group itself (sg-...)
```

**A self-referencing rule only allows traffic between members of that group.** So it must
be attached to *every* node including the control plane:

```
[CONSOLE] EC2 → Instances → control plane → Actions → Security → Change security groups
          → ADD k8s-lab-sg, KEEP the existing one (it holds SSH and WireGuard)
```

An instance can hold five security groups. Add, don't replace.

### [CP] verify — expect two IDs

```bash
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
MAC=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/network/interfaces/macs/ | head -1)
echo "SGs:";    curl -s -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/meta-data/network/interfaces/macs/${MAC}security-group-ids"; echo
echo "AZ:";     curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone; echo
echo "Subnet:"; curl -s -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/meta-data/network/interfaces/macs/${MAC}subnet-id"; echo
```

## 1.2 S3 bucket and gateway endpoint

```bash
aws s3 mb s3://webkaya-lab-models --region us-east-1
```

```
[CONSOLE] VPC → Endpoints → Create endpoint
          Service:      com.amazonaws.us-east-1.s3   (type: Gateway)
          VPC:          your VPC
          Route tables: the one your subnets use
```

No hourly charge, no data processing charge. Measured restore throughput through it:
**15 GB in 85 seconds, ~180 MB/s.** Model pulls never touch NAT or the internet.

## 1.3 IAM role

```
[CONSOLE] IAM → Roles → Create role → AWS service → EC2
          AmazonS3ReadOnlyAccess   (or admin)
          AmazonSSMManagedInstanceCore
          Name: k8s-lab-node-role
```

Attach to all nodes. `SSMManagedInstanceCore` gives Session Manager — a shell with **no
inbound rules at all**, which solves the rotating-residential-IP problem permanently.

An admin policy (`Action: *` on `Resource: *`) covers both. A policy named
"EC2FullAccess" does **not** — different services.

Note S3 *write* access is needed to create the backup tar, so read-only is insufficient
if you run the backup from a node.

## 1.4 Routing for the WireGuard subnet

GPU nodes in a second subnet have no route to `10.88.0.0/24`, so pod traffic to the
on-prem worker fails and Cilium flags it. Two changes:

```bash
# [CP] disable source/destination checking — EC2 drops forwarded packets by default
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
IID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
aws ec2 modify-instance-attribute --region us-east-1 --instance-id "$IID" --no-source-dest-check
```

```bash
# [CP] route 10.88.0.0/24 via the control plane's ENI
ENI=$(aws ec2 describe-instances --region us-east-1 --instance-ids "$IID" \
  --query 'Reservations[0].Instances[0].NetworkInterfaces[0].NetworkInterfaceId' --output text)
RTB=$(aws ec2 describe-route-tables --region us-east-1 \
  --filters "Name=association.main,Values=true" \
  --query 'RouteTables[0].RouteTableId' --output text)
echo "ENI=$ENI RTB=$RTB"

aws ec2 create-route --region us-east-1 \
  --route-table-id "$RTB" --destination-cidr-block 10.88.0.0/24 \
  --network-interface-id "$ENI"
```

Verify — must be `active`, not `blackhole`:

```bash
aws ec2 describe-route-tables --region us-east-1 \
  --filters "Name=association.main,Values=true" \
  --query 'RouteTables[].Routes[].{Dest:DestinationCidrBlock,ENI:NetworkInterfaceId,GW:GatewayId,State:State}' \
  --output table
```

---

# Part 2 — Launch

```
[CONSOLE] EC2 → Launch instances
```

| Setting | Value | Why |
|---|---|---|
| AMI | Amazon Linux 2023 | matches the control plane |
| Type | `g5.xlarge` | |
| Count | 2 | |
| Subnet | one AZ, both nodes | NCCL traffic stays local |
| Security groups | `k8s-lab-sg` + existing | self-reference is mandatory |
| IAM role | `k8s-lab-node-role` | |
| Root volume | 100 GB gp3 | GPU images are 5–10 GB each |
| Public IP | enable | needed for package installs |
| Placement group | none | |
| User data | Part 3 script | |

**Spot, if using it** — Advanced details → Purchasing option → Spot → Customize:

- Request type: **Persistent** (one-time requests never recover)
- Interruption behaviour: **Stop**, not terminate

`Stop` is the setting that matters most: the instance keeps its EBS root **and private
IP**, so when capacity returns it boots and the kubelet rejoins unattended. With
`terminate` you redo the join every time. `Stop` is only selectable once Persistent is
set.

---

# Part 3 — Node bootstrap

## 3.1 The corrected user-data script

Six bugs were fixed to get here. Notes follow the script.

```bash
#!/bin/bash
set -euxo pipefail
exec > >(tee /var/log/lab-bootstrap.log) 2>&1

dnf update -y
dnf install -y containerd

# --- kernel + sysctl ---------------------------------------------------------
cat > /etc/modules-load.d/k8s.conf <<'MODEOF'
overlay
br_netfilter
MODEOF
modprobe overlay && modprobe br_netfilter

cat > /etc/sysctl.d/k8s.conf <<'SYSEOF'
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
SYSEOF

cat > /etc/sysctl.d/99-inotify.conf <<'INOEOF'
fs.inotify.max_user_instances = 1024
fs.inotify.max_user_watches   = 524288
INOEOF

sysctl --system

# --- containerd --------------------------------------------------------------
mkdir -p /etc/containerd
containerd config default > /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# --- NVIDIA driver -----------------------------------------------------------
KVER=$(uname -r)
KMAJ=$(echo "$KVER" | cut -d. -f1,2)
dnf install -y "kernel${KMAJ}-devel-${KVER}" "kernel${KMAJ}-headers-${KVER}" \
  || dnf install -y "kernel-devel-${KVER}" "kernel-headers-${KVER}"
rpm -qa | grep -E 'kernel.*-devel'

dnf install -y nvidia-release
dnf install -y nvidia-driver-cuda

curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo \
  > /etc/yum.repos.d/nvidia-container-toolkit.repo
dnf install -y nvidia-container-toolkit
nvidia-ctk runtime configure --runtime=containerd --set-as-default
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
grep -c 'SystemdCgroup = true' /etc/containerd/config.toml

# --- kubernetes --------------------------------------------------------------
cat > /etc/yum.repos.d/kubernetes.repo <<'K8SEOF'
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.34/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.34/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
K8SEOF

dnf install -y --disableexcludes=kubernetes \
  "kubelet-1.34.9*" "kubeadm-1.34.9*" "kubectl-1.34.9*"

echo 'KUBELET_EXTRA_ARGS="--node-labels=lab.webkaya.com/gpu=a10g,lab.webkaya.com/location=aws"' \
  > /etc/sysconfig/kubelet

cat > /etc/crictl.yaml <<'CRIEOF'
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
CRIEOF

# --- instance store (see Part 3.3 for the scripts) ---------------------------
# installed separately; do NOT put a bare mkfs/mount here

# --- enable, not just start --------------------------------------------------
systemctl enable --now containerd
systemctl enable kubelet

nvidia-smi
echo "=== BOOTSTRAP OK ==="
```

### The bugs this script fixes

**Do not install `curl` or `gnupg2`.** AL2023 ships `curl-minimal` and
`gnupg2-minimal`, which *conflict* with the full packages. `dnf install -y curl gnupg2`
produces an unresolvable dependency error, and with `set -e` the entire script dies at
that line — no containerd config, no driver, no kubelet. `curl` is already present.

**Kernel devel packages are versioned: `kernel6.18-devel`, not `kernel-devel`.** AL2023
moved to versioned kernel package names; the bare `kernel` package is still the 6.1
line. The script derives the prefix from `uname -r` and falls back to the unversioned
name.

**Do not use `--exclude=kernel*` on the update.** It prevents `kernel6.18-devel` from
resolving at all.

**`nvidia-ctk runtime configure` rewrites `config.toml`** and reverts `SystemdCgroup`.
That's why the `sed` appears twice.

**`systemctl enable --now containerd`, never `systemctl restart`.** `restart` starts a
service but does not enable it for boot. A node built by a script that only *restarted*
containerd works fine — until the first stop/start, when containerd never comes up, the
kubelet crashloops on a missing CRI socket, and the node sits `NotReady` with a
misleading error. **Test with a reboot, not a restart.**

**inotify limits.** AL2023 defaults to `fs.inotify.max_user_instances = 128`. A node
running Cilium, Envoy, Alloy, kubelet and containerd exhausts that. Symptoms are diffuse:
`failed to create fsnotify watcher: too many open files` in unrelated pods, and
controller-runtime-based operators failing to start with `unable to start manager
{"error": "too many open files"}`.

**No bare `mkfs`/`mount` in user-data.** See Part 3.3 — user-data runs once, but the
instance store needs reformatting after every stop/start.

## 3.2 Verify, on both nodes

```bash
tail -40 /var/log/lab-bootstrap.log
nvidia-smi
grep -c 'SystemdCgroup = true' /etc/containerd/config.toml
grep -c nvidia /etc/containerd/config.toml
systemctl is-enabled containerd kubelet
systemctl is-active containerd
sysctl fs.inotify.max_user_instances
kubeadm version -o short
cat /etc/sysconfig/kubelet
ip -br addr | grep ens5
ping -c2 <control-plane-private-ip>
curl -k -m5 -o /dev/null -w 'apiserver HTTP %{http_code}\n' https://<cp-ip>:6443/healthz
```

**STOP.** Gates:

- `nvidia-smi` shows **one A10G, 23028MiB**. If not, the driver didn't build — check the
  log. Fallback is the **Deep Learning Base OSS Nvidia Driver AMI (AL2023)**.
- `SystemdCgroup` grep prints `1`
- **`systemctl is-enabled containerd` prints `enabled`** — not just `active`
- `curl` to the apiserver returns 200 — proves the self-referencing SG and cross-subnet
  routing both work

If the script died partway, it never reached `nvidia-smi`, so **no "BOOTSTRAP OK" is the
signal**. Allow 8–10 minutes; the driver build is slow.

## 3.3 Instance store — the part that must survive restarts

This deserves its own section because it caused three separate incidents.

### Three facts that combine badly

1. **Stop/start wipes the instance store's *filesystem*, not just its data.** The device
   comes back raw. An fstab entry pointing at it fails at boot.
2. **`nofail` in fstab turns a boot failure into a silent one.** Correct — the node boots
   — but nothing tells you the mount is missing.
3. **NVMe device names are not stable.** Observed on two nodes from the same launch,
   same AMI, same instance type:

   | Node | EBS root | Instance store |
   |---|---|---|
   | `ip-172-31-65-76` | `nvme0n1` | `nvme1n1` |
   | `ip-172-31-79-247` | **`nvme1n1`** | **`nvme0n1`** |

   A script that excludes `nvme0n1` by name and formats "the other one" will format the
   **root disk** on half your fleet.

### The safe script

```bash
cat > /usr/local/bin/prepare-instance-store.sh <<'SCRIPTEOF'
#!/bin/bash
set -euo pipefail

ROOT_SRC=$(findmnt -no SOURCE /)
ROOT_DISK=$(lsblk -no PKNAME "$ROOT_SRC" 2>/dev/null || true)
[ -z "$ROOT_DISK" ] && ROOT_DISK=$(basename "$ROOT_SRC")
echo "root disk: $ROOT_DISK"

NVME=""
while read -r name model; do
  dev="/dev/$name"
  [ "$name" = "$ROOT_DISK" ] && continue
  [ -n "$(lsblk -no NAME "$dev" | tail -n +2)" ] && continue
  findmnt -S "$dev" >/dev/null 2>&1 && continue
  echo "$model" | grep -qi "Instance Storage" || continue
  NVME="$dev"
  break
done < <(lsblk -dno NAME,MODEL)

if [ -z "$NVME" ]; then
  echo "no instance store device found; nothing to do"
  exit 0
fi
echo "instance store: $NVME"

blkid "$NVME" >/dev/null 2>&1 || { echo "formatting $NVME"; mkfs.xfs -f "$NVME"; }
mkdir -p /mnt/models
mountpoint -q /mnt/models || mount "$NVME" /mnt/models
chmod 777 /mnt/models
df -h /mnt/models
SCRIPTEOF
chmod +x /usr/local/bin/prepare-instance-store.sh
```

Four independent guards, any one of which prevents touching the wrong disk:

- skip the disk holding `/`, resolved via `findmnt` rather than assumed
- skip anything with child partitions (instance store is raw)
- skip anything currently mounted
- **require the device model to contain "Instance Storage"** — AWS reports EBS as
  "Amazon Elastic Block Store" and instance store as
  "Amazon EC2 NVMe Instance Storage"

`blkid` returning nothing means no filesystem, so it reformats only when needed. A reboot
that preserves the device won't destroy data.

### The unit — ordering matters in both directions

```bash
cat > /etc/systemd/system/prepare-instance-store.service <<'UNITEOF'
[Unit]
Description=Format and mount instance store
After=local-fs.target
Before=restore-models.service kubelet.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/prepare-instance-store.sh

[Install]
WantedBy=multi-user.target
UNITEOF

sed -i '/nvme1n1/d;/nvme0n1n/d' /etc/fstab   # the script owns the mount now

systemctl daemon-reload
systemctl enable --now prepare-instance-store.service
df -h /mnt/models
```

**`Before=kubelet.service` is mandatory.** If a pod with a `hostPath` volume binds
`/mnt/models` before the mount exists, that pod keeps writing to the *underlying
directory on the root disk* — invisible beneath the later mount. Observed: vLLM wrote
15 GB to the root volume while a 233 GB NVMe sat at 1% used. `hostPath` with
`type: Directory` only checks the path exists; it does not care whether it's a mountpoint.

To recover a shadowed directory:

```bash
mount --bind / /tmp/rootview
du -sh /tmp/rootview/mnt/models
mv /tmp/rootview/mnt/models/hf /mnt/models/hf     # cross-fs copy, ~2 min for 15G
umount /tmp/rootview && rmdir /tmp/rootview
```

### Model cache backup and restore

```bash
cat > /usr/local/bin/restore-models.sh <<'RESTOREEOF'
#!/bin/bash
set -euo pipefail
set -o pipefail
mountpoint -q /mnt/models || exit 0
[ -d /mnt/models/hf ] && [ -n "$(ls -A /mnt/models/hf 2>/dev/null)" ] && exit 0
aws s3 cp s3://webkaya-lab-models/hf-cache.tar - | tar -xf - -C /mnt/models
chmod -R 777 /mnt/models/hf
RESTOREEOF
chmod +x /usr/local/bin/restore-models.sh

cat > /etc/systemd/system/restore-models.service <<'RUNITEOF'
[Unit]
Description=Restore HF model cache from S3
After=network-online.target prepare-instance-store.service
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
TimeoutStartSec=600
ExecStart=/usr/local/bin/restore-models.sh

[Install]
WantedBy=multi-user.target
RUNITEOF

systemctl daemon-reload
systemctl enable restore-models.service
```

**`restore-models.service` must NOT have `Before=kubelet.service`.** The mount unit
should gate the kubelet — it's fast and local. A 15 GB *download* must not, or a failed
or slow restore leaves the node `NotReady` for up to `TimeoutStartSec`. Different units,
opposite decisions, for a reason.

Populate the bucket once, from a node that has the weights:

```bash
set -o pipefail
tar -cf - -C /mnt/models hf | aws s3 cp - s3://webkaya-lab-models/hf-cache.tar
echo "exit: $?"
aws s3 ls s3://webkaya-lab-models/ --human-readable
```

**`set -o pipefail` is not optional here.** Without it, a failed `tar` still produces a
"successful" upload — observed as a **10 KiB** `hf-cache.tar` that the restore path would
happily download and extract as garbage. A backup that looks valid and isn't is worse
than no backup. Expect ~14.2 GiB.

### Re-running these units

Both are `Type=oneshot` with `RemainAfterExit=yes`, so **`systemctl start` on an
already-active unit is a no-op**. Use `systemctl restart` to force a re-run after editing
the script.

---

# Part 4 — Join, label, taint

### [CP]

```bash
kubeadm token create --print-join-command
```

Tokens expire after 24 hours.

### [GPU] both nodes

```bash
kubeadm join <cp-private-ip>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --cri-socket unix:///run/containerd/containerd.sock
```

**No `--node-ip` needed** — these are in the VPC, so the kubelet picks a routable private
address by itself. (Unlike the on-prem worker, which needs it pinned to the tunnel.)

### [CP] verify and configure

```bash
kubectl get nodes -o wide
kubectl get nodes --show-labels | grep -o 'lab.webkaya.com/[^,]*'
```

```bash
# label the device plugin's affinity requires (see Part 5)
kubectl label nodes -l lab.webkaya.com/gpu=a10g nvidia.com/gpu.present=true

# taint, so monitoring workloads don't drift onto $1/hour hardware
kubectl taint nodes -l lab.webkaya.com/gpu=a10g nvidia.com/gpu=present:NoSchedule
```

Everything scheduled to GPU nodes from here needs:

```yaml
      tolerations:
      - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
```

Note `--node-labels` only applies at **first registration**. Labels survive restarts
because they live on the Node object, but a node that is deleted and rejoined needs them
re-applied.

---

# Part 5 — Device plugin

**Use a values file.** `--set nodeSelector."lab\.webkaya\.com/gpu"=a10g` does not survive
shell escaping reliably — it produced a nested `{lab: {webkaya: {com/gpu: ...}}}` map.

```bash
cat > /root/nvdp-values.yaml <<'EOF'
nodeSelector:
  lab.webkaya.com/gpu: a10g

tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
EOF

helm repo add nvdp https://nvidia.github.io/k8s-device-plugin
helm repo update

helm install nvdp nvdp/nvidia-device-plugin \
  --namespace nvidia-device-plugin --create-namespace \
  -f /root/nvdp-values.yaml

kubectl -n nvidia-device-plugin get ds
kubectl -n nvidia-device-plugin get pods -o wide
```

## The trap: DESIRED 0 with no error anywhere

The chart ships a **required `nodeAffinity`** looking for Node Feature Discovery labels:

```
feature.node.kubernetes.io/pci-10de.present = true
feature.node.kubernetes.io/cpu-model.vendor_id = NVIDIA
nvidia.com/gpu.present = true
```

Without NFD installed, none exist, so the DaemonSet matches nothing and reports
`DESIRED 0`. **The affinity does not appear in `kubectl get ds` output**, so it looks
identical to a broken `nodeSelector` or a failed toleration.

Diagnose:

```bash
kubectl -n nvidia-device-plugin get ds nvdp-nvidia-device-plugin \
  -o jsonpath='{.spec.template.spec.affinity}'; echo
```

Fix — the label from Part 4. Or add `affinity: null` to the values file.

`mps-control-daemon` staying at `DESIRED 0` is **correct** — MPS shares one GPU between
pods and needs `nvidia.com/mps.capable=true`. You don't want it.

## Verify

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,GPU:.status.capacity.'nvidia\.com/gpu'
```

Both GPU nodes must show `1`.

**Caution:** this field is *last reported status*, not a live check. A `NotReady` node
still shows its old GPU capacity. Always check node `STATUS` alongside it.

## Prove a container gets the GPU

Host `nvidia-smi` working does **not** mean containers do. Separate mechanism, separate
failure mode:

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: gpu-check
spec:
  restartPolicy: Never
  tolerations:
  - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
  containers:
  - name: cuda
    image: nvidia/cuda:12.6.2-base-ubuntu22.04
    command: ["nvidia-smi"]
    resources:
      limits:
        nvidia.com/gpu: 1
EOF

kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/gpu-check --timeout=300s
kubectl logs gpu-check
kubectl delete pod gpu-check
```

---

# Part 6 — DCGM exporter

```bash
cat > /root/dcgm-values.yaml <<'EOF'
nodeSelector:
  lab.webkaya.com/gpu: a10g

tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule

serviceMonitor:
  enabled: true
  additionalLabels:
    release: kps

resources:
  requests: {cpu: 100m, memory: 512Mi}
  limits:   {memory: 1Gi}
EOF

helm repo add gpu-helm-charts https://nvidia.github.io/dcgm-exporter/helm-charts
helm repo update

helm install dcgm gpu-helm-charts/dcgm-exporter -n monitoring -f /root/dcgm-values.yaml

kubectl -n monitoring rollout status ds/dcgm-dcgm-exporter --timeout=180s
kubectl -n monitoring get pods -l app.kubernetes.io/name=dcgm-exporter
```

**1Gi, not 256Mi.** At 256Mi it initialises DCGM and NVML successfully, logs
"DCGM successfully initialized!", then gets `OOMKilled` when it starts polling fields.
The logs look healthy right up to the kill.

**`additionalLabels.release: kps`** is mandatory — kube-prometheus-stack only selects
ServiceMonitors carrying it. Without the label it's created and silently ignored.

This chart has **no** NFD affinity, unlike the device plugin.

## Verify

```bash
PROM="/api/v1/namespaces/monitoring/services/kps-kube-prometheus-stack-prometheus:9090/proxy"
kubectl -n monitoring get --raw "${PROM}/api/v1/query?query=DCGM_FI_DEV_GPU_TEMP" | head -c 600; echo
```

Grafana → Explore:

```promql
DCGM_FI_DEV_GPU_TEMP
DCGM_FI_DEV_FB_USED
DCGM_FI_DEV_GPU_UTIL
DCGM_FI_DEV_POWER_USAGE
DCGM_FI_DEV_ECC_SBE_VOL_TOTAL
```

Two series each, idle ~28C and ~11W. Grafana dashboard **12239** is the standard DCGM one.

---

# Part 7 — NCCL benchmarking

## 7.1 MPI Operator

```bash
kubectl apply --server-side -f \
  https://raw.githubusercontent.com/kubeflow/mpi-operator/master/deploy/v2beta1/mpi-operator.yaml

kubectl -n mpi-operator get pods
kubectl get crd mpijobs.kubeflow.org
```

## 7.2 Single-GPU sanity check, no MPI

MPI is only needed for multi-node coordination. For one GPU it's pure risk surface — skip
it and validate the image, binaries, NCCL init, and GPU access in isolation:

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: nccl-solo
spec:
  restartPolicy: Never
  tolerations:
  - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
  containers:
  - name: t
    image: public.ecr.aws/hpc-cloud/nccl-tests:latest
    command: ["sh","-c"]
    args:
      - |
        find / -name 'all_reduce_perf' -type f 2>/dev/null
        echo "---"
        $(find / -name 'all_reduce_perf' -type f 2>/dev/null | head -1) -b 8 -e 128M -f 2 -g 1
    env:
    - {name: NCCL_DEBUG, value: "INFO"}
    resources:
      limits:
        nvidia.com/gpu: 1
EOF

kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/nccl-solo --timeout=300s
kubectl logs nccl-solo --tail=50
kubectl delete pod nccl-solo
```

In this image the binary is `/opt/nccl-tests/build/all_reduce_perf` and NCCL is at
`/opt/nccl/build/lib/`.

**Reading it:** `busbw` is 0.00 and `Avg bus bandwidth: 0` — correct for `nranks=1`, since
bus bandwidth measures inter-rank movement. The in-place column showing absurd figures
(600,000+ GB/s) is a no-op being timed. The meaningful number is **out-of-place algbw,
~240 GB/s at 128MB** — A10G memory bandwidth for read-modify-write. Not a network
measurement.

## 7.3 Two-node MPIJob

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: kubeflow.org/v2beta1
kind: MPIJob
metadata:
  name: nccl-2node
spec:
  slotsPerWorker: 1
  runPolicy:
    cleanPodPolicy: All
    activeDeadlineSeconds: 900
  mpiReplicaSpecs:
    Launcher:
      replicas: 1
      template:
        spec:
          tolerations:
          - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
          containers:
          - name: launcher
            image: public.ecr.aws/hpc-cloud/nccl-tests:latest
            command: ["mpirun"]
            args:
              - --allow-run-as-root
              - -np
              - "2"
              - -x
              - LD_LIBRARY_PATH
              - -x
              - NCCL_DEBUG=WARN
              - -x
              - NCCL_SOCKET_IFNAME=eth0
              - -x
              - NCCL_IB_DISABLE=1
              - -x
              - NCCL_NET_PLUGIN=none
              - -x
              - NCCL_SOCKET_NTHREADS=4
              - -x
              - NCCL_NSOCKS_PERTHREAD=4
              - /opt/nccl-tests/build/all_reduce_perf
              - -b
              - "8"
              - -e
              - 128M
              - -f
              - "2"
              - -g
              - "1"
    Worker:
      replicas: 2
      template:
        spec:
          tolerations:
          - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
          containers:
          - name: worker
            image: public.ecr.aws/hpc-cloud/nccl-tests:latest
            resources:
              limits:
                nvidia.com/gpu: 1
EOF
```

### Five things in there that are load-bearing

**`-x LD_LIBRARY_PATH` is mandatory.** Without it you get
`libnccl.so.2: cannot open shared object file` — even though the library exists and the
container's `LD_LIBRARY_PATH` includes it. The launcher SSHes into workers, and **sshd
builds a fresh environment per session**; it does not inherit PID 1's environment. The
solo pod works, the MPI job doesn't, and the error points at a missing file rather than a
missing variable.

**`-x` flags must come BEFORE the binary path.** Anything after it is parsed by
`all_reduce_perf`, not by `mpirun`. Appending them (e.g. via `jq '... args += [...]'`)
silently does nothing. Verify with:

```bash
kubectl exec <worker-pod> -- sh -c 'env | grep NCCL'
```

**`NCCL_SOCKET_IFNAME`** must match the actual interface. `eth0` inside pods with pod
networking; **`ens5`** for `hostNetwork: true`. `eth0` does not exist on the host on
AL2023. Wrong value → ranks bootstrap then hang forever with no error.

**`activeDeadlineSeconds: 900`.** NCCL's default collective timeout is **30 minutes**, so
a hung job looks healthy for half an hour.

**`cleanPodPolicy: All`.** With `Running`, worker pods survive job completion and keep
holding GPUs — the next job then sits `Pending` with `Insufficient nvidia.com/gpu`.

### Read the results

```bash
sleep 150
L=$(kubectl get pod -l training.kubeflow.org/job-name=nccl-2node,training.kubeflow.org/job-role=launcher -o jsonpath='{.items[0].metadata.name}')
kubectl logs $L --tail=32
kubectl get pods -l training.kubeflow.org/job-name=nccl-2node -o wide
kubectl delete mpijob nccl-2node
```

Check the workers landed on **different** nodes before trusting any number.

Expected log noise, all harmless on a non-EFA instance:

```
NET/OFI ... undefined symbol: ncclProfiler_v1
NCCL_OFI_TUNER is not available for platform : g5.xlarge
libnccl-tuner.so / libnccl-gin.so / libnccl-env.so: cannot open shared object file
misc/ibvwrap.cc:173 NCCL WARN lib wrapper not initialized
```

Confirm `NET/Socket : Using [0]eth0:10.244.x.x` appears — that's the transport actually
selected.

## 7.4 hostNetwork variant — documented, not working

The goal: escape the global Cilium MTU of 1370 and use `ens5` at 9001 directly. Add to
**both** launcher and worker pod specs:

```yaml
          hostNetwork: true
          dnsPolicy: ClusterFirstWithHostNet
```

and change `NCCL_SOCKET_IFNAME=ens5`.

**This did not work in testing — it hangs before NCCL starts.** Likely cause: with
`hostNetwork`, the worker container's sshd tries to bind port 22 on the host, colliding
with the node's own sshd. `mpirun` then reaches the node's real sshd, which has no MPI
keys.

Untested fix — move MPI's sshd to another port. Worker container:

```yaml
            command: ["/usr/sbin/sshd"]
            args: ["-De", "-p", "2222"]
```

Launcher args, before `-x LD_LIBRARY_PATH`:

```yaml
              - -mca
              - plm_rsh_args
              - "-p 2222"
```

Diagnostics if you return to this:

```bash
L=$(kubectl get pod -l training.kubeflow.org/job-name=<job>,training.kubeflow.org/job-role=launcher -o jsonpath='{.items[0].metadata.name}')
kubectl exec $L -- sh -c 'ps aux | grep -E "mpirun|ssh" | grep -v grep'
kubectl exec $L -- sh -c 'cat /etc/mpi/hostfile; timeout 10 ssh -o StrictHostKeyChecking=no <worker> hostname 2>&1 | tail -3'
```

## 7.5 The most useful finding: variance

Two runs of the **identical** configuration:

| Run | busbw @ 128MB | Avg busbw |
|---|---|---|
| 1 | 0.58 GB/s | 0.227 GB/s |
| 2 | 0.44 GB/s | 0.172 GB/s |

**~25% run-to-run variance on identical config.** Almost certainly the shared 10 Gbps
network on `g5.xlarge` — no dedicated bandwidth, noisy neighbours.

Two consequences that matter more than the absolute numbers:

- **A single run is not a baseline.** Record a range across 3+ runs.
- **Any chaos experiment producing less than ~25% change is indistinguishable from
  noise.** A 10% latency injection will not be detectable here.

---

# Part 8 — vLLM

## 8.1 Deploy

```bash
kubectl create secret generic vllm-api-key \
  --from-literal=key="$(openssl rand -hex 24)" -n default

cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels: {app: vllm}
  template:
    metadata:
      labels: {app: vllm}
    spec:
      enableServiceLinks: false
      nodeSelector:
        kubernetes.io/hostname: <gpu-node-1-hostname>
      tolerations:
      - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
      containers:
      - name: vllm
        image: vllm/vllm-openai:v0.26.0
        args:
          - --model=Qwen/Qwen2.5-7B-Instruct
          - --dtype=bfloat16
          - --gpu-memory-utilization=0.90
          - --max-model-len=8192
          - --port=8000
        env:
        - {name: HF_HOME, value: /mnt/models/hf}
        - name: VLLM_API_KEY
          valueFrom:
            secretKeyRef: {name: vllm-api-key, key: key}
        ports:
        - containerPort: 8000
        resources:
          limits:
            nvidia.com/gpu: 1
        volumeMounts:
        - {name: models, mountPath: /mnt/models}
        - {name: shm, mountPath: /dev/shm}
        readinessProbe:
          httpGet: {path: /health, port: 8000}
          initialDelaySeconds: 120
          periodSeconds: 15
          failureThreshold: 60
      volumes:
      - name: models
        hostPath: {path: /mnt/models, type: Directory}
      - name: shm
        emptyDir: {medium: Memory, sizeLimit: 8Gi}
---
apiVersion: v1
kind: Service
metadata:
  name: vllm
  labels: {app: vllm}
spec:
  selector: {app: vllm}
  ports:
  - {name: http, port: 8000, targetPort: 8000}
EOF
```

## 8.2 The five settings that matter

**`enableServiceLinks: false`** — the bug that took longest. Kubernetes injects legacy
Docker-link env vars for every Service into every pod in the namespace, uppercased. A
Service named `vllm` therefore produces `VLLM_PORT=tcp://10.x.x.x:8000`. vLLM reads
`VLLM_PORT` as its own config and dies:

```
ValueError: VLLM_PORT 'tcp://10.110.95.60:8000' appears to be a URI.
```

The traceback surfaces as `RuntimeError: Engine core initialization failed. See root cause
above` in the API server — the actual error is in the `EngineCore` subprocess output
further up the log. (Renaming the Service to `llm` also works but leaves the trap set for
the next app in that namespace.)

**`strategy: type: Recreate`** — with only 2 GPUs and one held by the running pod, a
`RollingUpdate` deadlocks: the new pod waits for a GPU, the old pod waits for the new one
to be Ready. It sits `Pending` forever with no error, no restarts, and a healthy-looking
cluster. **`RollingUpdate` structurally cannot work for a single-GPU deployment.**

**`/dev/shm` as a memory-backed `emptyDir`** — containers default to 64MB, and vLLM needs
far more for worker IPC.

**`nodeSelector` pinning to one node** — `/mnt/models` is node-local instance store.

**Pin the image tag.** `:latest` was 0.26.0 at time of writing.

Also: `--model` is deprecated in favour of a positional argument, and system RAM is
16GB against ~15.2GB of bf16 weights — tight. If it OOMs (exit 137), drop to
`Qwen/Qwen2.5-3B-Instruct` or use an AWQ checkpoint.

## 8.3 Watching startup

**`kubectl logs deploy/vllm` picks an arbitrary pod when multiple ReplicaSets exist** —
it will happily show a dead pod's logs and mislead you into thinking a fix failed. Use the
newest pod by name:

```bash
POD=$(kubectl get pods -l app=vllm --sort-by=.metadata.creationTimestamp -o jsonpath='{.items[-1].metadata.name}')
kubectl logs -f $POD
```

Cold start ~5–10 min (15GB download + CUDA graph capture). Warm start ~1–2 min.
`Application startup complete` is the finish line.

Tidy up dead ReplicaSets afterwards:

```bash
kubectl get rs -l app=vllm
kubectl delete rs <the ones with DESIRED 0>
```

## 8.4 Test

```bash
KEY=$(kubectl get secret vllm-api-key -o jsonpath='{.data.key}' | base64 -d)

kubectl run curl --rm -i --restart=Never --image=curlimages/curl -- \
  curl -s http://vllm.default.svc:8000/v1/chat/completions \
  -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"model":"Qwen/Qwen2.5-7B-Instruct","messages":[{"role":"user","content":"In one sentence: what does NCCL do?"}],"max_tokens":60}'
```

## 8.5 Metrics

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: vllm
  namespace: monitoring
  labels:
    release: kps
spec:
  namespaceSelector:
    matchNames: ["default"]
  selector:
    matchLabels:
      app: vllm
  endpoints:
  - port: http
    path: /metrics
    interval: 30s
EOF
```

```promql
vllm:num_requests_running
vllm:num_requests_waiting
rate(vllm:request_success_total[1m])
histogram_quantile(0.95, rate(vllm:time_to_first_token_seconds_bucket[5m]))
histogram_quantile(0.95, rate(vllm:e2e_request_latency_seconds_bucket[5m]))
vllm:gpu_cache_usage_perc
```

`num_requests_waiting` is the one that moves first when something upstream is wrong.

## 8.6 Load test

```bash
KEY=$(kubectl get secret vllm-api-key -o jsonpath='{.data.key}' | base64 -d)

kubectl run loadgen --rm -i --restart=Never --image=curlimages/curl -- sh -c "
for i in \$(seq 1 20); do
  curl -s -o /dev/null http://vllm.default.svc:8000/v1/chat/completions \
    -H 'Authorization: Bearer $KEY' -H 'Content-Type: application/json' \
    -d '{\"model\":\"Qwen/Qwen2.5-7B-Instruct\",\"messages\":[{\"role\":\"user\",\"content\":\"Write a paragraph about distributed systems.\"}],\"max_tokens\":300}' &
done
wait
echo done
"
```

Watch `num_requests_waiting` climb above zero and `DCGM_FI_DEV_POWER_USAGE` jump from
11W toward 250–300W.

---

# Part 9 — Operations

## Stopping and starting — the full checklist

**~$2.01/hour for the pair.** On-demand billing does not pause on its own.

```bash
aws ec2 stop-instances  --region us-east-1 --instance-ids <gpu-1> <gpu-2>
aws ec2 start-instances --region us-east-1 --instance-ids <gpu-1> <gpu-2>
```

Private IPs and EBS roots survive. Instance store does not.

**After every start, verify in this order:**

```bash
# [CP]
kubectl get nodes -o wide
kubectl -n monitoring get ds alloy dcgm-dcgm-exporter
kubectl -n nvidia-device-plugin get ds
kubectl get pods -A -o wide | grep -vE 'Running|Completed'
```

```bash
# [GPU] each node
systemctl is-enabled containerd kubelet
systemctl is-active containerd kubelet
nvidia-smi
df -h /mnt/models          # must be the 233G device, not the root fs
systemctl status prepare-instance-store.service --no-pager
systemctl status restore-models.service --no-pager
du -sh /mnt/models/hf
```

`df -h /mnt/models` showing your **root** filesystem means the mount failed and anything
writing there is filling the root disk.

## Known post-restart failure modes

| Symptom | Cause |
|---|---|
| Node `NotReady`, kubelet crashlooping on CRI socket | containerd not `enable`d |
| `/mnt/models` is the root fs | instance store came back raw; mount unit failed |
| vLLM re-downloads 15GB | restore ran before the mount existed, or tar missing from S3 |
| Root disk filling, NVMe at 1% | pod bound `hostPath` before the mount existed |
| Operator pods fail with "too many open files" | inotify limits reset / never applied |

## GPU capacity is the scarcest resource

Two GPUs total. **Nothing warns you loudly when they're exhausted** — pods just sit
`Pending`.

```bash
kubectl get pods -A -o wide | grep -E 'nccl|vllm|gpu'
kubectl describe node <gpu-node> | grep -A6 'Allocated resources'
```

vLLM and a 2-node NCCL job cannot coexist. Delete MPIJobs before deploying vLLM.

## Spot, if you go back to it

Install the **AWS Node Termination Handler** as a DaemonSet on GPU nodes, IMDS mode. It
watches for the 2-minute interruption notice and cordons + drains.

Also lower `NCCL_TIMEOUT` during experiments — a reclaimed rank leaves the collective
hung for 30 minutes by default.

---

# Part 10 — Gotchas from this phase

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | Bootstrap dies at first `dnf install` | `curl`/`gnupg2` conflict with `-minimal` packages | don't install them |
| 2 | `No match for kernel-devel-<ver>` | AL2023 uses versioned names | `kernel6.18-devel` |
| 3 | Kernel devel unresolvable after update | `--exclude=kernel*` | plain `dnf update`, derive from `uname -r` |
| 4 | Pods die under memory pressure, no logs | `nvidia-ctk` reverted `SystemdCgroup` | `sed` again after it runs |
| 5 | Script never reaches the end | `set -e` aborted it | `tail /var/log/lab-bootstrap.log` |
| 6 | Device plugin `DESIRED 0`, no error | chart's NFD `nodeAffinity` | label `nvidia.com/gpu.present=true` |
| 7 | Helm `nodeSelector` becomes a nested map | `--set` escaping | use a values file |
| 8 | DCGM `OOMKilled` after "initialized!" | 256Mi too low | 1Gi |
| 9 | ServiceMonitor created but ignored | missing `release: kps` | add the label |
| 10 | `libnccl.so.2: cannot open shared object file` | sshd doesn't inherit `LD_LIBRARY_PATH` | `-x LD_LIBRARY_PATH` |
| 11 | `-x` env vars have no effect | placed after the binary path | put them before it |
| 12 | New MPIJob `Pending`, `Insufficient nvidia.com/gpu` | `cleanPodPolicy: Running` kept old workers | `cleanPodPolicy: All` |
| 13 | Job appears healthy for 30 min then dies | NCCL default timeout | `activeDeadlineSeconds` |
| 14 | NCCL hangs at bootstrap, no error | wrong `NCCL_SOCKET_IFNAME`, or SG has no self-rule | `eth0` in pods, `ens5` on host |
| 15 | `VLLM_PORT ... appears to be a URI` | Service name collides with app env prefix | `enableServiceLinks: false` |
| 16 | vLLM pod `Pending` forever after a patch | RollingUpdate needs a 3rd GPU | `strategy: Recreate` |
| 17 | `kubectl logs deploy/x` shows stale errors | picks an arbitrary pod across ReplicaSets | select newest pod by name |
| 18 | Benchmark result differs 25% between runs | shared network on `g5.xlarge` | run 3×, record a range |
| 19 | **Node `NotReady` after stop/start, kubelet crashloop on CRI socket** | `systemctl restart containerd` never enabled it for boot | `systemctl enable --now` |
| 20 | **`/mnt/models` empty after start** | stop/start wipes the instance store *filesystem*, not just data | `prepare-instance-store.service` re-formats |
| 21 | **Script would `mkfs` the root disk** | NVMe names not stable; `nvme0n1` was root on one node, instance store on the other | identify by `MODEL` containing "Instance Storage" + `findmnt` for root |
| 22 | **Root disk filling, NVMe at 1% used** | pod bound `hostPath` before the mount existed; writes went to the shadowed directory | mount `Before=kubelet.service` |
| 23 | **S3 "backup" is 10 KiB** | `tar` failed but `aws s3 cp -` uploaded the empty pipe | `set -o pipefail` |
| 24 | **Node `NotReady` for 30 min after start** | `restore-models.service` had `Before=kubelet` and a 1800s timeout | remove that ordering; only the *mount* gates kubelet |
| 25 | **`unable to start manager: too many open files`** | `fs.inotify.max_user_instances` default 128 | raise to 1024 |
| 26 | Editing a script has no effect | `Type=oneshot` + `RemainAfterExit=yes`; `start` is a no-op | `systemctl restart` |

**Pattern worth internalising:** #6, #9, #12, #16, #20 and #22 all produce *silence*
rather than errors — a resource that never schedules, an object that's ignored, a pod that
never starts, data written to the wrong disk. When something simply doesn't happen, check
admission-time constraints and mount state before reading application logs.

**Second pattern:** #19, #20, #21, #24 were all invisible until the first stop/start.
Anything built by a script that was run by hand should be validated with a reboot before
you trust it.

---

# Part 11 — Reference

## Deployed

```
2 × g5.xlarge, AL2023, kernel 6.18.38-73.137
  NVIDIA driver 595.71.05, CUDA 13.2
  nvidia-container-toolkit, containerd 2.2.5, SystemdCgroup true
  kubelet/kubeadm/kubectl 1.34.9
  /mnt/models on 232G instance-store NVMe (xfs), managed by systemd unit
  fs.inotify.max_user_instances = 1024

nvidia-device-plugin  ns nvidia-device-plugin, DaemonSet 2/2
dcgm-exporter "dcgm"  ns monitoring, DaemonSet 2/2, ServiceMonitor → kps
mpi-operator          ns mpi-operator, MPIJob CRD v2beta1
vllm                  ns default, Qwen2.5-7B-Instruct, vllm-openai:v0.26.0
                      Service vllm:8000, ServiceMonitor → kps
```

## systemd units on GPU nodes

```
prepare-instance-store.service   Before=restore-models.service kubelet.service
restore-models.service           After=prepare-instance-store.service, NOT before kubelet
containerd.service               enabled
kubelet.service                  enabled
```

## Node labels and taints

```
lab.webkaya.com/gpu=a10g          set by kubelet at registration
lab.webkaya.com/location=aws      set by kubelet at registration
nvidia.com/gpu.present=true       required by device plugin affinity
taint: nvidia.com/gpu=present:NoSchedule
```

## Baselines — 25 July 2026

```
A10G idle                     28C, 11W / 300W, 0MiB / 23028MiB
Single-GPU algbw @128MB       ~240 GB/s   (memory bandwidth, not network)
2-node busbw @128MB           0.44 - 0.58 GB/s   ±25% run-to-run
2-node avg busbw              0.172 - 0.227 GB/s
2-node latency @8B            ~257 µs   (mostly NCCL proxy overhead; VPC RTT is ~100µs)
Transport                     NET/Socket (no EFA on g5.xlarge)
Cross-AZ ping to control plane 0.6 - 1.4 ms
vLLM cold start               5-10 min;  warm start 1-2 min
Model cache                   15 GB on disk, 14.2 GiB as tar in S3
S3 restore via gateway EP     15 GB in 85 s  (~180 MB/s)
```

## Environment variables for NCCL

```bash
NCCL_SOCKET_IFNAME=eth0      # pods; ens5 for hostNetwork or host-level
NCCL_IB_DISABLE=1            # no InfiniBand
NCCL_NET_PLUGIN=none         # skip the AWS OFI plugin (no EFA)
NCCL_DEBUG=INFO              # WARN once bootstrap is known-good
NCCL_SOCKET_NTHREADS=4
NCCL_NSOCKS_PERTHREAD=4
LD_LIBRARY_PATH              # must be forwarded with -x
```

## Instance IDs

```
control plane   i-09fd32f9f35c5b50b   t3.large      us-east-1b   172.31.27.239
gpu             i-0dc72b4bab285d075   g5.xlarge     us-east-1f
gpu             i-0c197e442c1faeba3   g5.xlarge     us-east-1f
node names      ip-172-31-65-76.ec2.internal
                ip-172-31-79-247.ec2.internal
```

## Open items

- **hostNetwork NCCL never worked** (§7.4). The 1370-vs-9001 MTU delta remains unmeasured.
- **`--model` is deprecated** in vLLM; move to a positional argument.
- **Second GPU is idle** — a natural home for an embedding model to serve the agent's RAG.
- **NCCL baseline is 2 runs, not 3+.** Range is known, mean is not well established.
