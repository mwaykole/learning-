# Tutorial 9: Canary Rollout with Traffic Splitting

> **Time**: 30 minutes  
> **Goal**: Deploy a model, roll out a new version with **canary** traffic, observe behavior, then **promote** or **roll back**.

---

## Before you start

- Kubernetes cluster with **KServe** and **Knative Serving** (canary traffic is implemented via Knative **Revisions** and **Route** weights).
- `kubectl` and optionally the **Knative CLI** (`kn`) for readable revision traffic columns.
- GCS access from the cluster for `gs://kfserving-examples/...` model URIs (or substitute your own bucket and paths).

```bash
export KSERVE_NS=kserve-canary-demo
kubectl create namespace "${KSERVE_NS}" 2>/dev/null || true
```

---

## How canary fits in

```mermaid
flowchart LR
    R[Service / Route 100%]
    R --> V1[Revision A stable]
    R2[Service / Route 80/20]
    R2 --> V1b[Revision A 80%]
    R2 --> V2[Revision B 20%]

    style R fill:#6366f1,stroke:#4f46e5,color:#fff
    style R2 fill:#8b5cf6,stroke:#6d28d9,color:#fff
    style V1 fill:#10b981,stroke:#059669,color:#fff
    style V1b fill:#10b981,stroke:#059669,color:#fff
    style V2 fill:#f59e0b,stroke:#d97706,color:#1f2937
```

`canaryTrafficPercent` on the **predictor** (and similarly on transformer/explainer) tells KServe what fraction of traffic should go to the **new candidate revision**, with the remainder pinned to the **last ready** revision.

---

## Step 1 — Deploy v1 (sklearn from gs://)

1. Save as `sklearn-v1.yaml`:

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-rollout
  namespace: kserve-canary-demo
spec:
  predictor:
    sklearn:
      protocolVersion: v2
      storageUri: "gs://kfserving-examples/models/sklearn/1.0/model"
```

2. Apply and wait until Ready:

```bash
kubectl apply -f sklearn-v1.yaml
kubectl wait --for=condition=Ready inferenceservice/sklearn-rollout -n "${KSERVE_NS}" --timeout=300s
```

---

## Step 2 — Verify v1 serves predictions

1. Resolve the internal **predictor** host (cluster DNS):

```bash
export PREDICTOR_HOST=$(kubectl get inferenceservice sklearn-rollout -n "${KSERVE_NS}" -o jsonpath='{.status.components.predictor.url}' | sed 's|http://||')
echo "${PREDICTOR_HOST}"
```

2. Send a v2 **infer** request from a short-lived pod (adjust JSON if you change protocol):

```bash
kubectl run -it --rm curl --restart=Never --image=curlimages/curl -- \
  curl -sS "http://${PREDICTOR_HOST}/v2/models/sklearn-rollout/infer" \
  -H "Content-Type: application/json" \
  -d '{"inputs":[{"name":"input-0","shape":[1,4],"datatype":"FP32","data":[5.1,3.5,1.4,0.2]}]}'
```

You should receive a JSON response with **outputs** (no HTTP errors).

---

## Step 3 — Add a new model version with `canaryTrafficPercent: 20`

1. Save as `sklearn-canary-20.yaml` (new `storageUri`, same `metadata.name`):

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-rollout
  namespace: kserve-canary-demo
spec:
  predictor:
    canaryTrafficPercent: 20
    sklearn:
      protocolVersion: v2
      storageUri: "gs://kfserving-examples/models/sklearn/iris"
```

2. Apply the update:

```bash
kubectl apply -f sklearn-canary-20.yaml
kubectl wait --for=condition=Ready inferenceservice/sklearn-rollout -n "${KSERVE_NS}" --timeout=300s
```

KServe creates a **new Revision** for the predictor while keeping the previous ready revision for the **80%** slice.

---

## Step 4 — Verify the traffic split

### 4a — `kn revision list` (recommended)

If you have `kn`:

```bash
kn revision list -n "${KSERVE_NS}" --service sklearn-rollout-predictor-default
```

You should see **two** revisions with traffic annotations such as **20%** on `latest` and **80%** on `prev` (wording may vary slightly by Knative version).  
If `--service` is unsupported in your `kn` version, run `kn revision list -n "${KSERVE_NS}"` and filter for `sklearn-rollout-predictor`.

### 4b — Loop requests and sample behavior

The HTTP response body may look similar across these two **iris** artifacts; trust the **`kn` traffic** row for the authoritative split, and use **metrics** from [Tutorial 8](08-monitoring.md) if you need request rates per revision.

From one ephemeral pod, send a burst of requests (passes the predictor host in as `HOST`):

```bash
kubectl run curl-loop -n "${KSERVE_NS}" --rm -i --restart=Never \
  --image=curlimages/curl \
  --env="HOST=${PREDICTOR_HOST}" \
  --command -- sh -c \
  'i=0; while [ "$i" -lt 40 ]; do i=$((i+1)); curl -sS "http://${HOST}/v2/models/sklearn-rollout/infer" -H "Content-Type: application/json" -d "{\"inputs\":[{\"name\":\"input-0\",\"shape\":[1,4],\"datatype\":\"FP32\",\"data\":[5.1,3.5,1.4,0.2]}]}"; echo; done'
```

