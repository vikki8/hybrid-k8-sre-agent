# Hybrid Kubernetes build — complete command sequence

Copy-paste reference. Every command in order, with the host marked for each block.

**Conventions used throughout:**

- `[AWS]` = run on the EC2 control plane, as root
- `[VM]` = run on the VMware Ubuntu node, as root
- `[CONSOLE]` = AWS web console, no command line
- **STOP** = do not continue until you have checked something or copied a value

All corrections are already applied. Where this disagrees with earlier notes, this is right.

---

# Part 0 — Variables

Set these once per shell session. **Re-run after every reconnect** — they don't persist.

### [AWS]

```bash
export EC2_PRIVATE_IP=172.31.27.239
export EC2_PUBLIC_IP=35.173.99.149
export WG_CP=10.88.0.1
export WG_WORKER=10.88.0.2
export K8S_VER=1.34.9
export CILIUM_VER=1.19.6
export CP_NODE=ip-172-31-27-239.ec2.internal
```

### [VM]

```bash
export EC2_PRIVATE_IP=172.31.27.239
export EC2_PUBLIC_IP=35.173.99.149
export WG_CP=10.88.0.1
export WG_WORKER=10.88.0.2
export K8S_VER=1.34.9
export CP_PUBKEY='1JlNZMN81BN8WT+7qT4SuBTVgiikrpAx76Qsi2KQlE0='
```

Replace the IPs and keys if rebuilding on new infrastructure.

---

# Part 1 — AWS control plane

## 1.1 Make kubectl work without sudo

### [AWS]

```bash
mkdir -p /home/ec2-user/.kube
cp /etc/kubernetes/admin.conf /home/ec2-user/.kube/config
chown ec2-user:ec2-user /home/ec2-user/.kube/config
```

Confirm the instance's private IP (the two-line form — the single nested `$( )` version breaks when pasted across lines):

```bash
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/local-ipv4; echo
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/public-ipv4; echo
```

## 1.2 Pre-flight inventory

### [AWS]

All read-only. Run it and read the output before changing anything.

```bash
echo "=== 1. kubeadm ClusterConfiguration ==="
kubectl -n kube-system get cm kubeadm-config -o jsonpath='{.data.ClusterConfiguration}'

echo; echo "=== 2. controller-manager flags ==="
grep -E 'cluster-cidr|service-cluster-ip-range|allocate-node-cidrs' \
  /etc/kubernetes/manifests/kube-controller-manager.yaml

echo; echo "=== 3. CIDR allocated per node ==="
kubectl get nodes -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR,IP:.status.addresses[0].address

echo; echo "=== 4. DaemonSets ==="
kubectl -n kube-system get ds

echo; echo "=== 5. CNI config + interfaces ==="
ls -la /etc/cni/net.d/ 2>/dev/null
ip -br link

echo; echo "=== 6. apiserver cert SANs ==="
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -text | grep -A1 'Subject Alternative Name'

echo; echo "=== 7. cluster state ==="
kubectl get nodes -o wide
kubectl get pods -A

echo; echo "=== 8. containerd cgroup driver ==="
grep -n SystemdCgroup /etc/containerd/config.toml
```

**STOP.** Three things must be true before continuing:

1. **`$EC2_PRIVATE_IP` appears in the cert SANs** (§6). It's there automatically if kubeadm was initialized with `--apiserver-advertise-address`. If it isn't, certs need regenerating — a different procedure.
2. **Pod and service CIDRs don't overlap the VPC.** `10.244.0.0/16` and `10.96.0.0/12` against a `172.31.0.0/16` VPC is fine.
3. **`SystemdCgroup = true`** (§8). If the grep is empty on containerd 2.x, fix it by hand under the runc options block.

## 1.3 Remove Flannel

### [AWS] — skip if Flannel was never installed

```bash
kubectl delete -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml 2>/dev/null

rm -f /etc/cni/net.d/10-flannel.conflist
ip link delete flannel.1 2>/dev/null
ip link delete cni0 2>/dev/null
rm -rf /run/flannel /var/lib/cni/flannel
```

