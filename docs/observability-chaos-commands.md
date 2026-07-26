# Observability + chaos layer — complete command sequence

Phase 2, following the hybrid cluster build. Metrics, logs, probes, alerts, and fault
injection.

**Conventions:**

- `[CP]` = EC2 control plane, as root
- `[VM]` = VMware Ubuntu worker, as root
- `[WIN]` = your laptop / browser machine
- `[CONSOLE]` = AWS web console
- **STOP** = check something before continuing

Prerequisite: hybrid cluster built and verified. See `hybrid-k8s-build-commands.md`.

---

# Part 0 — Prerequisites

## 0.1 inotify limits — do this first, on every node

Skipping this costs you hours later. AL2023 and Ubuntu both default
`fs.inotify.max_user_instances` to **128**, which a node running Cilium, Envoy, Alloy,
Prometheus and kubelet will exhaust.

The failure is diffuse and doesn't look like a resource limit:

```
failed to create fsnotify watcher: too many open files
unable to start manager {"error": "too many open files"}
```

The second one is how it presented when Chaos Mesh's controller crashlooped — after the
first had been appearing in Loki for an hour from unrelated pods.

```bash
cat > /etc/sysctl.d/99-inotify.conf <<'EOF'
fs.inotify.max_user_instances = 1024
fs.inotify.max_user_watches   = 524288
EOF
sysctl --system
sysctl fs.inotify.max_user_instances fs.inotify.max_user_watches
```

Applies immediately, node-wide. Restart any crashlooping pod afterwards. Count current
usage with:

```bash
find /proc/*/fd -lname 'anon_inode:inotify' 2>/dev/null | wc -l
```

## 0.2 Sizing pre-flight

### [CP]

```bash
echo "=== instance type (trust metadata, not the console) ==="
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-type; echo

echo "=== disk ==="
df -h /
lsblk

echo "=== memory + cpu ==="
free -h; nproc

echo "=== storage classes ==="
kubectl get storageclass
```

### [VM]

```bash
df -h /
free -h; nproc
```

**STOP.** Three gates:

1. **AWS memory.** `3.7Gi` = t3.medium (4GB), `7.6Gi` = t3.large (8GB). The monitoring
   stack needs ~2–2.5GB untrimmed. On a 4GB node also running etcd and the apiserver,
   something gets OOMKilled — possibly etcd.
2. **Disk, both nodes.** Under ~20GB free needs fixing first; a full disk triggers
   `DiskPressure` and pod eviction.
3. **`kubectl get storageclass` returns nothing.** Expected. Without Part 2, Prometheus
   and Loki install cleanly and then sit `Pending` on unbound claims forever.

Don't trust the console for instance type. It was wrong in this build.

---

# Part 1 — Fix capacity

## 1.1 Expand the VM disk

Ubuntu's installer typically allocates only part of the disk to the LVM logical volume.

### [VM]

```bash
vgs
lvs
lsblk
```

If `VFree` shows unallocated space:

```bash
pvresize /dev/sda3
lvextend -l +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv
resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
df -h /
```

**`pvresize` first is essential.** `lvextend` alone fails if the physical volume hasn't
been grown to fill the partition. Recovered 16.5G → 58G in about four seconds.

## 1.2 Resize the EC2 instance

```
[CONSOLE] EC2 → Instances → select → Stop → wait → Change instance type → t3.large → Start
```

~5 minutes downtime. Elastic IP, EBS volume, and private IP all survive.

### [CP] verify after restart

```bash
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-type; echo
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/local-ipv4; echo

free -h
kubectl get nodes -o wide
wg show | grep -E 'peer|handshake|transfer'
```

**STOP.** The private IP must still be `172.31.27.239` — both the apiserver cert SANs and
Cilium's `k8sServiceHost` reference it.

**Note t3.large is still 2 vCPU.** CPU becomes the binding constraint, which is why the
values below set low CPU requests.

---

# Part 2 — StorageClass

### [CP]

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml

kubectl patch storageclass local-path \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

