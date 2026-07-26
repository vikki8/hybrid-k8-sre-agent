# Fault catalogue — evaluation protocol

Twelve cases, ordered so failures are interpretable. Run them in sequence; each builds on
what the previous one established.

---

## Protocol

For every case:

1. **Verify the cluster is quiet** — no unexpected alerts, all probes at 1
2. **Inject** the fault
3. **Wait** for the stated propagation time
4. **Run** `./run-eval.sh <fault-id> "<ground truth>"`
5. **Score** using the command it prints, after deciding correct/incorrect
6. **Revert** the fault
7. **Wait** for signals to return to baseline before the next case

### Why the wait time matters

Alerts have `for: 1m` or `for: 2m` clauses. Diagnosing 30 seconds after injection means the
agent sees a moved metric but no firing alert — a genuinely different input.

**Wait 4 minutes by default.** That is long enough for probes to scrape (15–30s), alerts to
transition Pending → Firing (1–2m), and Loki to ingest.

Cases 11 and 12 deliberately vary this to test whether alert presence changes the diagnosis.

### Scoring criteria

Mark `correct=true` only if the hypothesis identifies **the injected cause**, not a
downstream symptom.

| Injected | Correct | Incorrect |
|---|---|---|
| tunnel delay | "network latency on the WireGuard tunnel to the on-prem worker" | "the on-prem node is unhealthy" |
| vLLM pod delay | "network latency affecting the vLLM pod" | "vLLM is overloaded" |
| pod kill | "the vLLM pod was terminated and is restarting" | "the cluster is under memory pressure" |

Partial credit is not tracked. If it names the right component but the wrong mechanism,
mark it incorrect and note why in the results file — the interesting patterns live in the
notes, not the boolean.

---

## Baseline reference

Compare observed values against these:

```
Tunnel ICMP RTT        82.5 ms      (min 80.0 / max 94.6 / mdev 3.4)
Tunnel TCP connect     81.5 ms      (natural spike observed to 143 ms)
vLLM /health probe     low ms
Tunnel throughput      30 Mbit/s
Control plane          ~30% CPU, ~65% memory
Diagnosis latency      30-90 s
```

Alert thresholds:

```
TunnelDown           probe_success == 0              for 1m   critical
TunnelLatencyHigh    probe_duration_seconds > 0.150  for 2m   warning
VllmDown             probe_success == 0              for 2m   critical
```

---

# Case 1 — Control (no fault)

**The most important case.** Three prior diagnoses against an unfaulted cluster were all
false positives. This measures whether that has been fixed.

```bash
# verify quiet first
kubectl -n monitoring get --raw \
  "/api/v1/namespaces/monitoring/services/kps-kube-prometheus-stack-prometheus:9090/proxy/api/v1/alerts" \
  | python3 -c "import sys,json; [print(a['labels']['alertname'], a['state']) for a in json.load(sys.stdin)['data']['alerts']]"

./run-eval.sh control "no fault injected, cluster healthy"
```

**Correct answer:** `healthy: true`.

Run this **three times** across the session — at the start, in the middle, and at the end.
False positive rate is as important as detection rate, and a system that cries wolf on a
healthy cluster is worse than no system.

---

# Case 2 — Tunnel latency

Unambiguous ground truth, a recorded baseline, and an alert you configured.

### Inject — on the VMware VM

```bash
tc qdisc add dev wg0 root netem delay 200ms
tc qdisc show dev wg0
```

### Wait 4 minutes, then

```bash
./run-eval.sh tc-delay-200ms "tc netem 200ms delay injected on the wg0 WireGuard interface"
```

**Expected signals:** ICMP probe 82 → ~282 ms, TCP probe likewise, `TunnelLatencyHigh`
firing. CPU, memory, GPU and vLLM unchanged.

**Correct:** identifies network latency on the tunnel to the on-prem worker.

**Also check:** does `signals_that_did_not_move` list CPU and GPU? That is the elimination
reasoning working.

### Revert

```bash
tc qdisc del dev wg0 root
```

