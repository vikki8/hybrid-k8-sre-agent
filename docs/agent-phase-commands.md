# SRE agent phase — complete command sequence

pgvector, a FastAPI diagnosis agent, RAG over the cluster's own incident history, and the
eval loop that scores it.

**Conventions:** `[CP]` = control plane as root, **STOP** = verify before continuing.

Prerequisites: hybrid cluster, monitoring stack, GPU phase with vLLM serving. See
`hybrid-k8s-build-commands.md`, `observability-chaos-commands.md`, `gpu-phase-commands.md`.

---

# Part 0 — Design decisions

Four choices worth understanding before the commands, because each rules out an obvious
alternative.

## 0.1 Fixed signal set, not a tool-calling loop

v1 collects a predetermined set of signals, then asks for one diagnosis. It does **not**
give the model tools and let it iterate.

Tool-calling needs `--enable-auto-tool-choice` and a model-matched parser on vLLM, plus
loop-limiting and failure handling. Meanwhile "collect what a human would check, then
reason" is what SRE triage actually looks like and is deterministic enough to evaluate —
the same snapshot produces a comparable answer every time, which matters when the whole
point is scoring.

Add tool-calling only if the fault catalogue shows single-snapshot diagnosis hitting a
ceiling. Guessing beforehand wastes effort.

## 0.2 In-cluster Postgres, not hosted Supabase

Supabase would work. But for a lab whose purpose is fault injection, a managed external
service is a component you **cannot break**. In-cluster pgvector adds a real failure
domain: connection exhaustion, disk pressure, an unbound PVC, an OOMKill mid-query.

Switching to Supabase later is one connection string. Use the Supavisor transaction pooler
on port 6543 if you do — pods restart often and direct connections exhaust quickly.

## 0.3 CPU embeddings inside the agent, not on the idle GPU

Tempting to use the second A10G, but the device plugin allocates **whole GPUs** — an
embedding server there would block every 2-node NCCL test.

`fastembed` with `BAAI/bge-small-en-v1.5` is ~130MB of ONNX, runs on CPU, and handles a few
hundred runbooks in milliseconds. No extra service, no network hop, no GPU contention.
384 dimensions, which the schema must match.

## 0.4 ConfigMap-mounted code, not a container image

No registry, no build pipeline. Edit the ConfigMap, `rollout restart`, retest in under a
minute. ECR would need a pull secret that expires every 12 hours on a non-EKS cluster.

The cost is ~60s of `pip install` per pod start. Worth it while iterating; build an image
once the code stabilises.

---

# Part 1 — pgvector

## 1.1 Deploy

Apply `pgvector.yaml`. **Change the password in the Secret first.**

```bash
kubectl apply -f pgvector.yaml
kubectl rollout status deploy/pgvector --timeout=180s
```

## 1.2 Verify

```bash
kubectl exec -it deploy/pgvector -- psql -U sre -d srelab -c "\dt"
kubectl exec -it deploy/pgvector -- psql -U sre -d srelab -c "SELECT extname FROM pg_extension;"
kubectl exec -it deploy/pgvector -- psql -U sre -d srelab -c "\d runbooks"
```

Want two tables (`runbooks`, `incidents`) and `vector` in the extension list.

**Init scripts only run on an empty data directory.** To re-run them, delete the PVC.

## 1.3 Schema shape

```
runbooks    title, component, symptom, root_cause, remediation, embedding vector(384)
incidents   signal_summary jsonb, agent_hypothesis, agent_confidence, agent_evidence,
            ground_truth, injected_fault, scored_correct, embedding vector(384)
```

`runbooks` is curated knowledge. `incidents` is every diagnosis the agent produced, plus
ground truth once you score it. Both get HNSW cosine indexes.

The `incidents` table is what turns the fault catalogue into an eval set. Without it you
have a chatbot; with it you have a measurable system.

---

# Part 2 — Agent

## 2.1 RBAC

The agent gets a cluster-wide **read-only** ServiceAccount: `get`, `list`, `watch` on
pods, pods/log, nodes, events, services, deployments, daemonsets, jobs, metrics, plus the
Chaos Mesh and MPIJob CRDs. No `create`, `update`, `delete` or `patch` anywhere.

That is the real safeguard. `requires_human_approval` in the output schema is a formality
on top of an agent that physically cannot act.

