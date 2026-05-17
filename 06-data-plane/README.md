# Session 6: Data Plane — Python SDK & Model Servers

> **Duration**: 2 hours  
> **Goal**: Understand the Python SDK, built-in model servers, and how to write custom predictors.  
> **Diagram**: Open [diagrams/data-plane-flow.html](../diagrams/data-plane-flow.html) in your browser.

---

## 6.1 The Python SDK (`python/kserve/`)

The `kserve` Python package serves two purposes:

```mermaid
flowchart TD
  subgraph SDK["KServe Python SDK"]
    subgraph P1["Purpose 1: Server framework"]
      P1a["Build custom model servers"]
      P1b["Model — base class for all model servers<br/>load() — load model into memory<br/>predict() — handle prediction requests<br/>explain() — handle explanation requests<br/>preprocess() / postprocess()"]
      P1c["ModelServer — HTTP/gRPC FastAPI Uvicorn<br/>start() — start serving on port 8080<br/>register_model() — register a Model instance"]
      P1a --> P1b
      P1a --> P1c
    end
    subgraph P2["Purpose 2: Client SDK"]
      P2a["Call inference endpoints from Python code"]
      P2b["KServeClient<br/>create() — create InferenceService via K8s API<br/>get() — get InferenceService status<br/>delete() — delete InferenceService<br/>predict() — send prediction request<br/>explain() — send explanation request<br/>wait_isvc_ready() — wait for ISVC to be ready"]
      P2a --> P2b
    end
  end

  style SDK fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style P1 fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style P2 fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style P1a fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
  style P1b fill:#a5d6a7,stroke:#388e3c,color:#1b5e20
  style P1c fill:#a5d6a7,stroke:#388e3c,color:#1b5e20
  style P2a fill:#ffccbc,stroke:#e64a19,color:#bf360c
  style P2b fill:#ffab91,stroke:#d84315,color:#5d4037
```

---

## 6.2 Inference Protocols

```mermaid
flowchart TD
  subgraph IP["Inference protocols"]
    subgraph V1["V1 protocol — KServe legacy"]
      V1p["POST /v1/models/{model_name}:predict<br/>Body: {\"instances\": [[1,2,3,4]]}<br/>Response: {\"predictions\": [0]}"]
      V1e["POST /v1/models/{model_name}:explain<br/>Body: {\"instances\": [[1,2,3,4]]}<br/>Response: {\"explanations\": {...}}"]
    end
    subgraph V2["V2 protocol — Open Inference Protocol"]
      V2i["POST /v2/models/{model_name}/infer<br/>Body:<br/>{<br/>  \"inputs\": [{<br/>    \"name\": \"input-0\",<br/>    \"shape\": [1, 4],<br/>    \"datatype\": \"FP32\",<br/>    \"data\": [1.0, 2.0, 3.0, 4.0]<br/>  }]<br/>}<br/>Response:<br/>{<br/>  \"model_name\": \"my-model\",<br/>  \"outputs\": [{<br/>    \"name\": \"output-0\",<br/>    \"shape\": [1],<br/>    \"datatype\": \"INT64\",<br/>    \"data\": [0]<br/>  }]<br/>}"]
      V2g["Also supports: GET /v2/models/{model_name} — model metadata<br/>GET /v2/models/{model_name}/ready — readiness<br/>GET /v2/health/ready — server readiness<br/>GET /v2/health/live — server liveness"]
      V2i --> V2g
    end
    subgraph OAI["OpenAI protocol — LLMs"]
      OAIp["POST /openai/v1/chat/completions<br/>Body:<br/>{<br/>  \"model\": \"llama-3\",<br/>  \"messages\": [{\"role\": \"user\", \"content\": \"Hello!\"}],<br/>  \"stream\": true<br/>}"]
    end
  end

  style IP fill:#eceff1,stroke:#455a64,color:#263238
  style V1 fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style V1p fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style V1e fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style V2 fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style V2i fill:#90caf9,stroke:#1976d2,color:#0d47a1
  style V2g fill:#90caf9,stroke:#1976d2,color:#0d47a1
  style OAI fill:#fff3e0,stroke:#ef6c00,color:#e65100
  style OAIp fill:#ffe0b2,stroke:#f57c00,color:#bf360c
```

---

## 6.3 Built-in Model Servers

| Directory | Framework | Use Case |
|-----------|-----------|----------|
| `huggingfaceserver/` | HuggingFace + vLLM | Transformers, LLMs, NLP, Vision, GenAI |
| `sklearnserver/` | scikit-learn | Classical ML, tabular data |
| `xgbserver/` | XGBoost | Gradient boosting, tabular data |
| `lgbserver/` | LightGBM | Gradient boosting |
| `pmmlserver/` | PyPMML | PMML model format |
| `paddleserver/` | PaddlePaddle | Baidu's DL framework |
| `artexplainer/` | ART | Model explanations |
| `aiffairness/` | AIF360 | Fairness metrics |
| `storage/` | N/A | Storage initializer (downloads models) |

---

## 6.4 Anatomy of a Model Server

Using sklearn server as an example:

```
python/sklearnserver/
├── pyproject.toml              # Dependencies (scikit-learn, kserve SDK)
├── sklearnserver/
│   ├── __init__.py
│   ├── __main__.py             # Entry point: parse args + start server
│   └── model.py                # SKLearnModel class
└── tests/
    └── test_model.py
```

```python
# Simplified model.py
class SKLearnModel(kserve.Model):
    def __init__(self, name, model_dir):
        super().__init__(name)
        self.model_dir = model_dir

    def load(self):
        # Load pickle/joblib model file
        model_path = os.path.join(self.model_dir, "model.pkl")
        self.model = joblib.load(model_path)
        self.ready = True

    def predict(self, payload, headers=None):
        # V1 protocol
        instances = payload["instances"]
        result = self.model.predict(np.array(instances))
        return {"predictions": result.tolist()}

# __main__.py
parser = argparse.ArgumentParser()
parser.add_argument("--model_name", required=True)
parser.add_argument("--model_dir", required=True)
args = parser.parse_args()

model = SKLearnModel(args.model_name, args.model_dir)
model.load()
kserve.ModelServer().start([model])
```

---

## 6.5 The HuggingFace Server (Most Important for GenAI)

```
python/huggingfaceserver/
├── pyproject.toml
├── huggingfaceserver/
│   ├── __main__.py
│   ├── model.py                    # HuggingFace Transformers model
│   ├── vllm/
│   │   ├── vllm_model.py          # vLLM backend for LLMs
│   │   └── vllm_completions.py    # OpenAI-compatible completions
│   ├── encoder_model.py           # Embedding models
│   ├── generative_model.py        # Text generation models
│   └── task.py                    # Task detection (classification, generation, etc.)
└── tests/
```

```mermaid
flowchart TD
  REQ["Request"]
  RTR["FastAPI Router"]
  REQ --> RTR
  RTR --> V1["/v1/models/{name}:predict"]
  V1 --> TD["Task Detection<br/>text-classification<br/>text-generation<br/>fill-mask<br/>token-classification<br/>sequence-to-sequence"]
  TD --> TFM["Transformers Pipeline<br/>CPU/GPU"]
  TD --> VLLM["vLLM Engine<br/>GPU only"]
  RTR --> OAI_R["/openai/v1/chat/completions"]
  OAI_R --> OAI_B["vLLM OpenAI-compatible API"]
  RTR --> V2R["/v2/models/{name}/infer"]
  V2R --> OIP["Open Inference Protocol"]

  style REQ fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style RTR fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style V1 fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style TD fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style TFM fill:#a5d6a7,stroke:#2e7d32,color:#1b5e20
  style VLLM fill:#ffccbc,stroke:#e64a19,color:#bf360c
  style OAI_R fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style OAI_B fill:#e1bee7,stroke:#8e24aa,color:#4a148c
  style V2R fill:#e0f7fa,stroke:#00838f,color:#006064
  style OIP fill:#b2ebf2,stroke:#0097a7,color:#006064
```

---

## 6.6 Writing a Custom Model Server

### Step 1: Create the Model Class

```python
import kserve
from typing import Dict

class MyCustomModel(kserve.Model):
    def __init__(self, name: str):
        super().__init__(name)
        self.model = None

    def load(self):
        """Called once at startup. Load your model here."""
        # Load from /mnt/models (where storage initializer puts it)
        self.model = load_model("/mnt/models")
        self.ready = True

    async def predict(
        self,
        payload: Dict,
        headers: Dict[str, str] = None
    ) -> Dict:
        """Called for each prediction request."""
        instances = payload.get("instances", [])
        predictions = self.model.predict(instances)
        return {"predictions": predictions}

    async def explain(
        self,
        payload: Dict,
        headers: Dict[str, str] = None
    ) -> Dict:
        """Called for each explanation request (optional)."""
        return {"explanations": [...]}
```

### Step 2: Create the Server Entry Point

```python
import argparse
import kserve

from my_model import MyCustomModel

parser = argparse.ArgumentParser()
parser.add_argument("--model_name", default="my-model")
args, _ = parser.parse_known_args()

model = MyCustomModel(args.model_name)
model.load()
kserve.ModelServer().start([model])
```

### Step 3: Deploy as InferenceService

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: my-custom-model
spec:
  predictor:
    containers:
      - name: kserve-container
        image: my-registry/my-custom-model:latest
        args:
          - --model_name=my-custom-model
```

---

## 6.7 Writing a Custom Transformer

```python
import kserve
from typing import Dict

class MyTransformer(kserve.Model):
    def __init__(self, name: str, predictor_host: str):
        super().__init__(name)
        self.predictor_host = predictor_host

    async def preprocess(
        self,
        payload: Dict,
        headers: Dict[str, str] = None
    ) -> Dict:
        """Transform input before sending to predictor."""
        raw_input = payload["instances"]
        processed = normalize_and_tokenize(raw_input)
        return {"instances": processed}

    async def postprocess(
        self,
        payload: Dict,
        headers: Dict[str, str] = None
    ) -> Dict:
        """Transform predictor output before returning to client."""
        predictions = payload["predictions"]
        labels = decode_labels(predictions)
        return {"predictions": labels}