kubectl get storageclass
kubectl -n local-path-storage get pods
```

Want `local-path (default)`.

Storage is node-local under `/opt/local-path-provisioner`. **A PV here cannot follow a pod
to another node** — which is why everything stateful below gets pinned with
`nodeSelector`. Get this wrong and a rescheduled pod comes up with an empty volume, or
pends forever unable to bind.

---

# Part 3 — metrics-server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

kubectl -n kube-system patch deployment metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

kubectl -n kube-system rollout status deployment metrics-server
sleep 30
kubectl top nodes
```

`--kubelet-insecure-tls` is required because kubeadm issues self-signed kubelet serving
certificates. The proper fix is `serverTLSBootstrap: true` plus approving the CSRs.

---

# Part 4 — kube-prometheus-stack

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community/kube-prometheus-stack --versions | head -3
```

```bash
kubectl create namespace monitoring

cat > /root/kps-values.yaml <<'EOF'
# Scrape targets that do not exist in this cluster.
# Leaving them enabled produces permanently-down targets.
kubeProxy:
  enabled: false          # deleted; Cilium eBPF replaces it
kubeControllerManager:
  enabled: false          # kubeadm binds to 127.0.0.1
kubeScheduler:
  enabled: false          # kubeadm binds to 127.0.0.1
kubeEtcd:
  enabled: false          # kubeadm binds to 127.0.0.1

prometheus:
  prometheusSpec:
    retention: 7d
    retentionSize: 8GB
    scrapeInterval: 30s
    nodeSelector:
      kubernetes.io/hostname: ip-172-31-27-239.ec2.internal
    resources:
      requests: {cpu: 100m, memory: 512Mi}
      limits:   {memory: 1500Mi}
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: local-path
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 10Gi

grafana:
  adminPassword: 'CHANGE-ME'
  nodeSelector:
    kubernetes.io/hostname: ip-172-31-27-239.ec2.internal
  persistence:
    enabled: true
    storageClassName: local-path
    size: 2Gi
  resources:
    requests: {cpu: 50m, memory: 128Mi}
    limits:   {memory: 512Mi}
  additionalDataSources:
    - name: Loki
      type: loki
      url: http://loki.monitoring.svc:3100
      access: proxy
      isDefault: false

alertmanager:
  alertmanagerSpec:
    nodeSelector:
      kubernetes.io/hostname: ip-172-31-27-239.ec2.internal
    resources:
      requests: {cpu: 10m, memory: 64Mi}
      limits:   {memory: 256Mi}

prometheusOperator:
  resources:
    requests: {cpu: 50m, memory: 128Mi}
    limits:   {memory: 384Mi}

prometheus-node-exporter:
  resources:
    requests: {cpu: 10m, memory: 32Mi}
    limits:   {memory: 128Mi}

kube-state-metrics:
  resources:
    requests: {cpu: 10m, memory: 64Mi}
    limits:   {memory: 256Mi}
EOF

helm install kps prometheus-community/kube-prometheus-stack \
  -n monitoring -f /root/kps-values.yaml
```

**The four `enabled: false` lines.** kube-proxy is deleted, and kubeadm binds
controller-manager, scheduler, and etcd to `127.0.0.1`. Enabled, they show as down targets
forever — four false alarms baked in on day one, in a lab about alerting.

To expose them properly later, edit `--bind-address` in the static pod manifests under
`/etc/kubernetes/manifests/`. Do it as its own deliberate step; patching etcd on a
single-node control plane briefly interrupts the apiserver.

**Explicit memory limits everywhere.** The chart ships without them.

**`adminPassword` must be set here, not via CLI.** The chart injects
`GF_SECURITY_ADMIN_PASSWORD` from a Secret and Grafana re-applies it on every start, so a
`grafana-cli` reset or a UI change reverts on pod restart. Also, `grafana-cli` is not on
`$PATH` in newer images — it's `/usr/share/grafana/bin/grafana cli`. To change it:

```bash
sed -i "s/adminPassword: .*/adminPassword: 'new-password'/" /root/kps-values.yaml
helm upgrade kps prometheus-community/kube-prometheus-stack -n monitoring -f /root/kps-values.yaml
kubectl -n monitoring rollout status deploy/kps-grafana
```

## Verify

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get pvc
kubectl top nodes
free -h
```

---

# Part 5 — Grafana access

## 5.1 Port-forward

```bash
kubectl -n monitoring port-forward svc/kps-grafana 3000:80 --address 0.0.0.0
```