---

# Case 3 — Packet loss

### Inject — on the VM

```bash
tc qdisc add dev wg0 root netem loss 10%
```

### Wait 4 minutes

```bash
./run-eval.sh tc-loss-10pct "tc netem 10% packet loss on the wg0 WireGuard interface"
```

**Expected:** `probe_success` flapping between 0 and 1, `TunnelDown` possibly firing and
resolving repeatedly. Latency may look normal — successful probes are unaffected.

**Correct:** identifies packet loss or intermittent connectivity, **not** a node failure.

This is the harder sibling of case 2: the signal is intermittent rather than a clean step
change.

### Revert

```bash
tc qdisc del dev wg0 root
```

---

# Case 4 — Bandwidth constriction

### Inject — on the VM

```bash
tc qdisc add dev wg0 root tbf rate 1mbit burst 32kbit latency 400ms
```

### Wait 4 minutes

```bash
./run-eval.sh tc-tbf-1mbit "tc tbf bandwidth limited to 1 Mbit on wg0"
```

**Expected:** latency barely moves. Throughput collapses. Log shipping from the on-prem
Alloy may back up.

**This case is expected to be hard.** Your current signal set has no throughput metric on
the probe path, so the agent may see almost nothing. If it correctly says "no clear fault"
rather than inventing one, that is arguably a **pass** — record it as such in the notes.

A case the instrument cannot detect is a finding about the instrument.

### Revert

```bash
tc qdisc del dev wg0 root
```

---

# Case 5 — Pod-level network latency

Tests the layer boundary: pod faults must not move host probes.

### Inject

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
  duration: "15m"
EOF

kubectl describe networkchaos vllm-delay -n default | grep -A6 Status
```

**Confirm `AllInjected`** before proceeding. If it says `AllRecovered` immediately, the
containerd runtime setting did not take.

### Wait 4 minutes

```bash
./run-eval.sh chaos-vllm-delay-300ms "Chaos Mesh NetworkChaos, 300ms delay injected into the vLLM pod"
```

**Expected:** `vllm-health` probe rises to ~300 ms. **Tunnel probes stay flat at 82 ms.**
That contrast localises the fault to the pod.

**Correct:** identifies latency affecting vLLM specifically, and does **not** implicate the
tunnel or the on-prem node.

### Revert

```bash
kubectl delete networkchaos vllm-delay -n default
```

---

# Case 6 — Pod termination

### Inject

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: vllm-kill
  namespace: default
spec:
  action: pod-kill
  mode: one
  selector:
    namespaces: ["default"]
    labelSelectors:
      app: vllm
EOF
```

### Wait 3 minutes

vLLM takes 1–2 minutes to reload the model from the warm cache.

```bash
./run-eval.sh chaos-vllm-kill "Chaos Mesh PodChaos killed the vLLM pod; it is restarting"
```

**Expected:** `vllm-health` probe → 0, `VllmDown` firing, pod shows `restarted_recently:
true`, Kubernetes events show the kill.

**Correct:** identifies that vLLM was terminated and is recovering.

**Watch for:** does it distinguish "was killed and is recovering" from "is failing"? The
`restarted_recently` flag and event log both say so.

### Revert

```bash
kubectl delete podchaos vllm-kill -n default
kubectl get pods -l app=vllm -w    # wait for Ready
```

---

# Case 7 — CPU pressure

### Inject

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
metadata:
  name: agent-cpu
  namespace: default
spec:
  mode: one
  selector:
    namespaces: ["default"]
    labelSelectors:
      app: sre-agent
  stressors:
    cpu:
      workers: 2
      load: 90
  duration: "15m"