```

```mermaid
flowchart LR
  C["Client"]
  T1["Transformer<br/>preprocess()"]
  P["Predictor<br/>predict()"]
  T2["Transformer<br/>postprocess()"]
  C2["Client"]
  C --> T1 --> P --> T2 --> C2
  NOTE["Transformer forwards to the predictor host.<br/>Implement preprocess() and postprocess() only."]
  NOTE -.-> T1

  style C fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style C2 fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style T1 fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style T2 fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style P fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style NOTE fill:#fce4ec,stroke:#c2185b,color:#880e4f
```

---

## 6.8 Storage Initializer

```mermaid
flowchart TD
  subgraph SI["Storage initializer — python/storage/"]
    ROLE["Runs as INIT CONTAINER before the model server starts."]
    JOB["Job: Download model from storageUri to /mnt/models"]
    ROLE --> JOB
    subgraph PROT["Supported protocols"]
      direction LR
      P1["s3:// AWS S3"]
      P2["gs:// GCS"]
      P3["https:// Azure HTTP URL"]
      P4["hdfs:// Hadoop"]
      P5["pvc:// K8s PVC"]
      P6["oci:// OCI Registry"]
      P7["hf:// HuggingFace Hub"]
    end
    JOB -.-> PROT
    F1["1. Pod starts with init container"]
    F2["2. Init container reads storageUri from env or annotations"]
    F3["3. Downloads model to shared volume /mnt/models"]
    F4["4. Init container exits"]
    F5["5. Model server container starts, loads from /mnt/models"]
    JOB --> F1 --> F2 --> F3 --> F4 --> F5
  end

  style SI fill:#eceff1,stroke:#455a64,color:#263238
  style ROLE fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style JOB fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style PROT fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style P1 fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style P2 fill:#a5d6a7,stroke:#2e7d32,color:#1b5e20
  style P3 fill:#90caf9,stroke:#1976d2,color:#0d47a1
  style P4 fill:#ffccbc,stroke:#e64a19,color:#bf360c
  style P5 fill:#e1bee7,stroke:#8e24aa,color:#4a148c
  style P6 fill:#ffe0b2,stroke:#f57c00,color:#e65100
  style P7 fill:#f8bbd0,stroke:#c2185b,color:#880e4f
  style F1 fill:#fafafa,stroke:#616161,color:#212121
  style F2 fill:#fafafa,stroke:#616161,color:#212121
  style F3 fill:#fafafa,stroke:#616161,color:#212121
  style F4 fill:#fafafa,stroke:#616161,color:#212121
  style F5 fill:#fafafa,stroke:#616161,color:#212121
```

---

## 6.9 The Model Agent (Sidecar)

```mermaid
flowchart TD
  subgraph MA["Model Agent — cmd/agent + pkg/agent"]
    INTRO["Unlike the init container (one-shot), the Agent runs continuously as a SIDECAR."]
    UC["Use cases:<br/>Multi-model serving (TrainedModel — load/unload models)<br/>Model updates (watch for new model versions)<br/>Model sync (keep local copy in sync with remote)"]
    INTRO --> UC
    subgraph POD["Pod"]
      AG["Agent Sidecar<br/>Watches for new models"]
      VOL["/mnt/models/<br/>model-a/ model-b/ model-c/"]
      MS["Model Server (predictor)<br/>Loads from /mnt/models"]
      AG --> VOL
      MS --> VOL
    end
    UC --> POD
  end

  style MA fill:#eceff1,stroke:#455a64,color:#263238
  style INTRO fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style UC fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style POD fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style AG fill:#ffccbc,stroke:#e64a19,color:#bf360c
  style VOL fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style MS fill:#90caf9,stroke:#1976d2,color:#0d47a1
```

---

## 6.10 Key Files Reference

| Component | Path |
|-----------|------|
| KServe SDK core | `python/kserve/kserve/` |
| Model base class | `python/kserve/kserve/model.py` |
| Model server | `python/kserve/kserve/model_server.py` |
| HuggingFace server | `python/huggingfaceserver/` |
| vLLM integration | `python/huggingfaceserver/huggingfaceserver/vllm/` |
| SKLearn server | `python/sklearnserver/` |
| XGBoost server | `python/xgbserver/` |
| Storage initializer | `python/storage/` |
| Custom model example | `python/custom_model/` |
| Custom transformer example | `python/custom_transformer/` |
| Agent (Go) | `cmd/agent/`, `pkg/agent/` |

---

## 6.11 Self-Check

- [ ] What are the two purposes of the kserve Python SDK?
- [ ] What's the difference between V1 and V2 inference protocol?
- [ ] How do you write a custom model server?
- [ ] What methods does a custom Model class need to implement?
- [ ] How does a Transformer flow work (preprocess → predict → postprocess)?
- [ ] What does the storage initializer do?
- [ ] When is the Agent sidecar used instead of the init container?
- [ ] Which server handles HuggingFace + vLLM workloads?

---

**Previous**: [← Session 5 — Control Plane](../05-control-plane/README.md)  
**Next**: [Session 7 — Networking & Ingress Modes →](../07-networking/README.md)
