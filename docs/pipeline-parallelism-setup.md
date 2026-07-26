# Pipeline parallelism — 14B across two A10Gs

Pool 46 GB of VRAM across two nodes to serve a model that fits on neither.

**Conventions:** `[CP]` = control plane as root, `[GPU1]` = `ip-172-31-65-76`,
`[GPU2]` = `ip-172-31-79-247`, **STOP** = verify before continuing.

Built and verified 26 July 2026. Part 7 lists what went wrong.

---

# Part 0 — Why PP, and why not KubeRay

## PP not TP

Tensor parallelism splits each layer across GPUs and needs an **all-reduce at every
layer** — roughly 64 collectives per token for a 48-layer model. The measured inter-node
NCCL performance on this cluster is 0.44–0.58 GB/s over TCP with ~257 µs small-message
latency:

```
64 collectives × ~257 µs ≈ 16 ms of pure network per token
→ ~60 tokens/s ceiling from network alone, before compute
→ in practice 1-5 tokens/s
```

Versus 30–50 tokens/s on one GPU. **Cross-node TP over TCP is a downgrade.** The NCCL
benchmark from the GPU phase is, in effect, the measurement that rules it out.

Pipeline parallelism splits by *layers*. Per token it sends **one hidden-state tensor** —
~10 KB in bf16 for a 14B model, once, not 64 all-reduces:

```
1 transfer × ~100 µs same-AZ RTT ≈ 0.2 ms per token
```

Negligible. PP is the correct choice for TCP-interconnected nodes.

## Why not KubeRay

KubeRay was tried first and abandoned. Two reasons:

**The `vllm/vllm-openai` image does not ship Ray.** `pip install ray` is required either
way, so the operator's value drops considerably.

**KubeRay generates its own `ray start` command** and expects to own the container
entrypoint. Since vLLM must launch *after* Ray is up in the same container, you end up
fighting the operator's command generation. The worker's injected `wait-gcs-ready` init
container also runs `ray health-check`, which fails when Ray is not in the image.

Two plain Deployments with Ray started by hand is fewer moving parts for a two-node
cluster, and you keep full control of ordering.

## What you gain and lose

**Gain:** 46 GB pooled VRAM. A 14B model in bf16 instead of 7B — 27.6 GiB of weights
across two 23 GiB cards.

**Lose:** both GPU nodes pinned to one workload. No NCCL benchmarking or second inference
server while it runs. **Stopping either node takes inference down.** Throughput does not
improve — pipeline bubbles mean similar or slightly worse tokens/s; the gain is model
capacity, not speed.

---

# Part 1 — Model to S3 first

Each Ray worker loads its own layer shard, so **both nodes need the full model files on
disk**. Downloading 42 GB twice from HuggingFace is slow; downloading once and syncing via
the S3 gateway endpoint runs at ~180 MB/s.

Measured: download 15–20 min, tar to S3 2m18s, restore on the second node 4m28s.

## 1.1 Download on GPU1

### [CP]

```bash
kubectl -n default run hf-download --restart=Never \
  --image=vllm/vllm-openai:v0.26.0 \
  --overrides='{
    "spec": {
      "nodeSelector": {"kubernetes.io/hostname": "ip-172-31-65-76.ec2.internal"},
      "tolerations": [{"key":"nvidia.com/gpu","operator":"Exists","effect":"NoSchedule"}],
      "containers": [{
        "name":"dl",
        "image":"vllm/vllm-openai:v0.26.0",
        "command":["sh","-c","export HF_HOME=/mnt/models/hf && hf download Qwen/Qwen2.5-14B-Instruct && du -sh /mnt/models/hf"],
        "volumeMounts":[{"name":"models","mountPath":"/mnt/models"}]
      }],
      "volumes":[{"name":"models","hostPath":{"path":"/mnt/models","type":"Directory"}}]
    }
  }'

kubectl logs -f hf-download
kubectl delete pod hf-download
```

**`huggingface-cli` is deprecated and no longer functional — use `hf`.** Also omit `-it`;
there is no TTY and `kubectl run` fails with "container did not allocate one".

Result: `/mnt/models/hf` at **42 GB** (both the 7B and 14B caches).

## 1.2 Push to S3

### [GPU1]

```bash
du -sh /mnt/models/hf
set -o pipefail
time tar -cf - -C /mnt/models hf | aws s3 cp - s3://webkaya-lab-models/hf-cache-14b.tar
echo "exit: $?"
aws s3 ls s3://webkaya-lab-models/ --human-readable
```

