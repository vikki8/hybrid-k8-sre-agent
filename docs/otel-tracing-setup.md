# Distributed tracing — Tempo + OpenTelemetry

Instrument the SRE agent so a `/diagnose` request shows where its 30–90 seconds actually
goes.

**Conventions:** `[CP]` = control plane as root, **STOP** = verify before continuing.

Prerequisites: monitoring stack, agent phase. See `observability-chaos-commands.md` and
`agent-phase-commands.md`.

Every step below was executed and corrected against a real build. Part 8 lists what went
wrong.

---

# Part 0 — Why now, and what shape

## Why this was deferred until last

Tracing earns its place when a request crosses several components. Earlier there was one
meaningful hop. Now a single `/diagnose` makes roughly **twenty sequential calls**:

| Phase | Calls | Unknown |
|---|---|---|
| collect | 10 PromQL, 4 LogQL, 4 Kubernetes API | which query is slow |
| retrieval | 3 embeddings, 2 pgvector | is CPU embedding a bottleneck |
| inference | 1 vLLM completion | queue time vs generation |

The total is 30–90 seconds and the split is entirely unknown. That is exactly the question
tracing answers, and no metric will.

## Direct to Tempo, no collector

An OpenTelemetry Collector sits between applications and the backend for buffering,
sampling and fan-out. With one instrumented service and Tempo in the same cluster, it is a
component to run and break for no benefit. Tempo accepts OTLP natively.

Add a collector when you have several senders, or want tail sampling.

## Auto-instrumentation carries most of the weight

`FastAPIInstrumentor` gives one span per HTTP request. `HTTPXClientInstrumentor` gives a
child span per outbound call — so all ten Prometheus queries, four Loki queries and the
vLLM completion appear automatically with URLs and status codes.
`URLLib3Instrumentor` covers the Kubernetes client.

**This alone is most of the value.** Manual phase spans are a refinement; get
auto-instrumentation working first and confirm traces arrive before adding them.

---

# Part 1 — Capacity check

The control plane is a 2 vCPU / 8GB node already running etcd, apiserver, Prometheus,
Grafana, Alertmanager, Loki, Alloy, Chaos Mesh, cert-manager, pgvector and the agent.

### [CP]

```bash
kubectl top nodes
kubectl top pods -A --sort-by=memory | head -15
free -h
df -h /
```

**STOP.** Tempo needs ~1Gi. If available memory on the control plane is under ~1.5Gi,
trim something first.

Measured after Tempo was added: **30% CPU, 65% memory**. Comfortable.

Cheapest reclaim if needed:

```bash
kubectl -n chaos-mesh scale deploy chaos-dashboard --replicas=0
```

`kubectl` manages Chaos Mesh objects fine without the dashboard.

---

# Part 2 — Tempo

### [CP]

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm show values grafana/tempo | head -80
```

**Check that structure against `tempo-values.yaml` before installing.** Chart schemas move
between versions, and a values file that silently does not apply is worse than one that
errors.

```bash
helm install tempo grafana/tempo -n monitoring -f tempo-values.yaml

kubectl -n monitoring rollout status statefulset/tempo --timeout=300s
kubectl -n monitoring get pods -l app.kubernetes.io/name=tempo
```

**It is a StatefulSet, not a Deployment** — `rollout status deploy/tempo` will fail.

## 2.1 Ports — the HTTP API is 3200

```bash
kubectl -n monitoring get svc tempo \
  -o jsonpath='{range .spec.ports[*]}{.name}{"\t"}{.port}{"\n"}{end}'
```

| Port | Purpose |
|---|---|
| **3200** | **HTTP API — readiness, search, Grafana datasource** |
| 4317 | OTLP gRPC receiver |
| 4318 | OTLP HTTP receiver |
| 6831/6832/14250/14268 | Jaeger receivers (unused) |
| 9411 | Zipkin receiver (unused) |
| 55678/55680/55681 | OpenCensus and legacy OTLP (unused) |

**3200, not 3100.** 3100 is Loki's port; using it gives
`no service port 3100 found for service "tempo"` and, in Grafana, an empty trace search
that looks like "no traces arriving" rather than "cannot reach Tempo".

```bash
kubectl -n monitoring get --raw \
  "/api/v1/namespaces/monitoring/services/tempo:3200/proxy/ready"
