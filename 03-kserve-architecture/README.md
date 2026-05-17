# Session 3: KServe Architecture Overview

> **Duration**: 1.5 hours  
> **Goal**: Understand the full KServe architecture — control plane, data plane, and how they interact.  
> **Diagram**: Open [diagrams/kserve-overview.html](../diagrams/kserve-overview.html) in your browser alongside this session.

---

## 3.1 The Big Picture

KServe has two planes:

```mermaid
flowchart TB
  subgraph SYS["KSERVE SYSTEM"]
    subgraph CP["CONTROL PLANE"]
      CPB["Written in: Go<br/>Runs as: kserve-controller-manager Deployment<br/><br/>Responsibilities:<br/>• Watch InferenceService CRDs<br/>• Create/update Deployments, Services, Ingress<br/>• Configure autoscaling (HPA/KEDA/Knative)<br/>• Inject storage credentials<br/>• Validate and default CRD specs<br/>• Manage model configuration<br/><br/>Key binaries: manager, agent, router"]
    end
    subgraph DP["DATA PLANE"]
      DPB["Written in: Python (+ prebuilt C++ servers like Triton)<br/>Runs as: Model server Pods<br/><br/>Responsibilities:<br/>• Load ML models into memory<br/>• Serve inference requests (predict/explain)<br/>• Handle pre/post-processing (transformers)<br/>• Scale based on request load<br/><br/>Key servers: HuggingFace/vLLM, SKLearn, XGBoost,<br/>TensorFlow Serving, Triton, ONNX Runtime"]
    end
    CPB -->|"creates & manages"| DPB
  end
  style CPB fill:#ffffff,stroke:#1565c0,color:#000
  style DPB fill:#ffffff,stroke:#2e7d32,color:#000
  style CP fill:#bbdefb,stroke:#1565c0,color:#000
  style DP fill:#c8e6c9,stroke:#2e7d32,color:#000
  style SYS fill:#eceff1,stroke:#37474f,color:#000
```

---

## 3.2 Control Plane Components

### The Controller Manager (`cmd/manager`)

The single most important binary. It runs all controllers and webhooks in one process.

```mermaid
flowchart TB
  subgraph CCM["kserve-controller-manager"]
    subgraph CTRL["CONTROLLERS"]
      CT["• InferenceService Controller<br/>• InferenceGraph Controller<br/>• TrainedModel Controller<br/>• ClusterServingRuntime Controller<br/>• LocalModel Controllers<br/>• LLMInferenceService Controller"]
    end
    subgraph WH["WEBHOOKS"]
      WHN["• InferenceService Defaulter<br/>• InferenceService Validator<br/>• ServingRuntime Validator<br/>• Pod Mutator (inject storage init, agent sidecar, credentials)<br/>• LLMInferenceService Defaulter + Validator<br/>• LocalModel Validators"]
    end
    subgraph SHR["SHARED STATE"]
      SHN["• K8s Cache (watches)<br/>• Leader Election<br/>• Metrics Server<br/>• Health Probes"]
    end
    CTRL --- WH
    WH --- SHR
  end
  style CT fill:#e3f2fd,stroke:#0d47a1,color:#000
  style WHN fill:#fff3e0,stroke:#e65100,color:#000
  style SHN fill:#f3e5f5,stroke:#6a1b9a,color:#000
  style CTRL fill:#90caf9,stroke:#0d47a1,color:#000
  style WH fill:#ffcc80,stroke:#e65100,color:#000
  style SHR fill:#ce93d8,stroke:#4a148c,color:#000
  style CCM fill:#eceff1,stroke:#37474f,color:#000
```

### The Agent (`cmd/agent`)

A sidecar container injected into model pods:

```mermaid
flowchart TB
  subgraph POD["MODEL POD"]
    direction LR
    MS["Model Server (predictor)<br/>Loads model from /mnt/models<br/>Serves predictions"]
    AG["Agent (sidecar)<br/>• Downloads model from cloud storage<br/>• Watches for model updates<br/>• Syncs new model versions"]
    AG -->|to /mnt/models| MS
  end
  SV["Shared Volume /mnt/models/"]
  MS --- SV
  AG --- SV
  style MS fill:#90caf9,stroke:#1565c0,color:#000
  style AG fill:#ffcc80,stroke:#e65100,color:#000
  style POD fill:#eceff1,stroke:#37474f,color:#000
  style SV fill:#c8e6c9,stroke:#2e7d32,color:#000
```