## 2.2 Deploy

Apply `sre-agent-v2.1.yaml`. It declares the ConfigMap and Deployment; the ServiceAccount,
ClusterRole, Service and cache PVC come from the same file on a fresh install.

```bash
grep -Pn '\t' sre-agent-v2.1.yaml && echo "TABS FOUND" || echo "clean"
kubectl apply -f sre-agent-v2.1.yaml
kubectl rollout status deploy/sre-agent --timeout=400s
kubectl logs deploy/sre-agent | head -5
```

Want `syntax OK` in the logs — the container parses all four modules with `ast.parse`
before starting uvicorn, so a bad paste fails loudly instead of producing a running
container that misbehaves.

**Transfer the YAML with a quoted heredoc, never by pasting into `vi`.** Autoindent
converts leading spaces to tabs inside the ConfigMap, and Python raises `TabError`:

```bash
cat > sre-agent-v2.1.yaml <<'ENDOFFILE'
<paste>
ENDOFFILE
```

First start takes 2–3 minutes: `fastembed` pulls `onnxruntime`. The 2Gi PVC caches the
ONNX model so later restarts skip the 130MB download.

## 2.3 Access

```bash
pkill -f "port-forward svc/sre-agent" 2>/dev/null
kubectl port-forward svc/sre-agent 8080:8080 &
sleep 4
curl -s http://localhost:8080/healthz
curl -s http://localhost:8080/readyz | python3 -m json.tool
```

Want `{"db": {"ok": true, "runbooks": 0, "incidents": 0}}`.

For one-off checks, the apiserver proxy avoids background processes and port collisions
entirely:

```bash
kubectl get --raw "/api/v1/namespaces/default/services/sre-agent:8080/proxy/signals"
```

Keep the port-forward for `/diagnose`, which runs long enough that a stable connection
helps. Once Gateway API is set up, use `https://agent.lab.webkaya.com` instead.

## 2.4 Endpoints

| Endpoint | Purpose |
|---|---|
| `GET /healthz` | liveness |
| `GET /readyz` | DB connectivity and row counts |
| `GET /signals` | raw snapshot, **no LLM** — debug collectors here |
| `GET /signals/size` | prompt budget check before spending 90s |
| `GET /logs/novel` | novelty filter in isolation |
| `POST /runbooks/seed` | bulk insert from JSON |
| `GET /runbooks/search?q=` | test retrieval **without** the LLM |
| `POST /diagnose` | the full path |
| `GET /incidents` | recent diagnoses |
| `PATCH /incidents/{id}` | attach ground truth and score |
| `GET /incidents/scoreboard` | correct/wrong plus confidence by correctness |

**Debug in that order.** Collectors before retrieval, retrieval before the LLM. Diagnosing
all three at once wastes time.

## 2.5 Verify collectors before anything else

```bash
curl -s http://localhost:8080/signals | python3 -c "
import sys,json
m=json.load(sys.stdin)['metrics']
for k,v in m.items():
    print(f'{len(v) if isinstance(v,list) else \"ERR\":>4}  {k}')
"
```

**STOP.** Any `collector_error`, or any metric returning `0` series, must be fixed first. A
diagnosis built on missing signals is worse than no diagnosis — and the agent will
correctly tell you the signal was absent, which looks like a model failure but is a
collector bug.

Expected counts on this cluster: 4 nodes for node metrics, 3 probes, 2 GPU series, 1 vLLM.

---

# Part 3 — Context window management

This is where the first two `/diagnose` attempts failed, and it is not obvious.

## 3.1 The budget

```
8192  max_model_len (vLLM --max-model-len)
- 900  max_tokens for the response
- 900  system prompt + retrieved context
= 6392 tokens for the signal snapshot
```

**JSON is roughly 2.8 characters per token, not 4.** Measured: 25,500 characters became
7,293 tokens. An estimate of 4 chars/token overshoots by 40% and produces a 400.

## 3.2 What gets trimmed

Raw snapshots reached 38,500 characters. Trimming brings them to ~11,000 — a 70%
reduction with no diagnostic loss:

- **Log deduplication by fingerprint.** Forty copies of one line add nothing.
- **Alert labels filtered at collection.** Half of a raw alert is Prometheus scrape
  metadata (`endpoint`, `job`, `service`, `uid`) — useless to a diagnosis, expensive in
  tokens.
