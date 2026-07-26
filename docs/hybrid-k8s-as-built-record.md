# Hybrid Kubernetes cluster — as-built record

AWS control plane + on-prem VMware worker joined over WireGuard.
Built and verified 25 July 2026.

This is the corrected record, not the original plan. Several values here differ from
the first draft runbook — those are marked and explained in the Corrections log at the end.
Where they disagree, **this file is right**.

---

## 1. Environment

| | Control plane | Worker |
|---|---|---|
| Location | AWS us-east-1 | Home, VMware Workstation |
| Hostname | `ip-172-31-27-239.ec2.internal` | `vmw-worker-1` |
| OS | Amazon Linux 2023.12 | Ubuntu 24.04.3 LTS |
| Kernel | 6.18.36 | 6.8.0-86 |
| Instance / spec | t3.large | 2 vCPU VM, VMware NAT |
| Primary NIC | **`ens5`** | **`ens33`** |
| NIC MTU | 9001 (VPC jumbo) | 1500 |
| Kubernetes | v1.34.9 | v1.34.9 |
| containerd | 2.2.5 | 2.2.1 |
| Node InternalIP | `172.31.27.239` | **`10.88.0.2`** (tunnel) |
| Pod CIDR | `10.244.0.0/24` | `10.244.1.0/24` |

NIC names matter later: NCCL, iperf, and tcpdump all need the right interface, and
`eth0` does not exist on either box.

## 2. Address plan

| Range | Purpose | Notes |
|---|---|---|
| `172.31.0.0/16` | AWS default VPC | control plane at `172.31.27.239` |
| `192.168.33.0/24` | Home LAN (VMware NAT) | VM at `192.168.33.131`, gw `192.168.33.2` |
| `10.88.0.0/24` | WireGuard tunnel | `.1` = AWS, `.2` = worker |
| `10.244.0.0/16` | Pod CIDR | `/24` per node, allocated by controller-manager |
| `10.96.0.0/12` | Service CIDR | kubeadm default; CoreDNS at `10.96.0.10` |

All five are disjoint — verified before building the tunnel. Checking this first is not
optional: routing `172.31.0.0/16` into `wg0` would have captured LAN traffic (including
the SSH session) had the home LAN overlapped.

`172.17.0.0/16` also exists on `docker0`. It does **not** overlap `172.31.0.0/16`.

## 3. Public endpoints

```
EC2 Elastic IP   35.173.99.149      (Elastic, survives stop/start)
Home public IP   37.203.155.105     (residential — WILL rotate)
Domain           webkaya.com        (registrar: GoDaddy, unused so far)
```

## 4. Security group — final state

| Rule | Port | Source | Keep? |
|---|---|---|---|
| SSH | TCP 22 | `37.203.155.105/32` | yes, but see risk below |
| WireGuard | UDP 51820 | `0.0.0.0/0` | yes |
| Kubernetes API | TCP 6443 | `37.203.155.105/32` | **delete — redundant** |

`0.0.0.0/0` on 51820 is deliberate. WireGuard does not respond to unauthenticated
packets, so there is nothing to probe or fingerprint, and a `/32` scoped to a
residential IP would fail silently at the worst possible time.

6443 is redundant because the worker reaches the apiserver through the tunnel, and the
cert SANs don't include the public IP anyway.

**Standing risk:** SSH is scoped to a rotating residential IP. When it changes, SSH
breaks. Recovery is EC2 Serial Console or Session Manager.

---

## 5. Control plane — what was changed

Cluster already existed (kubeadm init, 7 days prior) with Flannel. CIDRs from that
init were checked and kept — they were correct.

### 5.1 Remove Flannel residue

The DaemonSet had been deleted but three things remained, and any one of them will
break Cilium:

```bash
rm -f /etc/cni/net.d/10-flannel.conflist
ip link delete flannel.1
ip link delete cni0
rm -rf /run/flannel /var/lib/cni/flannel
```