**`set -o pipefail` is not optional.** A failed `tar` otherwise produces a
successful-looking tiny object.

Expect ~41.7 GiB. **Keep `hf-cache.tar` (7B).** It is the rollback path and an eval
variable — every incident before this change was diagnosed by the 7B, so comparison needs
it available. Storage is ~$1.30/month for both.

## 1.3 Restore on GPU2

### [GPU2]

```bash
df -h /mnt/models
time aws s3 cp s3://webkaya-lab-models/hf-cache-14b.tar - | tar -xf - -C /mnt/models
du -sh /mnt/models/hf
chmod -R 777 /mnt/models/hf
```

**STOP.** Both nodes must report the same `du -sh` figure. A partial model on one node
produces a Ray worker that fails during weight loading with an unhelpful error.

## 1.4 Update the restore units

On **both** GPU nodes:

```bash
sed -i 's|hf-cache.tar|hf-cache-14b.tar|' /usr/local/bin/restore-models.sh
grep hf-cache /usr/local/bin/restore-models.sh
```

**This now matters more than before.** With PP, a stop/start requires 41.7 GiB restored on
*both* nodes before Ray can start.

---

# Part 2 — Free the GPUs

### [CP]

```bash
kubectl delete deploy vllm -n default
kubectl delete svc vllm -n default
kubectl wait --for=delete pod -l app=vllm --timeout=180s

kubectl get nodes -o custom-columns=NAME:.metadata.name,GPU:.status.allocatable.'nvidia\.com/gpu'
kubectl get pods -A -o wide | grep -iE 'nccl|mpi|gpu-check' || echo "no other GPU consumers"
```

**The agent depends on vLLM.** With it removed, `/diagnose` returns a connection error.
Expected, and itself the finding from catalogue case 8: the agent cannot diagnose the
failure of its own dependency.

Langfuse runs on GPU2 but uses **CPU and memory only** — it coexists. Watch memory: GPU2
has 16 GB, Langfuse limits sum to ~7 GB, and the Ray worker needs several GB to stage
weights. If the worker OOMs during load, scale Langfuse to zero for the duration.

---

# Part 3 — Deploy

Apply `vllm-pipeline-parallel.yaml`.

```bash
grep -Pn '\t' vllm-pipeline-parallel.yaml && echo TABS || echo clean
kubectl apply -f vllm-pipeline-parallel.yaml
```

## 3.1 The settings that matter

**`publishNotReadyAddresses: true` on the headless Service.** Without it there is a
three-way deadlock: the head waits for the worker's GPU, the worker waits for DNS to
resolve `ray-head`, and DNS excludes the head because it is not `Ready` — and it is not
Ready because it is waiting for the worker. Nothing errors; all three sit there. This is
the single most important line in the manifest.

**Headless Service (`clusterIP: None`).** Ray needs the actual pod IP; a virtual ClusterIP
breaks GCS registration.

**Explicit `--object-manager-port=8076` and `--node-manager-port=8077`.** Ray otherwise
picks random ports, which no Service can expose.

**`--node-ip-address=$(hostname -i)`.** Without it Ray sometimes selects the wrong
interface in a pod and the worker registers an address the head cannot reach.

**`NCCL_SOCKET_IFNAME=eth0`**, not `ens5`. Ray pods use the Cilium overlay. Wrong value
means ranks bootstrap and then hang with no error.

**`VLLM_HOST_IP` from the downward API** — vLLM uses it for its own distributed setup and
guesses wrong in pods.

**`enableServiceLinks: false`** on the head, because the Service is named `vllm` and would
otherwise inject `VLLM_PORT` as a URI. Same trap as the single-GPU deployment.

**`--distributed-executor-backend ray`** — `mp` is single-node only.

**`/dev/shm` as memory-backed `emptyDir`** — Ray's object store and vLLM both need it; the
64 MB container default is far too small.

## 3.2 Watch the worker first

```bash
kubectl logs -f deploy/ray-worker
```

Expect: `ray 2.40.0` → `GCS reachable` → `ray start` output, then it blocks. Blocking is
correct.

If it loops on `waiting (N)`, DNS is not resolving `ray-head`:

```bash
kubectl get endpoints ray-head -o wide
kubectl run dnstest --rm -i --restart=Never --image=busybox:1.36 -- \
  nslookup ray-head.default.svc.cluster.local
```

Empty endpoints means `publishNotReadyAddresses` is missing.

