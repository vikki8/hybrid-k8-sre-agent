# Langfuse — LLM observability

Self-hosted Langfuse v3 for per-request prompt and completion capture, and — the actual
reason to run it — **prompt version tracking** across an evaluation.

**Conventions:** `[CP]` = control plane as root, **STOP** = verify before continuing.

Built and verified 26 July 2026. Part 6 lists what went wrong; there were five distinct
failures and none of them were Langfuse's fault exactly.

---

# Part 0 — Why, and why it is not obvious

## What you already had

vLLM exposes these and Prometheus was already scraping them:

```promql
histogram_quantile(0.95, sum(rate(vllm:time_to_first_token_seconds_bucket[10m])) by (le))
histogram_quantile(0.95, sum(rate(vllm:time_per_output_token_seconds_bucket[10m])) by (le))
rate(vllm:generation_tokens_total[10m])
vllm:num_requests_waiting
vllm:gpu_cache_usage_perc
```

Tempo already traced the `llm_call` span end to end. So TTFT, token throughput, queue
depth and request latency were **all present before Langfuse**.

## What Langfuse actually adds

| | Existing | Langfuse |
|---|---|---|
| TTFT, tokens/s | Prometheus, aggregate | per request |
| Request latency | Tempo span | with prompt and completion text |
| Prompt and response text | — | full capture |
| **Prompt version tracking** | — | **the reason to run it** |

**The real gap it fills:** the system prompt was changed five times during the fault
catalogue — calibration rule, alert-age rule, evidence hierarchy, baseline-floor note — and
nothing recorded which version produced which incident. That is a methodological hole in
any results table.

## The cheap alternative, stated honestly

A prompt hash in the incidents table gives you version tracking in ten lines:

```sql
ALTER TABLE incidents ADD COLUMN prompt_version text, ADD COLUMN model_name text;
```

```python
PROMPT_VERSION = hashlib.sha256(SYSTEM_PROMPT.encode()).hexdigest()[:12]
```

Langfuse adds the prompt *text* and a UI for comparison. Whether that is worth roughly
5 GB of memory and six pods is a judgement call. It took six rounds of debugging to get
running.

---

# Part 1 — Placement

## Not the control plane

Langfuse v3 needs Postgres, ClickHouse, Redis, S3-compatible blob storage, a web
deployment and a worker — roughly 5 GB of limits. The control plane (t3.large, 2 vCPU /
8 GB) was already at ~65% memory hosting Prometheus, Loki, Tempo, Grafana, Alertmanager,
pgvector and the agent.

**Target `ip-172-31-79-247`**, a g5.xlarge at ~7% memory. Langfuse uses CPU and memory, not
GPU, so it coexists with a Ray worker for pipeline parallelism — but see Part 5 on the
memory interaction.

Every subchart needs both a `nodeSelector` and the GPU taint toleration:

```yaml
  nodeSelector:
    kubernetes.io/hostname: ip-172-31-79-247.ec2.internal
  tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
```

## Check headroom first

### On the target node

```bash
df -h /
kubectl top node ip-172-31-79-247.ec2.internal
```

30 GiB of PVCs against a 100 GiB root volume already ~23% used.

---

# Part 2 — Secrets, before the first install

**Generate real values and put them in the values file before installing.** This is not
advice about hygiene — see Part 6 gotcha #2 for why doing it afterwards fails.

```bash
echo "salt:       $(openssl rand -hex 16)"
echo "nextauth:   $(openssl rand -base64 32)"
echo "encryption: $(openssl rand -hex 32)"
```

The encryption key must be **exactly 64 hex characters**. It protects any LLM API keys
stored in Langfuse; the salt protects hashed API keys. Those two are worth generating
properly. The four internal database passwords are cluster-internal with no exposed
Service, so a lab password is defensible.

---

# Part 3 — Install

### [CP]

```bash
helm repo add langfuse https://langfuse.github.io/langfuse-k8s
helm repo update
helm show values langfuse/langfuse | head -120
```

Verify the structure matches `langfuse-values.yaml` before installing — chart schemas move
between versions.

```bash
kubectl create ns langfuse
helm install langfuse langfuse/langfuse -n langfuse -f langfuse-values.yaml
kubectl -n langfuse get pods -w
```

Six pods: web, worker, postgresql, clickhouse, redis, s3 (MinIO).

## 3.1 Web will crashloop for the first ~90 seconds

**The chart has no ordering between web and its backends** — no init container waiting on
Postgres, no tolerant `startupProbe`. Web races them on every install and relies on
CrashLoopBackOff to eventually succeed.

