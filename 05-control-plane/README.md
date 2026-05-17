# Session 5: Control Plane — Controllers & Reconcilers

> **Duration**: 2 hours  
> **Goal**: Understand the InferenceService controller's reconciliation chain in detail.  
> **Diagram**: Open [diagrams/reconciliation-flow.html](../diagrams/reconciliation-flow.html) in your browser.

---

## 5.1 The InferenceService Reconciliation Chain

When you `kubectl apply` an InferenceService, this entire chain executes:

```mermaid
flowchart TD
    A["kubectl apply InferenceService"] --> M1["1 Mutating webhook — Defaulting<br/>pkg/apis/serving/v1beta1/inference_service_defaults.go<br/>Set default runtime, resources, ConfigMap defaults"]
    M1 --> V1["2 Validating webhook — Validation<br/>pkg/apis/serving/v1beta1/inference_service_validation.go<br/>Predictor required, storageUri, resources, compatible runtime"]
    V1 --> E["3 Stored in etcd — K8s persists the CRD"]
    E --> C["4 Controller Reconcile — pkg/controller/v1beta1/inferenceservice/<br/>a Resolve Runtime b ModelConfig c Raw/Knative<br/>d Service e Ingress f Autoscaler g OTel h CA Bundle Reconciler<br/>Update status"]
    style A fill:#64748b,color:#fff
    style M1 fill:#2563eb,color:#fff
    style V1 fill:#7c3aed,color:#fff
    style E fill:#0891b2,color:#fff
    style C fill:#16a34a,color:#fff
```

---

## 5.2 Sub-Reconciler Deep Dive

### a. Runtime Resolution

```mermaid
flowchart TD
    subgraph RR["Runtime resolution"]
        IN["Input: InferenceService with modelFormat sklearn"]
        S1["Step 1 List ClusterServingRuntimes + ServingRuntimes in namespace"]
        S2["Step 2 Filter by supportedModelFormats<br/>kserve-sklearnserver supports sklearn<br/>kserve-xgbserver no sklearn<br/>kserve-tritonserver supports sklearn"]
        S3["Step 3 If spec.runtime set use it else autoSelect true highest priority"]
        S4["Step 4 Merge runtime container into pod spec<br/>Image, args template substitution, env, resource defaults"]
        OUT["Output Complete PodSpec for Deployment creation"]
        IN --> S1 --> S2 --> S3 --> S4 --> OUT
    end
    style IN fill:#e0f2fe,stroke:#0284c7
    style S1 fill:#fef3c7,color:#000
    style S2 fill:#fde68a,color:#000
    style S3 fill:#fcd34d,color:#000
    style S4 fill:#fbbf24,color:#000
    style OUT fill:#bbf7d0,color:#000
    style RR fill:#f8fafc,stroke:#334155
```

### b. ModelConfig Reconciler

```mermaid
flowchart LR
    FILE["File pkg/controller/v1beta1/inferenceservice/reconcilers/modelconfig/modelconfig_reconciler.go"]
    PUR["Purpose Creates ConfigMap with model metadata name path framework<br/>model server reads at startup"]
    ISVC["InferenceService"] --> CM["ConfigMap my-model-config<br/>data models.json line<br/>[{modelName my-model, modelSpec ..., predictorHost ...}]"]
    FILE ~~~ PUR
    PUR ~~~ ISVC
    style FILE fill:#94a3b8,color:#000
    style PUR fill:#e2e8f0,color:#000
    style ISVC fill:#2563eb,color:#fff
    style CM fill:#16a34a,color:#fff
```

### c. Raw Kube Reconciler

```mermaid
flowchart TD
    FRAW["File pkg/controller/v1beta1/inferenceservice/reconcilers/raw/raw_kube_reconciler.go"]
    subgraph RAW["Raw Kube reconciler — deploymentMode RawDeployment"]
        ISVR["InferenceService"]
        DP["Deployment predictor<br/>Pod spec from runtime, init download, agent sidecar optional, volume mounts"]
        DT["Deployment transformer if specified"]
        DE["Deployment explainer if specified"]
        ISVR --> DP
        ISVR --> DT
        ISVR --> DE
        LOOP["Each Deployment 1 build desired 2 get existing 3 create if missing 4 update if differs 5 delete if removed"]
        KEY["KEY controller-runtime CreateOrUpdate"]
    end
    FRAW ~~~ RAW
    DP --> LOOP
    LOOP --> KEY
    style FRAW fill:#94a3b8,color:#000
    style RAW fill:#f8fafc,stroke:#334155
    style ISVR fill:#2563eb,color:#fff
    style DP fill:#16a34a,color:#fff
    style DT fill:#22c55e,color:#000
    style DE fill:#4ade80,color:#000
    style LOOP fill:#fef3c7,color:#000
    style KEY fill:#fca5a5,color:#000
```

