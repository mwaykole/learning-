# Session 8: GenAI & LLM Features

> **Duration**: 1.5 hours  
> **Goal**: Understand KServe's LLM-specific features — LLMInferenceService, vLLM, model caching, GPU serving.

---

## 8.1 The LLM Challenge

LLM serving has unique requirements that don't fit the traditional InferenceService model well:

| Aspect | Traditional (sklearn, xgboost) | LLM (Llama, Mistral) |
|--------|-------------------------------|----------------------|
| Model size | MBs | GBs–TBs |
| Load time | seconds | minutes |
| CPU / GPU | CPU is fine | GPU required |
| Request model | Stateless | Stateful (KV cache) |
| Latency | Uniform | Token-by-token streaming |
| Scaling | Simple (replicas) | Prefix caching, batching |
| Protocol | V1/V2 | OpenAI protocol |
| Container | Any container works | Needs vLLM/TGI/etc. |

---

## 8.2 LLMInferenceService (v1alpha2)

A specialized CRD designed for LLM workloads.

```yaml
apiVersion: serving.kserve.io/v1alpha2
kind: LLMInferenceService
metadata:
  name: llama-3-8b
spec:
  # The model to serve (HuggingFace model ID or storage path)
  modelId: meta-llama/Llama-3-8B-Instruct

  # The backend runtime (vLLM, llm-d, etc.)
  backendRuntime:
    name: vllm-runtime

  # Pool of GPU replicas
  poolSpec:
    minReplicas: 1
    maxReplicas: 8
    resources:
      requests:
        cpu: "4"
        memory: 16Gi
        nvidia.com/gpu: "1"
      limits:
        cpu: "4"
        memory: 16Gi
        nvidia.com/gpu: "1"
```

### Architecture

```mermaid
flowchart TD
  CR[LLMInferenceService CR]
  CTRL["LLMInferenceService Controller<br/>cmd/llmisvc, pkg/controller/v1alpha2/llmisvc/<br/>Creates pool of GPU pods and load balancer"]

  subgraph POOL["Pool of GPU Pods"]
    direction LR
    P1["Pod 1<br/>vLLM GPU 0"]
    P2["Pod 2<br/>vLLM GPU 0"]
    P3["Pod 3<br/>vLLM GPU 0"]
    PDOTS["..."]
  end

  LB["Load Balancer / Router<br/>distributes requests across GPU pods"]

  VS["vs InferenceService:<br/>• pool-based (not individual deployments)<br/>• GPU-aware scheduling<br/>• optimized for continuous batching<br/>• supports prefix caching, KV cache management"]

  CR -->|reconciled by| CTRL
  CTRL --> POOL
  CTRL --> LB
  CTRL -.-> VS

  style CR fill:#e3f2fd,stroke:#1565c0
  style CTRL fill:#fff8e1,stroke:#ff8f00
  style POOL fill:#e8f5e9,stroke:#2e7d32
  style P1 fill:#c8e6c9,stroke:#2e7d32
  style P2 fill:#c8e6c9,stroke:#2e7d32
  style P3 fill:#c8e6c9,stroke:#2e7d32
  style PDOTS fill:#c8e6c9,stroke:#2e7d32
  style LB fill:#f3e5f5,stroke:#7b1fa2
  style VS fill:#eceff1,stroke:#546e7a
```

---

## 8.3 vLLM Integration

KServe integrates vLLM through the HuggingFace server.

```mermaid
flowchart TB
  PATH["python/huggingfaceserver/huggingfaceserver/vllm/"]

  subgraph ENG["vLLM Engine"]
    CB["Continuous Batching<br/>multiple reqs processed in one GPU pass"]
    PA["PagedAttention<br/>efficient KV cache mgmt<br/>pages GPU memory like OS pages RAM<br/>reduces fragmentation"]
    PC["Prefix Caching<br/>cache KV for system prompts and common prefixes"]
    TP["Tensor Parallelism<br/>split model across multiple GPUs<br/>GPU 0 layers 0-15 GPU 1 layers 16-31"]
  end

  EP["Exposed endpoints<br/>/openai/v1/chat/completions OpenAI-compatible<br/>/openai/v1/completions text completion<br/>/v1/models/name predict KServe V1<br/>/v2/models/name infer Open Inference Protocol"]

  PATH --> ENG
  CB --- PA
  PC --- TP
  ENG --> EP

  style PATH fill:#e1f5fe,stroke:#0277bd
  style ENG fill:#fff3e0,stroke:#ef6c00
  style CB fill:#ffe0b2,stroke:#ef6c00
  style PA fill:#ffe0b2,stroke:#ef6c00
  style PC fill:#ffe0b2,stroke:#ef6c00
  style TP fill:#ffe0b2,stroke:#ef6c00
  style EP fill:#e8f5e9,stroke:#2e7d32
```

