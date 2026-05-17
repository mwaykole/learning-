# Tutorial 8: Set Up Monitoring for an InferenceService

> **Time**: 45 minutes  
> **Goal**: Enable Prometheus metrics, deploy Grafana, and build a dashboard for a running model.

---

## Before you start

You need a Kubernetes cluster with **KServe installed** and permission to install Helm charts (cluster admin or equivalent). This tutorial assumes **Knative Serving** as the deployment backend (the default for many KServe installs). Adjust namespaces if yours differ.

Export a working namespace:

```bash
export KSERVE_NS=kserve-demo
kubectl create namespace "${KSERVE_NS}" 2>/dev/null || true
```

---

## Architecture at a glance

```mermaid
flowchart LR
    subgraph k8s["Cluster"]
        P[InferenceService Pod]
        Q[queue-proxy + qpext]
        M[kserve-container /metrics]
        P --> Q
        P --> M
    end
    Pr[Prometheus]
    G[Grafana]
    Q -->|scrape: aggregated or qp port| Pr
    M -->|scrape: or via qpext aggregate| Pr
    Pr --> G

    style P fill:#6366f1,stroke:#4f46e5,color:#fff
    style Q fill:#10b981,stroke:#059669,color:#fff
    style M fill:#f59e0b,stroke:#d97706,color:#1f2937
    style Pr fill:#ef4444,stroke:#b91c1c,color:#fff
    style G fill:#8b5cf6,stroke:#6d28d9,color:#fff
```

---

## Step 1 — Deploy an InferenceService (sklearn)

1. Save the manifest as `sklearn-monitor.yaml`:

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-monitor
  namespace: kserve-demo
  annotations:
    serving.kserve.io/enable-prometheus-scraping: "true"
    serving.kserve.io/enable-metric-aggregation: "true"
spec:
  predictor:
    sklearn:
      protocolVersion: v2
      storageUri: "gs://kfserving-examples/models/sklearn/1.0/model"