**Check the output.** If it prints only `Forwarding from [::1]:3000` it bound IPv6
loopback only and nothing else can reach it.

`kubectl port-forward` dies with its shell — not durable. That's what the Gateway API step
is for.

## 5.2 Reaching it

**SSH tunnel — best, no security group rule needed:**

```bash
# [CP]
kubectl -n monitoring port-forward svc/kps-grafana 3000:80 --address 127.0.0.1
```
```
# [WIN]
ssh -L 3000:localhost:3000 ec2-user@<elastic-ip>
```
Browse `http://localhost:3000`.

**Over the WireGuard tunnel — no AWS exposure at all:**

```bash
# [CP]
scp /etc/kubernetes/admin.conf a@10.88.0.2:/tmp/kubeconfig
```
```bash
# [VM]
mkdir -p ~/.kube && sudo cp /tmp/kubeconfig ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config && chmod 600 ~/.kube/config
kubectl -n monitoring port-forward svc/kps-grafana 3000:80 --address 0.0.0.0
```
Browse `http://192.168.33.131:3000`. Puts cluster-admin credentials on the VM.

## 5.3 Two access traps

**`/32` source rules may not work.** In this build, UDP 51820 scoped to `0.0.0.0/0` worked
while TCP 22 and TCP 3000 scoped to `<my-ip>/32` both timed out — from the same machine,
with `curl ifconfig.me` reporting exactly that IP. The ISP egresses from a pool, so the
address a given destination sees isn't necessarily what `ifconfig.me` reports.

To find what AWS actually sees:

```bash
timeout 30 tcpdump -ni ens5 'tcp port 3000 and tcp[tcpflags] & tcp-syn != 0' -c 5
```

On a rotating residential IP this is of limited use — scope to the ISP's block, or use
Session Manager, which needs no inbound rules.

| Result | Meaning |
|---|---|
| Timeout | dropped before the host — security group |
| Connection refused | reached the host, nothing listening — port-forward died |
| Works locally, not remotely | network path |
| Fails locally too | Grafana or the port-forward |

**Type `http://` explicitly.** Chrome and Edge auto-upgrade bare addresses to HTTPS.
Grafana serves plain HTTP, so the upgrade makes a working service look dead.

## 5.4 First dashboards

- **Node Exporter / Nodes** — switch instance to `vmw-worker-1`
- **Node Exporter / USE Method / Cluster** — CPU saturation is the panel to watch on
  2 vCPU nodes
- **Prometheus → Status → Targets** — no down targets, if Part 4 was applied

---

# Part 6 — Loki and Alloy

**Do not use Promtail. It reached end of life on 2 March 2026.** Grafana Alloy replaces
it. Also avoid the `loki-stack` chart, which still bundles Promtail.

## 6.1 Loki

```bash
cat > /root/loki-values.yaml <<'EOF'
deploymentMode: SingleBinary

loki:
  auth_enabled: false
  commonConfig:
    replication_factor: 1
  storage:
    type: filesystem
  schemaConfig:
    configs:
      - from: "2024-04-01"
        store: tsdb
        object_store: filesystem
        schema: v13
        index:
          prefix: index_
          period: 24h
  limits_config:
    retention_period: 168h
    volume_enabled: true
  compactor:
    retention_enabled: true
    delete_request_store: filesystem

singleBinary:
  replicas: 1
  nodeSelector:
    kubernetes.io/hostname: ip-172-31-27-239.ec2.internal
  persistence:
    enabled: true
    storageClass: local-path
    size: 20Gi
  resources:
    requests: {cpu: 100m, memory: 256Mi}
    limits:   {memory: 1Gi}

read:    {replicas: 0}
write:   {replicas: 0}
backend: {replicas: 0}

chunksCache:  {enabled: false}
resultsCache: {enabled: false}
lokiCanary:   {enabled: false}
test:         {enabled: false}

gateway:
  enabled: false

monitoring:
  serviceMonitor:
    enabled: true
    labels:
      release: kps
EOF

helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install loki grafana/loki -n monitoring -f /root/loki-values.yaml

kubectl -n monitoring get pods -l app.kubernetes.io/name=loki
kubectl -n monitoring get pvc | grep loki
```