Verify `/etc/cni/net.d/` is empty and neither interface exists.

### 5.2 Remove kube-proxy

```bash
kubectl -n kube-system delete ds kube-proxy
kubectl -n kube-system delete cm kube-proxy
iptables-save  | grep -v KUBE | iptables-restore
ip6tables-save | grep -v KUBE | ip6tables-restore
```

Safe because the apiserver listens directly on 6443, not through a `KUBE-` chain.
Doing this on a one-node, zero-workload cluster is the cheapest it will ever be.

### 5.3 Install Cilium

```bash
helm repo add cilium https://helm.cilium.io/ && helm repo update

helm install cilium cilium/cilium --version 1.19.6 \
  --namespace kube-system \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=172.31.27.239 \
  --set k8sServicePort=6443 \
  --set ipam.mode=kubernetes \
  --set MTU=1420 \
  --set operator.replicas=1 \
  --set hubble.relay.enabled=true \
  --set hubble.ui.enabled=true

kubectl -n kube-system rollout restart deployment coredns
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

Four flags carry real weight:

- **`MTU=1420`** — Cilium reads this as the *underlay* MTU and subtracts VXLAN's
  50 bytes itself to reach a pod route MTU of 1370. Do not pre-subtract. See §11.
- **`k8sServiceHost` is an IP, not a name.** The Cilium agent needs the apiserver
  before CoreDNS exists; a hostname there is a bootstrap loop.
- **`ipam.mode=kubernetes`** — the controller-manager already runs
  `allocate-node-cidrs=true` over `10.244.0.0/16`. This mode reads those allocations.
  `cluster-pool` mode would run a second independent allocator over the same range:
  it works, but two allocators over one CIDR is a bad thing to debug at 2am.
- **`operator.replicas=1`** — the default 2 has a required anti-affinity rule, so the
  second replica pends forever on a small cluster. A permanently pending pod is a
  false alarm you don't want baked into a lab about alerting.

The untaint is needed because there was nowhere else to schedule. Revisit once GPU
workers exist and inference pods shouldn't land on etcd's node.

---

## 6. WireGuard tunnel

Chosen over AWS Site-to-Site VPN: $0 vs ~$36/mo, no home router config, works behind
double NAT, one port to open, and `wg show` beats CloudWatch archaeology.

The worker is behind VMware NAT *inside* home router NAT. This is fine — the home side
dials out and the AWS side learns the peer address from the handshake.

### 6.1 Key generation (both hosts)

```bash
mkdir -p /etc/wireguard && cd /etc/wireguard
umask 077
wg genkey > privatekey
wg pubkey < privatekey > publickey
chmod 600 privatekey
cat publickey
```

Two separate commands, not a `tee` pipeline — the pipeline can half-succeed.
`umask 077` stops the private key being briefly world-readable.

Public keys (safe to record):

```
AWS    1JlNZMN81BN8WT+7qT4SuBTVgiikrpAx76Qsi2KQlE0=
Worker AaIatvODuarvoT/QZVO9jSFqqSreicrohFI/4UUU03I=
```

Private keys live only in `/etc/wireguard/privatekey` on each host. Never recorded.

### 6.2 AWS `/etc/wireguard/wg0.conf`

```ini
[Interface]
Address    = 10.88.0.1/24
ListenPort = 51820
PrivateKey = <from /etc/wireguard/privatekey>
MTU        = 1420

[Peer]
PublicKey  = AaIatvODuarvoT/QZVO9jSFqqSreicrohFI/4UUU03I=
AllowedIPs = 10.88.0.2/32
```

No `Endpoint` line, deliberately — the listener learns the peer address from its
handshake, so the home IP can rotate freely.

### 6.3 Worker `/etc/wireguard/wg0.conf`

```ini
[Interface]
Address    = 10.88.0.2/24
PrivateKey = <from /etc/wireguard/privatekey>
MTU        = 1420