So "web crashlooping in the first 90 seconds" carries no information. Wait for the four
backends to reach `1/1`, then clear the backoff timer:

```bash
kubectl -n langfuse get pods
kubectl -n langfuse delete pod -l app.kubernetes.io/component=web
sleep 60
kubectl -n langfuse get pods
```

## 3.2 Raise the Node heap

Web dies at ~500 MB with:

```
FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory
```

**The container limit is not the constraint — V8's default heap is.** Node sizes its
old-space at roughly half of detected memory, so a 1 GiB limit yields a ~512 MB heap, and
Next.js exceeds it during MCP feature registration at startup.

In the values file:

```yaml
  web:
    resources:
      requests: {cpu: 100m, memory: 768Mi}
      limits:   {memory: 2Gi}
    extraEnv:
      - name: NODE_OPTIONS
        value: "--max-old-space-size=1536"
```

1536 of a 2 GiB limit leaves headroom for non-heap allocations that would otherwise get the
container OOMKilled instead.

Check the chart's key name — it may be `extraEnv`, `env`, or `additionalEnv`:

```bash
helm show values langfuse/langfuse | grep -n -A4 -iE 'extraenv|additionalenv'
```

**Put it in the values file, not a `kubectl patch`.** An imperative patch survives until the
next `helm upgrade`, then silently disappears.

## 3.3 Verify

```bash
kubectl -n langfuse get pods -o wide
kubectl logs -l app.kubernetes.io/component=web -n langfuse --tail=20
```

Want `No pending migrations to apply`, `Resolved ClickHouse compatibility`, MCP features
registered, and `Ready`.

---

# Part 4 — Exposure

## 4.1 Through the Gateway

Langfuse has its own login, unlike Hubble UI and the Chaos dashboard, so publishing it is
defensible.

**1.** GoDaddy: A record `langfuse.lab` → the Elastic IP. **Do this before creating the
Certificate** — see gotcha #4.

**2.** Add a listener and route:

```bash
kubectl patch gateway lab -n default --type=json -p='[
  {"op":"add","path":"/spec/listeners/-","value":{
    "name":"langfuse-https","protocol":"HTTPS","port":443,
    "hostname":"langfuse.lab.webkaya.com",
    "allowedRoutes":{"namespaces":{"from":"All"}},
    "tls":{"mode":"Terminate","certificateRefs":[{"kind":"Secret","name":"langfuse-tls"}]}}}
]'

cat <<'EOF' | kubectl apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: langfuse
  namespace: langfuse
spec:
  parentRefs:
    - name: lab
      namespace: default
      sectionName: langfuse-https
  hostnames: ["langfuse.lab.webkaya.com"]
  rules:
    - backendRefs:
        - name: langfuse-web
          port: 3000
EOF
```

**3.** `nextauth.url` **must match the URL you browse to**, or login succeeds and then
redirects you back to the login page:

```yaml
  nextauth:
    url: "https://langfuse.lab.webkaya.com"
```

```bash
helm upgrade langfuse langfuse/langfuse -n langfuse -f langfuse-values.yaml
kubectl -n langfuse get deploy langfuse-web \
  -o jsonpath='{range .spec.template.spec.containers[0].env[?(@.name=="NEXTAUTH_URL")]}{.value}{"\n"}{end}'
```

**4.** Verify:

```bash
dig +short langfuse.lab.webkaya.com @8.8.8.8
kubectl get certificate langfuse-tls -n default
curl -s -o /dev/null -w '%{http_code} verify=%{ssl_verify_result}\n' https://langfuse.lab.webkaya.com
```

## 4.2 First account

Browse, sign up, create an organisation and project, then Settings → API Keys. You need the
`pk-lf-...` / `sk-lf-...` pair.

Then close signup and upgrade:

```yaml
  features:
    signUpDisabled: true
```

---

# Part 5 — Instrument the agent

## 5.1 SDK v2, not v3

**The v3 SDK builds on OpenTelemetry and registers its own `TracerProvider`.** The agent
already calls `trace.set_tracer_provider()` for Tempo, and two providers competing for the
global would break one or both exporters.

The v2 client keeps its own queue and never touches OTel. Clean split:

```
Tempo    → infrastructure tracing (which call was slow)
Langfuse → LLM tracing (what was in the prompt, what came back)
```

```
langfuse==2.60.3
```

## 5.2 Internal service URL

```
LANGFUSE_HOST=http://langfuse-web.langfuse.svc:3000
```

Not the public hostname. Avoids DNS, TLS and the gateway entirely, and works before the
certificate issues.