### d. Knative Service Reconciler

```mermaid
flowchart TD
    FKN["File pkg/controller/v1beta1/inferenceservice/reconcilers/knative/ksvc_reconciler.go"]
    subgraph KSV["Knative Service reconciler — deploymentMode Serverless"]
        ISVK["InferenceService"]
        KP["Knative Service predictor<br/>runtime container, scale-to-zero, concurrency RPS, canary traffic"]
        KT["Knative Service transformer if specified"]
        KE["Knative Service explainer if specified"]
        ISVK --> KP
        ISVK --> KT
        ISVK --> KE
        KNCR["Knative creates Configuration Revision Deployment Pods<br/>Route traffic KPA scale-to-zero"]
        CAN["Canary predictor canaryTrafficPercent 20 → 80% stable 20% canary"]
    end
    FKN ~~~ KSV
    KP --> KNCR
    KNCR --> CAN
    style FKN fill:#94a3b8,color:#000
    style KSV fill:#f8fafc,stroke:#334155
    style ISVK fill:#2563eb,color:#fff
    style KP fill:#7c3aed,color:#fff
    style KT fill:#a78bfa,color:#000
    style KE fill:#c4b5fd,color:#000
    style KNCR fill:#fde68a,color:#000
    style CAN fill:#fbbf24,color:#000
```

### e. Service Reconciler

```mermaid
flowchart TD
    FSVC["File pkg/controller/v1beta1/inferenceservice/reconcilers/service/service_reconciler.go"]
    INT["Creates Kubernetes Services per InferenceService component"]
    IM["InferenceService my-model"]
    S1["Service my-model-predictor ClusterIP"]
    S2["Service my-model-transformer ClusterIP if transformer"]
    S3["Service my-model-explainer ClusterIP if explainer"]
    FSVC ~~~ INT
    INT ~~~ IM
    IM --> S1
    IM --> S2
    IM --> S3
    style FSVC fill:#94a3b8,color:#000
    style INT fill:#e2e8f0,color:#000
    style IM fill:#2563eb,color:#fff
    style S1 fill:#16a34a,color:#fff
    style S2 fill:#22c55e,color:#000
    style S3 fill:#4ade80,color:#000
```

### f. Ingress Reconciler

```mermaid
flowchart TD
    FIG["File pkg/controller/v1beta1/inferenceservice/reconcilers/ingress/ingress_reconciler.go"]
    subgraph ING["Ingress reconciler"]
        ONE["Cluster config picks ONE of"]
        II["Istio VirtualService path routing predictor transformer explainer"]
        GA["Gateway API HTTPRoute path routing predictor transformer explainer"]
        KI["K8s Ingress nginx traefik path routing predictor transformer explainer"]
        ONE --> II
        ONE --> GA
        ONE --> KI
        URL["URL http://{isvc-name}.{namespace}.{domain}/v1/models/{name}"]
        SUB["Sub ingress_reconciler dispatcher<br/>httproute_reconciler Gateway API<br/>kube_ingress_reconciler K8s Ingress"]
    end
    FIG ~~~ ING
    II --> URL
    GA --> URL
    KI --> URL
    URL --> SUB
    style FIG fill:#94a3b8,color:#000
    style ING fill:#f8fafc,stroke:#334155
    style ONE fill:#e0f2fe,color:#000
    style II fill:#2563eb,color:#fff
    style GA fill:#16a34a,color:#fff
    style KI fill:#ea580c,color:#fff
    style URL fill:#fef3c7,color:#000
    style SUB fill:#fcd34d,color:#000
```

### g. Autoscaler Reconciler