### Deploying an LLM with vLLM

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: llama-3-vllm
spec:
  predictor:
    model:
      modelFormat:
        name: huggingface
      args:
        - --backend=vllm                    # Use vLLM backend
        - --model_id=meta-llama/Llama-3-8B-Instruct
        - --max-model-len=4096
        - --gpu-memory-utilization=0.9
        - --dtype=float16
      resources:
        limits:
          nvidia.com/gpu: "1"
        requests:
          nvidia.com/gpu: "1"
          cpu: "6"
          memory: 24Gi
```

---

## 8.4 Model Caching (LocalModelCache)

```mermaid
flowchart TB
  subgraph PROB["Problem and solution"]
    PR["PROBLEM: Large models 10-100GB take minutes to download from cloud storage cold start is terrible for LLMs"]
    SOL["SOLUTION: Pre-cache models on cluster nodes"]
  end

  subgraph LMG["LocalModelNodeGroup + LocalModelCache"]
    NG["LocalModelNodeGroup gpu-nodes<br/>nodeSelector gpu true<br/>PV 500Gi SSD"]
    LC["LocalModelCache llama-cache<br/>modelId llama-3-8b<br/>sourceUri s3://models/...<br/>nodeGroup gpu-nodes"]
    LC -.->|targets nodeGroup| NG
  end

  subgraph STEPS["How it works"]
    S1["1 LocalModelCache CR created"]
    S2["2 Controller creates DaemonSet on matching nodes"]
    S3["3 DaemonSet pods download model to node-local PV"]
    S4["4 When InferenceService starts model is ALREADY on node"]
    S5["5 Pod mounts local PV instant model load"]
    S1 --> S2 --> S3 --> S4 --> S5
  end

  subgraph NODES["Nodes and pods"]
    subgraph NA["Node A GPU"]
      PVA["Local PV<br/>llama-3-8b model.safetensors tokenizer.json"]
      PA["Model Pod instant load"]
      PVA -->|mount| PA
    end
    subgraph NB["Node B GPU"]
      PVB["Local PV<br/>llama-3-8b model.safetensors tokenizer.json"]
      PB["Model Pod instant load"]
      PVB -->|mount| PB
    end
  end

  subgraph CTL["Controllers"]
    C1["cmd/localmodel cluster-level reconciler"]
    C2["cmd/localmodelnode node-level agent DaemonSet"]
  end

  PROB --> LMG
  LMG --> STEPS
  STEPS --> NODES
  CTL -.-> LMG

  style PR fill:#ffebee,stroke:#c62828
  style SOL fill:#e8f5e9,stroke:#2e7d32
  style NG fill:#e3f2fd,stroke:#1565c0
  style LC fill:#fff3e0,stroke:#ef6c00
  style STEPS fill:#f3e5f5,stroke:#7b1fa2
  style S1 fill:#f3e5f5,stroke:#7b1fa2
  style S2 fill:#f3e5f5,stroke:#7b1fa2
  style S3 fill:#f3e5f5,stroke:#7b1fa2
  style S4 fill:#f3e5f5,stroke:#7b1fa2
  style S5 fill:#f3e5f5,stroke:#7b1fa2
  style NA fill:#e0f7fa,stroke:#00838f
  style NB fill:#e0f7fa,stroke:#00838f
  style PVA fill:#b2ebf2,stroke:#00838f
  style PVB fill:#b2ebf2,stroke:#00838f
  style PA fill:#80deea,stroke:#00838f
  style PB fill:#80deea,stroke:#00838f
  style CTL fill:#eceff1,stroke:#546e7a
  style C1 fill:#cfd8dc,stroke:#546e7a
  style C2 fill:#cfd8dc,stroke:#546e7a
```

---

## 8.5 GPU Serving Best Practices

```yaml
resources:
  requests:
    nvidia.com/gpu: "1"      # Must be whole number
    cpu: "4"                # CPU for tokenization
    memory: 24Gi            # Model weights + overhead
  limits:
    nvidia.com/gpu: "1"     # Must equal request
