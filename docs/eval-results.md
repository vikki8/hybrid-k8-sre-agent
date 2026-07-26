# Evaluation results

Twenty-one scored diagnoses, four controlled ablations, seven findings.

Run 25–26 July 2026 against the hybrid cluster described in the build documentation.
Protocol in `fault-catalogue-protocol.md`.

---

# Summary

```
Scored incidents        17   (4 discarded as confounded)
Correct                  6
Wrong                   11
Mean confidence          0.7 - 0.8 regardless of correctness
Models tested            Qwen2.5-7B, Qwen2.5-14B (pipeline parallel)
Controlled ablations     4
```

**Headline:** raw accuracy is poor, and the reasons are almost entirely **signal-set
defects rather than model limitations**. Three of the four ablations changed accuracy by
altering what the agent could see; the one that changed the model changed nothing.

---

# Incident log

| # | Model | Injected | Diagnosis | Score | Failure mode |
|---|---|---|---|---|---|
| 1 | 7B | none | etcd connectivity issues | ✗ | false-positive, noise-as-signal |
| 2 | 7B | node restart (unplanned) | high load from restarting pods | ✗ | symptom-as-cause |
| 3 | 7B | none | etcd connectivity issues | ✗ | false-positive, noise-as-signal |
| 4 | 7B | VM powered off | on-prem worker unreachable | — | discarded, unintended fault |
| 5 | 7B | recovery churn | control plane high load | — | discarded, not a control |
| 6 | 7B | none | **cluster healthy** | ✓ | — |
| 7 | 7B | tc delay 200 ms | etcd connectivity issues | ✗ | noise-as-signal |
| 9 | 7B | tc loss 10% | etcd connectivity issues | ✗ | noise-as-signal, verbatim reuse |
| 10 | 7B | tc delay 200 ms | etcd connectivity issues | ✗ | ablation A step 2 |
| 11 | 7B | tc delay 200 ms | control plane CPU saturated | ✗ | confounded by own restart |
| 12 | 7B | tc delay 200 ms | **on-prem worker high latency tunnel** | ✓ | — |
| 13 | 7B | tc loss 10% | high latency tunnel | ✓ | right layer, mechanism wrong |
| 14 | 7B | NetworkChaos 300 ms on vLLM | **cluster healthy**, confidence 1.0 | ✗ | miss |
| 15 | 7B | same + VllmLatencyHigh alert | **vLLM high latency** | ✓ | spurious CPU attribution |
| 16 | 7B | none | control plane CPU | — | discarded, 40 s after rollout |
| 17 | 7B | none (real DNS fault) | vLLM latency + CPU | ✗ | detected, cause wrong |
| — | 7B | NetworkChaos 2 s on pgvector | **cluster healthy**, confidence 1.0 | ✗ | not stored — see finding 4 |
| 18 | 14B | none | on-prem worker high latency tunnel | ✗ | false-positive, verbatim reuse |
| 19 | 14B | tc delay 200 ms | on-prem worker high latency tunnel | ✓ | identical text to #18 |
| 20 | 14B | none | control plane CPU saturated | ✗ | false-positive, no baseline |
| 21 | 14B | tc delay 200 ms | **increased tunnel latency** | ✓ | cleanest diagnosis of the eval |

Incident 8 does not exist — the diagnosis failed before storage.

## Confidence is not calibrated

```
Mean confidence when wrong    0.75 - 0.80
Mean confidence when correct  0.70 - 0.80
```

**They overlap completely.** In two cases the model returned **confidence 1.0 while
missing an active fault** (14, and the unstored pgvector run). The calibration prompt rule
— "reserve above 0.8 for cases where a single piece of evidence directly names the failing
component" — narrowed the range but did not make it discriminating.

**Practical consequence:** self-reported confidence cannot be used to route diagnoses to a
human. It is currently decoration.

---

# Ablation A — log novelty baseline

**Question:** why does every diagnosis blame etcd?

Four runs of the **identical fault** (tc netem 200 ms on `wg0`), one variable changed each
time:

| Run | Configuration | Result |
|---|---|---|
| 7 | baseline | etcd |
| 10 | wrong-incident feedback removed | etcd — **hypothesis disproved** |
| 11 | + novelty absolute baseline floor | **etcd gone**, confounded by self-inflicted CPU |
| 12 | + CPU settled | **correct** |

## The mechanism

The novelty filter compared **rates**, not counts:

```
current window   30 occurrences / 15 min   = 2.00 /min
baseline window  79 occurrences / 180 min  = 0.44 /min
ratio                                        4.5×  → flagged "elevated"
```