```

The eleven ports include receivers you will never use. Harmless; the chart can disable
individual receivers if you want to reduce surface area.

## 2.2 The metrics generator

`metricsGenerator.enabled: true` makes Tempo derive RED metrics from spans and remote-write
them to Prometheus, so span latency becomes queryable in PromQL:

```promql
histogram_quantile(0.95, sum by (le, span_name) (rate(traces_spanmetrics_latency_bucket[5m])))
```

**Prometheus must accept remote writes.** If the generator logs 404s:

```bash
helm upgrade kps prometheus-community/kube-prometheus-stack -n monitoring \
  -f /root/kps-values.yaml \
  --set prometheus.prometheusSpec.enableFeatures={remote-write-receiver}
```

Skip this if memory is tight — the generator is a convenience, not a requirement.

---

# Part 3 — Grafana datasource

Add under the existing `grafana.additionalDataSources` list in `/root/kps-values.yaml`:

```yaml
    - name: Tempo
      type: tempo
      url: http://tempo.monitoring.svc:3200
      access: proxy
      jsonData:
        tracesToLogsV2:
          datasourceUid: loki
          spanStartTimeShift: '-2m'
          spanEndTimeShift: '2m'
          filterByTraceID: false
          filterBySpanID: false
          tags: [{ key: 'service.name', value: 'service_name' }]
        tracesToMetrics:
          datasourceUid: prometheus
        serviceMap:
          datasourceUid: prometheus
        nodeGraph:
          enabled: true
```

**Port 3200.**

```bash
grep -n 'additionalDataSources' -A20 /root/kps-values.yaml
helm upgrade kps prometheus-community/kube-prometheus-stack -n monitoring -f /root/kps-values.yaml
kubectl -n monitoring rollout status deploy/kps-grafana --timeout=180s
```

Verify it exists:

```bash
kubectl -n monitoring get secret kps-grafana -o jsonpath='{.data}' \
  | python3 -c "import sys,json;print(list(json.load(sys.stdin).keys()))"
```

If no datasource key appears, add Tempo through the Grafana UI instead — Connections →
Data sources → Add → Tempo → URL `http://tempo.monitoring.svc:3200`. Faster than another
Helm round-trip.

`tracesToLogsV2` is the part worth having: from a slow span you jump straight to that pod's
logs in that time window.

---

# Part 4 — Instrument the agent

## 4.1 Add the telemetry module and packages

```bash
kubectl get cm sre-agent-code -o json > /tmp/cm.json

python3 - <<'PYEOF'
import json
p = '/tmp/cm.json'
cm = json.load(open(p))

cm['data']['requirements.txt'] = cm['data']['requirements.txt'].rstrip() + """
opentelemetry-sdk==1.29.0
opentelemetry-exporter-otlp-proto-http==1.29.0
opentelemetry-instrumentation-fastapi==0.50b0
opentelemetry-instrumentation-httpx==0.50b0
opentelemetry-instrumentation-urllib3==0.50b0
"""

cm['data']['telemetry.py'] = '''
import os
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

OTLP_ENDPOINT = os.environ.get("OTLP_ENDPOINT", "")
SERVICE_NAME = os.environ.get("OTEL_SERVICE_NAME", "sre-agent")

_enabled = bool(OTLP_ENDPOINT)


def setup(app=None):
    """Idempotent. A no-op if OTLP_ENDPOINT is unset, so tracing can be disabled
    by removing one env var without touching code."""
    if not _enabled:
        return

    provider = TracerProvider(
        resource=Resource.create({
            "service.name": SERVICE_NAME,
            "service.namespace": "default",
            "deployment.environment": "lab",
        })
    )
    provider.add_span_processor(
        BatchSpanProcessor(
            OTLPSpanExporter(endpoint=f"{OTLP_ENDPOINT}/v1/traces")
        )
    )
    trace.set_tracer_provider(provider)

    from opentelemetry.instrumentation.httpx import HTTPXClientInstrumentor
    from opentelemetry.instrumentation.urllib3 import URLLib3Instrumentor
    HTTPXClientInstrumentor().instrument()
    URLLib3Instrumentor().instrument()

    if app is not None:
        from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
        FastAPIInstrumentor.instrument_app(app)


def tracer():
    return trace.get_tracer(SERVICE_NAME)


class span:
    """Context manager that is a no-op when tracing is disabled.

        with span("collect_signals", collector="prometheus"):
            ...
    """

    def __init__(self, name, **attrs):
        self.name = name
        self.attrs = attrs
        self._cm = None

    def __enter__(self):
        if not _enabled:
            return None
        self._cm = tracer().start_as_current_span(self.name)
        s = self._cm.__enter__()
        for k, v in self.attrs.items():
            s.set_attribute(k, v)
        return s

    def __exit__(self, *exc):
        if self._cm is not None:
            return self._cm.__exit__(*exc)
        return False
'''

json.dump(cm, open(p, 'w'))
print("telemetry.py added, packages appended")
PYEOF

kubectl apply -f /tmp/cm.json
```

