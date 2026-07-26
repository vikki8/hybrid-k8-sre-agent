# Gateway API + cert-manager + public HTTPS

Durable HTTPS endpoints for Grafana, the SRE agent, Hubble UI and the Chaos dashboard,
replacing `kubectl port-forward`.

**Conventions:** `[CP]` = control plane as root, `[CONSOLE]` = AWS console,
`[GODADDY]` = GoDaddy DNS panel, **STOP** = verify before continuing.

Every step below was executed and corrected against a real build. Part 11 lists what went
wrong.

---

# Part 0 — The design, and why

## HTTP-01, not DNS-01

Delegating `lab.webkaya.com` to Route 53 for the DNS-01 solver is only necessary for
**wildcard** certificates. For a handful of named hosts, HTTP-01 is simpler and removes:

- a Route 53 hosted zone (~$0.50/mo)
- NS delegation from GoDaddy, and the propagation wait
- IAM credentials or IRSA for cert-manager
- raising the IMDS hop limit so pods can reach the instance role

What HTTP-01 needs instead: a public A record per hostname, and **port 80 reachable from
the internet** so Let's Encrypt can fetch the challenge token.

Switch to DNS-01 later if you want `*.lab.webkaya.com`.

## Exposing the Gateway without a cloud load balancer

Cilium creates a Service named `cilium-gateway-<name>` of type `LoadBalancer`. This is a
self-managed kubeadm cluster with **no cloud controller manager**, so nothing assigns an
external IP and the Service stays `<pending>` forever. The Gateway then reports
`Programmed: False / AddressNotAssigned` and no listener is programmed.

**Do not patch `spec.externalIPs`.** Cilium's gateway controller owns that Service and
reconciles the change away — `kubectl patch` reports success and the value silently
disappears. That was the first approach tried here and it does not work.

The supported mechanism is **Cilium LB-IPAM**: a `CiliumLoadBalancerIPPool` whose
`serviceSelector` matches the gateway Service. Cilium assigns an address and populates
`status.loadBalancer.ingress`, which is what `AddressNotAssigned` is actually waiting on.

```
Internet → 35.173.99.149:443  (Elastic IP)
         → 172.31.27.239:443  (DNAT by AWS)
         → LB-IPAM address on the gateway Service
         → Cilium Envoy → HTTPRoute → backend
```

Assigning the node's own private IP looks alarming but is safe: Cilium only intercepts
the Service's ports (80 and 443), the host has no listener on either, and traffic already
arrives at that address via the Elastic IP. There is no ARP or routing ambiguity as there
would be on a physical LAN.

## Hostnames

| Host | Backend | Auth |
|---|---|---|
| `grafana.lab.webkaya.com` | `kps-grafana.monitoring:80` | Grafana login |
| `agent.lab.webkaya.com` | `sre-agent.default:8080` | **none** |
| `hubble.lab.webkaya.com` | `hubble-ui.kube-system:80` | **none** |
| `chaos.lab.webkaya.com` | `chaos-dashboard.chaos-mesh:2333` | **none** |

`vllm` and `pgvector` stay cluster-internal deliberately. See Part 9 before leaving any of
this reachable.

---

# Part 1 — DNS

### [GODADDY] webkaya.com → DNS → add four A records

| Type | Name | Value | TTL |
|---|---|---|---|
| A | `grafana.lab` | `35.173.99.149` | 600 |
| A | `agent.lab` | `35.173.99.149` | 600 |
| A | `hubble.lab` | `35.173.99.149` | 600 |
| A | `chaos.lab` | `35.173.99.149` | 600 |

GoDaddy appends the domain, so `grafana.lab` becomes `grafana.lab.webkaya.com`.

### [CP] verify before continuing

```bash
for h in grafana agent hubble chaos; do
  printf "%-8s " "$h"
  dig +short ${h}.lab.webkaya.com @8.8.8.8 | tr '\n' ' '
  echo
done
```

**STOP.** All four must return the Elastic IP. Let's Encrypt validates against public DNS;
if it does not resolve, issuance fails and burns rate limit.

