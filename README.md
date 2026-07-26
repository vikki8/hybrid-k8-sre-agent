# Hybrid AI SRE Lab

A four-node Kubernetes cluster spanning AWS and an on-premises VM in London, instrumented
end to end, with an LLM agent that reads its telemetry and produces structured diagnoses —
and an evaluation harness that scores whether those diagnoses are correct.

**The cluster is not the point. The cluster is the subject under test:** a system with
enough real complexity to produce genuine failures, enough instrumentation to observe them,
and enough tooling to inject them deliberately.

Twenty-one scored diagnoses and four controlled ablations later, the headline result is
counterintuitive:

> **Doubling model size (7B → 14B) did not improve diagnostic accuracy. Fixing the signal
> set did.**

Full analysis in [`docs/eval-results.md`](docs/eval-results.md).

---

## Contents

- [Findings](#findings)
- [Architecture](#architecture)
- [Component inventory](#component-inventory)
- [Design decisions](#design-decisions)
- [The agent](#the-agent)
- [Evaluation method](#evaluation-method)
- [Repository layout](#repository-layout)
- [Reproducing this](#reproducing-this)
- [Known limitations](#known-limitations)
- [Operational lessons](#operational-lessons)

---

## Findings

Four ablations, one variable each. Three changed the outcome; the model-size one did not.

### 1. Rate-based log anomaly detection fails on clusters with downtime

Every early diagnosis blamed etcd. The log novelty filter compared **rates**:

```
current   30 occurrences / 15 min  = 2.00 /min
baseline  79 occurrences / 180 min = 0.44 /min
ratio                                4.5×  → flagged "elevated"
```

A line seen 79 times in the baseline window is not novel. Its baseline *rate* was low only
because the cluster was stopped for part of those 180 minutes. **Downtime deflates the
denominator, and permanent background noise gets promoted to a signal.** The model then
anchors on it, because log lines are vivid and specific where metrics are not.

An absolute occurrence floor alongside the rate test fixed it. Verified across four runs of
an identical fault.

### 2. Agent detection is bounded by alert coverage, not by available data

Identical fault, identical telemetry, one difference:

| Configuration | Probe value | Result |
|---|---|---|
| no matching alert | 606 ms (5 ms baseline) | **healthy, confidence 1.0** |
| `VllmLatencyHigh` defined | 606 ms | **correct diagnosis** |

A 120× degradation was sitting in the prompt and read as healthy. Two compounding causes:
`probe_success = 1` so the model called it "successful", and it has **no baseline for that
metric** so 606 ms is uninterpretable.

The agent adds reasoning on top of alerts. It does not detect beyond them.

### 3. Retrieval over an agent's own diagnoses causes hypothesis reuse

| Configuration | Healthy cluster | 200 ms fault |
|---|---|---|
| incident feedback on | "on-prem worker has a high latency tunnel…" | **byte-identical string** |
| incident feedback off | "control plane node is CPU saturated…" | "Increased tunnel latency…" |

With feedback on, a healthy cluster and a faulted one produced the same hypothesis. On the
healthy run it cited `probe_latency_ms 80.577163` as evidence of "high latency" — **80 ms is
the documented baseline.** It reached for a remembered conclusion and then found a number to
attach.

Filtering to only *correct* prior diagnoses does not help; it makes the recycled text more
plausible and harder to spot. **The failure is invisible in any single run** — it requires
comparing a faulted run against a control.

### 4. The agent cannot detect that it is itself impaired

Injecting 2 s latency into pgvector pushed connections past their timeout. Retrieval and
incident storage both failed silently — both are wrapped in bare `except: pass`:

```
incident_id : None          ← storage failed
retrieved runbooks:         ← empty, retrieval failed
healthy     : True
confidence  : 1.0
```

Its own dependency was unavailable, two subsystems silently no-oped, and it reported perfect
health at maximum confidence.

### 5. Confidence is not calibrated

```
Mean confidence when wrong    0.75 - 0.80
Mean confidence when correct  0.70 - 0.80
```

They overlap completely, and twice the model returned **1.0 while missing an active fault**.
Self-reported confidence cannot be used to route diagnoses to a human.

### 6. Model size did not matter; signal completeness did

The 14B produced false positives on a quiet cluster in both configurations tested and
inherited every failure mode of the 7B.

Meanwhile a real 50× service degradation was diagnosed by a human in three minutes using
**one metric the agent was not given**:

```
probe_http_duration_seconds{phase="resolve"}     247.2 ms
probe_http_duration_seconds{phase="connect"}       0.8 ms
probe_http_duration_seconds{phase="processing"}    1.6 ms
```

Both CoreDNS replicas had been rescheduled onto the London node. The agent collects only
`probe_duration_seconds`, the total.

---

## Architecture

![Architecture](images/architecture.png)

```
                    Internet
                       │
              GoDaddy DNS (5 A records)
                       │
              Elastic IP 35.173.99.149
                       │
    ┌──────────────────┴──────────────────────────────────────┐
    │  AWS us-east-1  ·  VPC 172.31.0.0/16                    │
    │                                                          │
    │  ┌─ us-east-1b ──────────┐   ┌─ us-east-1f ──────────┐  │
    │  │ control plane          │   │ GPU workers × 2        │  │
    │  │ t3.large, 2 vCPU/8 GB  │   │ g5.xlarge, A10G 23 GB  │  │
    │  │                        │   │                        │  │
    │  │ etcd, apiserver        │   │ Ray head + worker      │  │
    │  │ Prometheus, Loki       │   │ vLLM Qwen2.5-14B       │  │
    │  │ Tempo, Grafana         │   │   pipeline-parallel    │  │
    │  │ pgvector, SRE agent    │   │ 13.79 GiB per GPU      │  │
    │  │ Cilium Gateway         │   │ Langfuse (GPU2, CPU)   │  │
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

**Network layers:**

| Layer | Detail |
|---|---|
| Public | Elastic IP, HTTPS via Cilium Gateway API, Let's Encrypt |
| VPC | `172.31.0.0/16`, self-referencing security group, S3 gateway endpoint |
| Tunnel | WireGuard `10.88.0.0/24`, home side initiates, `PersistentKeepalive 25` |
| Overlay | Cilium VXLAN, pod CIDR `10.244.0.0/16`, **pod route MTU 1370** |
| Service | `10.96.0.0/12`, kube-proxy replaced by eBPF |

The MTU chain constrains everything above it:

```
1500  internet path MTU
-  60  WireGuard overhead      → wg0 at 1420
-  50  Cilium VXLAN overhead   → pod route MTU 1370
-  28  ICMP + IP headers       → 1342 largest pingable payload
```

Cilium's MTU is a single cluster-wide value, so the WAN link sets the MTU for GPU-to-GPU
traffic inside the VPC too. A real cost of the hybrid design, quantified rather than hidden.

---

## Component inventory

### Infrastructure

| Component | Version / spec |
|---|---|
| Kubernetes | 1.34.9, kubeadm, single control plane |
| Cilium | 1.19.6 — VXLAN, eBPF kube-proxy replacement, Hubble, Gateway API |
| Container runtime | containerd 2.2.x, systemd cgroup driver |
| Control plane | t3.large, Amazon Linux 2023, 2 vCPU / 8 GB |
| GPU workers | 2 × g5.xlarge, A10G 23 GB, driver 595.71.05, CUDA 13.2 |
| On-prem worker | Ubuntu 24.04 LTS, VMware, joined over WireGuard |
| Storage | local-path-provisioner, node-local PVCs |

### Observability

| Component | Purpose | Retention |
|---|---|---|
| Prometheus | metrics | 7 d / 8 GB |
| Loki | logs | 7 d / 20 GB |
| Tempo | traces, OTLP 4317/4318, API 3200 | 7 d / 10 GB |
| Grafana Alloy | log collection, DaemonSet | — |
| Grafana | three datasources, trace-to-logs | — |
| blackbox-exporter | ICMP, TCP and HTTP probes | — |
| dcgm-exporter | GPU telemetry | — |
| Langfuse | LLM tracing, prompt versioning | — |

> Promtail is **not** used — end of life March 2026. Grafana Alloy replaces it.

### AI/ML

| Component | Detail |
|---|---|
| vLLM | 0.26.0, Qwen2.5-14B-Instruct, bf16, 8192 context |
| Parallelism | pipeline-parallel-size 2, Ray 2.40.0, 27.6 GiB across 2 GPUs |
| MPI Operator | Kubeflow v2beta1, NCCL benchmarking |
| pgvector | PostgreSQL 17 + `vector`, 384-dim |
| fastembed | `BAAI/bge-small-en-v1.5`, CPU |

### Chaos and ingress

| Component | Detail |
|---|---|
| Chaos Mesh | containerd runtime, DNS server enabled |
| `tc netem` | host-level injection on `wg0` |
| Cilium Gateway API | 6 listeners, LB-IPAM addressing |
| cert-manager | Let's Encrypt HTTP-01 via `gatewayHTTPRoute` |

---

## Design decisions

Each rules out an obvious alternative. The reasoning matters more than the choice.

**Cilium, not Flannel.** Flannel would have been simpler. Hubble flow observability is a
primary signal source for the agent; Flannel provides nothing to observe. eBPF kube-proxy
replacement and Gateway API came as consequences.

**WireGuard, not AWS Site-to-Site VPN.** $0 versus ~$36/month, no home router config, works
behind double NAT, one port to open. The home side initiates, so a rotating residential IP
never breaks the cluster.

**Pipeline parallelism, not tensor parallelism.** TP needs an all-reduce per layer — ~64
collectives per token. At the measured 0.44–0.58 GB/s and 257 µs latency that caps
throughput around 1–5 tokens/s. PP sends one ~10 KB tensor per token instead. **The NCCL
benchmark is what ruled TP out.**

**No KubeRay.** The `vllm/vllm-openai` image ships no Ray, so `pip install` is required
either way. KubeRay also generates its own `ray start` and expects to own the entrypoint,
which conflicts with launching vLLM in the same container.

**S3, not MinIO, for model weights.** Instance-store NVMe is wiped on every stop/start.
Measured 41.7 GiB restored in 4m28s via the gateway endpoint. Instance store is a **cache**,
never a store.

**In-cluster Postgres, not hosted Supabase.** For a lab whose purpose is fault injection, a
managed service is a component you cannot break.

**CPU embeddings, not the idle GPU.** The device plugin allocates whole GPUs; an embedding
server would block multi-node NCCL work.

**Fixed signal set, not a tool-calling loop.** Deterministic enough to evaluate — the same
snapshot produces a comparable answer, which matters when the point is scoring.

**Langfuse SDK v2, not v3.** v3 registers its own OpenTelemetry `TracerProvider` and would
fight the agent's Tempo exporter. Clean split: Tempo for infrastructure tracing, Langfuse
for LLM tracing.

**No service mesh.** mTLS adds nothing when WireGuard already encrypts the WAN link. L7
traffic management is meaningful with dozens of services; this cluster has five.

---

## The agent

FastAPI service with a **read-only cluster-wide ServiceAccount** — no `create`, `update`,
`delete` or `patch` on anything. It physically cannot act on the remediations it proposes.

```
POST /diagnose
  │
  ├─ 1. COLLECT
  │     Prometheus  → 10 PromQL queries + alerts with age_minutes
  │     Loki        → 4 LogQL queries, novelty filtered against a 180 min baseline
  │     Kubernetes  → node conditions, unhealthy pods, warning events
  │
  ├─ 2. TRIM        38,500 chars → 11,000 chars
  │     deduplicate logs, strip scrape metadata, cap lists but keep totals
  │     budget: (max_model_len − max_tokens − prompt) × 2.8 chars/token
  │
  ├─ 3. RETRIEVE
  │     fastembed   → 384-dim embedding of the signal summary
  │     pgvector    → top 3 runbooks (top 2 past incidents — disabled, see finding 3)
  │
  ├─ 4. REASON
  │     vLLM        → structured JSON, temperature 0.2
  │     Langfuse    → prompt text, completion, tokens, prompt_version hash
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

`signals_that_did_not_move` is what separates diagnosis from pattern matching. It forces the
model to state what it **ruled out** — how a human distinguishes a network fault from a CPU
fault from an application fault. It is also the most informative field to score, and it
performed well: correctly eliminating GPU, memory, disk and vLLM in nearly every run, even
when the primary hypothesis was wrong.

### Runbook corpus

28 entries, every one a real incident from building this cluster. Not synthetic.

A corpus of generic Kubernetes advice mostly duplicates what the model already knows from
pretraining. These describe **this** topology and **these** failure modes: a hostPath mount
shadowed by a later mount, NVMe device names that differ between two identical nodes,
inotify exhaustion surfacing in an unrelated component an hour before it caused an outage.

Written symptom-first, because symptom is what retrieval matches against. Measured
retrieval: **0.79–0.85 cosine similarity** for the correct entry, 0.15–0.25 separation from
the next result.

---

## Evaluation method

Every diagnosis is stored. Scoring is a separate human step.

```bash
./run-eval.sh tc-delay-200ms "tc netem 200ms delay injected on wg0"

curl -X PATCH "https://agent.example.com/incidents/{id}?\
ground_truth=<what+was+true>&injected_fault=<what+was+injected>&correct=true"

curl https://agent.example.com/incidents/scoreboard
```

The scoreboard reports correct/wrong counts and **mean confidence split by correctness** —
the measurement that determines whether confidence means anything.

### Built-in ablation

With an empty `runbooks` table the agent takes the identical code path minus retrieval, so
measuring whether RAG helps costs nothing:

```sql
DELETE FROM runbooks;   -- baseline
-- run the catalogue, score it, re-seed, compare scoreboards
```

### Confounds worth knowing about

**Diagnosing within 5 minutes of an agent restart** invalidated three runs. `pip install` on
a 2 vCPU node spikes load average to ~2.5 and fires `NodeSystemSaturation`.

**Diagnosing within 30 minutes of a cluster restart** invalidated one. The
`restarted_recently` flag uses a 30-minute window, so 50 healthy pods appear unhealthy.

**Diagnosing during an unnoticed real fault** invalidated two, and made one "control" run
misleading.

---

## Repository layout

```
docs/
  eval-results.md                   ← findings, ablations, scored incidents
  fault-catalogue-protocol.md       12-case injection protocol
  hybrid-k8s-build-commands.md      cluster + WireGuard
  hybrid-k8s-as-built-record.md     configuration reference
  observability-chaos-commands.md   Prometheus, Loki, Alloy, probes, Chaos Mesh
  gpu-phase-commands.md             GPU nodes, NCCL, single-GPU vLLM
  pipeline-parallelism-setup.md     Ray, 14B across 2 GPUs
  agent-phase-commands.md           pgvector, agent, RAG, eval loop
  gateway-api-https-setup.md        Cilium Gateway, cert-manager, DNS
  otel-tracing-setup.md             Tempo, OpenTelemetry
  langfuse-setup.md                 LLM tracing, prompt versioning

manifests/
  pgvector.yaml
  sre-agent-v2.1.yaml
  vllm-pipeline-parallel.yaml
  tempo-values.yaml

scripts/
  run-eval.sh                       inject → diagnose → record → scoring command

data/
  runbook-seed.json                 20 entries
  runbook-seed-additional.json       8 entries
```

Each `docs/` file follows the same structure: design decisions with rationale, ordered
commands with verification gates, a gotchas table, and a reference section with measured
values. **Every gotcha listed was encountered during the build**, not anticipated.

---

## Reproducing this

Documentation is written to be executed in order, but this is a lab, not a product. Expect
to adapt IPs, hostnames and instance IDs throughout.

| Component | Cost |
|---|---|
| Control plane, t3.large | ~$60/month |
| 2 × g5.xlarge on-demand | **~$2.01/hour** — stop when idle |
| EBS, S3, Elastic IP | ~$16/month |
| On-prem VM | existing hardware |

GPU nodes dominate. **Pipeline parallelism removes the ability to stop one independently** —
both must be running, and a cold start takes ~10 minutes including a 41.7 GiB S3 restore on
each.

**Prerequisites easy to miss:** a G-series vCPU quota increase (often zero on new accounts,
approval can take a day), and an Elastic IP allocated before configuring WireGuard.

---

## Known limitations

**Single control plane.** No etcd quorum, no HA. Acceptable for a lab; documented rather
than hidden.

**The control plane is 2 vCPU and hosts the entire observability stack.** Prometheus,
Grafana, Loki, Tempo, Alertmanager, pgvector and the agent alongside etcd and the apiserver.
It works — ~30% CPU, ~65% memory — but it is architecturally odd and means
`NodeSystemSaturation` fires on transient spikes, which has repeatedly confounded the eval.

**Three public endpoints have no authentication.** The SRE agent, Hubble UI and Chaos Mesh
dashboard are protected only by a security group rule scoped to one IP. The Chaos dashboard
runs with `securityMode: false`.

**The agent diagnoses; it does not remediate.** Deliberate — read-only RBAC is the safeguard
— but it limits what "SRE agent" can claim.

**Accuracy is 6 of 17.** With the caveat that most failures trace to signal-set defects that
are now identified and partially fixed.

**Prompt versions are unrecorded for incidents 1–21.** Tracking was added afterwards.

**No multi-node NCCL over `hostNetwork`.** Attempted and abandoned — the MPI launcher's sshd
collides with the host sshd on port 22. The MTU 1370 versus 9001 comparison is unmeasured.

---

## Operational lessons

The most transferable output. Each was encountered, diagnosed and documented.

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
| `/runbooks/seed` had no idempotency | duplicates silently halved retrieval quality |

**When something simply does not happen, check admission-time constraints and mount state
before reading application logs.**

### Four readiness and ordering deadlocks

Every one had correct components and wrong ordering semantics, and none errored:

- `prepare-instance-store` versus kubelet — pod bound a hostPath before the mount existed
- cert-manager versus DNS — CoreDNS cached NXDOMAIN from before the record existed
- Langfuse web versus Postgres — no init container, races on every install
- **Ray head versus worker versus DNS** — head waits for worker, worker waits for DNS, DNS
  excludes the head because it is not Ready. Fixed with `publishNotReadyAddresses: true`

### Things that work until a restart

Four faults stayed dormant for hours and surfaced together on the first stop/start:

- `systemctl restart` does not enable a service for boot — `enable --now` does
- Stop/start wipes the instance store's **filesystem**, not just its data
- `nofail` in `/etc/fstab` converts a boot failure into a silent one
- NVMe device names are **not stable**: `nvme0n1` was the EBS root on one node and the
  instance store on another, same AMI, same launch. **A script that formats by assumed name
  will eventually format the wrong disk.**

**Validate anything a hand-run script configured with an actual reboot.**

### When a summary contradicts its detail, trust the detail

- `cilium status` reported `Operator: OK` while every agent logged the operator as what it
  was waiting on — it was running, just stale
- `kubectl patch svc` reported `service patched` while the value silently disappeared;
  Cilium's gateway controller owns that Service
- `helm upgrade` changed a database password client-side while the server kept the original,
  because Bitnami charts set credentials only on first init of an empty data dir

### MTU is the diagnosis you will not reach on your own

Symptom: small requests succeed, large ones hang. No errors. TCP connects and stalls. It
presents as an application bug.

Cilium's `MTU` Helm value is the **underlay** MTU; Cilium subtracts encapsulation overhead
itself. Pre-subtracting yields a pod MTU 50 bytes too small — which still *works*, because
TCP clamps MSS to the route MTU. Nothing errors; you lose payload capacity silently.

`ip link` and `ip route` legitimately disagree inside a pod. **`ip route` is the number that
matters.**

### Measurement errors masquerade as configuration errors

Cases where a test could not detect what it claimed to:

- `ip -br link` omits the MTU column, so the check returned nothing useful
- Underlay path MTU tested from inside a pod, which cannot emit packets larger than its own
  interface MTU
- `grep -i otel` on environment variables, which cannot match `OTLP_ENDPOINT`
- `--sort-by=creationTimestamp` picking a stale ReplicaSet's pod and showing pre-fix logs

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

**Next, in value order** — see [`docs/eval-results.md`](docs/eval-results.md) for detail:

| Ablation | Change | Tests |
|---|---|---|
| **E — baselines** | reference ranges in the system prompt | the dominant failure mode; 5 of 11 failures |
| **F — signal completeness** | add `probe_http_duration_seconds` phases | whether it reasons badly or reasons over impoverished signals |
| **G — runbook RAG** | `books = []` | whether retrieval helps at all |
| **H — self-instrumentation** | `subsystem_status` in the output | finding 4 |

E and F are two-line changes addressing seven of eleven failures between them.

**Untested catalogue cases:** early detection before an alert fires (high value — directly
tests finding 2), pod kill, node restart with the runbook present.

**Not planned:** more components. The marginal service adds nothing to the question the
project exists to answer.