A line occurring 79 times in the baseline window is definitionally not novel. Its baseline
*rate* was only low because **the cluster was stopped for part of those 180 minutes**.
Downtime deflates the denominator, permanent background noise gets promoted to "elevated",
and the model anchors on it because log lines are vivid and specific.

The offending line was etcd's `rejected connection on client endpoint` — a health probe
opening a TCP connection and closing it without a handshake, every 30 seconds, since the
cluster was built.

## Fix

An absolute floor alongside the rate test:

```python
if base_count >= 15:
    suppressed += cur_counts[fp]
    continue
```

**Transferable result:** rate-based log anomaly detection fails on clusters that are not up
continuously. Any baseline window containing downtime under-reports the true rate of
recurring lines. An absolute occurrence floor is required.

## Its remaining limitation

After a restart the baseline window is empty, so every line is `new` and nothing is
suppressed — the filter degrades exactly when it is most needed. The collector reports
`baseline_lines` and the prompt weights log evidence low when it is small.

---

# Ablation B — alert coverage

**Question:** why did a 120× probe degradation read as healthy?

| Run | Configuration | Probe value | Result |
|---|---|---|---|
| 14 | no matching alert | 606 ms (baseline 5 ms) | **healthy, confidence 1.0** |
| 15 | `VllmLatencyHigh` defined | 606 ms | **correct diagnosis, 0.8** |

Identical fault, identical telemetry in the prompt. The only change was that an alert
existed.

## The mechanism

Two compounding causes.

**Probes are binary to the model.** `probe_success = 1`, so it wrote "probes to the on-prem
worker and vLLM service are successful." It never compared `probe_duration_seconds` against
anything, because **it has no baseline to compare against**. The 82 ms tunnel figure is
hardcoded in the system prompt; the 5 ms vLLM figure is not.

**The evidence hierarchy backfired.** The rule added in ablation A — "firing alerts
strongest, log lines weakest" — fixed the etcd anchoring and simultaneously taught the
model that *no firing alert means nothing is wrong*.

## Consequence

> **The agent's detection is bounded by alert coverage, not by the data it receives.** It
> adds reasoning on top of alerts; it does not detect beyond them.

That is a real and measured limit on the "AI SRE" claim. Unalerted degradation is invisible
regardless of how clearly it appears in the signal snapshot.

---

# Ablation C — retrieval over own diagnoses

**Question:** why are hypotheses byte-identical across different faults?

| Configuration | Control (healthy) | 200 ms fault |
|---|---|---|
| incident feedback on | "on-prem worker has a high latency tunnel causing issues with the vLLM service and potentially other services relying on it" | **identical string** |
| incident feedback off | "control plane node is CPU saturated, causing issues with service discovery and readiness probes" | "Increased tunnel latency causing issues with the on-prem worker node communication" |

Incidents 18/19 versus 20/21.

## The mechanism

`search_incidents()` retrieves prior diagnoses by embedding similarity and injects them into
the prompt. The model reuses their hypothesis **text** regardless of fit. In incident 18 —
a healthy cluster — it cited `probe_latency_ms value=80.577163` as evidence of "high
latency". **80 ms is the baseline.** It reached for a remembered conclusion and then found a
number to attach to it.

**Filtering to only *correct* prior diagnoses does not fix this.** That filter was applied
between incidents 9 and 10 and made no difference in ablation A; here it made the copied
text *more* plausible and therefore harder to spot.

## Why it took an eval harness to find

The failure is invisible in any single run. Incident 19 was scored **correct** — the
hypothesis was true. It only becomes visible when comparing a faulted run against a control
and noticing the strings match.

> **Retrieving an agent's own prior diagnoses causes hypothesis reuse independent of fit,
> and the standard output format hides it.**

## Side effect of disabling it

Incident 21, with feedback off, is the **cleanest diagnosis of the entire evaluation**: two
pieces of evidence, both correct, one affected component, no spurious attributions. Compare
incident 19, which named `vllm` alongside the tunnel for no reason.

---

# Ablation D — model size

| Model | Fault | Result |
|---|---|---|
| 7B | tc delay 200 ms | correct (incident 12, on the 4th configuration) |
| 14B | tc delay 200 ms | correct (19, 21) |
| 7B | control | correct (6) |
| 14B | control | **false positive** (18, 20) |

Pipeline parallelism across two A10Gs, 27.6 GiB of weights, 13.79 GiB per GPU.