---

# Part 2 — Security group

### [CONSOLE] add two inbound rules

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | `0.0.0.0/0` |
| HTTPS | TCP | 443 | `0.0.0.0/0` (tighten later — Part 9) |

**Port 80 must be open to the world, not to your IP.** Let's Encrypt validates from its own
servers in multiple regions. Scoping it to a `/32` fails validation, and it must stay open
for renewals every 60 days.

---

# Part 3 — Gateway API CRDs

**Install the CRDs before enabling Gateway API in Cilium.** Enabling it first leaves the
operator's reconciler failing on missing types.

Check the version your Cilium expects — this changes between releases:

```
https://docs.cilium.io/en/v1.19/network/servicemesh/gateway-api/gateway-api/
```

### [CP]

```bash
GWAPI=v1.3.0    # replace with the version the docs above specify

kubectl apply --server-side -f \
  https://github.com/kubernetes-sigs/gateway-api/releases/download/${GWAPI}/experimental-install.yaml

kubectl get crd | grep gateway.networking
```

**Use the experimental channel, not standard.** Cilium's Gateway controller has
historically required `TLSRoute` to be present; with standard-channel CRDs only, the
Gateway can sit at `Programmed: Unknown / Waiting for controller` indefinitely with only
oblique errors in the operator log.

Want: `gatewayclasses`, `gateways`, `httproutes`, `referencegrants`, `tlsroutes`,
`grpcroutes`.

---

# Part 4 — Enable Gateway API in Cilium

### [CP]

```bash
helm upgrade cilium cilium/cilium --version 1.19.6 \
  --namespace kube-system \
  --reuse-values \
  --set gatewayAPI.enabled=true \
  --set l7Proxy=true \
  --set rollOutCiliumPods=true
```

**`--reuse-values` is mandatory** or you lose `kubeProxyReplacement`, `MTU=1420`,
`k8sServiceHost`, IPAM mode and Hubble.

## 4.1 Restart the operator — this step is not optional

`rollOutCiliumPods=true` restarts the **agents only**. The operator keeps running with
pre-upgrade configuration, so it never creates the `CiliumEnvoyConfig` and
`CiliumClusterwideEnvoyConfig` CRDs that Gateway API requires. Every agent then blocks
at startup:

```
Still waiting for Cilium Operator to register CRDs
CRDs=[crd:ciliumenvoyconfigs.cilium.io crd:ciliumclusterwideenvoyconfigs.cilium.io]
```

Meanwhile `cilium status` reports `Operator: OK` — it is running, just stale.

```bash
kubectl -n kube-system rollout restart deploy/cilium-operator
kubectl -n kube-system rollout status deploy/cilium-operator --timeout=180s

sleep 25
kubectl get crd | grep -E 'ciliumenvoyconfig|ciliumclusterwideenvoyconfig'
```

Both must appear. The waiting agents then proceed within seconds.

```bash
kubectl -n kube-system rollout status ds/cilium --timeout=300s
cilium status --wait
kubectl get gatewayclass
```

Want all agents Ready and `cilium` GatewayClass `ACCEPTED: True`.

**Diagnostic tip:** compare the operator's startup log timestamp against the time you ran
the upgrade. If the operator started *before* the upgrade, it is stale regardless of what
the status summary says.

## 4.2 Confirm nothing was lost

```bash
kubectl -n kube-system get cm cilium-config \
  -o jsonpath='mtu={.data.mtu}{"\n"}kube-proxy-replacement={.data.kube-proxy-replacement}{"\n"}enable-gateway-api={.data.enable-gateway-api}{"\n"}enable-envoy-config={.data.enable-envoy-config}{"\n"}ipam={.data.ipam}{"\n"}k8s-service-host={.data.k8s-service-host}{"\n"}'
```

Want `mtu=1420`, `kube-proxy-replacement=true`, `enable-gateway-api=true`,
`enable-envoy-config=true`, `ipam=kubernetes`.