## 4.2 Wire it in — use regex anchors and assert

**String-literal `.replace()` on ConfigMap-embedded code silently does nothing when the
whitespace differs.** That happened here: `telemetry.py` was added and the packages
installed, but `agent.py` was never touched, so every span was a no-op and Tempo received
nothing. Nothing errored.

Two defences: match on regex that tolerates indentation, and **assert** that each
substitution actually changed the string.

```bash
kubectl get cm sre-agent-code -o json > /tmp/cm.json

python3 - <<'PYEOF'
import json, re, sys
p = '/tmp/cm.json'
cm = json.load(open(p))
a = cm['data']['agent.py']

if 'import telemetry' in a:
    print("already wired"); sys.exit()

m = re.search(r'^(\s*)import rag[ \t]*$', a, re.M) \
    or re.search(r'^(\s*)import collectors[ \t]*$', a, re.M)
if not m:
    print("no import anchor found; first 15 lines:")
    print("\n".join(repr(l) for l in a.split("\n")[:15]))
    sys.exit(1)

indent = m.group(1)
a = a[:m.end()] + f"\n{indent}import telemetry" + a[m.end():]

m2 = re.search(r'^(\s*)app = FastAPI\(.*$', a, re.M)
if not m2:
    print("no FastAPI anchor"); sys.exit(1)
a = a[:m2.end()] + f"\n{m2.group(1)}telemetry.setup(app)" + a[m2.end():]

cm['data']['agent.py'] = a
json.dump(cm, open(p, 'w'))
print(f"patched, indent={len(indent)} spaces")
PYEOF

kubectl apply -f /tmp/cm.json
kubectl get cm sre-agent-code -o jsonpath='{.data.agent\.py}' | grep -n telemetry
```

**Want two lines** — `import telemetry` and `telemetry.setup(app)`. If the grep is empty,
the patch did not apply and traces will never arrive.

If the anchors fail, inspect the real indentation:

```bash
kubectl get cm sre-agent-code -o jsonpath='{.data.agent\.py}' | head -20 | cat -A
```

## 4.3 Point it at Tempo

```bash
kubectl set env deploy/sre-agent \
  OTLP_ENDPOINT=http://tempo.monitoring.svc:4318 \
  OTEL_SERVICE_NAME=sre-agent

kubectl rollout status deploy/sre-agent --timeout=400s
kubectl logs deploy/sre-agent | head -5
```

Verify both landed — **do not grep for "otel", it will not match `OTLP_ENDPOINT`**:

```bash
kubectl get deploy sre-agent \
  -o jsonpath='{range .spec.template.spec.containers[0].env[*]}{.name}={.value}{"\n"}{end}'
```

Want `syntax OK` in the logs. Startup is 3–4 minutes; the OTel packages are substantial.

**`OTLP_ENDPOINT` is the kill switch.** Unset it and every span becomes a no-op with no code
change:

```bash
kubectl set env deploy/sre-agent OTLP_ENDPOINT-
```

## 4.4 Optional: manual phase spans

Only after auto-instrumentation is confirmed working. These name the phases explicitly
rather than leaving you to infer them from URLs:

```bash
kubectl get cm sre-agent-code -o json > /tmp/cm.json

python3 - <<'PYEOF'
import json, re, sys
p = '/tmp/cm.json'
cm = json.load(open(p))
a = cm['data']['agent.py']
changed = 0

pat = re.compile(r'^(\s*)signals = collectors\.collect_all\(\)[ \t]*$', re.M)
m = pat.search(a)
if m:
    ind = m.group(1)
    a = pat.sub(f'{ind}with telemetry.span("collect_signals"):\n{ind}    signals = collectors.collect_all()', a, count=1)
    changed += 1

pat2 = re.compile(r'^(\s*)raw = call_llm\(signals, question, context\)[ \t]*$', re.M)
m2 = pat2.search(a)
if m2:
    ind = m2.group(1)
    a = pat2.sub(f'{ind}with telemetry.span("llm_call"):\n{ind}    raw = call_llm(signals, question, context)', a, count=1)
    changed += 1

if changed == 0:
    print("no anchors matched, nothing changed"); sys.exit(1)

cm['data']['agent.py'] = a
json.dump(cm, open(p, 'w'))
print(f"added {changed} phase spans")
PYEOF

kubectl apply -f /tmp/cm.json
kubectl rollout restart deploy/sre-agent
kubectl logs deploy/sre-agent | head -5
```