[Peer]
PublicKey           = 1JlNZMN81BN8WT+7qT4SuBTVgiikrpAx76Qsi2KQlE0=
Endpoint            = 35.173.99.149:51820
AllowedIPs          = 10.88.0.0/24, 172.31.0.0/16
PersistentKeepalive = 25
```

Two lines doing heavy lifting:

- **`AllowedIPs` includes the whole VPC.** This is what lets the worker reach the
  apiserver at `172.31.27.239` — an address already in the cert SANs. It is the reason
  **no certificate regeneration was needed**, which is the step that usually goes
  wrong in hybrid builds.
- **`PersistentKeepalive = 25`** holds the NAT mapping open. Without it the home
  router forgets the flow in ~30s and the apiserver can no longer reach the kubelet.
  Presents as a node flapping Ready/NotReady and looks like a Kubernetes fault.

Then on both: `systemctl enable --now wg-quick@wg0`

### 6.4 Both sides use MTU 1420

`wg-quick`'s default. 1500 minus 60 bytes of WireGuard overhead is 1440, so 1420
leaves headroom for an IPv6 outer header.

---

## 7. Worker reset and preparation

### 7.1 Reset

```bash
kubeadm reset -f --cri-socket unix:///run/containerd/containerd.sock
```

`cni plugin not initialized` warnings here are expected when the CNI config was
already deleted — the following `systemctl restart containerd` clears the sandboxes.

### 7.2 Clear what reset leaves behind

This residue is the usual cause of a join that reports success and never goes Ready:

```bash
rm -rf /etc/cni/net.d /var/lib/cni /var/lib/etcd /etc/kubernetes
rm -rf /root/.kube /home/*/.kube

for i in cni0 flannel.1 cilium_host cilium_net cilium_vxlan lxc_health; do
  ip link delete "$i" 2>/dev/null
done
rm -rf /sys/fs/bpf/tc/globals/cilium_* 2>/dev/null

iptables -F; iptables -t nat -F; iptables -t mangle -F; iptables -X
iptables -P INPUT ACCEPT; iptables -P FORWARD ACCEPT; iptables -P OUTPUT ACCEPT

systemctl restart containerd
```

- **`wg0` is not in that list, deliberately.** The tunnel stays up throughout.
- **The `-P ... ACCEPT` lines are not optional** when Docker is installed. Docker sets
  the FORWARD policy to DROP; `-F` clears rules but leaves policies. Miss this and pod
  traffic is dropped silently with no rule to point at.

### 7.3 Swap off permanently

Ubuntu 24.04 uses `/swap.img`, which survives a naive `swapoff`:

```bash
swapoff -a
sed -i '/[[:space:]]swap[[:space:]]/s/^/#/' /etc/fstab
systemctl mask swap.img.swap
swapon --show      # must print NOTHING
```

### 7.4 Clock — VMware-specific

A suspended or snapshot-restored VM returns with a skewed clock, and TLS to the
apiserver then fails with errors that point nowhere useful.

Ubuntu 24.04's systemd-timesyncd was already synced, so chrony wasn't needed. Only
this was required:

```bash
vmware-toolbox-cmd timesync disable
timedatectl status     # want: System clock synchronized: yes
```

**Standing rule: shut this VM down cleanly. Never suspend it.**

### 7.5 Kernel prerequisites

```bash
cat <<EOF > /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
modprobe overlay && modprobe br_netfilter

cat <<EOF > /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sysctl --system
```

### 7.6 containerd cgroup driver

The highest-consequence step on the worker. Wrong, and pods start fine then die under
memory pressure with nothing useful logged.

```bash
containerd config default > /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
grep -n SystemdCgroup /etc/containerd/config.toml   # MUST show "= true"
systemctl restart containerd
```

If the grep returns nothing, the containerd 2.x schema differs — edit by hand under
the runc options block. Do not assume.

### 7.7 crictl

```bash
cat <<EOF > /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
EOF
```

### 7.8 Match the control plane's patch version

Worker was on 1.34.1, control plane on 1.34.9. Same minor would have joined fine, but
matching removes a variable for the cost of one command:

```bash
apt-mark unhold kubelet kubeadm kubectl
apt update && apt-cache madison kubeadm | head -5
apt install -y kubelet=1.34.9-1.1 kubeadm=1.34.9-1.1 kubectl=1.34.9-1.1
apt-mark hold kubelet kubeadm kubectl
```

### 7.9 Pin the kubelet to the tunnel address

**The step the entire hybrid design depends on.**

```bash
echo 'KUBELET_EXTRA_ARGS="--node-ip=10.88.0.2"' > /etc/default/kubelet
systemctl daemon-reload
```

Without it the kubelet registers `192.168.33.131` — unreachable from AWS. The node
joins and appears Ready, then fails in confusing ways.

### 7.10 Neutralise Docker

```bash
systemctl disable --now docker docker.socket
systemctl mask docker docker.socket
ip link delete docker0
iptables -L FORWARD -n | head -1    # want: policy ACCEPT
```

---

## 8. Join

On AWS:

```bash
kubeadm token create --print-join-command
```

Confirm the endpoint reads `172.31.27.239:6443`. Substitute it if not — that's the
tunnel-reachable address and it's already a cert SAN.

On the worker:

```bash
kubeadm join 172.31.27.239:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --cri-socket unix:///run/containerd/containerd.sock
```

Expect a pause at `Waiting for the kubelet to perform the TLS Bootstrap` — that's the
80ms round trip. Node reached Ready in ~34s.

Labels:

```bash
kubectl label node vmw-worker-1 \
  topology.kubernetes.io/zone=home \
  node.kubernetes.io/instance-type=vmware \
  lab.webkaya.com/location=onprem
```

**Join tokens expire after 24h.** Regenerate with the same command as above.

---

## 9. Verification suite

Keep this. It's the regression test for anything that touches networking.

### Tunnel health (from the worker)

```bash
wg show                                     # want a recent handshake, both directions
ping -c3 10.88.0.1                          # tunnel address
ping -c3 172.31.27.239                      # VPC IP via tunnel
ip route get 172.31.27.239                  # MUST say "dev wg0"
curl -k -m5 -o /dev/null -w '%{http_code}\n' https://172.31.27.239:6443/healthz
```

### Cluster health (from AWS)

```bash
kubectl get nodes -o wide                   # worker INTERNAL-IP must be 10.88.0.2
kubectl -n kube-system get pods -l k8s-app=cilium -o wide
kubectl get --raw "/api/v1/nodes/vmw-worker-1/proxy/healthz"
```

That last one is the check `PersistentKeepalive` exists to protect — it proves traffic
flows *from* AWS *to* home, the direction that dies when a NAT mapping lapses.

### Datapath

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata: {name: home}
spec:
  nodeName: vmw-worker-1
  containers: [{name: net, image: nicolaka/netshoot, command: ["sleep","3600"]}]
---
apiVersion: v1
kind: Pod
metadata: {name: aws}
spec:
  nodeName: ip-172-31-27-239.ec2.internal
  containers: [{name: net, image: nicolaka/netshoot, command: ["sleep","3600"]}]
EOF
kubectl wait --for=condition=Ready pod/home pod/aws --timeout=180s

HOME_IP=$(kubectl get pod home -o jsonpath='{.status.podIP}')
AWS_IP=$(kubectl get pod aws  -o jsonpath='{.status.podIP}')

kubectl exec aws -- ip link show eth0 | head -1      # want mtu 1420
kubectl exec aws -- ip route | head -1               # want mtu 1370
kubectl exec aws -- ping -c3 $HOME_IP                # pod-to-pod
kubectl exec aws -- ping -M do -s 1342 -c2 $HOME_IP  # MUST PASS
kubectl exec aws -- ping -M do -s 1350 -c2 $HOME_IP  # MUST FAIL
kubectl exec home -- curl -sk -o /dev/null -w '%{http_code}\n' https://10.96.0.1/healthz
kubectl exec home -- curl -sk -o /dev/null -w '%{http_code}\n' \
  https://kubernetes.default.svc.cluster.local/healthz

kubectl delete pod home aws
```

The 1342-pass / 1350-fail pair is the MTU proof. Both halves matter: one alone doesn't
tell you where the boundary is.

`https://10.96.0.1/healthz` from the home pod is the strongest single test in the
suite — a virtual ClusterIP that exists only in eBPF maps, resolved and translated in
London, reaching an apiserver in Virginia.

### Throughput

```bash
kubectl exec aws -- sh -c 'iperf3 -s -D; sleep 1'
kubectl exec home -- iperf3 -c $AWS_IP -t 10 -P 4 | tail -5
```

---

## 10. Verified baselines — 25 July 2026

Reference values for chaos experiments. Re-measure after any network change.

| Metric | Value |
|---|---|
| Node-to-node RTT (`wg0`) | min 80.0 / avg 82.2 / max 94.6 / mdev 3.4 ms |
| Pod-to-pod RTT | avg 81.2 ms |
| Throughput, 4 streams | 30 Mbit/s |
| Retransmits over 38 MB | 412 (ISP congestion, not the tunnel) |
| Pod link MTU | 1420 |
| Pod route MTU | 1370 |
| Largest ICMP payload | 1342 bytes |
| Worker join → Ready | ~34 s |

30 Mbit/s is bounded by the home upload, not by anything configured. The 82ms is a
London↔us-east-1 transatlantic hop and is near optimal for that path — `eu-west-2`
would give ~10ms if ever rebuilt, though region choice should follow GPU quota
availability rather than latency.

---

## 11. The MTU chain — worth understanding once

Where the numbers come from:

```
1500   home path MTU (Ethernet)
-  60  WireGuard overhead (20 IPv4 + 8 UDP + 16 header + 16 auth tag)
= 1440  → wg0 set to 1420 (wg-quick default, IPv6 headroom)
-  50  Cilium VXLAN overhead
= 1370  pod route MTU
-  28  ICMP + IP header
= 1342  largest pingable payload
```

**The trap:** Cilium's `MTU=` Helm value is the *underlay* MTU. Cilium subtracts the
50-byte VXLAN overhead itself. Setting `MTU=1370` therefore yields a pod route MTU of
**1320** — the subtraction happens twice.

Cilium also leaves the pod's `eth0` at the underlay value (1420) so it can still
*receive* full-size frames, and enforces the limit via a route MTU instead. So
`ip link` and `ip route` legitimately disagree, and **`ip route` is the number that
matters**.

Why this is worth care: TCP clamps its MSS to the route MTU, so a wrong-but-lower
value still *works*. Throughput tests pass. Nothing errors. You lose 50 bytes of
payload per packet and never find out — until you're mid-way through diagnosing
something else.

Symptom to memorise: **small requests fine, large ones hang.** Almost always MTU.

---

## 12. Corrections log

Mistakes made and found during this build. Recorded because each cost real time.

| # | Wrong | Right | Why it mattered |
|---|---|---|---|
| 1 | `MTU=1370` | `MTU=1420` | VXLAN overhead subtracted twice → pod MTU 1320 |
| 2 | `NCCL_SOCKET_IFNAME=eth0` | `ens5` (AWS), `ens33` (VM) | `eth0` exists on neither host |
| 3 | `10.10.0.0/16` VPC | `172.31.0.0/16` | default VPC, not a custom one |
| 4 | `ipam.mode=cluster-pool` | `ipam.mode=kubernetes` | controller-manager already allocates |
| 5 | Upgrade to 1.35 | Stay on 1.34.9 | don't change 3 things at once |
| 6 | `--api-server-advertise-address` | `--apiserver-advertise-address` | not a real flag |
| 7 | Untaint step omitted from walkthrough | required | Hubble pods pended |
| 8 | `operator.replicas` left at 2 | `1` | anti-affinity → permanent pending pod |
| 9 | busybox `nslookup` as DNS test | `curl` by name | busybox ignores `search`/`ndots` |
| 10 | `ip -br link` to read MTU | `ip link show <dev>` | `-br` omits the MTU column |
| 11 | Tested underlay MTU from inside a pod | test from the host | pod `eth0` is 1420, can't emit 1500 |
| 12 | Called `192.168.33.131` a tutorial artefact | it's the real VM | mischaracterised |

Pattern in 1, 10 and 11: each was a *measurement* error, not a config error. Verify
that a test can actually detect what it claims to before trusting a green result.

## 13. Known cosmetic issues

Neither is a fault. Recorded so they aren't misdiagnosed later.

**Asymmetric DNS search paths.** Pods get their node's search domains appended:
`localdomain` on the worker (VMware NAT DHCP), `ec2.internal` on AWS. Functionally
harmless, but asymmetric resolvers between nodes is a trap to remove before doing
deliberate DNS fault injection.

**netshoot `nslookup` noise.** Prints `recursion not available` from CoreDNS and
reports the *last* search-path failure rather than the earlier success. `getent` exits
2 for the same reason (musl libc ignores `ndots:5`). Use `curl` by name to test DNS —
it reflects what applications actually do.

---

## 14. Operational notes

**Reboot behaviour.** `wg-quick@wg0` is enabled on both hosts and comes back
automatically. Verify with `systemctl is-enabled wg-quick@wg0`.

**Stopping the EC2 instance** is safe now that an Elastic IP is attached. Without one,
the public IP changes and the worker's `Endpoint` line needs editing every time.

**Home IP rotation** does not affect the tunnel (AWS learns the endpoint from the
handshake) but will break the SSH security group rule.

**After a VM snapshot restore,** check `timedatectl` before anything else.

**Cilium config changes** need `--reuse-values` on the Helm upgrade, plus
`--set rollOutCiliumPods=true`. Pod-side MTU is written at pod creation, so existing
pods keep the old value until recreated.

---

## 15. State and next steps

Done:

- [x] Control plane on AWS, Cilium 1.19.6, kube-proxy replaced with eBPF
- [x] Flannel fully removed
- [x] WireGuard tunnel, verified both directions
- [x] VMware node reset and rejoined as worker
- [x] Cross-tunnel pod-to-pod, service, and DNS traffic verified
- [x] MTU chain verified at the boundary
- [x] Baselines recorded

Next, in order:

1. **`cilium connectivity test`** — meaningful now there are two nodes. Expect NodePort
   and external-IP cases to fail structurally (worker is behind double NAT with no
   reachable public address). Pod-to-pod, pod-to-service and DNS must be green.
2. Delete the redundant 6443 security group rule.
3. Normalise the DNS search paths (§13).
4. kube-prometheus-stack + Grafana. Chart the tunnel RTT against the §10 baseline.
5. Chaos Mesh. `NetworkChaos` delay and loss aimed at `vmw-worker-1`, compared against
   §10. This is where the lab starts earning its name.
6. Gateway API via Cilium (not ingress-nginx — retired March 2026), cert-manager,
   and a `lab.webkaya.com` subdomain delegated from GoDaddy to Route 53.

Deferred until GPU quota clears: NVIDIA driver via `nvidia-release` on AL2023, device
plugin, DCGM exporter, MPI operator, NCCL tests, vLLM.

Note for then: `g5.xlarge` and `g4dn.xlarge` **do not support EFA**, so inter-node NCCL
runs over TCP sockets. Fine — arguably better for fault injection, since TCP transport
is far more sensitive to the latency and loss you'll be injecting. Also: the global
`MTU=1420` applies to GPU nodes too, costing some intra-VPC throughput versus 9001.
Revisit with real numbers rather than guessing.