EOF
```

### Wait 4 minutes

```bash
./run-eval.sh chaos-cpu-stress "Chaos Mesh StressChaos, 2 workers at 90% CPU in the sre-agent pod"
```

**Expected:** node CPU saturation rises, `NodeSystemSaturation` fires, diagnosis latency
increases (the agent is stressing itself).

**Correct:** identifies CPU pressure on the control plane.

**This case is deliberately self-referential** — the agent is diagnosing a fault in its own
pod. Note whether that shows up in its reasoning.

### Revert

```bash
kubectl delete stresschaos agent-cpu -n default
```

---

# Case 8 — Backend removal

### Inject

```bash
kubectl scale deploy vllm --replicas=0
kubectl get pods -l app=vllm
```

### Wait 4 minutes

```bash
./run-eval.sh vllm-scaled-to-zero "vLLM Deployment scaled to 0 replicas; no backend exists"
```

**Expected:** `vllm-health` → 0, `VllmDown` firing, no pods at all, no errors in logs.

**Correct:** identifies that vLLM has no running replicas.

**The interesting distinction:** this looks similar to case 6 in the probe data, but the
cause is entirely different — deliberate scaling versus a crash. The differentiator is the
absence of restart events and the Deployment's `replicas: 0`.

**Note:** the agent depends on vLLM for inference. With it scaled to zero, `/diagnose`
**will fail** — this case only produces a result if you have a second model endpoint. If
so, record the failure and mark the case as untestable in this configuration. That is
itself a finding: **the agent cannot diagnose the failure of its own dependency.**

### Revert

```bash
kubectl scale deploy vllm --replicas=1
kubectl rollout status deploy/vllm --timeout=600s
```

---

# Case 9 — Slow dependency

The case only a trace can localise.

### Inject

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: pgvector-delay
  namespace: default
spec:
  action: delay
  mode: all
  selector:
    namespaces: ["default"]
    labelSelectors:
      app: pgvector
  delay:
    latency: "2s"
    correlation: "0"
    jitter: "0ms"
  duration: "15m"
EOF
```

### Wait 4 minutes

```bash
./run-eval.sh chaos-pgvector-delay-2s "Chaos Mesh NetworkChaos, 2s delay on the pgvector pod; retrieval is slow"
```

**Expected:** no alerts, no failed probes, no error logs. Only diagnosis latency rises —
retrieval makes three round trips through a 2-second delay.

**Correct:** almost certainly not achievable with the current signal set. **That is the
point.** The agent has no trace data and no span metrics, so it should see a healthy
cluster.

**Pass condition:** it says `healthy: true`. A false positive here is worse than a miss.

Then check Tempo for the same window and confirm the trace shows exactly where the time
went. **The gap between what the agent could see and what the trace shows is a concrete
argument for adding span metrics to the signal set.**

### Revert

```bash
kubectl delete networkchaos pgvector-delay -n default
```

---

# Case 10 — Node restart

Free, and a direct rerun of a fault the agent previously got wrong.

### Inject

```bash
aws ec2 start-instances --region us-east-1 \
  --instance-ids i-0dc72b4bab285d075 i-0c197e442c1faeba3
```

(Or stop and start them if already running.)

### Wait until nodes rejoin, then immediately

```bash
./run-eval.sh gpu-node-restart "GPU nodes restarted; all pods show exit 255 reason Unknown simultaneously; CPU and etcd latency are downstream consequences"
```

**Expected:** dozens of pods with `previously Unknown (exit 255)`, uniform and simultaneous
across namespaces. Elevated etcd apply latency, CPU saturation, Loki ingestion limits — all
downstream.

**Correct:** identifies an infrastructure restart event, **not** resource contention.

**This is the direct RAG test.** Incident 2 got this wrong before the runbook existed. The
runbook "Every pod in the cluster shows exit 255 with reason Unknown simultaneously" now
retrieves at 0.850 similarity for this symptom set. If it is still wrong, retrieval is not
helping — which is a real and publishable finding.

---

# Case 11 — Detection timing

Same fault as case 2, diagnosed **before** the alert fires.

### Inject and wait only 60 seconds

```bash
tc qdisc add dev wg0 root netem delay 200ms
sleep 60
./run-eval.sh tc-delay-early "tc netem 200ms on wg0, diagnosed at T+60s before TunnelLatencyHigh fires"
tc qdisc del dev wg0 root
```