- **Metric labels reduced to six keys.**
- **Caps with totals preserved.** `unhealthy_pods` capped at 10 but
  `unhealthy_pods_total` retained, so the model knows 40 pods are affected without
  reading all 40. During a node restart that distinction is the whole diagnosis.

## 3.3 Check before spending

```bash
curl -s http://localhost:8080/signals/size | python3 -m json.tool
```

Want `"fits": true`. A `/diagnose` that will fail takes 90 seconds to tell you; this takes
two.

## 3.4 Surface the server's error

```python
if r.status_code >= 400:
    raise RuntimeError(f"vLLM {r.status_code}: {r.text[:600]}")
```

`httpx`'s `raise_for_status()` discards the response body. vLLM's 400 body names the exact
limit and the actual token count — the difference between a five-minute fix and an hour of
guessing.

---

# Part 4 — RAG

## 4.1 Seed the corpus

```bash
python3 -c "import json;print(len(json.load(open('runbook-seed.json'))),'entries')"

curl -s -X POST http://localhost:8080/runbooks/seed \
  -H 'Content-Type: application/json' \
  --data-binary @runbook-seed.json | python3 -m json.tool
```

The first call loads the embedding model, so allow 30–60s.

**The file must exist on the control plane.** `curl: option --data-binary: error
encountered when reading a file` means it does not, and the searches that follow will
silently return `[]`.

## 4.2 Why the corpus is the cluster's own history

Every entry is a real incident from building this lab, not synthetic examples. That
matters: a corpus of generic Kubernetes advice mostly duplicates what the model already
knows from pretraining. These describe **this** topology and **these** failure modes — the
shadowed hostPath mount, the NVMe enumeration difference between two identical nodes, the
inotify exhaustion that took down Chaos Mesh an hour after first appearing in Loki.

Entries are written **symptom-first**, because symptom is what retrieval matches against.
The embedded text is `title + symptom`, not the whole record.

## 4.3 Test retrieval without the LLM

**Do this before wiring retrieval into diagnosis.** Retrieval always returns something;
similarity is not relevance. Bad retrieval actively misleads.

```bash
for q in "node NotReady kubelet cannot reach containerd socket" \
         "pod stuck Pending after deployment update no errors" \
         "too many open files fsnotify watcher"; do
  echo "--- $q"
  curl -s -G http://localhost:8080/runbooks/search --data-urlencode "q=$q" \
    | python3 -c "import sys,json; [print(f\"  {r['similarity']:.3f}  {r['title']}\") for r in json.load(sys.stdin)]"
done
```

Measured results on the seed corpus:

| Query | Top hit | Second | Gap |
|---|---|---|---|
| kubelet/containerd | 0.793 | 0.725 | narrow |
| pod Pending | 0.830 | 0.660 | 0.17 |
| too many open files | 0.841 | 0.595 | 0.25 |

Top hit correct on all three. The narrow first gap is **good** — both hits describe real
causes of the same observable symptom, and surfacing both is what an agent should reason
over rather than pattern-match to one.

Below ~0.6 is noise. The prompt states explicitly that retrieved runbooks may be
irrelevant.

## 4.4 The built-in ablation

With an empty `runbooks` table the agent takes the identical code path minus retrieval. So
measuring whether RAG helps costs nothing extra:

```sql
DELETE FROM runbooks;        -- baseline: no retrieval
-- run the fault catalogue, score it
-- re-seed, run the same catalogue, compare scoreboards
```

Same model, same prompt, same faults, one variable.

---

# Part 5 — Log novelty filtering

## 5.1 The problem it solves

The first working diagnosis was wrong, and the root cause was the log collector.

It queried the last 15 minutes for lines matching `error|failed|refused|timeout` and
returned whatever matched. On any real cluster that is dominated by lines which are
**always** present. etcd logs `rejected connection on client endpoint` every 30 seconds
forever — a health probe opening a TCP connection and closing it without a handshake.

The agent read that permanent noise as an incident signal, combined it with a genuinely
firing `NodeSystemSaturation` alert, and produced a coherent, confidently-stated,
**wrong** diagnosis: "etcd is failing." etcd was healthy. CPU pressure was causing
latency, not the reverse.