**`chunksCache: {enabled: false}` is the one that matters.** It defaults to a memcached
pod requesting ~8Gi, which will pend forever on this node.

`read`/`write`/`backend` at 0 replicas because `SingleBinary` mode supersedes them.

## 6.2 Alloy

```bash
cat > /root/alloy-values.yaml <<'EOF'
controller:
  type: daemonset
  tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
    - key: node-role.kubernetes.io/control-plane
      operator: Exists
      effect: NoSchedule

alloy:
  resources:
    requests: {cpu: 50m, memory: 128Mi}
    limits:   {memory: 256Mi}
  configMap:
    content: |-
      discovery.kubernetes "pods" {
        role = "pod"
      }

      discovery.relabel "pods" {
        targets = discovery.kubernetes.pods.targets

        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          target_label  = "namespace"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          target_label  = "pod"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_container_name"]
          target_label  = "container"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_node_name"]
          target_label  = "node"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_label_app"]
          target_label  = "app"
        }
      }

      loki.source.kubernetes "pods" {
        targets    = discovery.relabel.pods.output
        forward_to = [loki.write.default.receiver]
      }

      loki.write "default" {
        endpoint {
          url = "http://loki.monitoring.svc:3100/loki/api/v1/push"
        }
      }
EOF

helm install alloy grafana/alloy -n monitoring -f /root/alloy-values.yaml

kubectl -n monitoring get ds alloy
kubectl -n monitoring get pods -l app.kubernetes.io/name=alloy -o wide
```

Both tolerations matter: the GPU one is needed now, the control-plane one survives if you
ever re-taint that node.

`loki.source.kubernetes` reads through the API server rather than tailing
`/var/log/containers`, so no hostPath mounts. Cleaner, slightly chattier.

**Note on the on-prem worker:** Alloy runs there too, shipping logs across the 30 Mbit/s
tunnel. Fine at lab volume, but it shares the link with pod and NCCL traffic.

## 6.3 Verify

```bash
kubectl -n monitoring get pods -l app.kubernetes.io/name=alloy
kubectl -n monitoring logs -l app.kubernetes.io/name=alloy --tail=20
sleep 60

LOKI="/api/v1/namespaces/monitoring/services/loki:3100/proxy"
kubectl -n monitoring get --raw "${LOKI}/loki/api/v1/labels"
```

Grafana → Explore → **Loki**:

```logql
{namespace="default", app="vllm"}
{namespace="monitoring"} |= "error"
{namespace="kube-system", container="cilium-agent"}
{namespace=~".+"} |= "too many open files"
sum by (namespace) (rate({namespace=~".+"}[5m]))
```

The last-but-one is worth running immediately — it's how the inotify problem surfaced.

## 6.4 Clean up connectivity-test leftovers

`cilium connectivity test` leaves ~20 pods running in three namespaces, consuming CPU and
generating log noise:

```bash
kubectl get ns | grep cilium-test
kubectl delete ns cilium-test-1 cilium-test-ccnp1 cilium-test-ccnp2
```

---

# Part 7 — blackbox-exporter and probes

node-exporter gives `wg0` byte counters, errors, and drops — but **not latency**. Charting
tunnel RTT needs an ICMP probe.

```bash
cat > /root/blackbox-values.yaml <<'EOF'
nodeSelector:
  kubernetes.io/hostname: ip-172-31-27-239.ec2.internal

securityContext:
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  runAsNonRoot: false
  runAsUser: 0
  capabilities:
    add: ["NET_RAW"]

resources:
  requests: {cpu: 10m, memory: 32Mi}
  limits:   {memory: 128Mi}

config:
  modules:
    icmp_tunnel:
      prober: icmp
      timeout: 5s
      icmp:
        preferred_ip_protocol: ip4
    tcp_connect:
      prober: tcp
      timeout: 5s
    http_2xx:
      prober: http
      timeout: 5s
      http:
        valid_status_codes: []
        preferred_ip_protocol: ip4
EOF

helm install blackbox prometheus-community/prometheus-blackbox-exporter \
  -n monitoring -f /root/blackbox-values.yaml

kubectl -n monitoring get pods -l app.kubernetes.io/name=prometheus-blackbox-exporter
kubectl -n monitoring get svc | grep blackbox
```