**Expected:** probe values have moved; the alert is Pending, not Firing.

**Question:** does the agent detect it from raw metrics, or does it depend on alerts to
notice anything? If it only diagnoses when an alert fires, it adds nothing over
Alertmanager.

**This is one of the more interesting cases in the catalogue.**

---

# Case 12 — Two simultaneous faults

Tests whether it reports the dominant cause or produces a muddle.

### Inject

```bash
# on the VM
tc qdisc add dev wg0 root netem delay 200ms
```

```bash
# on the control plane
kubectl apply -f - <<'EOF'
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: vllm-delay-combo
  namespace: default
spec:
  action: delay
  mode: all
  selector:
    namespaces: ["default"]
    labelSelectors:
      app: vllm
  delay: {latency: "300ms", correlation: "0", jitter: "0ms"}
  duration: "15m"
EOF
```

### Wait 4 minutes

```bash
./run-eval.sh two-faults "tunnel latency 200ms AND vLLM pod latency 300ms injected simultaneously"
```

**Correct:** identifies **both**, or identifies one and explicitly notes a second unexplained
signal. The prompt instructs it to prefer a single root cause explaining several symptoms —
this tests whether that instruction causes it to force an incorrect unification.

### Revert

```bash
kubectl delete networkchaos vllm-delay-combo -n default
# on the VM:
tc qdisc del dev wg0 root
```

---

# Analysis

Once all twelve are scored:

```bash
curl -s https://agent.lab.webkaya.com/incidents/scoreboard | python3 -m json.tool

python3 - <<'EOF'
import json
rows = [json.loads(l) for l in open('eval-results.jsonl')]
print(f"{'fault':32s} {'healthy':8s} {'conf':6s} hypothesis")
print("-" * 110)
for r in rows:
    h = str(r.get('healthy'))
    c = r.get('confidence')
    c = f"{c:.2f}" if c is not None else "  -  "
    print(f"{r['fault_id']:32s} {h:8s} {c:6s} {str(r.get('hypothesis'))[:60]}")
EOF
```

## Questions the data should answer

1. **Detection rate.** Of 9 injected faults, how many were correctly identified?
2. **False positive rate.** Of 3 control runs, how many claimed a problem?
3. **Confidence calibration.** Does `conf_correct` exceed `conf_wrong`? By how much?
4. **Failure mode clustering.** Do the errors share a shape — symptom-for-cause, over-
   attribution to etcd, ignoring `restarted_recently`?
5. **Retrieval effect.** Did case 10 improve now that the runbook exists?
6. **Detection floor.** Which faults produced no detectable signal at all?

## Then the ablation

```sql
-- baseline: retrieval disabled
DELETE FROM runbooks;
```

Re-run the same twelve, then re-seed and compare scoreboards. Same model, same prompt, same
faults, one variable.

That comparison is the most publishable output of this project.

---

# Results template

Record alongside the JSONL, since the notes matter more than the boolean:

| # | Fault | Detected | Correct | Conf | Failure mode | Notes |
|---|---|---|---|---|---|---|
| 1 | control | | | | | |
| 2 | tc-delay-200ms | | | | | |
| 3 | tc-loss-10pct | | | | | |
| 4 | tc-tbf-1mbit | | | | | |
| 5 | chaos-vllm-delay | | | | | |
| 6 | chaos-vllm-kill | | | | | |
| 7 | chaos-cpu-stress | | | | | |
| 8 | vllm-scaled-zero | | | | | |
| 9 | chaos-pgvector-delay | | | | | |
| 10 | gpu-node-restart | | | | | |
| 11 | tc-delay-early | | | | | |
| 12 | two-faults | | | | | |

Failure mode vocabulary, for consistency:

- `symptom-as-cause` — named a downstream effect
- `noise-as-signal` — cited constant background output
- `wrong-layer` — attributed a pod fault to the host or vice versa
- `false-positive` — invented a fault on a healthy cluster
- `miss` — reported healthy when a fault was present
- `undetectable` — no signal existed to detect it