```

| Model size (params) | FP16 memory | GPU needed |
|--------------------|------------|------------|
| 7B | ~14 GB | 1x A100 40GB |
| 13B | ~26 GB | 1x A100 80GB |
| 70B | ~140 GB | 2x A100 80GB (TP=2) |
| 405B | ~810 GB | 8x A100 80GB (TP=8) |

Plus KV cache overhead (depends on context length) and runtime overhead (~2–4 GB).

```mermaid
flowchart TB
  subgraph RES["Resource requests"]
    R1["nvidia.com/gpu whole number"]
    R2["CPU for tokenization"]
    R3["Memory weights + overhead"]
    R4["limits equal requests for GPU"]
  end

  subgraph MEM["GPU memory planning"]
    M1["Rows above plus KV cache overhead"]
    M2["Runtime overhead about 2-4 GB"]
  end

  subgraph AUTO["Autoscaling for LLMs"]
    A1["Metric options"]
    A2["GPU utilization nvidia.com/gpu"]
    A3["Request concurrency"]
    A4["Queue depth"]
    A5["Custom vLLM metrics tokens/sec queue length"]
    A6["KEDA preferred supports custom metrics"]
    A1 --> A2
    A1 --> A3
    A1 --> A4
    A1 --> A5
    A2 --> A6
    A3 --> A6
    A4 --> A6
    A5 --> A6
  end

  RES --> MEM
  MEM --> AUTO

  style RES fill:#e3f2fd,stroke:#1565c0
  style MEM fill:#fff8e1,stroke:#ff8f00
  style AUTO fill:#e8f5e9,stroke:#2e7d32
  style R1 fill:#bbdefb,stroke:#1565c0
  style R2 fill:#bbdefb,stroke:#1565c0
  style R3 fill:#bbdefb,stroke:#1565c0
  style R4 fill:#bbdefb,stroke:#1565c0
  style M1 fill:#ffecb3,stroke:#ff8f00
  style M2 fill:#ffecb3,stroke:#ff8f00
  style A1 fill:#c8e6c9,stroke:#2e7d32
  style A2 fill:#c8e6c9,stroke:#2e7d32
  style A3 fill:#c8e6c9,stroke:#2e7d32
  style A4 fill:#c8e6c9,stroke:#2e7d32
  style A5 fill:#c8e6c9,stroke:#2e7d32
  style A6 fill:#a5d6a7,stroke:#1b5e20
```

---

## 8.6 llm-d Integration

llm-d (LLM Distributed): a specialized distributed LLM serving system that KServe integrates with (see `go.mod`: `llm-d-workload-variant-autoscaler` dependency).

**Features:**

- Disaggregated prefill + decode
- KV cache aware routing
- Workload-variant autoscaling
- Prefix-aware scheduling

**Architecture:**

```mermaid
flowchart LR
  REQ[Request]
  RTR[Router]
  PRE[Prefill Pod]
  KVC[KV Cache]
  ST["KV Cache Store"]
  DEC[Decode Pod]
  RES[Response to Client]

  REQ --> RTR --> PRE --> KVC
  KVC --> ST
  ST --> DEC
  DEC --> RES

  style REQ fill:#e3f2fd,stroke:#1565c0
  style RTR fill:#fff8e1,stroke:#ff8f00
  style PRE fill:#e8f5e9,stroke:#2e7d32
  style KVC fill:#fce4ec,stroke:#c2185b
  style ST fill:#f3e5f5,stroke:#7b1fa2
  style DEC fill:#e0f2f1,stroke:#00695c
  style RES fill:#ede7f6,stroke:#5e35b1
```

---

## 8.7 Key Files Reference

| Component | Path |
|-----------|------|
| LLMInferenceService types | `pkg/apis/serving/v1alpha2/` |
| LLMISVC controller | `pkg/controller/v1alpha2/llmisvc/` |
| LLMISVC binary | `cmd/llmisvc/` |
| vLLM integration | `python/huggingfaceserver/huggingfaceserver/vllm/` |
| LocalModel controller | `pkg/controller/v1alpha1/localmodel/` |
| LocalModel binary | `cmd/localmodel/`, `cmd/localmodelnode/` |
| LocalModel CRD types | `pkg/apis/serving/v1alpha1/local_model_cache.go` |
| LLM config | `config/llmisvcconfig/` |
| LLM Helm charts | `charts/kserve-llmisvc-resources/` |
| llm-d autoscaler | `go.mod` → `llm-d-workload-variant-autoscaler` |

---

## 8.8 Self-Check

- [ ] Why does LLM serving need a separate CRD (LLMInferenceService)?
- [ ] How does vLLM's continuous batching improve throughput?
- [ ] What is PagedAttention and why does it matter?
- [ ] How does LocalModelCache speed up LLM cold starts?
- [ ] What GPU resources does a 7B parameter model need?
- [ ] What is the difference between prefill and decode phases?
- [ ] How does KServe autoscale LLM workloads?

---

**Previous**: [← Session 7 — Networking](../07-networking/README.md)  
**Next**: [Session 9 — Build, Test & Contribute →](../09-build-test/README.md)
