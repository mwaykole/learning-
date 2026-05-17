# Session 9: Build, Test & Contribute

> **Duration**: 1.5 hours  
> **Goal**: Know how to build, test, and contribute to KServe — from local development to PR submission.

---

## 9.1 Build System Overview

```mermaid
flowchart TB
  subgraph FILES["Repo build inputs"]
    M[Makefile<br/>main build targets]
    MT[Makefile.tools.mk<br/>tool installation]
    DE[kserve-deps.env<br/>dependency versions]
    IE[kserve-images.env<br/>container image tags]
  end

  subgraph KT["Key targets"]
    A["make all<br/>test + build manager agent router"]
    B["make test<br/>Go unit tests with envtest"]
    C["make manager<br/>Build controller binary"]
    D["make agent<br/>Build model agent binary"]
    E["make router<br/>Build InferenceGraph router"]
    F["make manifests<br/>Regenerate CRD YAML from Go types"]
    G["make generate<br/>Regenerate deepcopy + client code"]
    H["make fmt<br/>Format Go code"]
    I["make vet<br/>Go static analysis"]
    J["make go-lint<br/>Run golangci-lint"]
    K["make py-fmt<br/>Format Python code ruff"]
    L["make py-lint<br/>Lint Python code ruff"]
    N["make tidy<br/>go mod tidy Go + qpext"]
    O["make docker-build-*<br/>Build container images"]
  end

  FILES --> KT

  style M fill:#e3f2fd,stroke:#1565c0
  style MT fill:#e3f2fd,stroke:#1565c0
  style DE fill:#fff8e1,stroke:#ff8f00
  style IE fill:#fff8e1,stroke:#ff8f00
  style KT fill:#e8f5e9,stroke:#2e7d32
  style A fill:#c8e6c9,stroke:#2e7d32
  style B fill:#c8e6c9,stroke:#2e7d32
  style C fill:#c8e6c9,stroke:#2e7d32
  style D fill:#c8e6c9,stroke:#2e7d32
  style E fill:#c8e6c9,stroke:#2e7d32
  style F fill:#c8e6c9,stroke:#2e7d32
  style G fill:#c8e6c9,stroke:#2e7d32
  style H fill:#c8e6c9,stroke:#2e7d32
  style I fill:#c8e6c9,stroke:#2e7d32
  style J fill:#c8e6c9,stroke:#2e7d32
  style K fill:#c8e6c9,stroke:#2e7d32
  style L fill:#c8e6c9,stroke:#2e7d32
  style N fill:#c8e6c9,stroke:#2e7d32
  style O fill:#c8e6c9,stroke:#2e7d32
```

---

## 9.2 Local Development Setup

```mermaid
flowchart TB
  subgraph PRQ["Prerequisites"]
    P1["Go 1.25+ check go.mod for exact version"]
    P2["Python 3.11+"]
    P3["Docker or Podman"]
    P4["kubectl + access to K8s cluster or kind minikube"]
    P5["make"]
    P6["uv Python package manager used by KServe"]
  end

  subgraph S1["Step 1 Clone and build"]
    S1a["git clone https://github.com/kserve/kserve.git"]
    S1b["cd kserve"]
    S1c["make all downloads tools runs tests builds bins"]
    S1a --> S1b --> S1c
  end

  subgraph S2["Step 2 Run tests"]
    S2a["make setup-envtest download K8s test binaries"]
    S2b["make test run all Go unit tests"]
    S2a --> S2b
  end

  subgraph S3["Step 3 Regenerate after API changes"]
    S3a["make generate deepcopy client code"]
    S3b["make manifests CRD YAML RBAC webhook config"]
    S3a --> S3b
  end

  subgraph S4["Step 4 Build images"]
    S4a["make docker-build-manager controller image"]
    S4b["make docker-build-agent agent image"]
    S4c["make docker-build-router router image"]
    S4a --> S4b --> S4c
  end

  PRQ --> S1 --> S2 --> S3 --> S4

  style PRQ fill:#e3f2fd,stroke:#1565c0
  style P1 fill:#bbdefb,stroke:#1565c0
  style P2 fill:#bbdefb,stroke:#1565c0
  style P3 fill:#bbdefb,stroke:#1565c0
  style P4 fill:#bbdefb,stroke:#1565c0
  style P5 fill:#bbdefb,stroke:#1565c0
  style P6 fill:#bbdefb,stroke:#1565c0
  style S1 fill:#fff8e1,stroke:#ff8f00
  style S2 fill:#fff8e1,stroke:#ff8f00
  style S3 fill:#fff8e1,stroke:#ff8f00
  style S4 fill:#fff8e1,stroke:#ff8f00
  style S1a fill:#ffecb3,stroke:#ff8f00
  style S1b fill:#ffecb3,stroke:#ff8f00
  style S1c fill:#ffecb3,stroke:#ff8f00
  style S2a fill:#ffecb3,stroke:#ff8f00
  style S2b fill:#ffecb3,stroke:#ff8f00
  style S3a fill:#ffecb3,stroke:#ff8f00
  style S3b fill:#ffecb3,stroke:#ff8f00
  style S4a fill:#ffecb3,stroke:#ff8f00
  style S4b fill:#ffecb3,stroke:#ff8f00
  style S4c fill:#ffecb3,stroke:#ff8f00
```