**No accuracy improvement.** The 14B produced false positives on a quiet cluster in both
configurations tested, and inherited the same failure modes: verbatim reuse when feedback
was on, and no-baseline misreading of CPU 0.99 when it was off.

> **Doubling model size did not improve diagnostic accuracy on this task. Signal-set fixes
> did.** Ablations A, B and C each changed the outcome; D did not.

That is the most useful comparative result here, and it is the opposite of the usual
instinct.

## Benchmarking caveat

```
14B, short loadgen prompt   TTFT p95 0.24 s
7B,  /diagnose (~3k tokens) TTFT p95 2.35 s
```

**These are not comparable.** Different prompt shapes. Do not put them side by side.

---

# Finding 4 — the agent cannot detect its own impairment

Injecting 2 s of latency into pgvector pushed connections past the 10 s timeout. Both
retrieval and incident storage failed. The response:

```
incident_id : None          ← storage failed
retrieved runbooks:         ← empty, retrieval failed
healthy     : True
confidence  : 1.0
```

`build_context` and `store_incident` are wrapped in bare `except: pass`, so both silently
no-oped. The agent ran with no RAG context, failed to record its own diagnosis, and reported
the cluster perfectly healthy at maximum confidence.

> **Its own dependency was degraded to unavailability, two of its subsystems silently
> failed, and it reported perfect health.**

**Fix:** a `subsystem_status` field in the output. Self-instrumentation is not optional for
a component that reports on system health.

This case was designed to be undetectable — no alert, no failed probe, no error log. It was
undetectable for a more interesting reason than intended.

---

# Finding 5 — no baselines

The dominant unresolved failure mode. Present in incidents 11, 14, 17, 18 and 20.

The agent receives metric *values* with no reference for normal:

| Value seen | Model's reading | Reality |
|---|---|---|
| `node_cpu_saturation 0.99` | "high CPU utilization" | ~normal for 2 vCPU hosting the observability stack |
| `probe_latency_ms 80.6` | "high latency tunnel" | the documented baseline |
| `probe_duration_seconds 0.606` | "probes successful" | 120× degradation |

It also **misquoted a figure**: cited CPU saturation as 0.54 when the value was 0.68
(incident 6). Numeric evidence in its output is not reliably verbatim.

**Untested fix** — reference ranges in the system prompt:

```
Normal ranges for this cluster:
  node_cpu_saturation   control plane 0.5-1.0 (2 vCPU, hosts observability)
                        GPU and on-prem nodes 0.02-0.10
  probe_duration_seconds  tunnel 0.080, vllm-health 0.005
  DNS resolve phase       under 0.005
```

This is the highest-value remaining experiment. It addresses five of eleven failures.

---

# Finding 6 — signal completeness beats reasoning quality

Incident 17 detected a real 50× degradation of `vllm-health` and attributed it to control
plane CPU. The actual cause:

```
probe_http_duration_seconds{phase="resolve"}  247.2 ms
probe_http_duration_seconds{phase="connect"}    0.8 ms
probe_http_duration_seconds{phase="processing"} 1.6 ms
```

Both CoreDNS replicas had been rescheduled onto the on-prem worker. Every DNS lookup from
the blackbox exporter crossed the tunnel — 247 ms ≈ 3 × 82 ms.

**The phase breakdown was in Prometheus and not in the agent's signal set.** It collects
only `probe_duration_seconds`, the total. A human diagnosed it in three minutes using one
metric the agent was not given.

**Untested fix**, two lines:

```python
"probe_phase_ms": "probe_http_duration_seconds * 1000",
```

Same fault, one more metric. That experiment directly tests whether the agent reasons badly
or reasons over an impoverished signal set.

---

# Finding 7 — incidental: DNS placement in a hybrid cluster

Not an eval result, but the eval surfaced it.

Nothing prevented cluster-critical addons from scheduling onto a node 82 ms away. A CoreDNS
restart placed **both replicas** on the on-prem worker, degrading an unrelated service 50×
with no error logs and no change to that service.

```bash
kubectl -n kube-system patch deploy coredns --type=merge -p '{
  "spec": {"template": {"spec": {
    "affinity": {"nodeAffinity": {"requiredDuringSchedulingIgnoredDuringExecution": {
      "nodeSelectorTerms": [{"matchExpressions": [
        {"key": "kubernetes.io/hostname", "operator": "NotIn", "values": ["vmw-worker-1"]}
      ]}]}}},
    "tolerations": [
      {"key": "CriticalAddonsOnly", "operator": "Exists"},
      {"key": "node-role.kubernetes.io/control-plane", "effect": "NoSchedule"},
      {"key": "nvidia.com/gpu", "operator": "Exists", "effect": "NoSchedule"}
    ]}}}}'
```

