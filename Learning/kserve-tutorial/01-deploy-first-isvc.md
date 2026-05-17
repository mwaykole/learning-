# Tutorial 1: Deploy Your First InferenceService

| | |
|---|---|
| **Time** | ~30 minutes |
| **Goal** | Deploy a real ML model on KServe, send predictions, and understand what KServe creates in the cluster |

**Prerequisites:** A working Kubernetes cluster, `kubectl` configured, and KServe installed (or access to a shared dev cluster). Basic familiarity with `kubectl`, YAML, and `curl`.

**Next:** [Tutorial 2: Add a New Field to a KServe CRD](02-add-crd-field.md)

---

## What you will learn

- How KServe connects **InferenceService** → **ServingRuntime** → **Pods** (init container + model server).
- How to inspect **Deployments**, **Services**, and **pod** layout for a predictor.
- How to call **REST V1** (`instances` / `predictions`) and **V2** (`/v2/models/.../infer`) APIs with `curl`.
- The **control-loop chain** from `kubectl apply` through the apiserver to the running pod.

---

## 1. Verify KServe is installed

Check that KServe CRDs exist:

```bash
kubectl get crd | grep kserve.io
```

You should see resources such as `inferenceservices.serving.kserve.io`, `clusterservingruntimes.serving.kserve.io`, etc.

Confirm KServe controller pods are running (namespace may be `kserve-system` or your vendor’s equivalent):

```bash
kubectl get pods -A | grep -E 'kserve|kserve-controller'
```

---

## 2. Inspect ServingRuntimes (how KServe picks a server image)

Cluster-scoped runtimes define which container image serves which model framework:

```bash
kubectl get clusterservingruntimes
kubectl get clusterservingruntimes kserve-sklearnserver -o yaml
```

For a namespaced runtime:

```bash
kubectl get servingruntime -A
```

**Takeaway:** Your `InferenceService` predictor references a **model format** and optional **runtime**; KServe resolves that to a **ServingRuntime** (cluster or namespace) and uses it when building the workload.

---

## 3. Create an `InferenceService` (sklearn + Iris)

Pick a namespace (example: `kserve-demo`):

```bash
kubectl create namespace kserve-demo
```

Create `sklearn-iris.yaml` (uses a public sample model; adjust `storageUri` if your cluster has no outbound access):

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-iris
  namespace: kserve-demo
spec:
  predictor:
    model:
      modelFormat:
        name: sklearn
      storageUri: "gs://kfserving-examples/models/sklearn/iris"
```

Apply:

```bash
kubectl apply -f sklearn-iris.yaml
```

---

## 4. Watch status until Ready

```bash
kubectl get inferenceservice sklearn-iris -n kserve-demo -w
```

When **READY** is `True`, note the **URL** column (or describe the resource for the full status):

```bash
kubectl describe inferenceservice sklearn-iris -n kserve-demo
```

If the URL is empty, your ingress layer may need DNS or a port-forward—see your platform docs. For many setups you get a host like `sklearn-iris-kserve-demo.example.com`.

---

## 5. Explore created resources

### 5.1 Deployment and ReplicaSet

Predictor workloads are typically named with a **predictor** suffix:

```bash
kubectl get deploy -n kserve-demo
kubectl describe deploy -n kserve-demo -l serving.kserve.io/inferenceservice=sklearn-iris
```

### 5.2 Service (ClusterIP / headless / knative—depends on deployment mode)

```bash
kubectl get svc -n kserve-demo
```

### 5.3 Pod: init container vs model server

```bash
kubectl get pods -n kserve-demo -l serving.kserve.io/inferenceservice=sklearn-iris -o wide
POD=$(kubectl get pod -n kserve-demo -l serving.kserve.io/inferenceservice=sklearn-iris -o jsonpath='{.items[0].metadata.name}')
kubectl get pod "$POD" -n kserve-demo -o jsonpath='{range .spec.initContainers[*]}{.name}{"\n"}{end}'
kubectl get pod "$POD" -n kserve-demo -o jsonpath='{range .spec.containers[*]}{.name}{": "}{.image}{"\n"}{end}'
```

You should see an **init container** (often named like `storage-initializer`) that downloads the model from `storageUri`, and the **main container** (often `kserve-container`) running the sklearn server image from the resolved **ServingRuntime**.

---

## 6. Send prediction requests with `curl`

Set variables for your environment (adjust host and scheme):

```bash
export HOST="sklearn-iris-kserve-demo.<your-domain>"   # from status/ingress
export SCHEME="https"   # or http for local / insecure clusters
```

### REST V1 (TensorFlow Serving-style JSON)

```bash
curl -k -s "${SCHEME}://${HOST}/v1/models/sklearn-iris:predict" \
  -H "Content-Type: application/json" \
  -d '{"instances": [[6.8, 2.8, 4.8, 1.4], [6.0, 3.4, 4.5, 1.6]]}'