## 3.3 Then the head

```bash
kubectl logs -f deploy/vllm
```

The sequence:

```
ray 2.40.0
=== starting ray head, node-ip 10.244.2.58 ===
Ray runtime started.
=== waiting for 2 GPUs in the cluster ===
  nodes=1 gpus=1.0        ← worker not yet joined
  nodes=2 gpus=2.0        ← joined
cluster ready
=== starting vLLM with pipeline_parallel_size=2 ===
Loading safetensors checkpoint shards: 100% | 8/8 [00:34<00:00]
Application startup complete.
```

**STOP at `nodes=2 gpus=2.0`.** The head exits with a clear message after 15 minutes if the
worker never joins, rather than hanging.

**Expected noise:** `WARNING [ray_utils.py] Tensor parallel size (2) exceeds available GPUs
(1)`. vLLM's Ray helper reports `world_size` there, not TP. The config line above it
correctly reads `tensor_parallel_size=1, pipeline_parallel_size=2`. Ignore it.

Weight loading took **34 seconds** — both nodes read shards from local NVMe in parallel.
The S3 pre-sync in Part 1 is what makes this fast.

---

# Part 4 — Verify the split

This is the check that proves PP is working rather than silently falling back.

```bash
kubectl logs deploy/vllm | grep -E 'Worker_PP[01].*for weight'
```

Want two lines, one per worker, each showing **13.79 GiB for weight**. Different pod IPs
confirm different nodes:

```
(Worker_PP0 pid=592)                    13.79 GiB for weight  ← GPU1
(Worker_PP1 pid=288, ip=10.244.3.128)   13.79 GiB for weight  ← GPU2
```

Or from DCGM:

```bash
kubectl -n monitoring get --raw \
  "/api/v1/namespaces/monitoring/services/kps-kube-prometheus-stack-prometheus:9090/proxy/api/v1/query?query=DCGM_FI_DEV_FB_USED" \
  | python3 -c "
import sys,json
for r in json.load(sys.stdin)['data']['result']:
    print(' ', r['metric'].get('Hostname','?'), int(r['value'][1]), 'MiB')
"
```

Both should show ~19–20 GB used.

## 4.1 KV cache is asymmetric

```
Worker_PP0  4.56 GiB KV cache   (head — also runs the API server and scheduler)
Worker_PP1  5.82 GiB KV cache
```

Effective context capacity is bounded by the smaller. vLLM suggests
`--kv-cache-memory=4204576666` to make it explicit. Not worth changing unless you hit
context limits.

## 4.2 Functional test

```bash
KEY=$(kubectl get secret vllm-api-key -o jsonpath='{.data.key}' | base64 -d)

kubectl run curl --rm -i --restart=Never --image=curlimages/curl -- \
  curl -s http://vllm.default.svc:8000/v1/chat/completions \
  -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"model":"Qwen/Qwen2.5-14B-Instruct","messages":[{"role":"user","content":"In one sentence: what is pipeline parallelism?"}],"max_tokens":60}'
```

The response `system_fingerprint` reads `vllm-0.26.0-pp2-...` — the `pp2` confirms the
topology.

## 4.3 Point the agent at it

```bash
kubectl set env deploy/sre-agent MODEL_NAME=Qwen/Qwen2.5-14B-Instruct
kubectl rollout status deploy/sre-agent --timeout=400s
kubectl get --raw "/api/v1/namespaces/default/services/sre-agent:8080/proxy/promptversion"
```

**Wait 5 minutes before diagnosing.** The agent restart spikes CPU on a 2 vCPU node and
that confound has invalidated three eval runs.

---

# Part 5 — Benchmarking caveat

TTFT measured with a short loadgen prompt is **not comparable** to TTFT from a `/diagnose`
call with a ~3,000-token prompt. Measured here:

```
14B, short prompt   TTFT p95 0.24 s
7B,  /diagnose      TTFT p95 2.35 s
```

Those numbers must not appear side by side in a results table. To compare models fairly,
measure both under the same prompt shape — or take TTFT from actual `/diagnose` runs only.

---

# Part 6 — Operations

## Stop and start

```bash
aws ec2 stop-instances --region us-east-1 --instance-ids <gpu-1> <gpu-2>
aws ec2 start-instances --region us-east-1 --instance-ids <gpu-1> <gpu-2>
```

**Both nodes must come back before inference works.** On start:

1. `prepare-instance-store.service` reformats and mounts the NVMe
2. `restore-models.service` pulls 41.7 GiB from S3 (~4-5 min per node)
3. Ray worker joins, head starts vLLM
4. Weight loading, ~35 s

Roughly 10 minutes end to end, versus 2 minutes for the single-GPU 7B. **PP removes the
ability to stop one GPU node independently.**

## Rollback to single-GPU 7B

```bash
kubectl delete -f vllm-pipeline-parallel.yaml
# on both GPU nodes:
sed -i 's|hf-cache-14b.tar|hf-cache.tar|' /usr/local/bin/restore-models.sh
# reapply the single-GPU manifest from gpu-phase-commands.md §8.1
kubectl set env deploy/sre-agent MODEL_NAME=Qwen/Qwen2.5-7B-Instruct
```

Keep the 7B tar in S3 for exactly this.

## Ray diagnostics

```bash
kubectl exec deploy/vllm -- ray status
kubectl exec deploy/vllm -- python3 -c "import ray; ray.init(address='auto'); print(ray.cluster_resources())"
kubectl port-forward deploy/vllm 8265:8265    # Ray dashboard
```

---

# Part 7 — Gotchas

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | `Failed to import Ray: No module named 'ray'` | `vllm/vllm-openai` does not ship Ray | `pip install ray[default]` at container start, or build an image |
| 2 | KubeRay worker stuck `Init:0/1` | injected `wait-gcs-ready` runs `ray health-check`; no Ray in image | abandon KubeRay for this setup |
| 3 | **Worker loops on "waiting for GCS", head loops on `nodes=1`** | headless Service excludes the not-Ready head from DNS; three-way deadlock | `publishNotReadyAddresses: true` |
| 4 | Worker registers an unreachable address | Ray picked the wrong interface | `--node-ip-address=$(hostname -i)` |
| 5 | NCCL hangs after Ray joins | `NCCL_SOCKET_IFNAME` set to `ens5` | `eth0` for pod networking |
| 6 | `huggingface-cli` prints a deprecation notice and exits | renamed | use `hf download` |
| 7 | `kubectl run` fails "container did not allocate a TTY" | `-it` with a non-interactive command | drop `-it` |
| 8 | `Tensor parallel size (2) exceeds available GPUs (1)` | vLLM logs `world_size` under a TP label | cosmetic; check the config line |
| 9 | Only one GPU shows memory used | PP not splitting | grep for two `Worker_PP*.*for weight` lines |
| 10 | S3 tar is a few KB | `tar` failed inside a pipe | `set -o pipefail` |
| 11 | Weight load fails on the worker only | model incomplete on that node | compare `du -sh` on both |
| 12 | Head restarts and reloads everything | any pod restart reloads 27.6 GiB | ~35 s from warm cache; not a hang |

**Pattern:** #3 is the fourth readiness/ordering deadlock in this build — after
`prepare-instance-store` versus kubelet, cert-manager versus DNS caching, and Langfuse web
versus Postgres. In every case the components were correct and the *ordering semantics*
were wrong, and in every case nothing errored.

---

# Reference

```
Model              Qwen/Qwen2.5-14B-Instruct, bf16
Weights            27.6 GiB total, 13.79 GiB per GPU
KV cache           4.56 GiB (PP0) + 5.82 GiB (PP1)
Parallelism        pipeline-parallel-size 2, distributed-executor-backend ray
Ray                2.40.0, installed at container start
GPUs               2 × A10G 23 GiB, ~46 GiB pooled
Interconnect       TCP over Cilium overlay, MTU 1370, same AZ (~100 µs)
Per-token transfer ~10 KB hidden state, one hop

Head               ip-172-31-65-76   pod label app=ray-head, also serves :8000
Worker             ip-172-31-79-247  pod label app=ray-worker, also hosts Langfuse (CPU)
Services           ray-head (headless, publishNotReadyAddresses) — 6379/10001/8265/8076/8077
                   vllm (ClusterIP) — 8000
S3                 hf-cache-14b.tar 41.7 GiB   |   hf-cache.tar 14.2 GiB (7B rollback)

Weight load        34 s from local NVMe, both nodes in parallel
Cold start total   ~10 min after a stop/start (includes S3 restore on both nodes)
```

**Open items**

- Both GPU nodes pinned; no NCCL benchmarking while PP runs
- Stopping either node takes inference down
- Langfuse and the Ray worker share GPU2's 16 GB of system memory
- KV cache asymmetry not tuned
- `pip install ray` at every pod start adds ~60-90 s; an image would remove it