---

## 9.3 Go Testing

### Unit Tests with envtest

```mermaid
flowchart TB
  subgraph ENV["envtest provides"]
    E1["Real API server kube-apiserver binary"]
    E2["Real etcd etcd binary"]
    E3["CRDs loaded from config/crd/"]
    E4["No kubelet no scheduler no nodes"]
  end

  subgraph SUITE["Test suite"]
    subgraph BS["BeforeSuite"]
      B1["Start envtest API server + etcd"]
      B2["Install CRDs"]
      B3["Create Manager + register controller"]
      B4["Start Manager in background goroutine"]
      B1 --> B2 --> B3 --> B4
    end
    subgraph TC["Test cases"]
      T1["Create InferenceService via k8sClient"]
      T2["Wait for controller to reconcile Eventually"]
      T3["Assert expected Deployments Services created"]
      T4["Assert status conditions set correctly"]
      T1 --> T2 --> T3 --> T4
    end
    subgraph AS["AfterSuite"]
      A1["Stop Manager"]
      A2["Stop envtest"]
      A1 --> A2
    end
    BS --> TC --> AS
  end

  ENV --> SUITE

  style ENV fill:#e3f2fd,stroke:#1565c0
  style E1 fill:#bbdefb,stroke:#1565c0
  style E2 fill:#bbdefb,stroke:#1565c0
  style E3 fill:#bbdefb,stroke:#1565c0
  style E4 fill:#bbdefb,stroke:#1565c0
  style SUITE fill:#f3e5f5,stroke:#7b1fa2
  style BS fill:#e1bee7,stroke:#7b1fa2
  style TC fill:#e1bee7,stroke:#7b1fa2
  style AS fill:#e1bee7,stroke:#7b1fa2
```

### Running specific tests

```bash
# All tests
make test

# Specific package
go test ./pkg/controller/v1beta1/inferenceservice/... -v

# Specific test by name
go test ./pkg/apis/serving/v1beta1/... -run TestInferenceServiceValidation -v

# With coverage
go test ./pkg/... -coverprofile=coverage.out
go tool cover -html=coverage.out
```

### Test patterns used

```go
// Table-driven tests (most common pattern)
func TestValidation(t *testing.T) {
    tests := []struct {
        name    string
        isvc    *InferenceService
        wantErr bool
    }{
        {
            name: "valid predictor",
            isvc: &InferenceService{
                Spec: InferenceServiceSpec{
                    Predictor: PredictorSpec{...},
                },
            },
            wantErr: false,
        },
        {
            name: "missing predictor",
            isvc: &InferenceService{
                Spec: InferenceServiceSpec{},
            },
            wantErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := tt.isvc.ValidateCreate()
            if (err != nil) != tt.wantErr {
                t.Errorf("got error %v, wantErr %v", err, tt.wantErr)
            }
        })
    }
}

// Gomega matchers (for controller tests)
Eventually(func() bool {
    dep := &appsv1.Deployment{}
    err := k8sClient.Get(ctx, key, dep)
    return err == nil && dep.Status.ReadyReplicas == 1
}, timeout, interval).Should(BeTrue())
```

---

## 9.4 Python Testing

