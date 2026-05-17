# Session 10: Observability & Monitoring

> **Duration**: 2.5 hours  
> **Goal**: Understand how KServe surfaces **metrics**, **logs**, and **traces**, how Prometheus scraping and aggregation work across Knative multi-container pods, how payload logging and OpenTelemetry collectors are wired, and how to turn signals into dashboards and alerts.  
> **Source tree**: Code references below use `model-serving/kserve/` as the checked-out KServe repo.

---

## 10.1 Observability Overview

Observability is the ability to infer internal state from external outputs. The three classical pillars apply directly to KServe:

| Pillar | Question it answers | KServe angle |
|--------|---------------------|--------------|
| **Metrics** | Rates, saturation, errors, latency distributions | Controller (Kubebuilder metrics), **queue-proxy** (Knative request path), **model server** (`/metrics` from Python `prometheus_client`), optional **aggregate endpoint** (qpext), **KEDA / autoscaler** queries |
| **Logs** | Discrete events, payloads, failures | Kubernetes container logs; **Inference Logger** (`pkg/logger`) + **agent sidecar** for request/response payload logging to HTTP CloudEvents or object storage |
| **Traces** | End-to-end request causality | Ingress / mesh / Knative may inject propagation headers; KServe’s **OpenTelemetry Collector** reconciler is primarily a **metrics path** (Prometheus scrape → OTLP) for **pod metrics autoscaling**, not a full automatic trace of every inference unless you add OTel SDKs and collectors for traces separately |

```mermaid
flowchart LR
  subgraph P["Metrics"]
    M1["Controller /metrics"]
    M2["Queue-proxy /metrics"]
    M3["Model server /metrics"]
    M4["9088 aggregate<br/>optional"]
  end
  subgraph L["Logging"]
    L1["Container stdout"]
    L2["Inference logger<br/>agent sidecar"]
  end
  subgraph T["Tracing"]
    T1["Headers W3C B3 etc"]
    T2["OTel SDK optional"]
    T3["Collector traces<br/>separate setup"]
  end
  U["User traffic"] --> M2
  M2 --> M3
  M3 --> L2
  U --- T1
  style P fill:#dbeafe,stroke:#2563eb
  style L fill:#dcfce7,stroke:#16a34a
  style T fill:#fae8ff,stroke:#a21caf
```

**How KServe implements each (code / behavior level)**

1. **Metrics**  
   - The **KServe controller** exposes standard **controller-runtime** metrics (reconciliation, workqueue, etc.) on the manager’s metrics bind address (`cmd/manager/main.go` uses `-metrics-addr`, default `:8080`).  
   - **Inference workloads** in **serverless (Knative) mode** run with a **queue-proxy** container that exposes Prometheus metrics on a well-known port (KServe defaults `prometheus.io/port` to **9091** when scraping targets queue-proxy directly).  
   - The **kserve-container** (model server) often exposes **`/metrics`** on **8080** (Python REST server wires `prometheus_client` to a metrics handler).  
   - Pod webhook logic can set **`prometheus.io/port`**, **`prometheus.io/path`**, and env vars so queue-proxy can **scrape** the model container and optionally **re-export** a **merged** `/metrics` on port **9088** (see §10.3).

2. **Logging**  
   - Ordinary **application logs** go to the container log stream (`kubectl logs`).  
   - **Payload logging** is optional: the **agent** sidecar (`pkg/webhook/admission/pod/agent_injector.go`) runs the logger process, and `pkg/logger` batches and dispatches records to **HTTP** (CloudEvents) or **S3 / GCS / Azure** URLs (see §10.5).

3. **Tracing**  
   - **Distributed tracing** is not fully automatic for arbitrary model code: you typically add **OpenTelemetry** (or mesh tracing) and a **trace pipeline** (collector + exporter).  
   - KServe’s first-class OTel integration in the controller (**`reconcilers/otel`**) creates an **OpenTelemetryCollector** custom resource (OpenTelemetry Operator API) in **`sidecar`** mode with a **Prometheus receiver** scraping **`localhost:<port>`** and an **OTLP exporter**—this supports **pod metric** workflows for KEDA/raw deployments rather than replacing a full trace stack.

---

## 10.2 Prometheus Metrics

### Enabling scraping (annotations & ConfigMap)

End-user facing annotation (defined in `pkg/constants/constants.go`):