Verify — the directory must be empty and neither interface present:

```bash
ls -la /etc/cni/net.d/
ip -br link | grep -E 'flannel|cni0' || echo "clean"
```

## 1.4 Remove kube-proxy

### [AWS]

```bash
kubectl -n kube-system delete ds kube-proxy
kubectl -n kube-system delete cm kube-proxy

iptables-save  | grep -v KUBE | iptables-restore
ip6tables-save | grep -v KUBE | ip6tables-restore
```

Safe: the apiserver listens directly on 6443, not through a `KUBE-` chain.

## 1.5 Install Helm and the Cilium CLI

### [AWS]

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
curl -sL --fail --remote-name-all \
  https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-amd64.tar.gz
tar xzvfC cilium-linux-amd64.tar.gz /usr/local/bin
rm -f cilium-linux-amd64.tar.gz

helm version --short
cilium version --client
```

## 1.6 Install Cilium

### [AWS]

```bash
helm repo add cilium https://helm.cilium.io/
helm repo update

helm install cilium cilium/cilium --version ${CILIUM_VER} \
  --namespace kube-system \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=${EC2_PRIVATE_IP} \
  --set k8sServicePort=6443 \
  --set ipam.mode=kubernetes \
  --set MTU=1420 \
  --set operator.replicas=1 \
  --set hubble.relay.enabled=true \
  --set hubble.ui.enabled=true

cilium status --wait
```

**`MTU=1420` is the value that matters most here.** Cilium treats it as the *underlay*
MTU and subtracts VXLAN's 50 bytes itself, giving a pod route MTU of 1370. Do not
pre-subtract — `MTU=1370` yields 1320 and the error is invisible until it isn't.

## 1.7 Restart CoreDNS and untaint

### [AWS]

CoreDNS still holds pre-Cilium IPs:

```bash
kubectl -n kube-system rollout restart deployment coredns
kubectl taint nodes --all node-role.kubernetes.io/control-plane- 2>/dev/null
```

## 1.8 Verify the control plane

### [AWS]

```bash
echo "=== pods (all Running) ==="
kubectl get pods -A -o wide

echo "=== cilium config ==="
kubectl -n kube-system get cm cilium-config \
  -o jsonpath='mtu={.data.mtu}{"\n"}routing-mode={.data.routing-mode}{"\n"}tunnel-protocol={.data.tunnel-protocol}{"\n"}ipam={.data.ipam}{"\n"}'

echo "=== cni config (cilium only) ==="
ls -la /etc/cni/net.d/

echo "=== kube-proxy replacement ==="
kubectl -n kube-system exec ds/cilium -- cilium-dbg status | grep -iE 'KubeProxyReplacement|IPAM'

echo "=== pod MTU: link 1420, route 1370 ==="
kubectl run mtutest --rm -i --restart=Never --image=busybox:1.36 -- sh -c \
  'ip link show eth0 | head -1; ip route | head -1'

echo "=== DNS + service datapath ==="
kubectl run dnstest --rm -i --restart=Never --image=busybox:1.36 -- \
  nslookup kubernetes.default.svc.cluster.local
```

Expected: `mtu=1420`, `routing-mode=tunnel`, `tunnel-protocol=vxlan`, `ipam=kubernetes`,
`KubeProxyReplacement: True`, pod link 1420 / route 1370, DNS resolving `10.96.0.1`.

---

# Part 2 — WireGuard, AWS side

## 2.1 Elastic IP

### [CONSOLE]

EC2 → **Elastic IPs** → Allocate → Associate with the instance.

Without one, the public IP changes on every stop/start and the worker's `Endpoint`
line needs editing each time. Free while attached to a running instance.

### [AWS] — confirm

```bash
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/public-ipv4; echo
```

## 2.2 Security group

### [CONSOLE]

EC2 → Instances → your instance → **Security** tab → the security group →
**Edit inbound rules** → **Add rule**:

| Field | Value |
|---|---|
| Type | Custom UDP |
| Port range | 51820 |
| Source | `0.0.0.0/0` |

`0.0.0.0/0` is deliberate. WireGuard doesn't respond to unauthenticated packets — no
handshake to probe, nothing to fingerprint. A `/32` scoped to a residential IP fails
silently when the ISP reassigns you.

This is the only port to open. Everything else rides inside the tunnel.

## 2.3 Install and generate keys

### [AWS]

```bash
dnf install -y wireguard-tools