**`mtu=1420` is the critical one.** Wrong, and pod traffic to the on-prem worker breaks
silently for large payloads while small requests keep working.

**The Cilium agent roll disrupts the datapath briefly per node.** Existing eBPF programs
stay loaded while an agent restarts, so pod networking survives; Hubble goes down for the
duration.

---

# Part 5 — cert-manager

### [CP]

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set crds.enabled=true \
  --set config.enableGatewayAPI=true \
  --set resources.requests.cpu=20m \
  --set resources.requests.memory=64Mi \
  --set resources.limits.memory=256Mi \
  --set webhook.resources.limits.memory=128Mi \
  --set cainjector.resources.limits.memory=256Mi

kubectl -n cert-manager rollout status deploy/cert-manager --timeout=180s
kubectl -n cert-manager get pods
```

`config.enableGatewayAPI=true` grants the RBAC and enables the `gatewayHTTPRoute` solver
plus the gateway-shim that auto-creates Certificates from Gateway annotations. On older
charts the equivalent is
`--set "extraArgs={--feature-gates=ExperimentalGatewayAPISupport=true}"`.

Three pods: controller, webhook, cainjector.

## 5.1 Issuers — staging first

**Always validate with staging.** Let's Encrypt allows 5 failed validations per hostname
per hour and 50 certificates per domain per week. A misconfiguration burns that quickly
and there is no way to reset it.

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    email: CHANGE-ME@example.com
    privateKeySecretRef:
      name: letsencrypt-staging-key
    solvers:
      - http01:
          gatewayHTTPRoute:
            parentRefs:
              - name: lab
                namespace: default
                kind: Gateway
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: CHANGE-ME@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
      - http01:
          gatewayHTTPRoute:
            parentRefs:
              - name: lab
                namespace: default
                kind: Gateway
EOF

kubectl get clusterissuer
```

Set a real email — Let's Encrypt sends expiry warnings there.

Both show `Ready: False` until the Gateway exists. Expected.

---

# Part 6 — Gateway

### [CP]

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: lab
  namespace: default
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-staging
spec:
  gatewayClassName: cilium
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All
    - name: grafana-https
      protocol: HTTPS
      port: 443
      hostname: grafana.lab.webkaya.com
      allowedRoutes:
        namespaces:
          from: All
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: grafana-tls
    - name: agent-https
      protocol: HTTPS
      port: 443
      hostname: agent.lab.webkaya.com
      allowedRoutes:
        namespaces:
          from: All
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: agent-tls
    - name: hubble-https
      protocol: HTTPS
      port: 443
      hostname: hubble.lab.webkaya.com
      allowedRoutes:
        namespaces:
          from: All
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: hubble-tls
    - name: chaos-https
      protocol: HTTPS
      port: 443
      hostname: chaos.lab.webkaya.com
      allowedRoutes:
        namespaces:
          from: All
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: chaos-tls
EOF

kubectl get gateway lab -o wide
```

The `cert-manager.io/cluster-issuer` annotation makes the gateway-shim create a
`Certificate` per HTTPS listener automatically. The HTTP listener is required — HTTP-01
challenges arrive on port 80.

At this point expect `PROGRAMMED: False`, listeners reporting
`Invalid CertificateRef, Secret "grafana-tls" not found`, and the HTTP listener
`Accepted: True`. All normal — the secrets do not exist yet.

## 6.1 Assign an address with LB-IPAM

```bash
kubectl get svc cilium-gateway-lab -n default
```

`EXTERNAL-IP` will be `<pending>`.

Confirm the labels Cilium put on the Service, so the selector matches:

```bash
kubectl get svc cilium-gateway-lab -n default -o jsonpath='{.metadata.labels}' | python3 -m json.tool
```

Expect `io.cilium.gateway/owning-gateway: lab` and
`gateway.networking.k8s.io/gateway-name: lab`.

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: cilium.io/v2
kind: CiliumLoadBalancerIPPool
metadata:
  name: gateway-pool
spec:
  blocks:
    - cidr: 172.31.27.239/32
  serviceSelector:
    matchLabels:
      io.cilium.gateway/owning-gateway: lab
EOF

sleep 20
kubectl get ciliumloadbalancerippool
kubectl get svc cilium-gateway-lab -n default
kubectl get gateway lab -o wide
```