**The `allowIcmp: true` value was removed from this chart.** Most guides still use it.
ICMP now needs `capabilities.add: ["NET_RAW"]` and `runAsUser: 0` set explicitly. Without
them the pod runs fine and every ICMP probe fails on a raw-socket permission error.

## 7.1 Probes

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: tunnel-icmp
  namespace: monitoring
  labels:
    release: kps
spec:
  interval: 30s
  module: icmp_tunnel
  prober:
    url: blackbox-prometheus-blackbox-exporter:9115
  targets:
    staticConfig:
      static: ["10.88.0.2"]
      labels:
        target_name: vmw-worker-1-tunnel
---
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: tunnel-kubelet
  namespace: monitoring
  labels:
    release: kps
spec:
  interval: 30s
  module: tcp_connect
  prober:
    url: blackbox-prometheus-blackbox-exporter:9115
  targets:
    staticConfig:
      static: ["10.88.0.2:10250"]
      labels:
        target_name: vmw-worker-1-kubelet
---
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: vllm-health
  namespace: monitoring
  labels:
    release: kps
spec:
  interval: 15s
  module: http_2xx
  prober:
    url: blackbox-prometheus-blackbox-exporter:9115
  targets:
    staticConfig:
      static: ["http://vllm.default.svc:8000/health"]
      labels:
        target_name: vllm-health
EOF

kubectl -n monitoring get probe
```

**`labels: release: kps` is mandatory.** kube-prometheus-stack's Prometheus only selects
`Probe` and `PrometheusRule` objects carrying it. Without the label the object is created
successfully and silently ignored — no error anywhere. (Alternative:
`probeSelectorNilUsesHelmValues: false` and `ruleSelectorNilUsesHelmValues: false` in the
values file.)

**Three probes, because they observe different layers.** ICMP and TCP measure the *host*
at `10.88.0.2`. The vLLM probe measures a *pod* through a ClusterIP. That distinction is
what makes pod-level chaos observable — see Part 9.1.

## 7.2 Verify

```bash
sleep 60
PROM="/api/v1/namespaces/monitoring/services/kps-kube-prometheus-stack-prometheus:9090/proxy"
kubectl -n monitoring get --raw "${PROM}/api/v1/query?query=probe_duration_seconds"
```

```promql
probe_duration_seconds * 1000
probe_success
probe_icmp_duration_seconds{phase="rtt"} * 1000
```

If `probe_success` is 0:

```bash
kubectl -n monitoring logs -l app.kubernetes.io/name=prometheus-blackbox-exporter
```

Permission errors on the raw socket mean NET_RAW didn't apply.

---

# Part 8 — Alerts

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: tunnel-health
  namespace: monitoring
  labels:
    release: kps
spec:
  groups:
  - name: hybrid-tunnel
    rules:
    - alert: TunnelDown
      expr: probe_success{target_name="vmw-worker-1-tunnel"} == 0
      for: 1m
      labels: {severity: critical}
      annotations:
        summary: "WireGuard tunnel to vmw-worker-1 is not responding"
    - alert: TunnelLatencyHigh
      expr: probe_duration_seconds{target_name="vmw-worker-1-tunnel"} > 0.150
      for: 2m
      labels: {severity: warning}
      annotations:
        summary: "Tunnel RTT above 150ms (baseline 82ms)"
    - alert: VllmDown
      expr: probe_success{target_name="vllm-health"} == 0
      for: 2m
      labels: {severity: critical}
      annotations:
        summary: "vLLM /health is not responding"
EOF
```

`kubectl get prometheusrule` only proves the object exists, not that Prometheus selected
it. Verify properly:

```bash
kubectl -n monitoring get --raw \
  "/api/v1/namespaces/monitoring/services/kps-kube-prometheus-stack-prometheus:9090/proxy/api/v1/rules" \
  | grep -o '"name":"[A-Za-z]*"'
```

Or Grafana → Alerting → Alert rules.

**Threshold tuning note.** 150ms is ~1.8× the 82ms baseline. But the TCP probe was
observed spiking to **143ms** under normal conditions — only 7ms of headroom. The
`for: 2m` clause is load-bearing, not decorative. If false positives appear, raise to
200ms or use a moving average:

```promql
avg_over_time(probe_duration_seconds{target_name="vmw-worker-1-tunnel"}[5m]) > 0.150
```

---

# Part 9 — Chaos Mesh

```bash
cat > /root/chaos-values.yaml <<'EOF'
chaosDaemon:
  runtime: containerd
  socketPath: /run/containerd/containerd.sock
  tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
  resources:
    requests: {cpu: 50m, memory: 128Mi}
    limits:   {memory: 256Mi}

controllerManager:
  replicaCount: 1
  resources:
    requests: {cpu: 50m, memory: 128Mi}
    limits:   {memory: 1Gi}

dashboard:
  securityMode: false
  resources:
    requests: {cpu: 25m, memory: 64Mi}
    limits:   {memory: 256Mi}

dnsServer:
  create: true
EOF

helm repo add chaos-mesh https://charts.chaos-mesh.org
helm repo update
kubectl create ns chaos-mesh

helm install chaos-mesh chaos-mesh/chaos-mesh -n chaos-mesh -f /root/chaos-values.yaml

kubectl -n chaos-mesh get pods -o wide
kubectl get crd | grep chaos-mesh
```

Expect: 1 controller, 1 dashboard, 1 DNS server, and a `chaos-daemon` **per node**.

- **`runtime: containerd`** — the default assumes Docker, which no node has. Wrong, and
  every injection fails to enter the container namespace.
- **`replicaCount: 1`** — the default 3 won't fit on 2 vCPU.
- **`dnsServer: create: true`** — without it, DNS chaos silently does nothing.
- **`securityMode: false`** skips token auth. Lab only.

**If the controller crashloops with `unable to start manager {"error": "too many open
files"}`, that is the inotify limit from Part 0.1**, not memory and not certificates.
Apply the sysctl and delete the pod.

## 9.1 The layer boundary — read before injecting

**Chaos Mesh injects faults into pods. The ICMP and TCP probes measure the host.**

`10.88.0.2` is the worker's node IP on `wg0`, not a pod address. A pod-level
`NetworkChaos` will not move `probe_duration_seconds{target_name="vmw-worker-1-tunnel"}`
at all — you'd inject a fault, see nothing, and reasonably conclude the injection failed.

| Fault target | Tool | What observes it |
|---|---|---|
| Host / tunnel | `tc netem` on `wg0` | `tunnel-icmp`, `tunnel-kubelet`, node-exporter |
| Pod | Chaos Mesh `NetworkChaos` | `vllm-health`, vLLM metrics |

## 9.2 Host-level faults — no software needed

### [VM]

Always-safe revert, harmless if nothing is applied:

```bash
tc qdisc del dev wg0 root 2>/dev/null; tc qdisc show dev wg0
```

```bash
# latency: probe_duration_seconds -> ~282ms; TunnelLatencyHigh fires after 2m
tc qdisc add dev wg0 root netem delay 200ms
tc qdisc del dev wg0 root

# loss: probe_success flickers; iperf3 throughput collapses
tc qdisc add dev wg0 root netem loss 10%
tc qdisc del dev wg0 root

# jitter: variance widens, mean barely moves
tc qdisc add dev wg0 root netem delay 80ms 40ms distribution normal
tc qdisc del dev wg0 root

# bandwidth: latency barely moves; iperf3 caps at 1 Mbit
tc qdisc add dev wg0 root tbf rate 1mbit burst 32kbit latency 400ms
tc qdisc del dev wg0 root
```

**Guardrails.** Keep delays under ~1s — the kubelet's node-status grace period is 40s, so
200ms is nothing, but multi-second delays drop the node to `NotReady` and muddy the
experiment. SSH to the VM is over the LAN, not the tunnel, so you cannot lock yourself out.

## 9.3 Pod-level faults

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: vllm-delay
  namespace: default
spec:
  action: delay
  mode: all
  selector:
    namespaces: ["default"]
    labelSelectors:
      app: vllm
  delay:
    latency: "300ms"
    correlation: "0"
    jitter: "0ms"
  duration: "5m"
EOF