mkdir -p /etc/wireguard && cd /etc/wireguard
umask 077
wg genkey > privatekey
wg pubkey < privatekey > publickey
chmod 600 privatekey

echo "AWS_PUBKEY: $(cat publickey)"
```

Two separate commands rather than a `tee` pipeline — the pipeline can half-succeed and
leave you with an empty key file.

```bash
wg --version
sysctl net.ipv4.ip_forward
```

`ip_forward` should be `1` already from the Kubernetes prep.

**STOP.** Copy the `AWS_PUBKEY` value. The VM needs it.

---

# Part 3 — WireGuard, VM side

## 3.1 Address collision check

### [VM]

```bash
lsb_release -a
echo "--- addresses ---"; ip -br addr
echo "--- routes ---";    ip route
echo "--- public IP ---"; curl -s ifconfig.me; echo
```

**STOP.** The tunnel will route `172.31.0.0/16` and `10.88.0.0/24` into `wg0`. If any
local address falls inside either range, that route captures LAN traffic — **including
the SSH session you're typing in**. Do not skip this.

`192.168.x.x` and `172.17.x.x` (docker0) are both fine.

Note the interface name and distro version — both matter later.

## 3.2 Install and generate keys

### [VM]

```bash
apt update && apt install -y wireguard

mkdir -p /etc/wireguard && cd /etc/wireguard
umask 077
wg genkey > privatekey
wg pubkey < privatekey > publickey
chmod 600 privatekey

echo "WORKER_PUBKEY: $(cat publickey)"
```

**STOP.** Copy the `WORKER_PUBKEY` value. AWS needs it.

Sanity check — the file must be non-empty:

```bash
test -s /etc/wireguard/privatekey && echo "private key OK" || echo "MISSING — regenerate"
```

## 3.3 Write the config

### [VM]

```bash
cd /etc/wireguard

cat > wg0.conf <<EOF
[Interface]
Address    = ${WG_WORKER}/24
PrivateKey = $(cat privatekey)
MTU        = 1420

[Peer]
PublicKey           = ${CP_PUBKEY}
Endpoint            = ${EC2_PUBLIC_IP}:51820
AllowedIPs          = 10.88.0.0/24, 172.31.0.0/16
PersistentKeepalive = 25
EOF
chmod 600 wg0.conf
```

Confirm the private key landed — this must print `1`:

```bash
grep -c '^PrivateKey = .\+$' wg0.conf
```

If it prints `0`, the key file was missing. Go back to 3.2. Starting the tunnel now
would only fail.

Two lines doing the heavy lifting:

- **`AllowedIPs` includes the whole VPC** — this is what lets the worker reach the
  apiserver at an address already in the cert SANs, so **no cert regeneration is
  needed**. That's the step that usually goes wrong in hybrid builds.
- **`PersistentKeepalive = 25`** holds the NAT mapping open. Without it the home router
  forgets the flow in ~30s, the apiserver loses reach to the kubelet, and the node
  flaps Ready/NotReady looking like a Kubernetes fault.

Don't start it yet — AWS needs the peer key first.

---

# Part 4 — WireGuard config on AWS

### [AWS]

Paste the worker's key into the variable:

```bash
export WORKER_PUBKEY='<paste WORKER_PUBKEY from step 3.2>'
```

```bash
cd /etc/wireguard

cat > wg0.conf <<EOF
[Interface]
Address    = ${WG_CP}/24
ListenPort = 51820
PrivateKey = $(cat privatekey)
MTU        = 1420

[Peer]
PublicKey  = ${WORKER_PUBKEY}
AllowedIPs = ${WG_WORKER}/32
EOF
chmod 600 wg0.conf