```mermaid
flowchart TD
    FAUTO["File pkg/controller/v1beta1/inferenceservice/reconcilers/autoscaler/autoscaler_reconciler.go"]
    subgraph AS["Autoscaler reconciler — serving.kserve.io/autoscalerClass"]
        HPA1["hpa"] --> HR["HPA Reconciler hpa_reconciler.go"] --> HPAO["HorizontalPodAutoscaler"]
        KEDA1["keda"] --> KR["KEDA Reconciler keda_reconciler.go"] --> KEDAO["KEDA ScaledObject"]
        KN1["Knative default"] --> KN2["Knative KPA no separate reconciler"]
        MET["Metrics cpu memory concurrency rps custom"]
    end
    FAUTO ~~~ AS
    HPAO --> MET
    KEDAO --> MET
    KN2 --> MET
    style FAUTO fill:#94a3b8,color:#000
    style AS fill:#f8fafc,stroke:#334155
    style HPA1 fill:#93c5fd,color:#000
    style HR fill:#2563eb,color:#fff
    style HPAO fill:#1d4ed8,color:#fff
    style KEDA1 fill:#86efac,color:#000
    style KR fill:#16a34a,color:#fff
    style KEDAO fill:#15803d,color:#fff
    style KN1 fill:#fbbf24,color:#000
    style KN2 fill:#f59e0b,color:#000
    style MET fill:#e9d5ff,color:#000
```

### h. OTel Reconciler

```
File: pkg/controller/v1beta1/inferenceservice/reconcilers/otel/
      otel_reconciler.go

Creates OpenTelemetry Instrumentation resources for observability.
Injects tracing/metrics collection into model server pods.
```

---

## 5.3 Webhook Deep Dive

### Defaulting Logic

```mermaid
flowchart TD
    subgraph DEF["Defaulting flow — inference_service_defaults.go"]
        D1["1 Read inferenceservice-config ConfigMap<br/>default deployment mode resources etc"]
        D2["2 Default Predictor<br/>no runtime → resolve modelFormat<br/>default protocol v1 or v2<br/>default resource requests limits<br/>container ports"]
        D3["3 Default Transformer if present<br/>default resources"]
        D4["4 Default Explainer if present<br/>default resources explainer type config"]
        D5["5 Set annotations<br/>deployment mode autoscaler class if unset"]
        D1 --> D2 --> D3 --> D4 --> D5
    end
    style DEF fill:#f8fafc,stroke:#334155
    style D1 fill:#dbeafe,color:#000
    style D2 fill:#93c5fd,color:#000
    style D3 fill:#60a5fa,color:#000
    style D4 fill:#3b82f6,color:#fff
    style D5 fill:#1d4ed8,color:#fff
```

### Validation Logic

```mermaid
flowchart TD
    subgraph VAL["Validation checks — inference_service_validation.go"]
        H["ValidateCreate ValidateUpdate"]
        V1["Predictor required"]
        V2["Only one of model or containers per component"]
        V3["storageUri valid URI"]
        V4["Resource requests ≤ limits"]
        V5["Replicas min ≤ max"]
        V6["Explicit runtime must exist"]
        V7["Protocol version supported by runtime"]
        V8["Model format supported by runtime"]
        V9["Container ports no conflict"]
        V10["GPU resources whole numbers"]
        V11["Canary traffic 0-100"]
        RET["Returns admission.Warnings error<br/>error → REJECTED not stored in etcd"]
        H --> V1 --> V2 --> V3 --> V4 --> V5 --> V6 --> V7 --> V8 --> V9 --> V10 --> V11 --> RET
    end
    style VAL fill:#f8fafc,stroke:#334155
    style H fill:#fef3c7,color:#000
    style V1 fill:#fde68a,color:#000
    style V2 fill:#fcd34d,color:#000
    style V3 fill:#fbbf24,color:#000
    style V4 fill:#f59e0b,color:#000
    style V5 fill:#d97706,color:#fff
    style V6 fill:#b45309,color:#fff
    style V7 fill:#92400e,color:#fff
    style V8 fill:#78350f,color:#fff
    style V9 fill:#fef08a,color:#000
    style V10 fill:#fde047,color:#000
    style V11 fill:#facc15,color:#000
    style RET fill:#ef4444,color:#fff
```