```mermaid
flowchart TB
  subgraph UNIT["Unit tests per model server"]
    U1["cd python/sklearnserver"]
    U2["uv sync install dependencies"]
    U3["pytest tests/ -v run tests"]
    U1 --> U2 --> U3
  end

  subgraph E2E["E2E tests location test/e2e/"]
    ROOT[test/e2e]
    PRED[predictor Predictor e2e]
    TRF[transformer Transformer e2e]
    GRA[graph InferenceGraph]
    LOG[logger Request logger]
    EXP[explainer Explainer]
    LLM[llmisvc LLMInferenceService]
    MC[modelcache LocalModelCache]
    QP[qpext Queue proxy extension]
    HELM[helm Helm chart tests]
    STOR[storagespec Storage spec]
    DATA[data Test data files]
    CF[conftest.py Shared fixtures]
    PI[pytest.ini Pytest configuration]
    ROOT --> PRED
    ROOT --> TRF
    ROOT --> GRA
    ROOT --> LOG
    ROOT --> EXP
    ROOT --> LLM
    ROOT --> MC
    ROOT --> QP
    ROOT --> HELM
    ROOT --> STOR
    ROOT --> DATA
    ROOT --> CF
    ROOT --> PI
  end

  RUN["Run e2e requires cluster with KServe:<br/>pytest test/e2e/predictor/ -v"]

  UNIT --> E2E
  E2E --> RUN

  style UNIT fill:#e3f2fd,stroke:#1565c0
  style U1 fill:#bbdefb,stroke:#1565c0
  style U2 fill:#bbdefb,stroke:#1565c0
  style U3 fill:#bbdefb,stroke:#1565c0
  style E2E fill:#e8f5e9,stroke:#2e7d32
  style ROOT fill:#c8e6c9,stroke:#2e7d32
  style PRED fill:#a5d6a7,stroke:#1b5e20
  style TRF fill:#a5d6a7,stroke:#1b5e20
  style GRA fill:#a5d6a7,stroke:#1b5e20
  style LOG fill:#a5d6a7,stroke:#1b5e20
  style EXP fill:#a5d6a7,stroke:#1b5e20
  style LLM fill:#a5d6a7,stroke:#1b5e20
  style MC fill:#a5d6a7,stroke:#1b5e20
  style QP fill:#a5d6a7,stroke:#1b5e20
  style HELM fill:#a5d6a7,stroke:#1b5e20
  style STOR fill:#a5d6a7,stroke:#1b5e20
  style DATA fill:#a5d6a7,stroke:#1b5e20
  style CF fill:#a5d6a7,stroke:#1b5e20
  style PI fill:#a5d6a7,stroke:#1b5e20
  style RUN fill:#fff8e1,stroke:#ff8f00
```

---

## 9.5 Code Generation Workflow

When you modify CRD types, you need to regenerate several files:

```mermaid
flowchart TD
  EDIT["YOU EDIT<br/>pkg/apis/serving/v1beta1/inference_service.go<br/>modify struct fields add markers"]

  GEN["make generate<br/>runs controller-gen + client-gen"]
  subgraph GOUT["Generates"]
    G1["zz_generated.deepcopy.go DeepCopyObject"]
    G2["zz_generated.defaults.go SetDefaults"]
    G3["pkg/client typed K8s client"]
    G3a["clientset/ CRUD"]
    G3b["informers/ watch cache"]
    G3c["listers/ list from cache"]
    G3 --> G3a
    G3 --> G3b
    G3 --> G3c
  end

  MAN["make manifests<br/>controller-gen CRD RBAC webhook YAML"]
  subgraph MOUT["Generates"]
    M1["config/crd/full/*.yaml CRD definitions"]
    M2["config/crd/minimal/*.yaml minimal CRDs"]
    M3["config/rbac/role.yaml RBAC from markers"]
    M4["config/webhook/ webhook config"]
  end

  VERIFY["make fmt && make vet && make test<br/>format lint test"]

  EDIT --> GEN --> GOUT --> MAN --> MOUT --> VERIFY

  style EDIT fill:#e3f2fd,stroke:#1565c0
  style GEN fill:#fff8e1,stroke:#ff8f00
  style GOUT fill:#ffe0b2,stroke:#ef6c00
  style G1 fill:#ffcc80,stroke:#ef6c00
  style G2 fill:#ffcc80,stroke:#ef6c00
  style G3 fill:#ffcc80,stroke:#ef6c00
  style G3a fill:#ffb74d,stroke:#e65100
  style G3b fill:#ffb74d,stroke:#e65100
  style G3c fill:#ffb74d,stroke:#e65100
  style MAN fill:#e8f5e9,stroke:#2e7d32
  style MOUT fill:#c8e6c9,stroke:#2e7d32
  style M1 fill:#a5d6a7,stroke:#1b5e20
  style M2 fill:#a5d6a7,stroke:#1b5e20
  style M3 fill:#a5d6a7,stroke:#1b5e20
  style M4 fill:#a5d6a7,stroke:#1b5e20
  style VERIFY fill:#f3e5f5,stroke:#7b1fa2
```

---

## 9.6 CI/CD Pipeline