systemctl enable --now wg-quick@wg0
wg show
```

**STOP.** `wg show` must list a `peer:` line. If it shows only the interface, WireGuard
rejected the key — most likely you pasted AWS's own public key instead of the worker's.
Compare against the VM's `/etc/wireguard/publickey` character by character.

No `Endpoint` line on this side, deliberately: the listener learns the peer's address
from its handshake, so the home IP can rotate freely.

---

# Part 5 — Bring up and verify the tunnel

## 5.1 Start on the VM

### [VM]

```bash
systemctl enable --now wg-quick@wg0
systemctl status wg-quick@wg0 --no-pager
wg show
```

## 5.2 Verify

### [VM]

```bash
echo "=== 1. handshake ==="
wg show

echo "=== 2. tunnel address ==="
ping -c3 ${WG_CP}

echo "=== 3. VPC IP through the tunnel ==="
ping -c3 ${EC2_PRIVATE_IP}

echo "=== 4. apiserver (200 = success) ==="
curl -k -m5 -o /dev/null -w 'HTTP %{http_code}\n' https://${EC2_PRIVATE_IP}:6443/healthz

echo "=== 5. routing (MUST say dev wg0) ==="
ip route get ${EC2_PRIVATE_IP}

echo "=== 6. baseline latency — RECORD THIS ==="
ping -c 20 ${WG_CP} | tail -2

echo "=== 7. firewall ==="
ufw status

echo "=== 8. survives reboot ==="
systemctl is-enabled wg-quick@wg0

echo "=== 9. underlay path MTU (1500 wanted) ==="
ping -M do -s 1472 -c2 1.1.1.1
```

### [AWS]

```bash
wg show
ping -c3 ${WG_WORKER}
```

**STOP.** All nine must pass before touching the VM's cluster. If check 1 shows no
handshake, the security group is the first suspect.

Diagnostic if the handshake never appears — on AWS start a capture:

```bash
tcpdump -ni any udp port 51820
```

Then on the VM force a retry (bypasses WireGuard's backoff):

```bash
wg set wg0 peer ${CP_PUBKEY} endpoint ${EC2_PUBLIC_IP}:51820
ping -c5 ${WG_CP}
```

Nothing arriving at AWS means packets are dropped before the instance — security group.

Record check 6. It's the reference your chaos experiments get compared against.

---

# Part 6 — Reset the VM

**Destructive.** Everything before this point is reversible; this is not. The tunnel is
now proven, which is why this comes here and not earlier.

## 6.1 Pre-flight

### [VM]

```bash
echo "=== k8s packages ==="
dpkg -l | grep -E 'kubelet|kubeadm|kubectl' | awk '{print $2, $3}'

echo "=== runtime ==="
containerd --version
systemctl is-active docker 2>/dev/null || echo "docker: not active"

echo "=== anything worth keeping? ==="
kubectl get pods -A --no-headers 2>/dev/null | grep -v kube-system || echo "nothing outside kube-system"