### Pod Mutator Webhook

```mermaid
flowchart TD
    FW["File pkg/webhook/admission/"]
    subgraph PM["Pod mutator"]
        SCOPE["Intercepts Pod CREATE not InferenceService<br/>pods from controller"]
        M1["1 Storage initializer<br/>storageUri annotation → init container download<br/>S3 GCS Azure HTTP to /mnt/models"]
        M2["2 Agent sidecar<br/>multi-model or model updates → agent sidecar"]
        M3["3 Credentials ServiceAccount annotations<br/>AWS env or IRSA GCS key mount Azure identity env"]
        M4["4 CA bundle custom CA → mount CA ConfigMap volume"]
        SCOPE --> M1 --> M2 --> M3 --> M4
    end
    FW ~~~ PM
    style FW fill:#94a3b8,color:#000
    style PM fill:#f8fafc,stroke:#334155
    style SCOPE fill:#e0e7ff,color:#000
    style M1 fill:#818cf8,color:#fff
    style M2 fill:#6366f1,color:#fff
    style M3 fill:#4f46e5,color:#fff
    style M4 fill:#4338ca,color:#fff
```

---

## 5.4 Status Management

```mermaid
flowchart TD
    subgraph ST["Status conditions"]
        INTRO["InferenceService status has these conditions"]
        R["Ready — overall readiness AND of all below"]
        P["PredictorReady — Predictor pods running + healthy"]
        T["TransformerReady — if applicable"]
        E["ExplainerReady — if applicable"]
        I["IngressReady — Ingress VirtualService HTTPRoute OK"]
        L["LatestDeployReady — latest deployment available"]
        AGG["Controller updates status END of reconcile<br/>aggregate Deployment Knative Service etc"]
        INTRO --> R --> P --> T --> E --> I --> L --> AGG
    end
    style ST fill:#f8fafc,stroke:#334155
    style INTRO fill:#ecfdf5,color:#000
    style R fill:#6ee7b7,color:#000
    style P fill:#34d399,color:#000
    style T fill:#10b981,color:#fff
    style E fill:#059669,color:#fff
    style I fill:#047857,color:#fff
    style L fill:#065f46,color:#fff
    style AGG fill:#d1fae5,color:#000
```

---

## 5.5 Key Files Reference

| Sub-Reconciler | File |
|----------------|------|
| Main controller | `pkg/controller/v1beta1/inferenceservice/inferenceservice_controller.go` |
| Raw Kube | `reconcilers/raw/raw_kube_reconciler.go` |
| Knative | `reconcilers/knative/ksvc_reconciler.go` |
| Service | `reconcilers/service/service_reconciler.go` |
| Ingress (main) | `reconcilers/ingress/ingress_reconciler.go` |
| Ingress (HTTPRoute) | `reconcilers/ingress/httproute_reconciler.go` |
| Ingress (K8s) | `reconcilers/ingress/kube_ingress_reconciler.go` |
| HPA | `reconcilers/hpa/hpa_reconciler.go` |
| KEDA | `reconcilers/keda/keda_reconciler.go` |
| Autoscaler | `reconcilers/autoscaler/autoscaler_reconciler.go` |
| ModelConfig | `reconcilers/modelconfig/modelconfig_reconciler.go` |
| OTel | `reconcilers/otel/otel_reconciler.go` |
| CA Bundle | `reconcilers/cabundleconfigmap/cabundle_configmap_reconciler.go` |
| Deployment | `reconcilers/deployment/deployment_reconciler.go` |

---

## 5.6 Self-Check

- [ ] Can you trace the full reconciliation chain from InferenceService creation to running pods?
- [ ] What does each sub-reconciler create?
- [ ] How does runtime resolution work?
- [ ] What's the difference between the Raw Kube and Knative reconcilers?
- [ ] What does the Pod Mutator inject and why?
- [ ] How does the ingress reconciler decide which ingress type to use?
- [ ] What conditions does InferenceService status track?

---

**Previous**: [← Session 4 — KServe CRDs](../04-kserve-crds/README.md)  
**Next**: [Session 6 — Data Plane: Python SDK & Model Servers →](../06-data-plane/README.md)