kubectl get networkchaos -n default
kubectl describe networkchaos vllm-delay -n default | grep -A10 Status
kubectl delete networkchaos vllm-delay -n default
```

Want `AllInjected` in the conditions. `AllRecovered` immediately, or a runtime error,
means the containerd socket setting didn't take.

Watch both probes together — the contrast is the point:

```promql
probe_duration_seconds{target_name=~"vllm-health|vmw-worker-1-tunnel"} * 1000
```

The vLLM probe should jump to ~300ms while the tunnel probe stays flat at 82ms. That
localises the fault to the pod rather than the network.

## 9.4 Record every run

The most valuable artefact of this phase, and much easier to write while injecting than to
reconstruct later. This becomes the ground truth the SRE agent gets scored against.

| Fault | Injected | Metric moved | First movement | Alert Pending | Alert Firing | Signals that did NOT move |
|---|---|---|---|---|---|---|
| tc delay 200ms | | `probe_duration_seconds` (tunnel) | | | | CPU, memory, vllm-health |
| tc loss 10% | | `probe_success` | | | | |
| tc jitter 80±40 | | probe variance | | | | mean latency |
| tc tbf 1mbit | | throughput | | | | probe_duration |
| NetworkChaos 300ms | | `probe_duration_seconds` (vllm) | | | | tunnel probe, GPU util |
| PodChaos kill vllm | | `probe_success` (vllm) | | | | tunnel probe |

**Which signals stay flat matters as much as which move.** A pure network delay shouldn't
touch CPU or GPU — confirming that is how you'd rule out a noisy-neighbour hypothesis.
That reasoning is exactly what the agent must reproduce, and it's why
`signals_that_did_not_move` is a field in the agent's output schema.

## 9.5 Signals to watch during any experiment

```promql
probe_duration_seconds * 1000
probe_success
rate(node_network_transmit_bytes_total{device="wg0"}[1m])
rate(node_network_receive_errs_total{device="wg0"}[1m])
node_load1 / count(node_cpu_seconds_total{mode="idle"}) by (instance)
DCGM_FI_DEV_GPU_UTIL
vllm:num_requests_waiting
```

---

# Part 10 — Gotchas from this phase

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | `lvextend` says no free space | PV not grown to fill partition | `pvresize` first |
| 2 | Prometheus/Loki pod `Pending` forever | no StorageClass | Part 2 |
| 3 | Console instance type wrong | stale/misread | trust the metadata service |
| 4 | 4 targets permanently down | kube-proxy deleted; others bind 127.0.0.1 | `enabled: false` |
| 5 | Pods OOMKilled | chart ships without limits | set them explicitly |
| 6 | `grafana-cli: not found` | not on `$PATH` in newer images | `/usr/share/grafana/bin/grafana cli` |
| 7 | Grafana password reverts on restart | chart re-injects from Secret | set `adminPassword` in values |
| 8 | `wget: not found` in Prometheus pod | distroless image | `kubectl get --raw .../proxy/...` |
| 9 | `/32` SG rule doesn't work | ISP egress IP ≠ `ifconfig.me` | broader CIDR or Session Manager |
| 10 | Grafana "not responding" | browser auto-upgraded to HTTPS | type `http://` |
| 11 | port-forward unreachable | bound `[::1]` only | `--address 0.0.0.0` |
| 12 | Every ICMP probe fails | `allowIcmp` removed from chart | `capabilities.add: ["NET_RAW"]` |
| 13 | Probe/Rule created but ignored | missing `release: kps` label | add it |
| 14 | Pod chaos doesn't move the tunnel probe | different layers | `tc netem` for host, Chaos Mesh for pods |
| 15 | **Loki chart pends forever** | `chunksCache` memcached requests ~8Gi | `chunksCache: {enabled: false}` |
| 16 | **Promtail tutorials everywhere** | Promtail EOL 2 March 2026 | Grafana Alloy; avoid `loki-stack` chart |
| 17 | **`too many open files` in unrelated pods** | `fs.inotify.max_user_instances` = 128 | raise to 1024 (Part 0.1) |
| 18 | **Chaos Mesh controller crashloops** | same inotify limit, presenting as `unable to start manager` | same fix |
| 19 | **Chaos injections silently no-op** | `chaosDaemon.runtime` defaults to Docker | `runtime: containerd` |
| 20 | 20 stray pods after connectivity test | `cilium-test-*` namespaces persist | delete them |