Watch **two** replica sets or revisions in:

```bash
kubectl get pods -n "${KSERVE_NS}" -l serving.kserve.io/inferenceservice=sklearn-rollout -o wide
```

---

## Step 5 — Monitor the canary

1. **Conditions** on the `InferenceService`:

```bash
kubectl describe inferenceservice sklearn-rollout -n "${KSERVE_NS}"
```

Look for **RoutesReady**, **PredictorReady**, and any **rollout** messages.

2. **If Prometheus is available** (see [Tutorial 8](08-monitoring.md)), compare request rates and error ratios **by revision**:

```promql
sum(rate(revision_request_count{namespace="kserve-canary-demo"}[2m])) by (revision_name)
```

Exact metric names depend on your Knative/Prometheus setup—use **Metrics explorer** to locate `revision_*` series.

---

## Step 6 — Promote: send 100% to the new revision

1. Save `sklearn-promote-100.yaml`:

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-rollout
  namespace: kserve-canary-demo
spec:
  predictor:
    canaryTrafficPercent: 100
    sklearn:
      protocolVersion: v2
      storageUri: "gs://kfserving-examples/models/sklearn/iris"
```

```bash
kubectl apply -f sklearn-promote-100.yaml
kubectl wait --for=condition=Ready inferenceservice/sklearn-rollout -n "${KSERVE_NS}" --timeout=300s
```

2. After the new revision is stable, **remove** the canary field so future updates start from a clean baseline. Save `sklearn-stable-final.yaml`:

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-rollout
  namespace: kserve-canary-demo
spec:
  predictor:
    sklearn:
      protocolVersion: v2
      storageUri: "gs://kfserving-examples/models/sklearn/iris"
```

```bash
kubectl apply -f sklearn-stable-final.yaml
```

Confirm only one revision receives traffic (`kn revision list`).

---

## Step 7 — Rollback scenario: `canaryTrafficPercent: 0`

If metrics or errors look bad mid-rollout, pin **zero** traffic to the candidate so all requests go back to the **last ready** revision. Save `sklearn-canary-abort.yaml`:

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-rollout
  namespace: kserve-canary-demo
spec:
  predictor:
    canaryTrafficPercent: 0
    sklearn:
      protocolVersion: v2
      storageUri: "gs://kfserving-examples/models/sklearn/iris"
```

```bash
kubectl apply -f sklearn-canary-abort.yaml
```

Verify traffic via `kn revision list`, then fix the artifact or configuration before attempting canary again (or delete the `InferenceService` and reapply `sklearn-v1.yaml` to return cleanly to the 1.0 URI).

---

## Step 8 — Raw deployment mode (no built-in canary)

When KServe runs predictors in **Raw Kubernetes Deployment** mode, revisions and built-in **traffic splitting are not available** in the same way—`canaryTrafficPercent` on the predictor is wired for the **Knative** reconciler path.

**Options**:

- Switch the cluster / `InferenceService` deployment mode to **Knative** for native percentage rollouts.
- Use a **service mesh** (Istio, Linkerd) or an ingress/gateway that supports weighted routes across two **Services** or subsets.
- Use a progressive delivery controller (**Flagger**, **Argo Rollouts**) to manage canary analysis and promotion against Deployments.

```mermaid
flowchart TD
    K[Knative + KServe]
    R[Raw Deployment mode]
    K -->|built-in canaryTrafficPercent| OK[Unified rollouts]
    R -->|no revision split| Alt[Istio / Flagger / manual dual Service]

    style K fill:#10b981,stroke:#059669,color:#fff
    style R fill:#f87171,stroke:#dc2626,color:#fff
    style OK fill:#6366f1,stroke:#4f46e5,color:#fff
    style Alt fill:#f59e0b,stroke:#d97706,color:#1f2937
```

---

## Step 9 — Clean up

```bash
kubectl delete inferenceservice sklearn-rollout -n "${KSERVE_NS}" --ignore-not-found
rm -f sklearn-v1.yaml sklearn-canary-20.yaml sklearn-promote-100.yaml sklearn-stable-final.yaml sklearn-canary-abort.yaml
# kubectl delete namespace "${KSERVE_NS}"  # optional
```

---

## What You Learned

- How to **roll forward** an `InferenceService` while keeping a stable revision live.
- How **`canaryTrafficPercent`** maps to **Knative** traffic percentages.
- How to **promote** (100% then remove the field) and **abort** a canary (0%).
- Why **Raw** mode needs an **external** traffic-shaping layer for the same UX.

---

## Navigation

- **Previous**: [Tutorial 8: Set Up Monitoring for an InferenceService](08-monitoring.md)
- **Back to tutorial index**: [Tutorial index](README.md)
