# Session 4: KServe CRDs Deep Dive

> **Duration**: 1.5 hours  
> **Goal**: Understand every KServe CRD, their fields, relationships, and how they map to Go types.  
> **Diagram**: Open [diagrams/crd-hierarchy.html](../diagrams/crd-hierarchy.html) in your browser.

---

## 4.1 CRD Overview

```mermaid
flowchart TD
    subgraph FAMILY["KServe CRD family"]
        subgraph CORE["CORE v1beta1"]
            IS["InferenceService<br/>Primary abstraction — deploys a model for serving"]
        end
        subgraph RUNTIME["RUNTIME v1alpha1"]
            direction LR
            SR["ServingRuntime<br/>Namespace-scoped<br/>Maps framework → container image"]
            CSR["ClusterServingRuntime<br/>Cluster-scoped<br/>Same for all namespaces"]
        end
        subgraph ADVANCED["ADVANCED v1alpha1"]
            direction LR
            IG["InferenceGraph<br/>DAG / ensemble inference steps"]
            TM["TrainedModel<br/>Multi-model serving — attach model to runtime"]
        end
        subgraph GENAI["GENAI v1alpha2"]
            LLM["LLMInferenceService<br/>Specialized for LLM workloads (vLLM, llm-d)"]
        end
        subgraph CACHING["CACHING v1alpha1"]
            direction LR
            LMC["LocalModelCache<br/>Pre-cache models on cluster nodes"]
            LMNG["LocalModelNodeGroup<br/>Which nodes cache which models"]
        end
        subgraph STORAGE["STORAGE v1alpha1"]
            CSC["ClusterStorageContainer<br/>Storage initializer container per protocol"]
        end
    end
    style IS fill:#2563eb,color:#fff
    style SR fill:#16a34a,color:#fff
    style CSR fill:#15803d,color:#fff
    style IG fill:#9333ea,color:#fff
    style TM fill:#7c3aed,color:#fff
    style LLM fill:#ea580c,color:#fff
    style LMC fill:#0891b2,color:#fff
    style LMNG fill:#0e7490,color:#fff
    style CSC fill:#64748b,color:#fff
    style FAMILY fill:#f8fafc,stroke:#334155
    style CORE fill:#eff6ff,stroke:#2563eb
    style RUNTIME fill:#f0fdf4,stroke:#16a34a
    style ADVANCED fill:#faf5ff,stroke:#9333ea
    style GENAI fill:#fff7ed,stroke:#ea580c
    style CACHING fill:#ecfeff,stroke:#0891b2
    style STORAGE fill:#f1f5f9,stroke:#64748b
```

---

## 4.2 InferenceService — The Main CRD

### Full Spec Breakdown

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: my-model
  namespace: default
  annotations:
    # Deployment mode: Serverless (Knative) or RawDeployment
    serving.kserve.io/deploymentMode: Serverless
    # Autoscaler class: hpa, keda, or Knative's KPA
    serving.kserve.io/autoscalerClass: hpa
    # Target metric for autoscaling
    serving.kserve.io/targetUtilizationPercentage: "70"
    # Min/max replicas
    serving.kserve.io/minReplicas: "1"
    serving.kserve.io/maxReplicas: "10"
spec:
  # PREDICTOR — Required — Runs the model
  predictor:
    # Option A: Use model spec (auto-selects runtime)
    model:
      modelFormat:
        name: sklearn          # Framework name
        version: "1"           # Framework version (optional)
      storageUri: gs://bucket/sklearn/model   # Where the model lives
      runtime: kserve-sklearnserver           # Explicit runtime (optional)
      protocolVersion: v2      # v1 or v2 inference protocol

    # Option B: Use a custom container directly
    containers:
      - name: custom-predictor
        image: my-registry/my-model:v1
        ports:
          - containerPort: 8080
            protocol: TCP

    # Shared pod-level settings
    minReplicas: 1
    maxReplicas: 5
    scaleTarget: 10            # Concurrent requests per pod
    scaleMetric: concurrency   # or rps, cpu, memory
    timeout: 60                # Request timeout in seconds

  # TRANSFORMER — Optional — Pre/post processing
  transformer:
    containers:
      - name: my-transformer
        image: my-registry/transformer:v1

  # EXPLAINER — Optional — Model explanations
  explainer:
    art:                       # ART (Adversarial Robustness Toolbox)
      type: SqueezeNet
      storageUri: gs://bucket/explainer
```

### Go Type Structure

```go
// pkg/apis/serving/v1beta1/inference_service.go