Resolve phase dropped from 247 ms to 3.1 ms.

**Any hybrid cluster with a high-latency member needs anti-affinity on cluster-critical
addons from the start.** CoreDNS, and arguably Prometheus and the agent.

---

# Methodological notes

## Confounds encountered

**Diagnosing within 5 minutes of an agent restart** invalidated incidents 11, 16 and the
first control-14b attempt. `pip install` on a 2 vCPU node spikes CPU to ~2.5 load average
and fires `NodeSystemSaturation`. Rule: wait 5 minutes after any rollout.

**Diagnosing within 30 minutes of a cluster restart** invalidated incident 5. The
`restarted_recently` flag uses a 30-minute window, so 50 healthy pods appear unhealthy.

**Diagnosing during an unnoticed real fault** invalidated incident 4 (VM off) and made 17 a
misleading "control".

## Overfitting avoided, then not

Three prompt fixes were made early, each from a single observed failure — calibration,
alert age, evidence hierarchy. That is tuning on n=1, and the protocol was amended to say
so. Ablations A–D were then run properly with one variable per step.

**The prompt changed five times during the evaluation and nothing recorded which version
produced which incident.** This was the concrete argument for adding prompt-version
tracking, now a `sha256` hash on every Langfuse trace. Earlier incidents cannot be
retrospectively attributed.

## What the harness made possible

Ablation C is the clearest case. Verbatim hypothesis reuse is invisible when reading any
single diagnosis — incident 19's hypothesis was *true*. It required storing every diagnosis
and comparing a faulted run against a control.

---

# Remaining work

## Untested ablations, in value order

| Ablation | Change | Tests |
|---|---|---|
| **E — baselines** | reference ranges in the prompt | finding 5, the dominant failure mode |
| **F — signal completeness** | add `probe_http_duration_seconds` phases | finding 6, reasoning vs signals |
| **G — runbook RAG** | `books = []` | whether retrieval helps at all |
| **H — self-instrumentation** | `subsystem_status` in the output | finding 4 |

E and F are two-line changes addressing seven of eleven failures between them.

## Untested catalogue cases

| Case | Value | Why |
|---|---|---|
| 11 early detection | high | diagnose at T+60 s before the alert fires — directly tests ablation B's conclusion |
| 6 pod kill | medium | different signal shape: probe to 0 plus Kubernetes events |
| 10 node restart | medium | direct RAG test; a runbook now exists for the fault incident 2 got wrong |
| 4 bandwidth | low | expected undetectable, no throughput metric on the probe path |
| 7 CPU stress | low | accidental data already exists from incident 11 |
| 8 scale vLLM to zero | untestable | removes the agent's own inference backend |
| 12 two faults | low | not needed for a first result |

## Data hygiene

- `prompt_version` and `model_name` columns exist but are unpopulated
- `score_incident` accepts nonexistent IDs silently (zero-row UPDATE)
- `eval-results.jsonl` is missing the first several runs due to a recording bug
- Incidents 1–17 are attributable to the 7B; 18–21 to the 14B; prompt versions unknown for
  all of them

---

# Reference

```
Cluster            4 nodes, AWS us-east-1 + London over WireGuard
Models             Qwen2.5-7B-Instruct (single A10G)
                   Qwen2.5-14B-Instruct (pipeline parallel, 2 × A10G)
Signal set         10 PromQL, alerts with age, 4 LogQL (novelty filtered),
                   Kubernetes nodes/pods/events
Retrieval          pgvector, 28 runbooks from this cluster's own history,
                   384-dim bge-small-en-v1.5 on CPU
Output             structured JSON with signals_that_did_not_move
Diagnosis latency  30-90 s
Fault injection    tc netem on wg0 (host), Chaos Mesh (pod)
Observability      Prometheus, Loki + Alloy, Tempo, blackbox probes, Langfuse
```

**Verified baselines**

```
Tunnel ICMP RTT        82.5 ms   (min 80.0 / max 94.6 / mdev 3.4)
Tunnel TCP connect     81.5 ms
vLLM /health probe      5.0 ms
DNS resolve phase       under 3 ms (247 ms when CoreDNS was remote)
Control plane CPU sat   0.6 - 0.7 idle, 2.5 during a rollout
NCCL 2-node busbw       0.44 - 0.58 GB/s, ±25% run-to-run
```

The **±25% NCCL variance sets a detection floor**: any injected fault producing less than
that change is indistinguishable from noise on shared-tenancy hardware.