Want an `EXTERNAL-IP` on the Service and **`PROGRAMMED: True`** on the Gateway.

Use `cilium.io/v2`. `v2alpha1` still applies but warns about deprecation.

Verify the listener answers:

```bash
curl -sv --max-time 5 http://172.31.27.239/ 2>&1 | tail -4
```

Want `server: envoy`. An empty 404 response is correct for a request with no matching
hostname — the header is the proof.

**Note:** with kube-proxy replacement, `ss -tlnp | grep :80` shows **nothing** even when
this works. Cilium handles the address in eBPF rather than with a socket listener, so the
absence of a listener is not evidence of a problem.

## 6.2 Sequencing matters

The dependency chain is strictly ordered, and getting it wrong looks like a certificate
problem when it is an addressing problem:

```
Cilium agents Ready
  → operator restarted, Envoy CRDs exist
    → GatewayClass Accepted
      → Gateway created
        → LB-IPAM assigns address → Programmed: True
          → port 80 answers
            → HTTP-01 challenges succeed
              → certificates issue
                → HTTPS listeners become valid
```

Certificates cannot issue while the Gateway has no address, because Let's Encrypt cannot
reach port 80.

---

# Part 7 — HTTPRoutes

### [CP]

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: grafana
  namespace: monitoring
spec:
  parentRefs:
    - name: lab
      namespace: default
      sectionName: grafana-https
  hostnames: ["grafana.lab.webkaya.com"]
  rules:
    - backendRefs:
        - name: kps-grafana
          port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: sre-agent
  namespace: default
spec:
  parentRefs:
    - name: lab
      namespace: default
      sectionName: agent-https
  hostnames: ["agent.lab.webkaya.com"]
  rules:
    - backendRefs:
        - name: sre-agent
          port: 8080
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: hubble-ui
  namespace: kube-system
spec:
  parentRefs:
    - name: lab
      namespace: default
      sectionName: hubble-https
  hostnames: ["hubble.lab.webkaya.com"]
  rules:
    - backendRefs:
        - name: hubble-ui
          port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: chaos-dashboard
  namespace: chaos-mesh
spec:
  parentRefs:
    - name: lab
      namespace: default
      sectionName: chaos-https
  hostnames: ["chaos.lab.webkaya.com"]
  rules:
    - backendRefs:
        - name: chaos-dashboard
          port: 2333
EOF

kubectl get httproute -A
kubectl describe gateway lab | grep -i 'attached routes'
```

Each HTTPRoute lives in the same namespace as its backend, so no `ReferenceGrant` is
needed. If you later route *across* namespaces you will see `ResolvedRefs: False` with
`RefNotPermitted`, and the fix is a `ReferenceGrant` in the target namespace.

---

# Part 8 — Certificates

```bash
kubectl get certificate -A
kubectl get challenge -A
kubectl get order -A
```

Staging issuance takes 1–3 minutes. `kubectl get challenge -A` returning
`No resources found` **after** the certificates are Ready means the challenges completed
and were cleaned up — that is success, not absence.

If a challenge sticks:

```bash
kubectl describe challenge -A | grep -A6 Reason
kubectl -n cert-manager logs deploy/cert-manager --tail=40
```

Verify the ACME path independently:

```bash
curl -s -o /dev/null -w '%{http_code}\n' --max-time 10 \
  http://grafana.lab.webkaya.com/.well-known/acme-challenge/test