```mermaid
flowchart TB
  subgraph PR["On pull request"]
    subgraph GOCHECKS["Go checks"]
      GC1["go build ./..."]
      GC2["go test ./..."]
      GC3["golangci-lint"]
      GC4["go vet"]
      GC5["Verify generated code up-to-date"]
      GC1 --- GC2 --- GC3 --- GC4 --- GC5
    end
    subgraph PYCHECKS["Python checks"]
      PY1["ruff check linting"]
      PY2["ruff format --check formatting"]
      PY3["pytest unit tests"]
      PY1 --- PY2 --- PY3
    end
    subgraph SEC["Security"]
      SC1["Verify pinned GitHub Actions"]
      SC2["Dependency scanning"]
      SC1 --- SC2
    end
    subgraph HELMCHK["Helm"]
      HM1["Helm lint"]
      HM2["Helm template validation"]
      HM1 --- HM2
    end
    GOCHECKS --- PYCHECKS
    PYCHECKS --- SEC
    SEC --- HELMCHK
  end

  subgraph MERGE["On merge to main"]
    M1["Build + push container images"]
    M2["Run e2e tests on real cluster"]
    M3["Publish Helm charts"]
    M1 --> M2 --> M3
  end

  style PR fill:#e3f2fd,stroke:#1565c0
  style GOCHECKS fill:#bbdefb,stroke:#1565c0
  style GC1 fill:#90caf9,stroke:#1565c0
  style GC2 fill:#90caf9,stroke:#1565c0
  style GC3 fill:#90caf9,stroke:#1565c0
  style GC4 fill:#90caf9,stroke:#1565c0
  style GC5 fill:#90caf9,stroke:#1565c0
  style PYCHECKS fill:#c8e6c9,stroke:#2e7d32
  style PY1 fill:#a5d6a7,stroke:#2e7d32
  style PY2 fill:#a5d6a7,stroke:#2e7d32
  style PY3 fill:#a5d6a7,stroke:#2e7d32
  style SEC fill:#fff8e1,stroke:#ff8f00
  style SC1 fill:#ffecb3,stroke:#ff8f00
  style SC2 fill:#ffecb3,stroke:#ff8f00
  style HELMCHK fill:#f3e5f5,stroke:#7b1fa2
  style HM1 fill:#e1bee7,stroke:#7b1fa2
  style HM2 fill:#e1bee7,stroke:#7b1fa2
  style MERGE fill:#fce4ec,stroke:#c2185b
  style M1 fill:#f8bbd9,stroke:#c2185b
  style M2 fill:#f8bbd9,stroke:#c2185b
  style M3 fill:#f8bbd9,stroke:#c2185b
```

---

## 9.7 Contributing Workflow

```mermaid
flowchart TD
  N1["1 Pick an issue<br/>https://github.com/kserve/kserve/issues<br/>good first issue help wanted"]

  N2["2 Fork and branch<br/>git checkout -b feature/my-change"]

  subgraph N3["3 Make changes"]
    N3a["Edit Go types if API change"]
    N3b["make generate && make manifests"]
    N3c["Edit controller logic"]
    N3d["Edit Python SDK/servers"]
    N3e["Add/update tests"]
    N3x["Edits ready"]
    N3a --> N3b --> N3x
    N3c --> N3x
    N3d --> N3x
    N3e --> N3x
  end

  subgraph N4["4 Verify locally"]
    V1["make fmt format code"]
    V2["make vet static analysis"]
    V3["make go-lint linter"]
    V4["make test unit tests"]
    V5["make py-fmt Python format"]
    V6["make py-lint Python lint"]
    V7["If you changed CRD types:<br/>make generate<br/>make manifests<br/>git diff verify generated files changed"]
    V1 --> V2 --> V3 --> V4 --> V5 --> V6 --> V7
  end

  N5["5 Submit PR<br/>link issue describe what and why<br/>CI must pass get review from maintainers"]

  N6["6 Address review feedback<br/>push additional commits CI runs again merge when approved"]

  N1 --> N2
  N2 --> N3a
  N2 --> N3c
  N2 --> N3d
  N2 --> N3e
  N3x --> V1
  V7 --> N5 --> N6

  style N1 fill:#e3f2fd,stroke:#1565c0
  style N2 fill:#e3f2fd,stroke:#1565c0
  style N3 fill:#fff8e1,stroke:#ff8f00
  style N3a fill:#ffecb3,stroke:#ff8f00
  style N3b fill:#ffecb3,stroke:#ff8f00
  style N3c fill:#ffecb3,stroke:#ff8f00
  style N3d fill:#ffecb3,stroke:#ff8f00
  style N3e fill:#ffecb3,stroke:#ff8f00
  style N3x fill:#ffb74d,stroke:#e65100
  style N4 fill:#e8f5e9,stroke:#2e7d32
  style V1 fill:#c8e6c9,stroke:#2e7d32
  style V2 fill:#c8e6c9,stroke:#2e7d32
  style V3 fill:#c8e6c9,stroke:#2e7d32
  style V4 fill:#c8e6c9,stroke:#2e7d32
  style V5 fill:#c8e6c9,stroke:#2e7d32
  style V6 fill:#c8e6c9,stroke:#2e7d32
  style V7 fill:#a5d6a7,stroke:#1b5e20
  style N5 fill:#f3e5f5,stroke:#7b1fa2
  style N6 fill:#ffe0b2,stroke:#ef6c00
```