If `syntax OK` does not appear, the indentation substitution broke the file — revert by
re-applying `sre-agent-v2.1.yaml` and redoing 4.1–4.3.

---

# Part 5 — Verify

```bash
curl -s -m 300 -X POST https://agent.lab.webkaya.com/diagnose > /dev/null
sleep 20

kubectl -n monitoring get --raw \
  "/api/v1/namespaces/monitoring/services/tempo:3200/proxy/api/search/tags"
```

**`{"tagNames":[],"metrics":{}}` means Tempo has received nothing.** Either
`OTLP_ENDPOINT` is unset or the agent patch did not apply.

A working response lists attributes:

```
asgi.event.type, deployment.environment, exception.message, http.flavor, http.host,
http.method, http.route, http.scheme, http.status_code, http.target, http.url,
net.peer.ip, net.peer.port, service.name, service.namespace, telemetry.sdk.language ...
```

Both HTTP client and server attributes present means FastAPI and httpx instrumentation are
both working.

If still empty, the SDK logs export failures to stderr:

```bash
kubectl logs deploy/sre-agent --tail=40 | grep -iE 'otlp|export|connection|refused'
```

---

# Part 6 — Reading traces in Grafana

## 6.1 Use the TraceQL tab, not Search

Grafana's Search builder generates **unquoted** values, which TraceQL rejects:

```
{resource.service.name=sre-agent}     ← Grafana Search builds this
invalid TraceQL query: parse error at line 1, col 24: unexpected IDENTIFIER
```

**TraceQL requires quoted string values:**

```
{resource.service.name="sre-agent"}
```

Click **Edit in TraceQL** or use the TraceQL tab directly. Once traces exist the builder
offers values from a dropdown and quotes them correctly, so this only bites on an empty
backend — exactly when you are trying to work out whether anything arrived.

Useful queries:

```
{resource.service.name="sre-agent"}
{resource.service.name="sre-agent" && duration > 30s}
{resource.service.name="sre-agent" && name="POST /diagnose"}
{span.http.status_code >= 400}
```

## 6.2 Expected structure

```
POST /diagnose                                    total
├── GET .../api/v1/alerts                         Prometheus
├── GET .../api/v1/query          × 10            Prometheus
├── GET .../loki/api/v1/query_range × 4           Loki (2 per expression: window + baseline)
├── urllib3 GET .../api/v1/pods   × 4             Kubernetes API
└── POST .../v1/chat/completions                  vLLM
```

With the optional phase spans from 4.4, `collect_signals` and `llm_call` wrap the relevant
children.

## 6.3 What to look for

**Is `llm_call` most of the time?** If it is 55 of 60 seconds, the collectors are fine and
the only lever is inference — smaller model, fewer output tokens, or quantisation.

**Are the Loki queries slow?** The novelty filter runs **two** range queries per log
expression: a 15-minute window and a 180-minute baseline. Four total, and the baseline ones
scan twelve times more data. If they dominate, shorten `LOG_BASELINE_MIN`.

**How long does embedding take?** It runs three times per diagnosis. The decision in
`agent-phase-commands.md` §0.3 was to keep it on CPU rather than consume the idle GPU. If
it costs seconds rather than milliseconds, that was wrong. **Tracing is how you find out
rather than assume** — but note that without the 4.4 phase spans, embedding is invisible,
since it makes no HTTP call.

**Is anything sequential that could be parallel?** Ten PromQL queries run one after
another. `asyncio.gather` is an obvious win, but only worth doing if the trace says so.

## 6.4 Span metrics

If the generator is running:

```promql
histogram_quantile(0.95, sum by (le, span_name) (rate(traces_spanmetrics_latency_bucket{service_name="sre-agent"}[5m])))
sum by (span_name) (rate(traces_spanmetrics_calls_total{service_name="sre-agent"}[5m]))
```

That turns span latency into something alertable — for example, `llm_call` p95 above 120s.

---

# Part 7 — vLLM tracing (optional)

vLLM emits OTLP spans showing queue time, prefill and decode separately — the breakdown
*inside* `llm_call`.

```bash
kubectl patch deploy vllm --type=json -p='[
  {"op":"add","path":"/spec/template/spec/containers/0/args/-",
   "value":"--otlp-traces-endpoint=http://tempo.monitoring.svc:4317"}
]'
kubectl rollout status deploy/vllm --timeout=600s
```

**Costs a full vLLM restart.** With `strategy: Recreate` that is downtime plus a model
reload — 1–2 minutes warm, longer if the instance-store cache was wiped.