type InferenceService struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`
    Spec   InferenceServiceSpec   `json:"spec,omitempty"`
    Status InferenceServiceStatus `json:"status,omitempty"`
}

type InferenceServiceSpec struct {
    Predictor   PredictorSpec    `json:"predictor"`
    Transformer *TransformerSpec `json:"transformer,omitempty"`
    Explainer   *ExplainerSpec   `json:"explainer,omitempty"`
}
```

### Status Structure

```yaml
status:
  url: http://my-model.default.example.com
  address:
    url: http://my-model.default.svc.cluster.local
  conditions:
    - type: Ready
      status: "True"
    - type: PredictorReady
      status: "True"
    - type: IngressReady
      status: "True"
  components:
    predictor:
      url: http://my-model-predictor.default.svc.cluster.local
      readyReplicas: 2
      traffic:
        - latestRevision: true
          percent: 100
```

---

## 4.3 Predictor Types

```mermaid
flowchart TD
    subgraph PRED["Predictor options"]
        direction LR
        subgraph MS["ModelSpec — framework-aware"]
            MS1["modelFormat name sklearn<br/>storageUri gs://..."]
            MS2["Automatically:<br/>Selects runtime<br/>Injects storage<br/>Sets model path<br/>Configures proto"]
        end
        subgraph CCU["Custom container — bring your own"]
            CC1["containers: image myimg:v1<br/>ports containerPort 8080"]
            CC2["You handle:<br/>Image, model loading, inference endpoint"]
        end
    end
    subgraph FMTS["Supported model formats"]
        direction TB
        R1["sklearn • tensorflow • pytorch • xgboost"]
        R2["onnx • triton • pmml • lightgbm"]
        R3["paddle • huggingface • vLLM"]
    end
    style MS fill:#2563eb,color:#fff
    style MS1 fill:#3b82f6,color:#fff
    style MS2 fill:#1d4ed8,color:#fff
    style CCU fill:#ea580c,color:#fff
    style CC1 fill:#fb923c,color:#000
    style CC2 fill:#c2410c,color:#fff
    style PRED fill:#f8fafc,stroke:#334155
    style FMTS fill:#f0fdf4,stroke:#16a34a
    style R1 fill:#bbf7d0,color:#000
    style R2 fill:#86efac,color:#000
    style R3 fill:#4ade80,color:#000
    PRED --> FMTS
```

---

## 4.4 ServingRuntime / ClusterServingRuntime

Maps a model format to a container image + configuration.

```yaml
apiVersion: serving.kserve.io/v1alpha1
kind: ClusterServingRuntime
metadata:
  name: kserve-sklearnserver
spec:
  # Which model formats this runtime supports
  supportedModelFormats:
    - name: sklearn
      version: "1"
      autoSelect: true    # Auto-select when modelFormat matches
      priority: 1         # Priority when multiple runtimes match

  # The container that runs the model
  containers:
    - name: kserve-container
      image: kserve/sklearnserver:latest
      args:
        - --model_name={{.Name}}
        - --model_dir=/mnt/models
      resources:
        requests:
          cpu: "1"
          memory: 2Gi
        limits:
          cpu: "1"
          memory: 2Gi

  # Which inference protocols are supported
  protocolVersions:
    - v1
    - v2
```

### Runtime Selection Flow

```mermaid
flowchart LR
    subgraph SPEC["InferenceService spec"]
        MF["modelFormat name sklearn"]
        RT["runtime kserve-sklearn<br/>optional"]
    end
    subgraph SEL["Runtime selection"]
        S1["1 Find Cluster + ServingRuntimes<br/>that support sklearn"]
        S2["2 Filter by version if specified"]
        S3["3 If explicit runtime set, use it"]
        S4["4 If autoSelect true, pick by priority"]
        S5["5 Merge runtime container spec<br/>into InferenceService pod spec"]
    end
    MF --> S1
    RT --> S3
    S1 --> S2 --> S3 --> S4 --> S5
    style MF fill:#2563eb,color:#fff
    style RT fill:#3b82f6,color:#fff
    style SPEC fill:#eff6ff,stroke:#2563eb
    style S1 fill:#fef3c7,color:#000
    style S2 fill:#fde68a,color:#000
    style S3 fill:#fcd34d,color:#000
    style S4 fill:#fbbf24,color:#000
    style S5 fill:#f59e0b,color:#000
    style SEL fill:#fffbeb,stroke:#d97706
```

---

## 4.5 InferenceGraph

