# Hybrid AI SRE Lab

A four-node Kubernetes cluster spanning AWS and an on-premises VM in London, instrumented
end to end, with an LLM agent that reads its telemetry and produces structured diagnoses —
and an evaluation harness that scores whether those diagnoses are correct.

The cluster is not the point. The cluster is the **subject under test**: a system with
enough real complexity to produce genuine failures, enough instrumentation to observe
them, and enough tooling to inject them deliberately.

---

## Contents

- [Why this exists](#why-this-exists)
- [Architecture](#architecture)
- [Component inventory](#component-inventory)
- [Design decisions](#design-decisions)
- [The agent](#the-agent)
- [Evaluation methodology](#evaluation-methodology)
- [Results so far](#results-so-far)
- [Repository layout](#repository-layout)
- [Reproducing this](#reproducing-this)
- [Known limitations](#known-limitations)
- [Operational lessons](#operational-lessons)

---

## Why this exists

Most "AI for operations" demonstrations run against synthetic incidents in a clean
environment, and stop when the model produces a plausible-sounding answer. Plausibility is
not correctness, and a clean environment does not contain the thing that makes real
diagnosis hard: **signals that are always noisy, alerts that lag reality, and symptoms
that look like causes.**

This project takes the opposite approach. The cluster is deliberately heterogeneous —
different hardware, different operating systems, an 82ms WAN link in the critical path —
so that failures are messy in the way production failures are messy. Every diagnosis the
agent produces is stored and scored against known ground truth.

Three questions the setup is designed to answer:

1. Can a small locally-hosted model correctly diagnose faults from real cluster telemetry?
2. Does retrieval over a cluster's own incident history improve accuracy, or just
   confidence?
3. Is a model's self-reported confidence calibrated enough to route low-confidence
   diagnoses to a human?

None are answered yet. The infrastructure to answer them is complete.

---

## Architecture

```
                    Internet
                       │
              GoDaddy DNS (4 A records)
                       │
              Elastic IP 35.173.99.149
                       │
    ┌──────────────────┴──────────────────────────────────────┐
    │  AWS us-east-1  ·  VPC 172.31.0.0/16                    │
    │                                                          │
    │  ┌─ us-east-1b ──────────┐   ┌─ us-east-1f ──────────┐  │
    │  │ control plane          │   │ GPU worker × 2         │  │
    │  │ t3.large, 2 vCPU/8 GB  │   │ g5.xlarge, A10G 23 GB  │  │
    │  │                        │   │                        │  │
    │  │ etcd, apiserver        │   │ vLLM (Qwen2.5-7B)      │  │
    │  │ Prometheus, Loki       │   │ 232 GB instance store  │  │
    │  │ Tempo, Grafana         │   │ DCGM, device plugin    │  │
    │  │ pgvector, SRE agent    │   │                        │  │
    │  │ Cilium Gateway         │   │  ←── NCCL over TCP ──→ │  │
    │  └────────────────────────┘   └────────────────────────┘  │
    └────────────────────┬─────────────────────────────────────┘
                         │
        WireGuard  UDP 51820  ·  82 ms RTT  ·  30 Mbit/s
                         │
    ┌────────────────────┴─────────────────────────────────────┐
    │  Home lab, London                                         │
    │  Ubuntu 24.04 VM behind VMware NAT behind home router NAT │
    │  Kubernetes worker, node IP 10.88.0.2 on wg0              │
    └───────────────────────────────────────────────────────────┘
```

**Network layers, top to bottom:**

| Layer | Detail |
|---|---|
| Public | Elastic IP, HTTPS via Cilium Gateway API, Let's Encrypt certificates |
| VPC | `172.31.0.0/16`, self-referencing security group, S3 gateway endpoint |
| Tunnel | WireGuard `10.88.0.0/24`, home side initiates, `PersistentKeepalive 25` |
| Overlay | Cilium VXLAN, pod CIDR `10.244.0.0/16`, **pod route MTU 1370** |
| Service | `10.96.0.0/12`, kube-proxy replaced by eBPF |

The MTU chain is worth stating explicitly, because it constrains everything above it:

```
1500  internet path MTU
-  60  WireGuard overhead      → wg0 at 1420
-  50  Cilium VXLAN overhead   → pod route MTU 1370
-  28  ICMP + IP headers       → 1342 largest pingable payload
```

Cilium's MTU is a single cluster-wide value, so the WAN link sets the MTU for GPU-to-GPU
traffic inside the VPC too. That is a real cost of the hybrid design, quantified rather
than hidden.

---

## Component inventory

### Infrastructure

| Component | Version / spec | Notes |
|---|---|---|
| Kubernetes | 1.34.9, kubeadm | single control plane |
| Cilium | 1.19.6 | VXLAN, eBPF kube-proxy replacement, Hubble, Gateway API |
| Container runtime | containerd 2.2.x | systemd cgroup driver |
| Control plane | t3.large, Amazon Linux 2023 | 2 vCPU / 8 GB |
| GPU workers | 2 × g5.xlarge, AL2023 | NVIDIA A10G 23 GB, driver 595.71.05, CUDA 13.2 |
| On-prem worker | Ubuntu 24.04 LTS | VMware, joined over WireGuard |
| Storage | local-path-provisioner | node-local PVCs |

### Observability

| Component | Purpose | Retention |
|---|---|---|
| Prometheus | metrics | 7 d / 8 GB |
| Loki | logs | 7 d / 20 GB |
| Tempo | traces | 7 d / 10 GB |
| Grafana Alloy | log collection (DaemonSet) | — |
| Grafana | visualisation, three datasources | — |
| Alertmanager | alert routing | — |
| blackbox-exporter | ICMP, TCP and HTTP probes | — |
| dcgm-exporter | GPU telemetry | — |

> Promtail is **not** used. It reached end of life in March 2026; Grafana Alloy replaces
> it.

### AI/ML

| Component | Detail |
|---|---|
| vLLM | 0.26.0, Qwen2.5-7B-Instruct, bfloat16, 8192 context |
| MPI Operator | Kubeflow v2beta1, for NCCL benchmarking |
| NVIDIA device plugin | GPU resource advertisement |
| pgvector | PostgreSQL 17 + `vector`, 384-dim embeddings |
| fastembed | `BAAI/bge-small-en-v1.5`, CPU inference |

### Chaos and ingress

| Component | Detail |
|---|---|
| Chaos Mesh | containerd runtime, DNS server enabled |
| `tc netem` | host-level fault injection on `wg0` |
| Cilium Gateway API | 5 listeners, LB-IPAM addressing |
| cert-manager | Let's Encrypt HTTP-01 via `gatewayHTTPRoute` solver |

---

## Design decisions

Each of these rules out an obvious alternative. The reasoning matters more than the
choice.

### Cilium, not Flannel

Flannel would have worked and been simpler. Cilium was chosen because **Hubble flow
observability is a primary signal source for the agent** — Flannel provides nothing to
observe. The eBPF kube-proxy replacement and Gateway API implementation came as a
consequence, not a goal.

### WireGuard, not AWS Site-to-Site VPN

$0 versus ~$36/month, no home router configuration, works behind double NAT, one port to
open, and `wg show` beats CloudWatch archaeology. The home side initiates the connection,
so a rotating residential IP never breaks the cluster.

### No EFA, and that is fine

`g5.xlarge` does not support EFA, so inter-node NCCL runs over TCP sockets at 0.44–0.58
GB/s. For a lab whose purpose is fault injection this is arguably **better**: TCP transport
is far more sensitive to the latency and loss being injected than an RDMA fabric that
papers over jitter.

### S3, not MinIO, for model weights

Instance-store NVMe is wiped on every stop/start. MinIO backed by it would lose the model
repository on a routine event. S3 with a gateway endpoint is durable and costs nothing in
transfer — measured at 15 GB restored in 85 seconds. Instance store is used as a **cache**,
never a store.

### In-cluster Postgres, not hosted Supabase

For a lab whose purpose is fault injection, a managed external service is a component you
**cannot break**. In-cluster pgvector adds a real failure domain: connection exhaustion,
disk pressure, an unbound PVC, an OOMKill mid-query.

### CPU embeddings, not the idle GPU

The device plugin allocates whole GPUs, so an embedding server on the second A10G would
block every multi-node NCCL test. `fastembed` runs on CPU inside the agent pod — no extra
service, no network hop, no GPU contention.

### Fixed signal set, not a tool-calling loop

The agent collects a predetermined set of signals and produces one diagnosis. It does not
iterate with tools. This is deterministic enough to evaluate — the same snapshot produces a
comparable answer every time — which matters when the point is scoring. Tool-calling is a
later step, justified only if single-snapshot diagnosis plateaus.

### No service mesh

Cilium's service mesh was considered and rejected. mTLS adds nothing when WireGuard already
encrypts the WAN link and intra-VPC traffic is private. L7 traffic management is meaningful
with dozens of services; this cluster has four. Gateway API was enabled for ingress, which
is a different concern.

---

## The agent

A FastAPI service with a **read-only cluster-wide ServiceAccount** — no `create`, `update`,
`delete` or `patch` on anything. It physically cannot act on the remediations it proposes.

### The diagnosis path

```
POST /diagnose
  │
  ├─ 1. COLLECT
  │     Prometheus  → 10 PromQL queries + firing alerts with age
  │     Loki        → 4 LogQL queries, novelty filtered
  │     Kubernetes  → node conditions, unhealthy pods, warning events
  │
  ├─ 2. TRIM        38,500 chars → 11,000 chars
  │     deduplicate logs, strip scrape metadata, cap lists but keep totals
  │
  ├─ 3. RETRIEVE
  │     fastembed   → 384-dim embedding of the signal summary
  │     pgvector    → top 3 runbooks, top 2 scored past incidents
  │
  ├─ 4. REASON
  │     vLLM        → structured JSON, temperature 0.2
  │
  └─ 5. STORE
        pgvector    → incidents row, embedded, returns incident_id
```

### Output schema

```json
{
  "healthy": false,
  "hypothesis": "string",
  "confidence": 0.0,
  "evidence": ["specific metric, log line, or event"],
  "affected_components": ["string"],
  "signals_that_did_not_move": ["string"],
  "proposed_remediation": "string",
  "requires_human_approval": true
}
```

`signals_that_did_not_move` is the field that separates diagnosis from pattern matching. It
forces the model to state what it **ruled out** — which is how a human distinguishes a
network fault from a CPU fault from an application fault. It is also the most informative
thing to score.

### Log novelty filtering

The first working diagnosis was wrong, and the log collector was the reason.

It queried the last 15 minutes for lines matching `error|failed|refused|timeout`. On any
real cluster that is dominated by lines which are **always** present — etcd logs
`rejected connection on client endpoint` every 30 seconds, forever, from a health probe.
The agent read that as an incident signal and produced a confident, coherent, wrong
diagnosis.

The fix compares a 15-minute window against a 180-minute baseline, fingerprints lines by
collapsing variable parts (UUIDs, IPs, timestamps, numbers), and surfaces only lines that
are **new** or whose rate rose by 3× or more. A `suppressed_recurring` count tells the model
that filtering occurred.

The approach has an inherent limitation, which is documented rather than hidden: after a
cluster restart the baseline window is empty, so nothing is suppressed. The collector
reports `baseline_lines` and the prompt weights log evidence low when it is small.

### The runbook corpus

28 entries, every one a real incident from building this cluster. Not synthetic examples.

That distinction matters. A corpus of generic Kubernetes advice mostly duplicates what the
model already knows from pretraining. These describe **this** topology and **these** failure
modes: the hostPath mount shadowed by a later mount, NVMe device names that differ between
two identical nodes, inotify exhaustion surfacing in an unrelated component an hour before
it caused an outage.

Entries are written symptom-first, because symptom is what retrieval matches against.
Measured retrieval quality: 0.79–0.85 cosine similarity for the correct entry, with 0.15–0.25
separation from the next result.

---

## Evaluation methodology

Every diagnosis is stored. Scoring is a separate, human step:

```bash
curl -X PATCH "https://agent.example.com/incidents/{id}?\
ground_truth=<what+was+actually+true>&\
injected_fault=<what+was+injected>&\
correct=true"
```

```bash
curl https://agent.example.com/incidents/scoreboard
```

```json
{
  "correct": 0, "wrong": 3, "unscored": 0,
  "conf_correct": null, "conf_wrong": 0.766
}
```

**`conf_correct` versus `conf_wrong` is the measurement that matters.** If they converge,
self-reported confidence is decoration. If correct diagnoses run meaningfully higher, the
field is usable for triage — low-confidence diagnoses route to a human, high-confidence
ones could eventually auto-remediate.

### The built-in ablation

With an empty `runbooks` table the agent takes the identical code path minus retrieval. So
measuring whether RAG helps costs nothing:

```sql
DELETE FROM runbooks;   -- baseline
-- run the fault catalogue, score it
-- re-seed, run the same catalogue, compare scoreboards
```

Same model, same prompt, same faults, one variable.

### Fault catalogue

| Fault | Injection | Layer | Expected signal |
|---|---|---|---|
| Tunnel latency | `tc netem delay 200ms` on `wg0` | host | ICMP probe → 282 ms, `TunnelLatencyHigh` |
| Packet loss | `tc netem loss 10%` | host | `probe_success` flapping |
| Jitter | `tc netem delay 80ms 40ms` | host | probe variance widens, mean stable |
| Bandwidth | `tc tbf rate 1mbit` | host | throughput collapses, latency stable |
| Pod latency | Chaos Mesh `NetworkChaos` on vLLM | pod | vLLM HTTP probe only |
| Pod kill | Chaos Mesh `PodChaos` | pod | `probe_success`, Kubernetes events |
| GPU pressure | `gpu-burn` sidecar | node | DCGM memory and power |
| Node restart | stop/start an instance | infra | uniform `exit 255 Unknown` across all pods |
| DNS removal | delete an A record | external | external probe only; **invisible internally** |

The final row is the interesting one: from inside the cluster everything looks healthy,
because the failure is entirely external.

### A methodological note

Three prompt fixes were made early, each from a single observed failure. That is
overfitting — you cannot tell whether a change helped or you drew a different sample. The
correct procedure, documented in the project and now followed, is to run the full catalogue
and look at the **pattern** before changing anything.

---

## Results so far

**The infrastructure is complete. The measurements are not.**

| Metric | Value |
|---|---|
| Scored incidents | 3 |
| Correct | 0 |
| Mean confidence when wrong | 0.766 |
| Mean confidence when correct | no data |

All three wrong diagnoses were produced against an **unfaulted** cluster — they are
false positives, not missed detections. Two shared a failure mode:

- **Reading permanent background noise as signal.** Cited etcd connection warnings that had
  recurred every 30 seconds since the cluster was built. Fixed structurally by the novelty
  filter.
- **Confusing a symptom with a cause.** After a node restart, reported "high load due to
  restarting pods indicating resource contention" — which is the consequence, not the cause.
  The uniform `exit 255 Unknown` signature across 40 pods in unrelated namespaces can only
  be an infrastructure event.

Worth recording what it got right, because the elimination reasoning was sound:

- `signals_that_did_not_move` correctly ruled out GPU, memory, disk and vLLM every time
- It **ignored irrelevant retrieved runbooks** rather than forcing a match — the specific
  failure mode that makes RAG dangerous
- It **flagged a missing metric** rather than assuming a value, which surfaced a real bug:
  `node_load1 / count(...) by (instance)` returns empty because the operands carry different
  label sets. The model found a collector defect that had gone unnoticed.

Verified baselines used for comparison:

```
Tunnel RTT           min 80.0 / avg 82.2 / max 94.6 / mdev 3.4 ms
Tunnel throughput    30 Mbit/s (4 parallel streams)
NCCL 2-node busbw    0.44 – 0.58 GB/s at 128 MB   ← ±25% run-to-run variance
Pod route MTU        1370
vLLM cold start      5–10 min;  warm 1–2 min
Diagnosis latency    30–90 s
```

**The 25% NCCL variance is a finding in itself:** any injected fault producing less than
that change is indistinguishable from noise on shared-tenancy hardware. It sets a floor on
what this lab can detect.

---

## Repository layout

```
docs/
  hybrid-k8s-build-commands.md      cluster + WireGuard, phase 1
  hybrid-k8s-as-built-record.md     configuration reference
  observability-chaos-commands.md   Prometheus, Loki, Alloy, probes, Chaos Mesh
  gpu-phase-commands.md             GPU nodes, NCCL, vLLM
  agent-phase-commands.md           pgvector, agent, RAG, eval loop
  gateway-api-https-setup.md        Cilium Gateway, cert-manager, DNS
  otel-tracing-setup.md             Tempo, OpenTelemetry instrumentation

manifests/
  pgvector.yaml                     Postgres 17 + vector extension
  sre-agent-v2.1.yaml               agent, RBAC, ConfigMap-mounted code
  tempo-values.yaml                 Tempo Helm values

data/
  runbook-seed.json                 20 runbook entries
  runbook-seed-additional.json      8 further entries
```

Each `docs/` file follows the same structure: design decisions with rationale, ordered
commands with verification gates, a gotchas table, and a reference section with measured
values. **Every gotcha listed was encountered during the build**, not anticipated.

---

## Reproducing this

The documentation is written to be executed in order, but this is a lab, not a product.
Expect to adapt IP addresses, hostnames and instance IDs throughout.

Approximate running cost:

| Component | Cost |
|---|---|
| Control plane, t3.large on-demand | ~$60/month |
| 2 × g5.xlarge on-demand | **~$2.01/hour** — stop when idle |
| EBS, S3, Elastic IP | ~$15/month |
| On-prem VM | existing hardware |

GPU nodes dominate. They are only required for vLLM and NCCL work; the observability, chaos
and agent-development phases run entirely on the control plane.

**Prerequisites that are easy to miss:** a G-series vCPU quota increase (often zero on new
accounts, and approval can take a day), and an Elastic IP allocated before configuring
WireGuard.

---

## Known limitations

**Single control plane.** No etcd quorum, no HA. A control plane failure takes the cluster
down. Acceptable for a lab; the documentation says so rather than pretending otherwise.

**The control plane is 2 vCPU and hosts the entire observability stack.** Prometheus,
Grafana, Loki, Tempo, Alertmanager, pgvector and the agent all run alongside etcd and the
apiserver. It works — measured at 30% CPU and 65% memory — but it is architecturally odd and
means `NodeSystemSaturation` fires on transient load spikes.

**Three public endpoints have no authentication.** The SRE agent, Hubble UI and Chaos Mesh
dashboard are protected only by a security group rule scoped to one IP. The Chaos dashboard
runs with `securityMode: false`, meaning anyone who reaches it can delete pods.

**The agent diagnoses; it does not remediate.** This is deliberate — read-only RBAC is the
safeguard — but it limits what "SRE agent" can claim.

**Accuracy is unmeasured.** Three scored incidents, zero correct, all against an unfaulted
cluster.

**No multi-node NCCL over `hostNetwork`.** Attempted and abandoned; the MPI launcher's sshd
collides with the host sshd on port 22 when host networking is enabled. The MTU 1370 versus
9001 comparison remains unmeasured.

---

## Operational lessons

The most transferable output of this project. Each was encountered, diagnosed and
documented.

### Failures that produce silence, not errors

The recurring theme. Kubernetes reports many misconfigurations as "not yet" rather than
"wrong":

| What happened | What it looked like |
|---|---|
| DaemonSet with unsatisfiable `nodeAffinity` | `DESIRED 0`, no events, no error |
| ServiceMonitor missing a `release` label | created successfully, silently ignored |
| RollingUpdate on a single-GPU Deployment | pod `Pending` forever, cluster healthy |
| Pod bound a `hostPath` before the mount existed | 15 GB written to the wrong disk, invisible |
| `tar` failed in a pipe to `aws s3 cp` | a 10 KiB "backup" that looked valid |
| String `.replace()` missed ConfigMap indentation | instrumentation present but never wired in |

**When something simply does not happen, check admission-time constraints and mount state
before reading application logs.**

### Things that work until a restart

Four faults stayed dormant for hours and surfaced together on the first stop/start:

- `systemctl restart` does not enable a service for boot — `enable --now` does
- Stop/start wipes the instance store's **filesystem**, not just its data
- `nofail` in `/etc/fstab` converts a boot failure into a silent one
- NVMe device names are **not stable**: `nvme0n1` was the EBS root on one node and the
  instance store on another, same AMI, same launch. A script that formats by assumed name
  will eventually format the wrong disk.

**Validate anything a hand-run script configured with an actual reboot.**

### When a summary contradicts its detail, trust the detail

- `cilium status` reported `Operator: OK` while every agent logged the operator as the thing
  it was waiting on. The operator was running, just stale — `rollOutCiliumPods` restarts
  agents, not the operator.
- `kubectl patch svc` reported `service patched` while the value silently disappeared,
  because Cilium's gateway controller owns that Service and reverts external edits.

### MTU is the diagnosis you will not reach on your own

Symptom: small requests succeed, large ones hang. No errors. TCP connects and stalls. It
presents as an application bug.

Cilium's `MTU` Helm value is the **underlay** MTU; Cilium subtracts encapsulation overhead
itself. Pre-subtracting yields a pod MTU 50 bytes too small — which still *works*, because
TCP clamps MSS to the route MTU. Nothing errors. You lose payload capacity silently.

`ip link` and `ip route` legitimately disagree inside a pod. **`ip route` is the number that
matters.**

### Measurement errors masquerade as configuration errors

Three separate cases where a test could not detect what it claimed to:

- `ip -br link` omits the MTU column, so the check returned nothing useful
- Underlay path MTU tested from inside a pod, which cannot emit packets larger than its own
  interface MTU
- `grep -i otel` on environment variables, which cannot match `OTLP_ENDPOINT`

**Verify that a test can detect the failure it is checking for, before trusting a green
result.**

### Distroless images have no debugging tools

`curl`, `wget` and shells are increasingly absent from operator and exporter images. The
apiserver service proxy works without them:

```bash
kubectl -n <ns> get --raw "/api/v1/namespaces/<ns>/services/<svc>:<port>/proxy/<path>"
```

---

## Roadmap

**Next:** run the fault catalogue, score a dozen incidents, and publish accuracy plus the
confidence calibration split. That converts this from a system that poses a question into
one that answers it.

**Then:**

- RAG ablation — the same catalogue with and without the runbook corpus
- Model comparison — 3B versus 7B versus quantised 13B on identical faults
- Signal ablation — metrics only, versus metrics + logs, versus + traces
- Tool-calling, only if single-snapshot diagnosis plateaus
- `hostNetwork` NCCL, to measure the MTU 1370 versus 9001 cost

**Not planned:** more components. The marginal service adds nothing to the question the
project exists to answer.

---

## Acknowledgements

Built and debugged over roughly 24 hours. Every command in the documentation was executed;
every gotcha listed was encountered. Where an approach failed, the failure is documented
alongside the fix rather than quietly replaced.
