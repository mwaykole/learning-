# Session 1: Prerequisites & Kubernetes Fundamentals

> **Duration**: 1.5 hours  
> **Goal**: Ensure you have the foundational knowledge needed before diving into KServe internals.

---

## 1.1 Languages You Need

### Go (Primary — Control Plane)

KServe's entire control plane is written in Go. The controller, webhooks, agent, and router are all Go binaries.

**What you need to know:**

```go
// Structs with JSON/YAML tags — every CRD type looks like this
type InferenceServiceSpec struct {
    Predictor   PredictorSpec    `json:"predictor"`
    Transformer *TransformerSpec `json:"transformer,omitempty"`
    Explainer   *ExplainerSpec   `json:"explainer,omitempty"`
}

// Interfaces — controllers implement the Reconciler interface
type Reconciler interface {
    Reconcile(ctx context.Context, req Request) (Result, error)
}

// Pointer receivers — methods on CRD types
func (s *InferenceServiceSpec) SetDefaults(config *InferenceServicesConfig) {
    s.Predictor.SetDefaults(config)
}

// Error handling — you'll see this pattern thousands of times
result, err := r.Client.Get(ctx, key, obj)
if err != nil {
    return ctrl.Result{}, err
}
```

**Key Go concepts for KServe:**
- Struct embedding (CRD types embed Kubernetes types)
- Interfaces (Reconciler, Defaulter, Validator)
- Code generation via marker comments (`// +kubebuilder:...`)
- Go modules (`go.mod` / `go.sum`)
- Table-driven tests