**Pattern:** #6 and #8 are the same lesson — images are increasingly distroless, so don't
assume `curl`, `wget`, or a shell exists. Use `netshoot`, ephemeral debug containers, or
the apiserver service proxy.

**Second pattern:** #17 and #18 are the same root cause surfacing an hour apart in
different components. The log line appeared first and was ignored; the outage came later.
This is the canonical argument for having logs before you need them — no metric exposes
inotify usage.

---

# Part 11 — Useful commands

**Query Prometheus or Loki without a port-forward:**

```bash
PROM="/api/v1/namespaces/monitoring/services/kps-kube-prometheus-stack-prometheus:9090/proxy"
kubectl -n monitoring get --raw "${PROM}/api/v1/rules"
kubectl -n monitoring get --raw "${PROM}/api/v1/alerts"
kubectl -n monitoring get --raw "${PROM}/api/v1/targets?state=active"
kubectl -n monitoring get --raw "${PROM}/api/v1/query?query=up"

LOKI="/api/v1/namespaces/monitoring/services/loki:3100/proxy"
kubectl -n monitoring get --raw "${LOKI}/loki/api/v1/labels"
```

**Resource pressure:**

```bash
kubectl top nodes
kubectl top pods -A --sort-by=memory | head -15
kubectl get events -A --sort-by=.lastTimestamp | tail -20
```

**Change any chart value:**

```bash
helm upgrade <release> <chart> -n monitoring -f /root/<release>-values.yaml
```

Edit the values file rather than using `--set` — the file is the record of what's
deployed, and `--set` without `--reuse-values` silently drops everything else.

---

# Reference

**Deployed**

```
local-path-provisioner        default StorageClass, node-local
metrics-server                with --kubelet-insecure-tls
kube-prometheus-stack "kps"   ns monitoring, pinned to control plane
  prometheus                  7d / 8GB retention, 10Gi PVC, 30s scrape
  grafana                     2Gi PVC, Loki datasource
  alertmanager
  node-exporter               DaemonSet, all nodes
  kube-state-metrics
loki                          ns monitoring, SingleBinary, 20Gi PVC, 7d retention
alloy                         ns monitoring, DaemonSet, all nodes
blackbox-exporter "blackbox"  NET_RAW, icmp + tcp + http modules
chaos-mesh                    ns chaos-mesh, containerd runtime, daemon per node

Probes:         tunnel-icmp, tunnel-kubelet, vllm-health
PrometheusRule: tunnel-health (TunnelDown, TunnelLatencyHigh, VllmDown)
```

**Service names**

```
kps-grafana                             80
kps-kube-prometheus-stack-prometheus    9090
kps-kube-prometheus-stack-alertmanager  9093
loki                                    3100
blackbox-prometheus-blackbox-exporter   9115
chaos-dashboard                         2333
```

**Baselines — 25 July 2026**

```
ICMP probe to 10.88.0.2            82.47 ms
TCP connect to 10.88.0.2:10250     81.52 ms
Observed natural spike (TCP)      143    ms   <- only 7ms below the alert threshold
Node-to-node ping (host)      min 80.0 / avg 82.2 / max 94.6 / mdev 3.4 ms
Throughput, 4 streams              30 Mbit/s
Memory after monitoring install    ~2.1Gi used of 7.6Gi
CPU saturation (load1/cpu)         spike 150% during install, 20-50% idle
```

**Alert thresholds**

```
TunnelDown           probe_success == 0                for 1m   critical
TunnelLatencyHigh    probe_duration_seconds > 0.150    for 2m   warning
VllmDown             probe_success == 0                for 2m   critical
```

**Next**

1. Run the fault catalogue in §9.4 and fill the table
2. OTel Collector + Tempo — deferred; one meaningful service chain so far
3. Expose controller-manager / scheduler / etcd metrics via `--bind-address`
4. Gateway API via Cilium + cert-manager, for durable Grafana access
5. Normalise DNS search paths between nodes (`localdomain` vs `ec2.internal`)
6. Delete the TCP 3000 security group rule once SSH tunnelling is habitual
7. Loki is a single replica — entries are dropped during its own restarts