- **`serving.kserve.io/enable-prometheus-scraping`** → `SetPrometheusAnnotation`  
  When set to `"true"` (after webhook / ConfigMap defaults apply), the pod receives standard **`prometheus.io/port`** and **`prometheus.io/path`** annotations (`/metrics`).

Related annotations for **model container** scrape targets:

- **`prometheus.kserve.io/port`** — port of the **kserve-container** `/metrics` (default **8080** if unset in many runtimes).  
- **`prometheus.kserve.io/path`** — path on the model server (default **`/metrics`**).

**Metric aggregation** (separate toggle):

- **`serving.kserve.io/enable-metric-aggregation`** — when `true`, the webhook configures queue-proxy env vars and exposes the **aggregate** port (**9088**) so a single scrape sees **queue-proxy + model** metrics (wired in `pkg/webhook/admission/pod/metrics_aggregate_injector.go`).

Global defaults for aggregation / prometheus scraping often come from the **`metricsAggregator`** JSON blob in the **`inferenceservice-config`** ConfigMap (`MetricsAggregatorConfigMapKeyName`), which can pre-populate the per-pod annotations if they are absent.

### What each component exposes (typical)

| Component | Port / path (typical) | Examples of signal classes |
|-----------|------------------------|------------------------------|
| **KServe controller** | Manager `-metrics-addr` (default `:8080`) | Workqueue depth, reconcile latency, standard controller-runtime metrics |
| **queue-proxy** | **9091** `/metrics` | Request concurrency, queue depth / proxy queue latency, Knative autoscaler-related series, HTTP handling |
| **kserve-container** (Python REST) | **8080** `/metrics` | `request_predict_seconds`, `request_preprocess_seconds`, etc. (`python/kserve/kserve/metrics.py`) |
| **Aggregate (qpext)** | **9088** `/metrics` | Merged exposition from queue-proxy **9091** plus rewritten model metrics with **serverless labels** |

### Metric types you care about operationally

- **Request latency**: Histograms such as `request_*_seconds_bucket` from the Python server; queue-proxy latency / queue wait series from Knative (exact names depend on Knative version).  
- **Request count / errors**: Counters or derived `rate()` over status buckets; HTTP 4xx/5xx from gateway or app.  
- **Model load time**: Often observed indirectly—**init container** duration, time until **readiness** passes, first successful **`/v1/models/...`** or **`/ready`** probe; some runtimes add custom timers.  
- **Queue depth / concurrency**: From **queue-proxy** / autoscaler metrics (critical for diagnosing backpressure vs GPU saturation).

### Prometheus Operator: `PodMonitor` vs `ServiceMonitor`

- **PodMonitor** selects **Pods** by labels; it fits **Knative Revisions** and **Raw Deployments** when each pod should be scraped directly. Use `podMetricsEndpoints` with **`port` or `targetPort`** matching the scraped container (e.g. **9088** if aggregation is on, else **9091** for queue-proxy-only, or **8080** for model-only in raw multi-container setups).  
- **ServiceMonitor** scrapes **Services**; use when you expose a stable Service that selects inference pods and exposes the metrics port by name.  
- Align with **`prometheus.io/*`** annotations only if your Prometheus stack is annotation-based (`prometheus-kubernetes-scrape` style); Operator CRDs are preferred for RBAC, TLS, and relabeling.  
- For **Istio** or **mesh mTLS**, configure scrape to skip sidecar or use federation patterns as your platform requires.

```mermaid
flowchart TD
  PM["PodMonitor / ServiceMonitor"] --> POD["Inference pod"]
  POD --> QP["queue-proxy :9091"]
  POD --> KS["kserve-container :8080"]
  POD --> AG["aggregate :9088<br/>if enabled"]
  PM -.->|"/metrics scrape"| AG
  style PM fill:#fef9c3,stroke:#ca8a04
  style POD fill:#e0f2fe,stroke:#0284c7
  style AG fill:#bbf7d0,stroke:#15803d
```

---

## 10.3 Queue Proxy Extension (`qpext/`)

### What it is

`qpext/` is a **separate Go module** shipping a custom **`main`** that:

1. Starts an HTTP server on **`AGGREGATE_PROMETHEUS_METRICS_PORT`** (from env; KServe uses **9088**) serving **`/metrics`**.  
2. Runs **`knative.dev/serving/pkg/queue/sharedmain.Main()`** in a goroutine—the actual **queue-proxy** behavior.

Implementation: `qpext/cmd/qpext/main.go` (merge logic + `sharedmain`), shared helper code in `qpext/logger.go`.