Worth it only if `llm_call` dominates and you want queueing versus generation.

vLLM uses **gRPC (4317)**; the agent uses **HTTP (4318)**. Both receivers are enabled.

---

# Part 8 — Gotchas

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | `no service port 3100 found for service "tempo"` | Tempo's HTTP API is 3200; 3100 is Loki | use 3200 everywhere |
| 2 | `rollout status deploy/tempo` fails | Tempo is a StatefulSet | `rollout status statefulset/tempo` |
| 3 | **`{"tagNames":[]}` — nothing ingested** | `OTLP_ENDPOINT` unset, or agent patch never applied | check both |
| 4 | `telemetry.py` exists but no traces | string `.replace()` silently did not match ConfigMap indentation | regex anchors + asserts (§4.2) |
| 5 | `grep -i otel` on env shows nothing | `OTLP_ENDPOINT` does not contain "otel" | print all env vars |
| 6 | Grafana Search returns 400 | builder emits unquoted TraceQL values | use TraceQL tab, quote the value |
| 7 | Empty trace search, no error | datasource URL wrong (3100) | verify the datasource |
| 8 | Traces appear then stop | `BatchSpanProcessor` drops on backpressure when Tempo is unhealthy | check Tempo logs and memory |
| 9 | Tempo OOMKilled | 1Gi is a floor | raise limit or shorten retention |
| 10 | Generator logs 404 on remote write | Prometheus lacks `remote-write-receiver` | enable the feature |
| 11 | Helm values silently ignored | chart schema differs by version | `helm show values` first |
| 12 | Agent startup times out | OTel packages push pip past the readiness window | raise `failureThreshold` |
| 13 | No spans for Kubernetes API calls | the python client uses urllib3, not httpx | `URLLib3Instrumentor` |
| 14 | `service.name` is `unknown_service` | resource attributes not set | `OTEL_SERVICE_NAME` |
| 15 | Trace-to-logs jump finds nothing | Loki label mismatch | tags map `service.name` → `service_name` |

**Pattern:** #3, #4 and #5 compounded into one failure that produced no error anywhere —
a module present but unused, an env var absent, and a grep that could not have matched.
Each was individually silent. **When instrumentation produces nothing, verify each link in
the chain explicitly rather than assuming the previous step worked.**

---

# Part 9 — What this adds to the lab

Two new fault classes, both hard to detect any other way:

| Fault | Injection | Expected signal |
|---|---|---|
| Slow dependency | `NetworkChaos` delay on pgvector | pgvector span grows; total latency rises; **no error anywhere** |
| Partial degradation | `NetworkChaos` on one Prometheus path | one child span slow, others normal |

The first is the interesting one. A slow dependency produces no errors, no restarts, no
failed probes — just a request that takes longer. Metrics show elevated latency without
saying where. Logs show nothing. **Only a trace localises it.**

That is also a good agent test: the current signal set has no trace data, so the agent would
see "things are slower" with no way to explain it. Adding a span-metrics query to the
collectors would close the gap:

```python
"span_p95_seconds": 'histogram_quantile(0.95, sum by (le, span_name) (rate(traces_spanmetrics_latency_bucket[5m])))',
```

Worth adding once the generator is confirmed writing.

---

# Reference

**Deployed**

```
tempo             ns monitoring, StatefulSet, single binary, 10Gi PVC, 7d retention
                  HTTP API 3200, OTLP gRPC 4317, OTLP HTTP 4318
                  metrics generator → Prometheus remote write
grafana           Tempo datasource at :3200, tracesToLogsV2 → Loki
sre-agent v2.2    OTel SDK, auto-instrumented FastAPI + httpx + urllib3
```

**Environment**

```
OTLP_ENDPOINT      http://tempo.monitoring.svc:4318    (unset disables tracing entirely)
OTEL_SERVICE_NAME  sre-agent
```

**Verified working**

```
tagNames returned: asgi.event.type, deployment.environment, exception.*, http.flavor,
http.host, http.method, http.route, http.scheme, http.server_name, http.status_code,
http.target, http.url, http.user_agent, net.host.port, net.peer.ip, net.peer.port,
service.name, service.namespace, telemetry.sdk.*

Control plane after Tempo: 618m CPU (30%), 5035Mi memory (65%)
```

**Open items**

- Manual phase spans (§4.4) not applied — embedding and pgvector timings still invisible
- vLLM tracing not enabled — needs a restart
- Span metrics not yet in the agent's collectors
- No sampling configured; fine at this volume
- Collector-less design means a Tempo outage drops spans rather than buffering them