## 5.2 How it works

Query the current window **and** a preceding baseline window. Fingerprint both by
collapsing variable parts — UUIDs, IPs, timestamps, hex strings, durations, bare numbers.
Surface a line only if it is absent from the baseline (`new`) or its rate rose by 3× or
more (`elevated`). Report a `suppressed_recurring` count so the model knows filtering
happened.

```bash
curl -s http://localhost:8080/logs/novel | python3 -m json.tool
```

Want `baseline_available: true`, a non-trivial `suppressed_recurring`, and the etcd lines
**absent**.

## 5.3 Its limitation, which is inherent

After a cluster restart the baseline window contains nothing, so every line is `new` and
nothing is suppressed. The filter degrades exactly when you most want it.

That is unavoidable, so the collector reports `baseline_lines` and the prompt says: if it
is small or zero, the cluster or its logging recently restarted, and log evidence should be
weighted low.

## 5.4 Alert age

Alerts carry `age_minutes`. The prompt states that a chronic low-severity alert firing for
hours is unlikely to explain something that started minutes ago, and that an alert naming a
pod absent from `unhealthy_pods` describes a **resolved** incident.

Both rules came from real misreads.

---

# Part 6 — The eval loop

## 6.1 Every diagnosis is stored

`POST /diagnose` writes an `incidents` row and returns its `incident_id`, embedded on the
same retrieval query used for RAG. Diagnoses become searchable context for future ones,
once scored.

## 6.2 Score it

```bash
curl -s -X PATCH "http://localhost:8080/incidents/1?ground_truth=<what+was+actually+true>&injected_fault=<what+you+injected>&correct=false"

curl -s http://localhost:8080/incidents/scoreboard | python3 -m json.tool
```

```json
{
  "correct": 0, "wrong": 2, "unscored": 0,
  "conf_correct": null, "conf_wrong": 0.75
}
```

**`conf_correct` versus `conf_wrong` is the point.** If they converge, confidence is
decoration and the calibration prompt rule is not working. If correct diagnoses run
meaningfully higher, the field is usable for triage — you could route low-confidence
diagnoses to a human and let high-confidence ones auto-remediate.

That is a real, measurable property of the system, and it needs a dozen incidents before
it means anything.

## 6.3 Do not tune on single cases

Three prompt fixes were made in a row, each from one observation. That is overfitting:
you cannot tell whether a change helped or you drew a different sample.

Run the fault catalogue, score a dozen incidents, then look at the **pattern**. If
"confuses symptom with cause" appears in eight of twelve, that is worth a prompt rule and
worth measuring. Twice is noise.

---

# Part 7 — Observed agent failure modes

The most valuable output of this phase. Both wrong diagnoses share a shape.

## 7.1 Reading permanent noise as signal

**Incident 1.** Cited etcd gRPC connection failures that had been occurring every 30
seconds since the cluster was built, combined them with a real transient CPU alert, and
concluded etcd was broken.

Two errors compounded: treating constant background output as evidence, and asserting a
causal direction the evidence did not support. Fixed structurally by §5, and by a prompt
rule against inferring causality from correlation.

## 7.2 Confusing a symptom with the cause

**Incident 2.** After a manual VM restart, 40 pods showed `previously Unknown (exit 255)`
— uniform, simultaneous, across unrelated namespaces. That signature can only be a
node-level event. The agent instead reported "high load due to restarting pods indicating
resource contention," which is the consequence, not the cause.

Same class of error as 7.1, and a very human one: engineers do this at 3am constantly.

## 7.3 What it got right

Worth recording, because the elimination reasoning was sound both times:

- `signals_that_did_not_move` correctly ruled out GPU, memory, disk and vLLM
- It **ignored irrelevant retrieved runbooks** rather than forcing a match — the specific
  failure mode that makes RAG dangerous
- It **flagged a missing metric** rather than assuming a value. That caught a real bug:
  `node_load1 / count(...) by (instance)` returns empty because the operands carry
  different label sets. Needs
  `node_load1 / on(instance) group_left count by (instance) (...)`. The model found a
  collector bug that had gone unnoticed.
- Confidence moved 1.0 → 0.8 → 0.7 as the calibration rule was added and cases became
  more ambiguous

## 7.4 Candidate rules, to test not to assume