### The Router (`cmd/router`)

Handles request routing for InferenceGraph (DAG of services):

```mermaid
flowchart TD
  IG0[InferenceGraph] --> RUV[Router]
  RUV --> NA["Node A (preproc)"]
  RUV --> NB["Node B (model1)"]
  RUV --> NC["Node C (model2)"]
  NA --> ND["Node D (ensemble)"]
  NB --> ND
  NC --> ND
  style IG0 fill:#cfd8dc,stroke:#455a64,color:#000
  style RUV fill:#ffb74d,stroke:#e65100,color:#000
  style NA fill:#90caf9,stroke:#0d47a1,color:#000
  style NB fill:#a5d6a7,stroke:#2e7d32,color:#000
  style NC fill:#a5d6a7,stroke:#2e7d32,color:#000
  style ND fill:#ce93d8,stroke:#6a1b9a,color:#000
```

---

## 3.3 Data Plane Components

### InferenceService Components

Each InferenceService can have up to three components:

```mermaid
flowchart LR
  subgraph ISVC["InferenceService"]
    REQ[Request] --> TR["TRANSFORMER (optional)<br/>Pre/post processing<br/>Examples: Tokenize, Normalize, Feature extraction"]
    TR --> PR["PREDICTOR (required)<br/>Runs the ML model<br/>Examples: sklearn, tensorflow, pytorch, xgboost, vLLM"]
    PR --> EX["EXPLAINER (optional)<br/>Explains predictions<br/>Examples: SHAP, LIME, ART"]
  end
  FOOT["Each component runs as a separate Deployment/KnativeService"]
  EX --> FOOT
  style REQ fill:#e3f2fd,stroke:#1565c0,color:#000
  style TR fill:#fff9c4,stroke:#f9a825,color:#000
  style PR fill:#90caf9,stroke:#0d47a1,color:#000
  style EX fill:#ce93d8,stroke:#6a1b9a,color:#000
  style FOOT fill:#eceff1,stroke:#546e7a,color:#000
  style ISVC fill:#fafafa,stroke:#424242,color:#000
```

### ServingRuntime — The Framework-to-Container Mapping

```mermaid
flowchart TB
  subgraph SR["HOW SERVINGRUNTIME WORKS"]
    IS["InferenceService says: I'm an sklearn model<br/>spec:<br/>predictor:<br/>model:<br/>modelFormat:<br/>name: sklearn<br/>storageUri: gs://..."]
    RT["ServingRuntime says: sklearn runs in this container image with these args<br/>spec:<br/>containers:<br/>- image: kserve/sklearnserver:latest<br/>args:<br/>- --model_name=...<br/>- --model_dir=..."]
    IS -->|modelFormat| RT
    SM["The controller MATCHES the modelFormat to a ServingRuntime, then uses its container spec to create the Deployment."]
    RT --> SM
  end
  style IS fill:#90caf9,stroke:#0d47a1,color:#000
  style RT fill:#fff59d,stroke:#f57f17,color:#000
  style SM fill:#c8e6c9,stroke:#2e7d32,color:#000
  style SR fill:#eceff1,stroke:#37474f,color:#000
```

---

## 3.4 Deployment Modes

KServe supports two deployment modes:

```mermaid
flowchart TB
  subgraph DM["Deployment modes"]
    subgraph M1["MODE 1: SERVERLESS (Knative) — DEFAULT"]
      N1["InferenceService<br/>▼<br/>Knative Service (ksvc)<br/>├── Knative Route (traffic splitting)<br/>├── Knative Configuration<br/>│   └── Knative Revision<br/>│       └── Deployment + Pods<br/>└── Knative Autoscaler (KPA)<br/>    └── Scale to zero when idle<br/><br/>PROS: Scale-to-zero, canary rollouts, request-based scaling<br/>CONS: Requires Knative Serving installed"]
    end
    subgraph M2["MODE 2: RAW KUBERNETES — LIGHTWEIGHT"]
      N2["InferenceService<br/>├── Deployment + Pods<br/>├── Service (ClusterIP)<br/>├── HPA or KEDA ScaledObject<br/>└── Ingress / HTTPRoute / VirtualService<br/><br/>PROS: No Knative dependency, simpler stack<br/>CONS: No scale-to-zero, no built-in canary"]
    end
    M1 --- M2
  end
  style M1 fill:#e3f2fd,stroke:#1565c0,color:#000
  style M2 fill:#e8f5e9,stroke:#2e7d32,color:#000
  style N1 fill:#bbdefb,stroke:#0d47a1,color:#000
  style N2 fill:#c8e6c9,stroke:#1b5e20,color:#000
  style DM fill:#eceff1,stroke:#37474f,color:#000
```