```

2. Apply it (replace the namespace in the YAML if you changed `KSERVE_NS`):

```bash
kubectl apply -f sklearn-monitor.yaml
kubectl wait --for=condition=Ready inferenceservice/sklearn-monitor -n "${KSERVE_NS}" --timeout=300s
```

3. Confirm the predictor pod is **Running** and **Ready**:

```bash
kubectl get pods -n "${KSERVE_NS}" -l serving.kserve.io/inferenceservice=sklearn-monitor
```

> **Tip**: If your cluster already sets default metric annotations in `inferenceservice-config`, you may omit the annotations here. Check with:  
> `kubectl get configmap inferenceservice-config -n kserve -o yaml | grep -A5 metricsAggregator`

---

## Step 2 — Confirm Prometheus scrape annotations

The KServe webhook should add standard `prometheus.io/*` annotations on the **Revision pod** when `serving.kserve.io/enable-prometheus-scraping` is `"true"`.

1. Describe the predictor pod:

```bash
POD=$(kubectl get pods -n "${KSERVE_NS}" -l serving.kserve.io/inferenceservice=sklearn-monitor -o jsonpath='{.items[0].metadata.name}')
kubectl get pod "${POD}" -n "${KSERVE_NS}" -o yaml | grep -E "prometheus\.io/|prometheus\.kserve\.io/"
```

2. You should see entries similar to `prometheus.io/scrape`, `prometheus.io/port`, and `prometheus.io/path` (exact keys depend on KServe version and whether aggregation is enabled).

---

## Step 3 — Install Prometheus (kube-prometheus-stack)

Skip this section if Prometheus is already scraping workload pods in your cluster.

1. Add the Helm repo and install the stack into a `monitoring` namespace:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install kube-prom prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues=false \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false
```

2. Wait until Prometheus and operator pods are ready:

```bash
kubectl get pods -n monitoring
```

> **Note**: The chart installs Prometheus Operator, Alertmanager, Grafana, and kube-state-metrics. Your organization may use a different distro; the verification steps below still apply if you can open the Prometheus UI.

---

## Step 4 — Verify metrics are scraped

### 4a — Curl the model `/metrics` locally

1. Port-forward the **predictor pod** (not the Service) and inspect raw metrics:

```bash
kubectl port-forward "pod/${POD}" 8080:8080 -n "${KSERVE_NS}"
```

2. In another terminal:

```bash
curl -sS localhost:8080/metrics | head -n 40
```

3. Search for KServe predict histograms (from the Python model server) such as `request_predict_seconds_*`:

```bash
curl -sS localhost:8080/metrics | grep -E 'request_predict_seconds|REQUEST|http_'
```

Stop the port-forward when finished (`Ctrl+C`).

### 4b — Check Prometheus targets

1. Forward the Prometheus service (name may vary slightly after Helm install):

```bash
kubectl get svc -n monitoring | grep prometheus
kubectl port-forward svc/kube-prom-kube-prometheus-prometheus -n monitoring 9090:9090
```

2. Open [http://localhost:9090/targets](http://localhost:9090/targets) and confirm your model pod (or ServiceMonitor / PodMonitor, depending on how your Prometheus discovers targets) appears and is **UP**.

3. In the **Graph** tab, run an exploratory query (see Step 6) and confirm data returns.

If targets for KServe pods do not appear, your Prometheus may be restricted to specific namespaces or label selectors. Extend `serviceMonitorSelector` / `podMonitorSelector` or add a scrape config that includes `${KSERVE_NS}`.

---

## Step 5 — Key metrics to monitor

| Area | Why it matters |
|------|----------------|
| **Request latency** | End-user experience, SLOs, and autoscaling behavior |
| **Request count / rate** | Traffic growth, capacity planning |
| **Model load / cold start** | Startup cost after deploy or scale-from-zero |
| **Error rate** | Regressions, bad artifacts, or upstream dependency failures |

On **Knative** backends, queue-proxy metrics complement model-server metrics (concurrency, queue depth, request counts). With **qpext aggregation** enabled, one scrape endpoint can combine queue-proxy and model-container series—see Step 9.

---

## Step 6 — Example PromQL queries

Run these in Prometheus **Graph** and adjust label matchers (`namespace`, `pod`, `model_name`, `job`) to match your scrape configuration. After fresh deploy, use **Metrics explorer** or `/metrics` grep to confirm exact metric names.

**1 — Predict path latency (p95, KServe histogram)**

```promql
histogram_quantile(
  0.95,
  sum(rate(request_predict_seconds_bucket{namespace="kserve-demo"}[5m])) by (le, model_name)
)
```

**2 — Request rate (per-second), generic HTTP counter**

> If your scrape uses `http_requests_total` from the ASGI timing stack, use:

```promql
sum(rate(http_requests_total{namespace="kserve-demo"}[5m])) by (handler)
```

If that series does not exist, approximate traffic with:

```promql
sum(rate(request_predict_seconds_count{namespace="kserve-demo"}[5m])) by (model_name)
```

**3 — Model load / cold start (practical approaches)**

There is not always a single “model load seconds” series. Use one of:

- **Warmup latency**: p99 of `request_predict_seconds` over the first minutes after a new Revision rolls out.
- **Knative queue**: explore queue-proxy histograms if exposed on your scrape (names differ by Knative version), e.g. search in Prometheus for `queue_` or `revision_`.

Example (illustrative—verify names in your cluster):

```promql
histogram_quantile(
  0.99,
  sum(rate(request_predict_seconds_bucket{namespace="kserve-demo"}[1m])) by (le)
)
```

**4 — Error rate**

If HTTP status labels exist on `http_requests_total`:

```promql
sum(rate(http_requests_total{namespace="kserve-demo", status=~"5.."}[5m]))
/
sum(rate(http_requests_total{namespace="kserve-demo"}[5m]))
```

If status labels are missing, combine with Kubernetes logs or Istio / gateway metrics, or add a custom counter in your model server.

---

## Step 7 — Grafana: install (if not bundled) and build a KServe dashboard

The **kube-prometheus-stack** chart already deploys Grafana. Get the admin password and port-forward:

```bash
kubectl get secret -n monitoring kube-prom-grafana -o jsonpath='{.data.admin-password}' | base64 -d
echo

kubectl port-forward svc/kube-prom-grafana -n monitoring 3000:80
```

Open [http://localhost:3000](http://localhost:3000) (user `admin`).

**Create a dashboard**

1. **Connections → Data sources**: confirm Prometheus points at the in-cluster Prometheus URL (often pre-provisioned).
2. **Dashboards → New → Import** (optional): search [Grafana.com](https://grafana.com/grafana/dashboards/) for **Knative** or **Kubernetes / KServe** community dashboards and import by ID.
3. Or **New dashboard → Add visualization** and paste the queries from Step 6.

Save the dashboard as “KServe sklearn (demo)”.

---

## Step 8 — Basic alert: elevated 5xx rate

Create `kserve-high-error-rate.yaml` (adjust namespace selectors and metric names to match your scrape).  
Set `metadata.labels.release` to the **Helm release name** you used (`helm list -n monitoring`), so the Prometheus Operator picks up the rule—often `kube-prom` if you followed the install command above.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: kserve-high-error-rate
  namespace: monitoring
  labels:
    release: kube-prom
spec:
  groups:
    - name: kserve.rules
      rules:
        - alert: KServeHigh5xxRate
          expr: |
            (
              sum(rate(http_requests_total{namespace="kserve-demo", status=~"5.."}[5m]))
              /
              sum(rate(http_requests_total{namespace="kserve-demo"}[5m]))
            ) > 0.05
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High 5xx rate for sklearn-monitor"
            description: "More than 5% HTTP 5xx over 5m in namespace kserve-demo."
```

Apply:

```bash
kubectl apply -f kserve-high-error-rate.yaml
```

Open **Alertmanager** or Grafana alerting UI to confirm the rule is loaded. If the `http_requests_total` label layout differs, substitute the error-rate expression you validated in Step 6.

---

## Step 9 — Knative mode: how qpext aggregates metrics

In Knative mode each predictor pod typically runs **`queue-proxy`** (request path) and **`kserve-container`** (model). Both can expose `/metrics`, but a pod’s Prometheus annotations usually describe **one** scrape endpoint.

**qpext** extends queue-proxy with an extra listener (by default on port **9088**) that **scrapes queue-proxy and the model container internally** and **merges** their exposition format into one response. When you set:

- `serving.kserve.io/enable-prometheus-scraping: "true"`
- `serving.kserve.io/enable-metric-aggregation: "true"`

…the KServe webhook configures queue-proxy so Prometheus can scrape **one** aggregate endpoint instead of picking a single container’s port.

```mermaid
flowchart TD
    A[Prometheus scrape] --> B[queue-proxy aggregate port]
    B --> C[qpext merges]
    C --> D[queue-proxy metrics]
    C --> E[kserve-container /metrics]

    style A fill:#ef4444,stroke:#b91c1c,color:#fff
    style B fill:#10b981,stroke:#059669,color:#fff
    style C fill:#6366f1,stroke:#4f46e5,color:#fff
    style D fill:#fde68a,stroke:#d97706,color:#1f2937
    style E fill:#fde68a,stroke:#d97706,color:#1f2937
```

**Operations checklist**

- qpext must be **installed in the cluster** (Knative `config-deployment` image patch). See `model-serving/kserve/qpext/README.md` in this repository.
- Override model port/path with `prometheus.kserve.io/port` and `prometheus.kserve.io/path` if your runtime differs from ClusterServingRuntime defaults.

---

## Step 10 — Clean up

```bash
kubectl delete inferenceservice sklearn-monitor -n "${KSERVE_NS}" --ignore-not-found
kubectl delete prometheusrule kserve-high-error-rate -n monitoring --ignore-not-found
rm -f sklearn-monitor.yaml kserve-high-error-rate.yaml
# Optional: uninstall Helm release and CRDs if you created them only for this tutorial
# helm uninstall kube-prom -n monitoring
```

---

## What You Learned

- How to turn on **Prometheus scraping** (and optional **metric aggregation**) for an `InferenceService`.
- How to install **kube-prometheus-stack**, verify **targets**, and run **PromQL** against KServe model metrics.
- How to **visualize** metrics in Grafana and wire a **PrometheusRule** alert.
- How **qpext** helps in **Knative** deployments when multiple containers emit metrics.

---

## Navigation

- **Previous**: [Tutorial 7: End-to-End Feature Development](07-e2e-feature.md)
- **Next**: [Tutorial 9: Canary Rollout with Traffic Splitting](09-canary-rollout.md)
- **Index**: [Tutorial index](README.md)