echo "=== interfaces before ==="
ip -br link
```

## 6.2 Reset

### [VM]

```bash
kubeadm reset -f --cri-socket unix:///run/containerd/containerd.sock
```

`cni plugin not initialized` warnings are expected if the CNI config was already
deleted. The containerd restart below clears the orphaned sandboxes.

## 6.3 Clear the residue

### [VM]

```bash
rm -rf /etc/cni/net.d /var/lib/cni /var/lib/etcd /etc/kubernetes
rm -rf /root/.kube /home/*/.kube

for i in cni0 flannel.1 cilium_host cilium_net cilium_vxlan lxc_health; do
  ip link delete "$i" 2>/dev/null
done

rm -rf /sys/fs/bpf/tc/globals/cilium_* 2>/dev/null

iptables -F; iptables -t nat -F; iptables -t mangle -F; iptables -X
iptables -P INPUT ACCEPT; iptables -P FORWARD ACCEPT; iptables -P OUTPUT ACCEPT
command -v ipvsadm >/dev/null && ipvsadm -C

systemctl restart containerd
```

Two things worth knowing:

- **`wg0` is deliberately not in that interface list.** Don't add it.
- **The `-P ... ACCEPT` lines are not optional** when Docker is installed. Docker sets
  the FORWARD policy to DROP; `-F` clears rules but leaves policies alone. Miss this
  and pod traffic is dropped silently with no rule to point at.

Confirm the tunnel survived:

```bash
ping -c2 ${WG_CP}
```

## 6.4 Swap off permanently

### [VM]

```bash
swapoff -a
sed -i '/[[:space:]]swap[[:space:]]/s/^/#/' /etc/fstab
systemctl mask swap.img.swap 2>/dev/null
swapon --show
```

That last command must print **nothing at all**.

## 6.5 Clock

### [VM]

```bash
timedatectl status
vmware-toolbox-cmd timesync disable 2>/dev/null; echo done
```

Want `System clock synchronized: yes`. Ubuntu 24.04's systemd-timesyncd usually
handles this. If it isn't synced:

```bash
apt install -y chrony && systemctl enable --now chrony
```

Disabling VMware Tools time sync stops it fighting the NTP client after a snapshot
restore. **Standing rule from here: shut this VM down cleanly, never suspend it.**

## 6.6 Hostname

### [VM]

```bash
hostnamectl set-hostname vmw-worker-1
hostname
```

Becomes the node name in the cluster. Must be unique and not `localhost`.

---

# Part 7 — Prepare the worker

## 7.1 Kernel modules and sysctl

### [VM]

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
sysctl --system > /dev/null

sysctl -n net.ipv4.ip_forward net.bridge.bridge-nf-call-iptables
```

Both must print `1`.

## 7.2 containerd cgroup driver

### [VM]

Highest-consequence step on the worker. Wrong, and pods start fine then die under
memory pressure with nothing useful logged.

```bash
mkdir -p /etc/containerd
containerd config default > /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
grep -n SystemdCgroup /etc/containerd/config.toml
systemctl restart containerd
systemctl is-active containerd
```

**STOP.** The grep must print a line ending `= true`. If it prints nothing, containerd
2.x uses a different schema — edit by hand under the runc options block. Don't guess.

## 7.3 crictl

### [VM]

```bash
cat <<EOF > /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
EOF
crictl ps
```

An empty table is success — it means crictl reached containerd.

## 7.4 Kubernetes packages, matching the control plane

### [VM]

Fresh install:

```bash
K8S_MINOR=v1.34

apt install -y apt-transport-https ca-certificates curl gpg
mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/Release.key \
  | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/ /" \
  > /etc/apt/sources.list.d/kubernetes.list

apt update
apt-cache madison kubeadm | head -5
```

Then pin to the exact patch version:

```bash
apt-mark unhold kubelet kubeadm kubectl 2>/dev/null
apt install -y kubelet=${K8S_VER}-1.1 kubeadm=${K8S_VER}-1.1 kubectl=${K8S_VER}-1.1
apt-mark hold kubelet kubeadm kubectl

kubeadm version -o short
kubelet --version
```

If snap versions exist they shadow the apt binaries — remove them first:

```bash
snap list 2>/dev/null | grep kube && snap remove kubeadm kubelet kubectl
```

## 7.5 Pin the kubelet to the tunnel address

### [VM]

**The step the entire hybrid design depends on.**

```bash
echo "KUBELET_EXTRA_ARGS=\"--node-ip=${WG_WORKER}\"" > /etc/default/kubelet
cat /etc/default/kubelet
systemctl daemon-reload
```

Without it the kubelet registers its LAN address (`192.168.33.131`), which AWS cannot
reach. The node joins and reports Ready, then fails in confusing ways.

## 7.6 Neutralise Docker

### [VM]

```bash
systemctl disable --now docker docker.socket 2>/dev/null
systemctl mask docker docker.socket 2>/dev/null
ip link delete docker0 2>/dev/null
iptables -L FORWARD -n | head -1
```

Must read `Chain FORWARD (policy ACCEPT)`.

## 7.7 Verify before joining

### [VM]

```bash
echo "=== versions ==="
kubelet --version; kubeadm version -o short

echo "=== node-ip pin ==="
cat /etc/default/kubelet

echo "=== containerd ==="
systemctl is-active containerd
grep -c 'SystemdCgroup = true' /etc/containerd/config.toml

echo "=== sysctl ==="
sysctl -n net.ipv4.ip_forward net.bridge.bridge-nf-call-iptables

echo "=== FORWARD policy ==="
iptables -L FORWARD -n | head -1

echo "=== swap (must be empty) ==="
swapon --show || echo "none"

echo "=== tunnel + apiserver ==="
ping -c2 -q ${WG_CP} | tail -1
curl -k -m5 -o /dev/null -w 'apiserver HTTP %{http_code}\n' https://${EC2_PRIVATE_IP}:6443/healthz
```

---

# Part 8 — Join

## 8.1 Generate a token

### [AWS]

```bash
kubeadm token create --print-join-command
```

**STOP.** Check the endpoint in the output. It must be `${EC2_PRIVATE_IP}:6443`.
Substitute it if kubeadm printed something else — that's the tunnel-reachable address
and it's already a cert SAN.

Tokens expire after 24 hours. Re-run this command to mint a new one.

## 8.2 Join

### [VM]

```bash
kubeadm join ${EC2_PRIVATE_IP}:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --cri-socket unix:///run/containerd/containerd.sock
```

Expect a pause at `[kubelet-start] Waiting for the kubelet to perform the TLS
Bootstrap` — that's the 80ms round trip.

## 8.3 Watch and label

### [AWS]

```bash
kubectl get nodes -o wide -w
```

`NotReady` first is correct — the kubelet has registered but Cilium hasn't started
there yet. It pulls a ~500MB image across the Atlantic. `Ctrl-C` when it turns Ready.

```bash
kubectl label node vmw-worker-1 \
  topology.kubernetes.io/zone=home \
  node.kubernetes.io/instance-type=vmware \
  lab.webkaya.com/location=onprem
```

## 8.4 The critical check

### [AWS]

```bash
kubectl get nodes -o wide
```

**`INTERNAL-IP` for `vmw-worker-1` must read `10.88.0.2`.**

If it shows `192.168.33.131`, step 7.5 didn't take. Fix, then:

```bash
kubectl delete node vmw-worker-1
# [VM]: kubeadm reset -f --cri-socket unix:///run/containerd/containerd.sock
# then rejoin from 8.1
```

```bash
echo "=== cilium on both nodes ==="
kubectl -n kube-system get pods -l k8s-app=cilium -o wide

echo "=== podCIDRs ==="
kubectl get nodes -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR,IP:.status.addresses[0].address

echo "=== apiserver -> remote kubelet (want: ok) ==="
kubectl get --raw "/api/v1/nodes/vmw-worker-1/proxy/healthz"; echo
```

That last one proves traffic flows *from* AWS *to* home — the direction that dies when
a NAT mapping lapses. It's what `PersistentKeepalive` protects.

---

# Part 9 — Full datapath verification

Keep this whole section. It's the regression test for anything touching networking.

### [AWS]

## 9.1 Create test pods

```bash
cat <<EOF | kubectl apply -f -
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
  nodeName: ${CP_NODE}
  containers: [{name: net, image: nicolaka/netshoot, command: ["sleep","3600"]}]
EOF

kubectl wait --for=condition=Ready pod/home pod/aws --timeout=300s
```

## 9.2 Run the tests

```bash
HOME_IP=$(kubectl get pod home -o jsonpath='{.status.podIP}')
AWS_IP=$(kubectl get pod aws  -o jsonpath='{.status.podIP}')
echo "home=$HOME_IP  aws=$AWS_IP"

echo "=== MTU: link 1420, route 1370 ==="
kubectl exec aws -- ip link show eth0 | head -1
kubectl exec aws -- ip route | head -1

echo "=== pod-to-pod across the tunnel ==="
kubectl exec aws -- ping -c3 $HOME_IP

echo "=== MTU boundary: 1342 MUST PASS ==="
kubectl exec aws -- ping -M do -s 1342 -c2 $HOME_IP

echo "=== MTU boundary: 1350 MUST FAIL ==="
kubectl exec aws -- ping -M do -s 1350 -c2 $HOME_IP || echo "^ correct"

echo "=== ClusterIP from the remote pod ==="
kubectl exec home -- curl -sk -m5 -o /dev/null -w 'HTTP %{http_code}\n' https://10.96.0.1/healthz

echo "=== DNS by name from the remote pod ==="
kubectl exec home -- curl -sk -m5 -o /dev/null -w 'HTTP %{http_code}\n' \
  https://kubernetes.default.svc.cluster.local/healthz

echo "=== throughput — RECORD THIS ==="
kubectl exec aws -- sh -c 'iperf3 -s -D; sleep 1'
kubectl exec home -- iperf3 -c $AWS_IP -t 10 -P 4 | tail -5
```

Notes on reading these:

- **The 1342-pass / 1350-fail pair is the MTU proof.** One alone doesn't locate the
  boundary — you need both.
- **`https://10.96.0.1/healthz` from the home pod is the strongest single test.** A
  virtual ClusterIP existing only in eBPF maps, resolved and translated in London,
  reaching an apiserver in Virginia.
- **Test DNS with `curl` by name, not `nslookup`.** netshoot's nslookup reports the
  last search-path failure rather than the earlier success, and `getent` exits 2 because
  musl libc ignores `ndots:5`. Both are cosmetic; `curl` reflects real behaviour.
- **Don't measure the underlay MTU from inside a pod.** Pod `eth0` is 1420 so it can
  never emit 1500 bytes. Run `ping -M do -s 1472 1.1.1.1` from the VM host.

## 9.3 Clean up

```bash
kubectl delete pod home aws
```

## 9.4 Connectivity suite

```bash
cilium connectivity test
```

~10 minutes, ~20 pods. NodePort and external-IP cases fail structurally — the worker is
behind double NAT with no reachable public address. Pod-to-pod, pod-to-service and DNS
must be green.

---

# Part 10 — Operations

## Changing Cilium config

### [AWS]

```bash
helm upgrade cilium cilium/cilium --version ${CILIUM_VER} \
  --namespace kube-system \
  --reuse-values \
  --set <key>=<value> \
  --set rollOutCiliumPods=true
```

`--reuse-values` is required or you silently lose every other setting. Pod-side MTU is
written at pod creation, so existing pods keep the old value until recreated:

```bash
kubectl -n kube-system rollout restart deployment coredns hubble-relay hubble-ui
```

## Tunnel restart

```bash
systemctl restart wg-quick@wg0
wg show
```

## New join token

### [AWS]

```bash
kubeadm token create --print-join-command
```

## Remove and rejoin the worker

### [AWS]

```bash
kubectl drain vmw-worker-1 --ignore-daemonsets --delete-emptydir-data
kubectl delete node vmw-worker-1
```

### [VM]

```bash
kubeadm reset -f --cri-socket unix:///run/containerd/containerd.sock
rm -rf /etc/cni/net.d /var/lib/cni /etc/kubernetes
for i in cilium_host cilium_net cilium_vxlan lxc_health; do ip link delete "$i" 2>/dev/null; done
rm -rf /sys/fs/bpf/tc/globals/cilium_* 2>/dev/null
systemctl restart containerd
# then rejoin from Part 8
```

`wg0`, `/etc/default/kubelet`, and the containerd config all survive — no need to redo
Part 7.

## Hubble UI

### [AWS]

```bash
cilium hubble ui
```

## Health snapshot

### [AWS]

```bash
kubectl get nodes -o wide
cilium status
kubectl get --raw "/api/v1/nodes/vmw-worker-1/proxy/healthz"; echo
```

### [VM]

```bash
wg show | grep -E 'handshake|transfer'
ping -c3 -q ${WG_CP} | tail -1
```

---

# Part 11 — Troubleshooting

| Symptom | Cause | Command |
|---|---|---|
| No WireGuard handshake | SG missing UDP 51820 | `tcpdump -ni any udp port 51820` on AWS |
| `wg show` lists no peer | wrong public key (often the host's own) | compare against the other host's `publickey` |
| Handshake OK, ping fails | `AllowedIPs` doesn't cover the destination | `ip route get <dest>` |
| Join hangs at discovery | tunnel down, or public IP used instead of private | `curl -k https://${EC2_PRIVATE_IP}:6443/healthz` |
| Join OK, node NotReady | leftover `/etc/cni/net.d`, or Cilium crashlooping | `kubectl -n kube-system logs -l k8s-app=cilium` |
| Cilium CrashLoopBackOff on worker | can't reach `k8sServiceHost` | `nc -zv ${EC2_PRIVATE_IP} 6443` from VM |
| Node flaps Ready/NotReady | missing keepalive, or clock skew | `wg show`, `timedatectl` |
| `logs`/`exec` fail on worker only | apiserver→kubelet:10250 blocked | `kubectl get --raw ".../proxy/healthz"` |
| **Small requests fine, large hang** | **MTU** | `kubectl exec <pod> -- ip route` |
| `INTERNAL-IP` shows LAN address | `--node-ip` not applied | `cat /etc/default/kubelet` |
| Broken after snapshot restore | clock skew | `chronyc makestep` or `timedatectl` |
| Pod traffic silently dropped | Docker set FORWARD to DROP | `iptables -L FORWARD -n \| head -1` |

---

# Reference values

```
AWS control plane   172.31.27.239   ip-172-31-27-239.ec2.internal   ens5    MTU 9001
AWS public          35.173.99.149   (Elastic IP)
VM worker           192.168.33.131  vmw-worker-1                    ens33   MTU 1500
VM public           37.203.155.105  (residential — rotates)

WireGuard           10.88.0.1 (AWS)  <->  10.88.0.2 (worker)   UDP 51820   MTU 1420
Pod CIDR            10.244.0.0/16    .0.0/24 AWS, .1.0/24 worker
Service CIDR        10.96.0.0/12     CoreDNS 10.96.0.10, apiserver 10.96.0.1
Pod MTU             link 1420, route 1370, max ICMP payload 1342

Kubernetes 1.34.9   Cilium 1.19.6   containerd 2.2.5 (AWS) / 2.2.1 (VM)

AWS pubkey     1JlNZMN81BN8WT+7qT4SuBTVgiikrpAx76Qsi2KQlE0=
Worker pubkey  AaIatvODuarvoT/QZVO9jSFqqSreicrohFI/4UUU03I=
```

**Verified baselines — 25 July 2026**

```
Node-to-node RTT    min 80.0 / avg 82.2 / max 94.6 / mdev 3.4 ms
Pod-to-pod RTT      avg 81.2 ms
Throughput          30 Mbit/s (4 streams, home uplink bound)
Join to Ready       ~34 s
```

**MTU chain**

```
1500  home path MTU
- 60  WireGuard (20 IPv4 + 8 UDP + 16 header + 16 auth tag)
=1440  -> wg0 set to 1420 (wg-quick default)
- 50  Cilium VXLAN
=1370  pod route MTU        <- Cilium subtracts this itself; pass MTU=1420
- 28  ICMP + IP
=1342  largest pingable payload
```

**Corrections from the original plan**

| Wrong | Right |
|---|---|
| `MTU=1370` | `MTU=1420` (Cilium subtracts VXLAN itself) |
| `NCCL_SOCKET_IFNAME=eth0` | `ens5` on AWS, `ens33` on the VM |
| `10.10.0.0/16` VPC | `172.31.0.0/16` (default VPC) |
| `ipam.mode=cluster-pool` | `ipam.mode=kubernetes` |
| Upgrade to 1.35 | stay on 1.34.9 |
| `--api-server-advertise-address` | `--apiserver-advertise-address` |
| `operator.replicas` default 2 | `1` (anti-affinity pends the second) |
| busybox `nslookup` as DNS test | `curl` by name |
| `ip -br link` to read MTU | `ip link show <dev>` |
| Underlay MTU tested from a pod | test from the host |