**Learn**: [Go Tour](https://go.dev/tour/) → [Effective Go](https://go.dev/doc/effective_go)

---

### Python (Secondary — Data Plane)

Model servers and the client SDK are Python.

```python
# A custom KServe model server looks like this
import kserve

class MyModel(kserve.Model):
    def __init__(self, name: str):
        super().__init__(name)
        self.model = None
        self.ready = False

    def load(self):
        self.model = load_my_model()
        self.ready = True

    def predict(self, payload, headers=None):
        instances = payload["instances"]
        results = self.model.predict(instances)
        return {"predictions": results.tolist()}

if __name__ == "__main__":
    model = MyModel("my-model")
    model.load()
    kserve.ModelServer().start([model])
```

**Key Python concepts for KServe:**
- `async/await` (async inference handlers)
- FastAPI / Uvicorn (HTTP server framework)
- `pyproject.toml` + `uv` (dependency management)
- pytest (testing)

---

## 1.2 Kubernetes Fundamentals

### Core Objects You Must Understand

```mermaid
flowchart TD
    subgraph CLUSTER ["🏗️ Kubernetes Cluster"]
        subgraph NS ["📁 Namespace-Scoped Resources"]
            DEP("📦 Deployment<br/>Manages ReplicaSets")
            RS("🔄 ReplicaSet<br/>Maintains pod replicas")
            POD("🟢 Pod<br/>Runs containers")
            CTR("📦 Container<br/>App process")
            SVC("🌐 Service<br/>ClusterIP / NodePort / LB")
            CM("📋 ConfigMap<br/>Configuration data")
            SEC("🔒 Secret<br/>Credentials & certs")
            SA("👤 ServiceAccount<br/>Pod identity")
            HPA("📈 HPA<br/>Autoscaler")
            ING("🚪 Ingress<br/>External access")

            DEP --> RS --> POD --> CTR
            SVC -->|"routes to"| POD
            CM -->|"mounted in"| POD
            SEC -->|"mounted in"| POD
            SA -->|"attached to"| POD
            HPA -->|"scales"| DEP
            ING -->|"exposes"| SVC
        end

        subgraph CS ["🌍 Cluster-Scoped Resources"]
            CRD("🧩 CRD<br/>Extends K8s API<br/>e.g. InferenceService")
            CR("🛡️ ClusterRole<br/>RBAC permissions")
            NODE("🖥️ Node<br/>Worker machine")
        end
    end

    style CLUSTER fill:#0f172a,stroke:#334155,color:#e2e8f0
    style NS fill:#1e293b,stroke:#3b82f6,color:#e2e8f0
    style CS fill:#1e293b,stroke:#8b5cf6,color:#e2e8f0
    style DEP fill:#2563eb,stroke:#1d4ed8,color:#fff
    style RS fill:#3b82f6,stroke:#2563eb,color:#fff
    style POD fill:#10b981,stroke:#059669,color:#fff
    style CTR fill:#14b8a6,stroke:#0d9488,color:#fff
    style SVC fill:#f59e0b,stroke:#d97706,color:#fff
    style CM fill:#6366f1,stroke:#4f46e5,color:#fff
    style SEC fill:#ef4444,stroke:#dc2626,color:#fff
    style SA fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style HPA fill:#06b6d4,stroke:#0891b2,color:#fff
    style ING fill:#f97316,stroke:#ea580c,color:#fff
    style CRD fill:#ec4899,stroke:#db2777,color:#fff
    style CR fill:#a855f7,stroke:#9333ea,color:#fff
    style NODE fill:#64748b,stroke:#475569,color:#fff
```

### How KServe Uses Each Object

| K8s Object | How KServe Uses It |
|------------|-------------------|
| **Pod** | Runs model server containers (predictor, transformer, explainer) |
| **Deployment** | Created by Raw Kube reconciler for non-serverless mode |
| **Service** | Exposes model endpoints within the cluster |
| **ConfigMap** | Stores controller config (`inferenceservice-config`), model configs, CA bundles |
| **Secret** | Cloud storage credentials (S3, GCS, Azure), TLS certs |
| **ServiceAccount** | Attached to model pods for cloud credential access |
| **CRD** | Defines InferenceService, ServingRuntime, InferenceGraph, etc. |
| **Namespace** | Isolates InferenceServices per team/project |
| **RBAC** | Controller needs cluster-admin-like permissions to manage resources |
| **HPA** | Horizontal Pod Autoscaler for scaling model servers |
| **Ingress** | External access to model endpoints |

---

### Custom Resource Definitions (CRDs) — The Extension Mechanism

CRDs let you teach Kubernetes new object types. KServe adds ~10 new types.

```yaml
# This is what a CRD looks like — it DEFINES a new type
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: inferenceservices.serving.kserve.io
spec:
  group: serving.kserve.io
  versions:
    - name: v1beta1
      served: true
      storage: true
  scope: Namespaced
  names:
    plural: inferenceservices
    singular: inferenceservice
    kind: InferenceService
    shortNames: [isvc]
```

```yaml
# This is an INSTANCE of that CRD — a real InferenceService
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-iris
spec:
  predictor:
    model:
      modelFormat:
        name: sklearn
      storageUri: gs://my-bucket/sklearn/iris
```

---

## 1.3 Container & Build Tooling

### Docker / Podman

KServe builds container images for:
- `kserve-controller-manager` — the main Go controller
- `agent` — sidecar that downloads models
- `router` — request router for InferenceGraph
- `storage-initializer` — init container for model download
- Model server images (sklearn, xgboost, huggingface, etc.)

```dockerfile
# KServe's Dockerfile pattern (simplified)
# Stage 1: Build Go binary
FROM golang:1.25 AS builder
WORKDIR /workspace
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o manager ./cmd/manager

# Stage 2: Minimal runtime
FROM gcr.io/distroless/static:nonroot
COPY --from=builder /workspace/manager .
ENTRYPOINT ["/manager"]
```

### Make

All build tasks go through the Makefile:
```bash
make all          # test + build manager, agent, router
make test         # Go unit tests
make manifests    # Regenerate CRD YAML from Go types
make generate     # Regenerate deepcopy, client code
make docker-build # Build container images
make fmt          # Format Go code
make vet          # Go static analysis
```

---

## 1.4 Cloud Storage Basics

Models are stored in cloud storage and downloaded into pods at startup.

```mermaid
flowchart LR
    S3("🟠 AWS S3<br/>s3://")
    GCS("🔵 GCS<br/>gs://")
    AZURE("🔷 Azure<br/>blob")
    PVC("💾 PVC")
    HTTP("🌐 HTTP")
    OCI("📦 OCI")

    S3 --> SI
    GCS --> SI
    AZURE --> SI
    PVC --> SI
    HTTP --> SI
    OCI --> SI

    SI("⚙️ Storage Initializer<br/>init container / sidecar<br/>Downloads model artifacts")

    SI -->|"writes to"| VOL("📂 /mnt/models/<br/>emptyDir volume<br/>in the pod")

    VOL -->|"read by"| SERVER("🚀 Model Server<br/>kserve-container<br/>Serves predictions")

    style S3 fill:#FF9900,stroke:#cc7a00,color:#fff
    style GCS fill:#4285F4,stroke:#3367d6,color:#fff
    style AZURE fill:#0078D4,stroke:#005a9e,color:#fff
    style PVC fill:#326CE5,stroke:#2553b7,color:#fff
    style HTTP fill:#6B7280,stroke:#4b5563,color:#fff
    style OCI fill:#8B5CF6,stroke:#7c3aed,color:#fff
    style SI fill:#059669,stroke:#047857,color:#fff
    style VOL fill:#d97706,stroke:#b45309,color:#fff
    style SERVER fill:#dc2626,stroke:#b91c1c,color:#fff
```

| Source | URI Pattern | Example |
|--------|------------|---------|
| AWS S3 | `s3://` | `s3://my-bucket/sklearn/model` |
| Google Cloud Storage | `gs://` | `gs://kfserving-examples/models/sklearn/1.0/model` |
| Azure Blob | `https://*.blob.core.windows.net` | `https://myacct.blob.core.windows.net/models/model` |
| PVC | `pvc://` | `pvc://my-pvc/models/sklearn` |
| HTTP/HTTPS | `https://` | `https://example.com/models/model.tar.gz` |
| OCI Registry | `oci://` | `oci://registry/model:v1` |

---

## 1.5 Essential CLI Tools

```bash
# Kubernetes
kubectl get isvc                    # List InferenceServices (isvc = short name)
kubectl describe isvc my-model      # Detailed status
kubectl logs deploy/my-model-predictor  # Model server logs
kubectl get events --sort-by='.lastTimestamp'

# Go
go build ./cmd/manager              # Build controller
go test ./pkg/...                   # Run tests
go mod tidy                         # Clean dependencies
go vet ./pkg/...                    # Static analysis

# Python
uv sync                             # Install Python deps (KServe uses uv)
pytest test/e2e/                    # Run e2e tests

# Build
make all                            # Full build + test
make manifests                      # Regenerate CRDs
```

---

## 1.6 Self-Check

Before moving to Session 2, make sure you can answer:

- [ ] What is a Pod and how does it relate to containers?
- [ ] What does a Deployment do that a Pod alone doesn't?
- [ ] What is a CRD and why does KServe need them?
- [ ] What are admission webhooks (mutating vs validating)?
- [ ] What is the difference between a ConfigMap and a Secret?
- [ ] Can you write a basic Go struct with JSON tags?
- [ ] Can you write a basic Python class with `async` methods?
- [ ] What does `make test` do in a Go project?

---

**Next**: [Session 2 — Kubernetes Operator Pattern →](../02-operator-pattern/README.md)