## 5.3 Apply

`patch-langfuse.sh` creates the secret, adds `llmtrace.py`, wires `call_llm`, adds a
`PROMPT_VERSION` hash and a `/promptversion` endpoint. Every substitution has an assert.

```bash
chmod +x patch-langfuse.sh
bash -n patch-langfuse.sh && ./patch-langfuse.sh
kubectl get --raw "/api/v1/namespaces/default/services/sre-agent:8080/proxy/promptversion"
```

Want `langfuse_enabled: true` and a 12-character hash.

**`log_generation` never raises** — wrapped in a bare except. Telemetry failing must not
break diagnosis. That is exactly the trap the pgvector chaos case exposed, where degraded
dependencies silently no-oped and the agent reported perfect health.

## 5.4 What a trace looks like

```
diagnose
└── llm_call    6,448 prompt → 264 completion (Σ 6,712)
                Qwen/Qwen2.5-7B-Instruct, temperature 0.2, max_tokens 900
                metadata: prompt_version=41d062f5a8eb
```

Filter by `prompt_version` to compare prompt revisions across incidents — the thing the
eval actually needed.

## 5.5 Memory interaction with pipeline parallelism

Langfuse sits on the same node as the Ray worker. Limits sum to ~5 GB for Langfuse plus
11 GB for the worker on a 16 GB node. Limits are not reservations so it schedules, but if
the Ray worker OOMs during weight loading:

```bash
kubectl -n langfuse scale deploy langfuse-web langfuse-worker --replicas=0
# load the model, then scale back
```

---

# Part 6 — Gotchas

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | Web `FATAL ERROR: Reached heap limit` at ~500 MB | V8 old-space defaults to ~half the container limit | `NODE_OPTIONS=--max-old-space-size=1536`, limit 2 GiB |
| 2 | **`P1000: Authentication failed` after changing a DB password on upgrade** | Bitnami charts set credentials only on first init of an empty data dir; the client secret changed, the server did not | uninstall, delete PVCs, reinstall — or `ALTER USER`. **Set passwords before the first install.** |
| 3 | Web crashlooping in the first 90 s with `P1001` | the chart has no ordering between web and its backends | wait for backends, then delete the web pod |
| 4 | **cert-manager challenge stuck `pending`, "no such host" naming `10.96.0.10`** | the A record was created after something queried it; CoreDNS cached NXDOMAIN. cert-manager's self-check uses cluster DNS, not public DNS | `kubectl -n kube-system rollout restart deploy/coredns`. Create DNS records *before* the Certificate. |
| 5 | Login redirects back to the login page | `NEXTAUTH_URL` does not match the browsed URL | set it to the real hostname and upgrade |
| 6 | Worker `ENCRYPTION_KEY must be 256 bits` | placeholder left in the values file | 64 hex chars from `openssl rand -hex 32` |
| 7 | `kubectl logs` shows the old error after a fix | stale ReplicaSet still has a pod | select the newest pod by creation timestamp |
| 8 | `NODE_OPTIONS` appears twice in env | both a `kubectl patch` and the values file applied | remove the patch; values file wins |

**Pattern:** #2 and #4 are both cases where a change appears to apply, reports success, and
silently does not take effect where it matters. #2 is the Helm-specific version of a theme
running through this whole build.

---

# Reference

```
Namespace      langfuse
Node           ip-172-31-79-247 (all six pods)
Components     web (2 GiB, NODE_OPTIONS 1536), worker (1 GiB),
               postgresql (768 Mi, 8 Gi PVC), clickhouse (2 GiB, 10 Gi PVC),
               redis (512 Mi, 2 Gi PVC), s3/MinIO (768 Mi, 10 Gi PVC)
Storage        30 GiB local-path, node-local
URL            https://langfuse.lab.webkaya.com  (public, has its own auth)
Internal       http://langfuse-web.langfuse.svc:3000  (used by the agent)
SDK            langfuse==2.60.3 (v2 API, no OpenTelemetry)
Agent env      LANGFUSE_HOST, LANGFUSE_PUBLIC_KEY, LANGFUSE_SECRET_KEY
Prompt hash    sha256(SYSTEM_PROMPT)[:12], e.g. 41d062f5a8eb
```

**Open items**

- `prompt_version` and `model_name` columns exist in the `incidents` table but are not yet
  populated, so pgvector and Langfuse cannot be joined on the hash
- Scores are tracked in pgvector, not Langfuse; the `score()` helper in `llmtrace.py` is
  unused
- Signup is open unless `signUpDisabled: true` was set after account creation
- No retention policy configured on ClickHouse