---

## 9.8 Common Development Tasks

### Adding a New Field to InferenceService

```
1. Edit the Go struct in pkg/apis/serving/v1beta1/
2. Add JSON tag: `json:"myField,omitempty"`
3. Add kubebuilder markers if needed: // +kubebuilder:validation:Optional
4. Run: make generate        (deepcopy, client)
5. Run: make manifests       (CRD YAML)
6. Add defaulting in inference_service_defaults.go
7. Add validation in inference_service_validation.go
8. Add tests for defaults + validation
9. Update controller if it needs to use the new field
10. Run: make test
```

### Adding a New Reconciler

```
1. Create new file: reconcilers/myreconciler/myreconciler.go
2. Implement Reconcile(ctx, isvc) -> error
3. Register in the main controller's Reconcile() chain
4. Add tests in reconcilers/myreconciler/myreconciler_test.go
5. Add RBAC markers if controller needs new permissions
6. Run: make manifests  (to update RBAC)
7. Run: make test
```

### Adding a New Python Model Server

```
1. Create directory: python/myserver/
2. Create pyproject.toml with dependencies
3. Create myserver/model.py (extend kserve.Model)
4. Create myserver/__main__.py (entry point)
5. Create tests/test_model.py
6. Create Dockerfile
7. Create ServingRuntime YAML in config/runtimes/
8. Run: pytest tests/
```

---

## 9.9 Debugging Tips

```mermaid
flowchart TB
  subgraph CNR["Controller not reconciling"]
    C1["kubectl logs deploy/kserve-controller-manager -n kserve-system"]
    C2["kubectl get events -n <namespace> --sort-by=.lastTimestamp"]
    C1 --- C2
  end

  subgraph STUCK["InferenceService stuck"]
    S1["kubectl describe isvc <name> conditions and events"]
    S2["kubectl get pods check pod status"]
    S3["kubectl describe pod <name> init container errors"]
    S1 --- S2 --- S3
  end

  subgraph LOAD["Model not loading"]
    L1["kubectl logs <pod> -c storage-initializer download errors"]
    L2["kubectl logs <pod> -c kserve-container server errors"]
    L3["kubectl logs <pod> -c agent agent errors"]
    L1 --- L2 --- L3
  end

  subgraph WH["Webhook rejecting"]
    W1["kubectl get events admission errors"]
    W2["kubectl logs deploy/kserve-controller-manager -n kserve-system"]
    W1 --- W2
  end

  subgraph NET["Networking issues"]
    N1["kubectl get virtualservice Istio routes"]
    N2["kubectl get httproute Gateway API routes"]
    N3["kubectl get ingress K8s ingress"]
    N4["kubectl get ksvc Knative services"]
    N1 --- N2 --- N3 --- N4
  end

  subgraph TF["Test failures"]
    T1["go test ./pkg/... -v -run TestMyTest verbose single test"]
    T2["go test ./pkg/... -count=1 disable test caching"]
    T1 --- T2
  end

  style CNR fill:#ffebee,stroke:#c62828
  style STUCK fill:#fff3e0,stroke:#ef6c00
  style LOAD fill:#e8f5e9,stroke:#2e7d32
  style WH fill:#f3e5f5,stroke:#7b1fa2
  style NET fill:#e3f2fd,stroke:#1565c0
  style TF fill:#eceff1,stroke:#546e7a
```

---

## 9.10 Self-Check

- [ ] Can you build the controller binary from source?
- [ ] Can you run the Go unit tests?
- [ ] What happens when you change a CRD type? What commands do you run?
- [ ] How does envtest work for testing controllers?
- [ ] Where are e2e tests located and how do you run them?
- [ ] What's the workflow for submitting a PR?
- [ ] How do you debug a stuck InferenceService?

---

**Previous**: [← Session 8 — GenAI Features](../08-genai-features/README.md)  
**Back to Index**: [← Learning Guide Index](../README.md)