```

`404` is success — it proves the request reached the gateway.

`optimistic locking` and `re-queuing item` messages in cert-manager logs are normal retry
chatter, not errors.

## 8.1 Verify staging

```bash
curl -sv --max-time 10 https://grafana.lab.webkaya.com/ 2>&1 | grep -iE 'issuer|subject|SSL|certificate'
```

**Expect a certificate trust error.** Let's Encrypt staging is deliberately untrusted;
seeing `SEC_E_UNTRUSTED_ROOT` (Windows) or `unable to get local issuer certificate`
(Linux) means TLS termination and routing both work. That error is the pass condition.

## 8.2 Switch to production

Only once staging issues cleanly for all four:

```bash
kubectl annotate gateway lab -n default \
  cert-manager.io/cluster-issuer=letsencrypt-prod --overwrite

kubectl delete secret grafana-tls agent-tls hubble-tls chaos-tls -n default
kubectl delete certificate grafana-tls agent-tls hubble-tls chaos-tls -n default

kubectl get certificate -A -w
```

Deleting both the secrets and the Certificate objects forces the shim to recreate them
against production.

```bash
for h in grafana agent hubble chaos; do
  printf "%-8s " "$h"
  curl -s -o /dev/null -w '%{http_code} verify=%{ssl_verify_result}\n' \
    --max-time 10 https://${h}.lab.webkaya.com/
done
```

`verify=0` means a trusted certificate.

---

# Part 9 — Authentication. Do not skip this.

**Three of these four endpoints are now on the public internet with no authentication:**

- `agent.lab.webkaya.com` — exposes the cluster's full signal set; `/diagnose` costs GPU
  time on every request
- `hubble.lab.webkaya.com` — full network flow visibility
- `chaos.lab.webkaya.com` — **can inject faults and kill pods**, because the dashboard runs
  with `securityMode: false`

Grafana has its own login. The other three do not.

The minimum viable fix, and the one that costs nothing:

```
[CONSOLE] Security groups → edit inbound rules
  TCP 443 → change source from 0.0.0.0/0 to <your IP>/32 or your ISP block
  TCP 80  → LEAVE at 0.0.0.0/0        (ACME renewals need it every 60 days)
  TCP 3000 → delete                    (Grafana is behind the gateway now)
```

Certificates still renew because port 80 stays open; the dashboards are not publicly
reachable.

On a rotating residential IP this rule needs periodic updating, and Session Manager is
your way in regardless. Durable alternatives, in increasing order of effort: a
CiliumNetworkPolicy allowing only the WireGuard subnet and reaching the dashboards through
the tunnel; or an OAuth proxy in front of the gateway.

**Do not leave the Chaos Mesh dashboard publicly reachable.**

---

# Part 10 — Verify and clean up

```bash
echo "=== gateway ==="
kubectl get gateway lab -o wide
kubectl get svc cilium-gateway-lab -n default

echo "=== routes ==="
kubectl get httproute -A

echo "=== certs ==="
kubectl get certificate -A

echo "=== endpoints ==="
for h in grafana agent hubble chaos; do
  printf "%-8s " "$h"
  curl -s -o /dev/null -w '%{http_code}\n' --max-time 10 https://${h}.lab.webkaya.com/