Set via annotation:
```yaml
metadata:
  annotations:
    serving.kserve.io/deploymentMode: RawDeployment   # or Serverless (default)
```

---

## 3.5 Request Flow — End to End

```mermaid
flowchart LR
  CRQ[Client Request] --> IG2["Ingress Gateway<br/>Istio / Envoy / nginx"]
  IG2 --> KR2["KServe Routing<br/>Istio / GatewayAPI / Knative"]
  KR2 --> MP2["Model Pod<br/>Init Ctnr (download model)<br/>Model Server (predict)<br/>Agent (sidecar)"]
  style CRQ fill:#e3f2fd,stroke:#1565c0,color:#000
  style IG2 fill:#fff9c4,stroke:#f9a825,color:#000
  style KR2 fill:#ffcc80,stroke:#ef6c00,color:#000
  style MP2 fill:#c8e6c9,stroke:#2e7d32,color:#000
```

---

## 3.6 Configuration System

```mermaid
flowchart TB
  subgraph CFG["KSERVE CONFIGURATION LAYERS"]
    L1["LAYER 1: inferenceservice-config ConfigMap<br/>Namespace: kserve-system<br/>Contains:<br/>• Default deployment mode (Serverless/RawDeployment)<br/>• Default ingress config (domain, URL scheme, class)<br/>• Default resource limits<br/>• Logger/batcher config<br/>• Autoscaler settings"]
    L2["LAYER 2: ServingRuntime / ClusterServingRuntime<br/>Maps model formats → container images<br/>Can be per-namespace (ServingRuntime) or cluster-wide"]
    L3["LAYER 3: InferenceService spec<br/>User-provided overrides per model deployment<br/>• Custom resources, env vars, args<br/>• Explicit runtime selection<br/>• Annotations for behavior control"]
    PR["PRIORITY: InferenceService > ServingRuntime > ConfigMap"]
    L1 --> L2 --> L3 --> PR
  end
  style L1 fill:#90caf9,stroke:#0d47a1,color:#000
  style L2 fill:#fff59d,stroke:#f57f17,color:#000
  style L3 fill:#a5d6a7,stroke:#2e7d32,color:#000
  style PR fill:#f48fb1,stroke:#880e4f,color:#000
  style CFG fill:#eceff1,stroke:#37474f,color:#000
```

---

## 3.7 Codebase Map

```
pkg/
├── apis/serving/               ◀── CRD TYPE DEFINITIONS
│   ├── v1alpha1/               ◀── InferenceGraph, ServingRuntime, TrainedModel, LocalModel
│   ├── v1alpha2/               ◀── LLMInferenceService
│   └── v1beta1/                ◀── InferenceService (the main one)
│
├── controller/                 ◀── RECONCILIATION LOGIC
│   ├── v1beta1/
│   │   └── inferenceservice/   ◀── InferenceService controller + sub-reconcilers
│   └── v1alpha1/
│       ├── inferencegraph/     ◀── InferenceGraph controller
│       ├── trainedmodel/       ◀── TrainedModel controller
│       └── localmodel/         ◀── LocalModel controllers
│
├── webhook/                    ◀── ADMISSION WEBHOOKS
│   └── admission/              ◀── Pod mutator (inject init containers, sidecars)
│
├── constants/                  ◀── ALL CONSTANTS (annotations, labels, defaults)
├── credentials/                ◀── Cloud credential injection (S3, GCS, Azure)
├── agent/                      ◀── Model download/sync agent logic
├── utils/                      ◀── Shared utilities
└── client/                     ◀── Generated K8s client (clientset, informers, listers)
```

---

## 3.8 Self-Check

- [ ] Can you draw the control plane vs data plane split from memory?
- [ ] What are the three components of an InferenceService?
- [ ] What's the difference between Serverless and RawDeployment mode?
- [ ] What does the Agent sidecar do?
- [ ] What does a ServingRuntime define?
- [ ] What is the `inferenceservice-config` ConfigMap?
- [ ] Can you trace a request from client to model prediction?

---

**Previous**: [← Session 2 — Operator Pattern](../02-operator-pattern/README.md)  
**Next**: [Session 4 — KServe CRDs Deep Dive →](../04-kserve-crds/README.md)