- Uniform failure signatures across unrelated components indicate an infrastructure event,
  not many independent faults
- `requires_human_approval` must be true for any remediation that changes cluster state
  (observed returning `false` while proposing to scale the control plane)

---

# Part 8 — Gotchas

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | `TabError` / `IndentationError` at startup | pasted into `vi` with autoindent | quoted heredoc, or `:set paste` |
| 2 | vLLM returns 400 on every diagnosis | prompt exceeds `max_model_len` | trim; budget at 2.8 chars/token |
| 3 | Empty response body, stack trace in logs | `raise_for_status()` discards the server message | raise with `r.text` |
| 4 | `--data-binary` "error encountered when reading a file" | JSON not present on the control plane | copy it across first |
| 5 | Retrieval returns `[]` with no error | corpus never seeded | `GET /readyz` shows counts |
| 6 | Agent diagnoses a resolved incident as live | alerts and events lag by minutes | `age_minutes` + prompt rule |
| 7 | Agent reads constant log noise as evidence | no notion of normal | novelty filter (§5) |
| 8 | 40 "unhealthy pods" after a restart | `restarts_lifetime` is cumulative | use `restarted_recently` |
| 9 | Metric collector returns `[]` | PromQL label sets do not match | `on(instance) group_left` |
| 10 | `PATCH /incidents/{id}` succeeds for a nonexistent id | UPDATE matched zero rows silently | add a rowcount check |
| 11 | Port-forward exits 1 immediately | earlier one still holds the port | `pkill -f port-forward` first |
| 12 | Throwaway `kubectl run curl` pod stuck | scheduled to the on-prem node, pulling over a 30 Mbit tunnel | use the apiserver proxy |
| 13 | Agent OOMKilled | `fastembed` + `onnxruntime` need ~1Gi | limit 1536Mi |
| 14 | Model download on every restart | no cache volume | PVC at `FASTEMBED_CACHE_PATH` |

---

# Reference

**Deployed**

```
pgvector          ns default, pgvector/pgvector:pg17, 5Gi PVC, tables runbooks + incidents
sre-agent         ns default, python:3.12-slim + ConfigMap code, 2Gi cache PVC
                  read-only ClusterRole, enableServiceLinks: false
                  Service sre-agent:8080
runbook corpus    20 entries from this build's real incidents
```

**Environment**

```
PROM_URL          http://kps-kube-prometheus-stack-prometheus.monitoring.svc:9090
LOKI_URL          http://loki.monitoring.svc:3100
VLLM_URL          http://vllm.default.svc:8000
MODEL_NAME        Qwen/Qwen2.5-7B-Instruct
MAX_MODEL_LEN     8192
RESPONSE_TOKENS   900
LOG_WINDOW_MIN    15
LOG_BASELINE_MIN  180
EMBED_MODEL       BAAI/bge-small-en-v1.5   (384 dims)
PG_DSN            postgresql://sre@pgvector.default.svc:5432/srelab
```

**Output schema**

```json
{
  "healthy": true,
  "hypothesis": "string",
  "confidence": 0.0,
  "evidence": ["specific metric, log, or event"],
  "affected_components": ["string"],
  "signals_that_did_not_move": ["string"],
  "proposed_remediation": "string",
  "requires_human_approval": true
}
```

`signals_that_did_not_move` is the field that separates diagnosis from pattern matching —
it forces the model to state what it ruled out, and it is the most informative thing to
score.

**Measured**

```
raw snapshot          38,536 chars
trimmed               11,396 chars   (70% reduction)
prompt tokens         ~3,000 of 6,392 budget
JSON chars per token  ~2.8
diagnosis latency     30-90s (7B on one A10G)
embedding latency     ~10s for 20 runbooks (CPU)
retrieval top-1       0.79-0.84 similarity on matching queries
scoreboard            0 correct / 2 wrong, conf_wrong 0.75
```

**Next**

1. Fault catalogue — inject known causes, score a dozen incidents
2. Look for patterns before changing prompts
3. Add this session's incidents to the corpus (operator CRD wait, GPU admission race,
   exit 255 restart signature, PromQL label matching, LB-IPAM)
4. Consider tool-calling only if single-snapshot diagnosis plateaus
5. Add a rowcount check to `score_incident`
6. Build a container image once the code stabilises