done
```

Retire the port-forwards:

```bash
pkill -f "kubectl port-forward"
curl -s https://agent.lab.webkaya.com/readyz | python3 -m json.tool
```

---

# Part 11 — Gotchas

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | Gateway stuck `Programmed: Unknown`, "Waiting for controller" | standard-channel CRDs missing TLSRoute | install experimental channel |
| 2 | **Agents stuck `0/1 Running`, "Still waiting for Cilium Operator to register CRDs"** | `rollOutCiliumPods` restarts agents, not the operator; operator kept stale config | `kubectl -n kube-system rollout restart deploy/cilium-operator` |
| 3 | `cilium status` says `Operator: OK` while agents blame the operator | operator is running, just stale | compare operator start time to upgrade time |
| 4 | MTU or kube-proxy settings lost | `helm upgrade` without `--reuse-values` | re-apply full values, verify `cilium-config` |
| 5 | `cilium-gateway-lab` EXTERNAL-IP `<pending>` forever | no cloud controller manager | `CiliumLoadBalancerIPPool` |
| 6 | **`kubectl patch svc ... externalIPs` reports success but the value is empty** | Cilium's gateway controller owns the Service and reverts external edits | use LB-IPAM, not externalIPs |
| 7 | `v2alpha1 CiliumLoadBalancerIPPool is deprecated` | old API version | use `cilium.io/v2` |
| 8 | Listeners report `Invalid CertificateRef` | secrets do not exist yet | expected before issuance |
| 9 | Certificates never issue | Gateway has no address, so port 80 is unreachable | fix addressing first (§6.2) |
| 10 | `ss -tlnp` shows nothing on 80/443 | eBPF handles the address, no socket listener | not a fault |
| 11 | Challenge stuck `pending` | port 80 not reachable, or DNS not propagated | `dig`, then curl the acme-challenge path |
| 12 | `No resources found` for challenges | they completed and were garbage collected | check certificates instead |
| 13 | Browser warns after issuance | staging issuer still annotated | switch to prod, delete secrets AND certificates |
| 14 | Rate limited by Let's Encrypt | tested against production | staging first, always |
| 15 | 404 from the gateway | hostname mismatch between listener and HTTPRoute | must match exactly |

**Pattern worth noting:** #2, #3 and #6 are all cases where a component reports success
while the detail contradicts it. The operator says OK while agents name it as the blocker;
`kubectl patch` says patched while the value is gone. When a summary and its detail
disagree, trust the detail.

---

# Part 12 — What this adds to the lab

Three new fault classes for the catalogue:

| Fault | Injection | Expected signal |
|---|---|---|
| Certificate expiry | delete the Secret, block port 80 | TLS failures, cert-manager errors |
| Gateway backend loss | scale a backend to 0 | 503 from the gateway, HTTPRoute status change |
| DNS failure | remove an A record | probe failures, **no cluster-side errors at all** |

The third is the interesting one. From inside the cluster everything looks healthy,
because the failure is entirely external. Worth a blackbox probe against the public
hostnames so it is observable at all:

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: public-endpoints
  namespace: monitoring
  labels:
    release: kps
spec:
  interval: 60s
  module: http_2xx
  prober:
    url: blackbox-prometheus-blackbox-exporter:9115
  targets:
    staticConfig:
      static:
        - https://grafana.lab.webkaya.com/login
        - https://agent.lab.webkaya.com/healthz
      labels:
        target_name: public-endpoint
EOF
```

That probe leaves the cluster, resolves public DNS, and returns through the gateway — so
it exercises DNS, the Elastic IP, the security group, TLS termination and routing in one
check. It is also the only signal that would catch a certificate about to expire or an A
record removed at the registrar.

---

# Reference

**Deployed**

```
Gateway API CRDs        experimental channel
Cilium                  gatewayAPI.enabled=true, l7Proxy=true, MTU 1420 preserved
cert-manager            ns cert-manager, config.enableGatewayAPI=true
ClusterIssuers          letsencrypt-staging, letsencrypt-prod (HTTP-01 via gateway)
Gateway                 default/lab, class cilium, 5 listeners
CiliumLoadBalancerIPPool gateway-pool → 172.31.27.239/32
HTTPRoutes              grafana, sre-agent, hubble-ui, chaos-dashboard
Certificates            grafana-tls, agent-tls, hubble-tls, chaos-tls
```

**Endpoints**

```
https://grafana.lab.webkaya.com   Grafana        (has auth)
https://agent.lab.webkaya.com     SRE agent      (NO AUTH)
https://hubble.lab.webkaya.com    Hubble UI      (NO AUTH)
https://chaos.lab.webkaya.com     Chaos Mesh     (NO AUTH — can kill pods)
```

**Ports**

```
80   0.0.0.0/0        must stay open for ACME renewal
443  <your IP>/32     scope this
```

**Open items**

- No authentication on three endpoints; security group scoping is the only control
- LB-IPAM pool uses the node's own IP; a secondary ENI address would be cleaner
- Certificates renew automatically at 60 days, but only if port 80 stays reachable
- No `public-endpoints` probe alert yet — add one so expiry is caught before it bites