### Why it exists

Knative **Revisions** are **multi-container pods**: **queue-proxy** sits in front of the user container. Platform operators often want **one scrape target** that includes **both** proxy-level **queue / concurrency** metrics **and** **application** Prometheus metrics, with **consistent labels** for PromQL joins.

### How it works (behavioral)

On `GET /metrics` to the aggregate server:

1. **Scrape queue-proxy** at `http://localhost:9091/metrics` (constants in `main.go`).  
2. **Scrape model** at `http://localhost:<KSERVE_CONTAINER_PROMETHEUS_METRICS_PORT><PATH>`.  
3. Stream queue-proxy text first; parse model metrics, **sanitize** problematic `UNTYPED` families (`_created` → counter, `_total` → gauge workaround), inject **serverless** labels `service_name`, `configuration_name`, `revision_name` from env (`SERVING_*`), then write text exposition.

The webhook sets the env vars **`KSERVE_CONTAINER_PROMETHEUS_METRICS_PORT`**, **`KSERVE_CONTAINER_PROMETHEUS_METRICS_PATH`**, and **`AGGREGATE_PROMETHEUS_METRICS_PORT`** on **queue-proxy** when aggregation is enabled (`metrics_aggregate_injector.go`).

### Wiring in the admission path

**File**: `pkg/webhook/admission/pod/metrics_aggregate_injector.go`

- Reads **`MetricsAggregator`** struct from ConfigMap (`enableMetricAggregation`, `enablePrometheusScraping`).  
- Merges pod annotations; if **`enable-metric-aggregation`** → adds env + container port **`aggregate-metrics`** on queue-proxy.  
- If **`enable-prometheus-scraping`** → sets `prometheus.io/port` to **9091** or **9088** (aggregate) and `prometheus.io/path` to **`/metrics`**.

```mermaid
flowchart LR
  P["Prometheus scrape<br/>pod :9088"] --> QPA["qpext /metrics handler"]
  QPA --> QP["localhost:9091<br/>queue-proxy native"]
  QPA --> APP["localhost:8080<br/>kserve /metrics"]
  QP --> MERGE["merge + relabel text"]
  APP --> MERGE
  MERGE --> P
  style P fill:#fde68a,stroke:#d97706
  style QPA fill:#93c5fd,stroke:#1d4ed8
  style MERGE fill:#86efac,stroke:#15803d
```

---

## 10.4 OpenTelemetry Integration

### OTel reconciler in the controller chain

**File**: `pkg/controller/v1beta1/inferenceservice/reconcilers/otel/otel_reconciler.go`

The **`OtelReconciler`** creates an **`OpenTelemetryCollector`** CR (OpenTelemetry Operator **`v1beta1`**) with:

- **`spec.mode: sidecar`**  
- **Receiver**: `prometheus` scraping **`localhost:<port>`** where `<port>` comes from annotation **`prometheus.kserve.io/port`** on component metadata, default **8080**.  
- **Processors**: `resourcedetection/env`, `transform` (sets `namespace`, `deployment`, `pod` attributes from resource k8s metadata), optional **`filter/metrics`** including only metric names passed from the InferenceService autoscaling spec.  
- **Exporter**: `otlp` to **`metricReceiverEndpoint`** from config (TLS `insecure: true` in generated config).  
- **Pipeline**: `metrics` receivers → processors → exporters.

**When it runs**

- **`raw_kube_reconciler.go`** constructs the reconciler if **autoscaling** includes **`PodMetric`** sources whose backend is **`opentelemetry`** (compared to `constants.OTelBackend` `"opentelemetry"`). It collects all **`metricNames`** from those sources and, if non-empty, creates `NewOtelReconciler(...)`.

### InferenceService ConfigMap keys

**File**: `pkg/apis/serving/v1beta1/configmap.go`

- Key **`opentelemetryCollector`** (`OtelCollectorConfigName`) unmarshals to **`OtelCollectorConfig`**: `scrapeInterval`, `metricReceiverEndpoint`, `metricScalerEndpoint`, `resource` (CPU/memory for the collector sidecar).

### KEDA and pod-metric queries

**File**: `pkg/controller/v1beta1/inferenceservice/reconcilers/keda/keda_reconciler.go`

For `PodMetric` with backend **`opentelemetry`**, KEDA gets an **external** trigger whose `metricQuery` wraps your query with **`namespace`** and **`deployment`** labels for isolation, and **`scalerAddress`** from **`metricScalerEndpoint`** (or per-metric override `serverAddress`).