DAG of inference steps for ensembles, pipelines, and A/B testing.

```yaml
apiVersion: serving.kserve.io/v1alpha1
kind: InferenceGraph
metadata:
  name: model-ensemble
spec:
  nodes:
    root:                           # Entry point
      routerType: Sequence          # Sequence, Switch, Splitter, Ensemble
      steps:
        - serviceName: preprocessor
          name: preprocess
        - nodeName: ensemble-node
          name: ensemble

    ensemble-node:
      routerType: Ensemble          # Fan-out to multiple models
      steps:
        - serviceName: model-a
          name: model-a
          weight: 50
        - serviceName: model-b
          name: model-b
          weight: 50
```

```mermaid
flowchart TD
    subgraph RT["Router types"]
        subgraph SEQ["Sequence"]
            direction LR
            SQ1[A] --> SQ2[B] --> SQ3[C]
        end
        subgraph SW["Switch"]
            SWQ{condition?}
            SWQ -->|yes| SWA[A]
            SWQ -->|no| SWB[B]
        end
        subgraph SPL["Splitter"]
            direction TB
            SP0[A] --> SP1[B 50%]
            SP0 --> SP2[C 50%]
        end
        subgraph ENS["Ensemble"]
            direction LR
            EA[A]
            EB[B]
            EC[Combine]
            EA --> EC
            EB --> EC
        end
    end
    style SQ1 fill:#2563eb,color:#fff
    style SQ2 fill:#3b82f6,color:#fff
    style SQ3 fill:#1d4ed8,color:#fff
    style SWQ fill:#f59e0b,color:#000
    style SWA fill:#34d399,color:#000
    style SWB fill:#f87171,color:#000
    style SP0 fill:#8b5cf6,color:#fff
    style SP1 fill:#a78bfa,color:#000
    style SP2 fill:#c4b5fd,color:#000
    style EA fill:#ec4899,color:#fff
    style EB fill:#f472b6,color:#fff
    style EC fill:#be185d,color:#fff
    style RT fill:#f8fafc,stroke:#334155
    style SEQ fill:#eff6ff,stroke:#2563eb
    style SW fill:#fffbeb,stroke:#d97706
    style SPL fill:#faf5ff,stroke:#9333ea
    style ENS fill:#fdf2f8,stroke:#be185d
```

---

## 4.6 TrainedModel (Multi-Model Serving)

```yaml
apiVersion: serving.kserve.io/v1alpha1
kind: TrainedModel
metadata:
  name: iris-model
spec:
  inferenceService: my-isvc        # Attach to this InferenceService
  model:
    framework: sklearn
    storageUri: gs://bucket/iris
    memory: 256Mi
```

```mermaid
flowchart TD
    subgraph MMS["Multi-model serving"]
        ISVC["InferenceService<br/>1 pod, 1 runtime"]
        subgraph SRC["ServingRuntime container"]
            MA["Model A TrainedModel"]
            MB["Model B TrainedModel"]
            MC["Model C TrainedModel"]
            NOTE["All models share same process<br/>Efficient for many small models"]
        end
        ISVC --> SRC
    end
    style ISVC fill:#2563eb,color:#fff
    style SRC fill:#e0f2fe,stroke:#0284c7
    style MA fill:#16a34a,color:#fff
    style MB fill:#22c55e,color:#000
    style MC fill:#4ade80,color:#000
    style NOTE fill:#fef9c3,color:#000
    style MMS fill:#f8fafc,stroke:#334155
```

---

## 4.7 LLMInferenceService (v1alpha2)

Specialized CRD for LLM workloads.

```yaml
apiVersion: serving.kserve.io/v1alpha2
kind: LLMInferenceService
metadata:
  name: llama-service
spec:
  modelId: meta-llama/Llama-3-8B-Instruct
  backendRuntime:
    name: vllm-runtime
  poolSpec:
    minReplicas: 1
    maxReplicas: 4
    resources:
      requests:
        nvidia.com/gpu: "1"
      limits:
        nvidia.com/gpu: "1"
```

---

## 4.8 LocalModelCache / LocalModelNodeGroup

Pre-download models to nodes for fast startup.

```yaml
apiVersion: serving.kserve.io/v1alpha1
kind: LocalModelCache
metadata:
  name: llama-cache
spec:
  modelId: meta-llama/Llama-3-8B
  sourceModelUri: s3://models/llama-3-8b
  nodeGroup: gpu-nodes

---
apiVersion: serving.kserve.io/v1alpha1
kind: LocalModelNodeGroup
metadata:
  name: gpu-nodes
spec:
  nodeSelector:
    nvidia.com/gpu.present: "true"
  persistentVolumeSpec:
    accessModes: [ReadWriteOnce]
    resources:
      requests:
        storage: 100Gi
```