```

### Open Inference Protocol (V2) — `/v2/.../infer`

```bash
curl -k -s "${SCHEME}://${HOST}/v2/models/sklearn-iris/infer" \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": [
      {
        "name": "input-0",
        "shape": [2, 4],
        "datatype": "FP32",
        "data": [6.8, 2.8, 4.8, 1.4, 6.0, 3.4, 4.5, 1.6]
      }
    ]
  }'
```

**Tip:** If auth or TLS is in the way, use port-forward to the predictor **Service** and call `localhost` with `http`.

---

## 7. Trace the end-to-end chain

This is the mental model KServe developers use daily.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#5B8DEF', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2E4A8F', 'lineColor': '#F4A259', 'secondaryColor': '#2EC4B6', 'tertiaryColor': '#E8F4F8'}}}%%
flowchart LR
  subgraph client["Client"]
    A[kubectl apply / curl]
  end
  subgraph cp["Control plane"]
    B[API server + etcd]
    C[Validating / mutating webhooks]
    D[KServe controller]
  end
  subgraph dp["Data plane"]
    E[Deployment / Knative Service]
    F[Pod]
    G[Init: storage download]
    H[Model server container]
  end

  A --> B
  B --> C
  C --> B
  B --> D
  D --> E
  E --> F
  F --> G
  G --> H
  A -.->|predict| H
```

| Step | What happens |
|------|----------------|
| **apply** | Resource persisted in **etcd** via API server. |
| **webhook** | Pod mutating webhook may inject storage init, volumes, GPU tweaks, etc. |
| **controller** | `InferenceService` reconciler creates/updates **Deployment** (or Knative **Service**), **Service**, **Ingress** / routes, status. |
| **workload** | Scheduler runs **Pod**; **init container** fetches the model; **model server** starts and becomes Ready. |
| **predict** | Traffic hits **Ingress** / mesh / gateway → **Service** → **Pod** on the inference HTTP port. |

The checked-in controller for `InferenceService` lives under  
`model-serving/kserve/pkg/controller/v1beta1/inferenceservice/controller.go` in this workspace.

---

## 8. Clean up

```bash
kubectl delete inferenceservice sklearn-iris -n kserve-demo
kubectl delete namespace kserve-demo
```

---

## 9. Experiments (optional stretch)

### 9.1 Explicit replicas (RawDeployment-style clusters)

If your cluster uses Kubernetes **Deployment** mode, try pinning replicas on the predictor (exact field names depend on your KServe version—check the CRD OpenAPI):

```yaml
spec:
  predictor:
    minReplicas: 2
    maxReplicas: 2
    model:
      modelFormat:
        name: sklearn
      storageUri: "gs://kfserving-examples/models/sklearn/iris"
```

Verify two ready pods (when HPA/autoscaling is not scaling them down).

### 9.2 RawDeployment

If your install is configured for **RawDeployment** (no Knative Service), compare:

- Resources: plain `Deployment` + `Service` vs Knative `Service`.
- Status conditions on the `InferenceService`.

See your platform’s “deployment mode” documentation and the `DeployConfig` / annotations used in your environment.

### 9.3 XGBoost sample

Swap `modelFormat` and `storageUri` to an XGBoost example from KServe docs; repeat pod and `curl` steps to see how **ServingRuntime** resolution changes the container image while the **InferenceService** shape stays familiar.

---

## Troubleshooting cheatsheet

| Symptom | What to check |
|---------|----------------|
| Init container errors | `kubectl logs POD -n NS -c storage-initializer` and storage credentials / network egress. |
| Image pull failures | Runtime image name, registry pull secrets, rate limits. |
| Not Ready | `kubectl describe isvc`, `kubectl describe pod`, events. |
| 404 on predict path | Model name in URL must match resource name / served model name for V2. |

You’re ready for CRD-level changes next: **[Tutorial 2](02-add-crd-field.md)**.