### Trace propagation (conceptual)

- **This reconciler** configures **metric** scrape → OTLP, **not** automatic span export from model code.  
- For **traces**, propagate **W3C Trace Context** (or B3) through **ingress → queue-proxy → model** and instrument with **OTel** or mesh tracing.  
- **Collector configuration** for traces would add OTLP **receivers** and Jaeger/Tempo **exporters** in a separate collector manifest or Helm values—treat that as platform layering on top of KServe.

```mermaid
flowchart TD
  ISVC["InferenceService<br/>pod metrics backend otel"] --> RAW["Raw reconciler"]
  RAW --> OTC["OpenTelemetryCollector CR<br/>sidecar"]
  OTC --> SCRAPE["Prometheus receiver<br/>localhost:8080"]
  SCRAPE --> OTLP["OTLP exporter"]
  OTLP --> BACK["Metric sink e.g. central collector"]
  KEDA["KEDA ScaledObject"] --> EXT["external scaler query"]
  BACK --> EXT
  style ISVC fill:#ddd6fe,stroke:#7c3aed
  style OTC fill:#bae6fd,stroke:#0369a1
  style BACK fill:#fef08a,stroke:#ca8a04
```

---

## 10.5 Payload Logging (`pkg/logger/`)

### Architecture

- **`LoggerHandler`** (`handler.go`) wraps the data-plane HTTP handler: intercepts request/response per `LoggerType`, skips kubelet probes, builds **`LogRequest`** objects.  
- **`QueueLogRequest`** pushes work onto **`WorkQueue`**.  
- **`StartDispatcher`** (`dispatcher.go`) starts **workers** (HTTP / CloudEvents path) and a **batch pipeline** for blob storage.

### Batching strategies

All implement **`BatchStrategy`** (`store.go`):

| Strategy | File | Behavior |
|----------|------|----------|
| **Immediate** | `batch_immediate.go` | Each record flushed as **single-record batch** |
| **Size-only** | `batch_size.go` | Flush when **N** records buffered |
| **Timed + size** | `batch_timed.go` | Flush on **N** **or** interval **whichever first**; timer reset after flush |

Selection is driven by **`BatchSize`** and **`BatchInterval`** (see injector below): **`BatchSize` defaults to 1** (immediate) per API docs on `LoggerSpec`; intervals apply when **`BatchSize` > 1**.

### Dispatch paths

- **HTTP / HTTPS sink** (`GetStorageStrategy` → `HttpStorage`): CloudEvents sent via **`worker.go`** using **cloudevents SDK**, types `org.kubeflow.serving.inference.request` / `.response`.  
- **Object storage** (`s3`, `gs`, `abfs`): **`BlobStore`** (`store.go`) marshalls batch and writes through `pkg/agent/storage` **Provider** abstraction.

### Marshalling formats

| Format | Implementation | Notes |
|--------|----------------|-------|
| **JSON** | `marshaller_json.go` | HTTP **`NewJSONMarshallerHandler`**, `Content-Type` + `X-Log-Marshal-Extension` |
| **HTTP bridge** | `marshaller_http.go` | POST batch to marshaller URL |
| **CSV** | `marshaller_csv.go` | Tabular batch layout |
| **Parquet** | `marshaller_parquet.go` | Columnar batches for analytics |

Default marshaller URL in API docs: embedded JSON at `http://localhost:9083/marshal` when unspecified.

### InferenceService configuration

**`LoggerSpec`** is defined on the generic **`Component`** type in `component.go` (predictor, transformer, and explainer can each carry **`logger`** in the API). Today, **`getLoggerConfigs`** in `agent_injector.go` only merges **storage / marshaller / batch** fields from **`spec.predictor.logger`** when building the sidecar—if you rely on transformer-only logger settings, confirm behavior against your KServe version or extend the injector consistently.

Fields on **`LoggerSpec`** (`inference_service.go`):

- **`url`** — sink for CloudEvents HTTP(S).  
- **`mode`** — `all` | `request` | `response`.  
- **`metadataHeaders`**, **`metadataAnnotations`** — copied into CloudEvent extensions.  
- **`storage`** — `LoggerStorageSpec` (inline `StorageSpec` + serviceAccount) for **S3/GCS/Azure** style URIs.  
- **`marshallerUrl`**, **`batchSize`**, **`batchInterval`** — tune batching and transform service.

### Logger sidecar injection

**File**: `pkg/webhook/admission/pod/agent_injector.go`