---

## 4.9 CRD Relationships

```mermaid
flowchart TD
    CSR2["ClusterServingRuntime"]
    SR2["ServingRuntime"]
    RUN["Runtime provides container spec"]
    ISVC2["InferenceService uses Runtime"]
    CSR2 --> RUN
    SR2 --> RUN
    RUN --> ISVC2
    ISVC2 --> D1["Deployment / Knative Service"]
    ISVC2 --> D2["Service"]
    ISVC2 --> D3["HPA / KEDA ScaledObject"]
    ISVC2 --> D4["Ingress / VirtualService / HTTPRoute"]
    ISVC2 --> D5["ConfigMap model config"]
    TM2["TrainedModel"] -->|attaches to| ISVC2
    IG2["InferenceGraph"] -->|routes to| IS3["InferenceServices"]
    IG2 --> RD["Router Deployment"]
    LMC2["LocalModelCache"] -->|uses| LMNG2["LocalModelNodeGroup"]
    LMC2 --> DS["DaemonSet pre-download on nodes"]
    CSC2["ClusterStorageContainer"] -->|defines| ST["Init Container for storage protocols"]
    LLM2["LLMInferenceService"] -->|is specialized form of| ISREF["InferenceService for LLMs"]
    LLM2 --> GPU["Pool of GPU pods"]
    style CSR2 fill:#15803d,color:#fff
    style SR2 fill:#16a34a,color:#fff
    style RUN fill:#fde68a,color:#000
    style ISVC2 fill:#2563eb,color:#fff
    style D1 fill:#93c5fd,color:#000
    style D2 fill:#93c5fd,color:#000
    style D3 fill:#93c5fd,color:#000
    style D4 fill:#93c5fd,color:#000
    style D5 fill:#93c5fd,color:#000
    style TM2 fill:#7c3aed,color:#fff
    style IG2 fill:#9333ea,color:#fff
    style IS3 fill:#3b82f6,color:#fff
    style RD fill:#c4b5fd,color:#000
    style LMC2 fill:#0891b2,color:#fff
    style LMNG2 fill:#0e7490,color:#fff
    style DS fill:#a5f3fc,color:#000
    style CSC2 fill:#64748b,color:#fff
    style ST fill:#cbd5e1,color:#000
    style LLM2 fill:#ea580c,color:#fff
    style ISREF fill:#fdba74,color:#000
    style GPU fill:#fed7aa,color:#000
```

---

## 4.10 Where CRDs Live in Code

| CRD | Go Types | Generated YAML |
|-----|----------|---------------|
| InferenceService | `pkg/apis/serving/v1beta1/inference_service.go` | `config/crd/full/` |
| ServingRuntime | `pkg/apis/serving/v1alpha1/serving_runtime.go` | `config/crd/full/` |
| ClusterServingRuntime | `pkg/apis/serving/v1alpha1/cluster_serving_runtime.go` | `config/crd/full/` |
| InferenceGraph | `pkg/apis/serving/v1alpha1/inference_graph.go` | `config/crd/full/` |
| TrainedModel | `pkg/apis/serving/v1alpha1/trained_model.go` | `config/crd/full/` |
| LLMInferenceService | `pkg/apis/serving/v1alpha2/llminferenceservice_types.go` | `config/crd/full/` |
| LocalModelCache | `pkg/apis/serving/v1alpha1/local_model_cache.go` | `config/crd/full/` |
| ClusterStorageContainer | `pkg/apis/serving/v1alpha1/cluster_storage_container.go` | `config/crd/full/` |

---

## 4.11 Self-Check

- [ ] Can you list all KServe CRDs and their purpose?
- [ ] What are the three components of an InferenceService spec?
- [ ] How does the controller select which ServingRuntime to use?
- [ ] What's the difference between ServingRuntime and ClusterServingRuntime?
- [ ] What are the four InferenceGraph router types?
- [ ] What is multi-model serving and how does TrainedModel enable it?
- [ ] What does LLMInferenceService add beyond InferenceService?

---

**Previous**: [← Session 3 — Architecture Overview](../03-kserve-architecture/README.md)  
**Next**: [Session 5 — Control Plane: Controllers & Reconcilers →](../05-control-plane/README.md)