- Internal annotations such as **`serving.kserve.io/internal/logger`** and **`.../logger-sink-url`** trigger injection (set by higher layers from `LoggerSpec`).  
- **`getLoggerConfigs`** merges **global** `logger` JSON from **`inferenceservice-config`** with **per-ISVC** `predictor.logger` fields (storage, marshaller URL, batch settings).  
- Container **`agent`** receives CLI flags: `--log-url`, `--log-mode`, `--log-batch-size`, `--log-batch-interval`, `--log-marshaller-url`, metadata flags, TLS options, etc.

### Storage backend options

Derived from **URL scheme** (`store.go` / `GetStorageStrategy`):

- **`http`/`https`** — CloudEvents to an HTTP receiver (Kafka bridge, Knative broker, custom).  
- **`s3`/`s3a`**, **`gs`**, **`abfs`** — durable object storage batches (credentials via storage initializer patterns / service account).

```mermaid
flowchart TD
  REQ["Ingress request"] --> H["LoggerHandler"]
  H --> DP["Model handler"]
  H --> WQ["WorkQueue"]
  WQ --> D["Dispatcher"]
  D -->|http scheme| CE["Workers CloudEvents POST"]
  D -->|s3 gs abfs| BAT["BatchStrategy"]
  BAT --> ST["BlobStore Marshal"]
  ST --> OBJ["Object storage prefix"]
  CE --> SINK["HTTP sink"]
  style H fill:#fecaca,stroke:#dc2626
  style D fill:#fde68a,stroke:#ca8a04
  style ST fill:#a7f3d0,stroke:#059669
```

---

## 10.6 Model Server Metrics

### Built-in (Python KServe REST)

**File**: `python/kserve/kserve/metrics.py` defines Prometheus **Histograms** with label **`model_name`**:

- `request_preprocess_seconds`  
- `request_postprocess_seconds`  
- `request_predict_seconds`  
- `request_explain_seconds`

**Exposure**: `python/kserve/kserve/protocol/rest/server.py` — `metrics_handler` uses `prometheus_client` **REGISTRY** (`/metrics` route on the REST server).

**Applies to** flows using this stack: **sklearn**, **custom** Python predictors, **HuggingFace** server when it uses the shared REST dataplane patterns, etc.

### HuggingFace / vLLM

- **HuggingFace multi-model server** may combine KServe histograms with **runtime-specific** metrics (e.g. **vLLM** exposes its own Prometheus registry when enabled in upstream vLLM).  
- **vLLM-oriented signals** (names vary by vLLM version; confirm on your `/metrics` scrape):  
  - **Throughput**: tokens per second, iterations per second.  
  - **Latency**: time-to-first-token, inter-token latency histograms.  
  - **Scheduling**: **waiting** / **running** request counts, queue length gauges.  
  - **Hardware**: GPU utilization (when exposed via NVIDIA DCGM sidecar or vLLM’s own GPU metrics, depending on build), **KV cache** usage / capacity gauges.  
- Treat **exact metric names** as **version-sensitive**—always **scrape `/metrics`** from your running image and **document the series** you own.

### Exposing custom metrics (Python)

- Register **Counters**, **Gauges**, or **Histograms** with **`prometheus_client`** in your model class (same **REGISTRY** as KServe so they appear on `/metrics`).  
- Keep **cardinality** low: avoid unbounded label values (per-request IDs as labels will explode Prometheus).  
- For **multi-worker** Uvicorn, be aware of **multiprocess** mode nuances if you scale processes horizontally within one container.

---

## 10.7 Dashboards & Alerting

### Grafana dashboard patterns

Organize layers (swap in your scrape names):

1. **Workload health** — Running pods, revision / deployment age, readiness.  
2. **Traffic & errors** — `rate(http_requests_total{...}[5m])` or mesh equivalents; 5xx rate vs 4xx.  
3. **Latency** — histogram `histogram_quantile(0.99, sum(rate(..._bucket[5m])) by (le, model_name))`.  
4. **Saturation** — queue depth / concurrency; GPU utilization; KV cache pressure for LLMs.  
5. **Scaling** — desired vs actual replicas (`kube_*` cadvisor / kube-state-metrics); HPA / KEDA scaler metrics.  
6. **Logger & storage** — CloudEvents delivery failures (app logs), object storage write errors.

### Key alerts (starting points)

| Symptom | Idea | Notes |
|---------|------|-------|
| **High latency** | p95/p99 above SLO | Split **queue wait** vs **model compute** using proxy vs app metrics |
| **High error rate** | `rate(5xx[5m])` | Correlate with rollout / OOM / upstream |
| **OOM** | container restart count; cgroup OOM events | Tune batch size / concurrent requests |
| **Model load failure** | init container failures; readiness never true | Storage, permissions, model URI |
| **Scale-to-zero stuck** | nonzero concurrency while Revision desired = 0; cold start timeouts | Activator / proxy path; minReplicas overrides |

### PromQL examples (illustrative)

Substitute labels (`namespace`, `service`, `model_name`, `pod`) to match your `kube-prometheus` or `openshift-monitoring` conventions.

**Request rate (Python KServe histogram count proxy):**

```promql
sum(rate(request_predict_seconds_count{namespace="demo"}[5m])) by (model_name)
```

**p99 predict latency:**

```promql
histogram_quantile(
  0.99,
  sum(rate(request_predict_seconds_bucket{namespace="demo"}[5m])) by (le, model_name)
)
```

**Error ratio if you export HTTP metrics with status label:**

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

**Queue saturation (replace metric with your Knative queue-proxy series):**

```promql
# Example placeholder — verify exact series from your scrape
avg(queue_requests_per_second{namespace="demo"})
```

---

## 10.8 Key Files Reference

| Area | Path (under `model-serving/kserve/`) |
|------|--------------------------------------|
| Prometheus annotation constants | `pkg/constants/constants.go` (`SetPrometheusAnnotation`, `EnableMetricAggregation`, ports `9091`/`9088`, env var keys) |
| Metrics aggregation webhook | `pkg/webhook/admission/pod/metrics_aggregate_injector.go` |
| Queue-proxy aggregate binary | `qpext/cmd/qpext/main.go`, `qpext/logger.go` |
| Controller metrics server flags | `cmd/manager/main.go` |
| OTel collector reconciler | `pkg/controller/v1beta1/inferenceservice/reconcilers/otel/otel_reconciler.go` |
| Raw deployment OTel wiring | `pkg/controller/v1beta1/inferenceservice/reconcilers/raw/raw_kube_reconciler.go` |
| KEDA + pod metrics queries | `pkg/controller/v1beta1/inferenceservice/reconcilers/keda/keda_reconciler.go` |
| InferenceService OTel ConfigMap | `pkg/apis/serving/v1beta1/configmap.go` (`opentelemetryCollector` key) |
| Logger types & batching | `pkg/logger/types.go`, `dispatcher.go`, `batch_*.go` |
| Logger HTTP / CloudEvents | `pkg/logger/handler.go`, `worker.go` |
| Log storage & schemes | `pkg/logger/store.go` |
| Marshallers JSON/HTTP/CSV/Parquet | `pkg/logger/marshaller_*.go` |
| Agent / logger sidecar injection | `pkg/webhook/admission/pod/agent_injector.go` |
| Logger API | `pkg/apis/serving/v1beta1/inference_service.go` (`LoggerSpec`) |
| Python Prometheus metrics | `python/kserve/kserve/metrics.py`, `python/kserve/kserve/protocol/rest/server.py` |

---

## 10.9 Self-Check

- [ ] Name the **three observability pillars** and which KServe subsystem covers each for your deployment mode (serverless vs raw).  
- [ ] What do **`serving.kserve.io/enable-prometheus-scraping`** and **`serving.kserve.io/enable-metric-aggregation`** change on the pod?  
- [ ] Which ports are **`9091`**, **`9088`**, and **model `8080`** used for, and when do you scrape which?  
- [ ] What does **`qpext`** merge, and why must some metrics be **sanitized**?  
- [ ] What CR does **`OtelReconciler`** create, and is it for **traces**, **metrics**, or **both** in the stock generated config?  
- [ ] How does **`pkg/logger`** split **HTTP CloudEvents** vs **object storage** sinks?  
- [ ] Name the three **batching** strategies and when **`batchInterval`** matters.  
- [ ] Which **Python histograms** does KServe register out of the box?  
- [ ] Draft **one PromQL** alert for **high error rate** and **one** for **high latency** using metrics you actually scrape.  
- [ ] Which files would you open to change **default logger image** or **OTel scrape interval** globally?

---

**Previous**: [← Session 9 — Build, Test & Contribute](../09-build-test/README.md)  
**Next**: [Session 11](../11/README.md)  
**Back to index**: [← Learning guide](../README.md)
