# KServe Development Expert Guide

> **Goal**: Go from zero to KServe development expert in 3 days.  
> **Total time**: ~24 hours across 12 learning sessions + 9 hands-on tutorials.  
> **For**: Developers who want to understand and contribute to [KServe](https://github.com/kserve/kserve).

---

## How to Use This Guide

- Follow sessions **in order** — each builds on the previous
- Open **Mermaid diagrams** in a Mermaid-compatible viewer (GitHub, VS Code, etc.)
- Read the **source code** alongside each session — file paths are provided
- Complete the **self-check** at the end of each session before moving on
- Use the **tutorials** to practice what you learned hands-on

---

## Day 1 — Foundations & Control Plane

| # | Session | Time | What You'll Learn | Status |
|---|---------|------|-------------------|--------|
| 1 | [Prerequisites & K8s Fundamentals](01-prerequisites/README.md) | 1.5 hr | Go, Python, Kubernetes core objects, CRDs, CLI tools | &#9744; |
| 2 | [Kubernetes Operator Pattern](02-operator-pattern/README.md) | 1.5 hr | Reconciliation loop, Kubebuilder, controller-runtime, webhooks | &#9744; |
| 3 | [KServe Architecture Overview](03-kserve-architecture/README.md) | 1.5 hr | Control plane vs data plane, components, deployment modes | &#9744; |
| 4 | [KServe CRDs Deep Dive](04-kserve-crds/README.md) | 1.5 hr | InferenceService, ServingRuntime, InferenceGraph, all CRDs | &#9744; |
| 5 | [Control Plane — Controllers & Reconcilers](05-control-plane/README.md) | 2 hr | Reconciliation chain, sub-reconcilers, webhook deep dive | &#9744; |

## Day 2 — Data Plane, Networking, GenAI & Contributing

| # | Session | Time | What You'll Learn | Status |
|---|---------|------|-------------------|--------|
| 6 | [Data Plane — Python SDK & Model Servers](06-data-plane/README.md) | 2 hr | kserve SDK, inference protocols, built-in servers, custom models | &#9744; |
| 7 | [Networking & Ingress Modes](07-networking/README.md) | 1.5 hr | Istio, Gateway API, Knative, K8s Ingress, credential injection | &#9744; |
| 8 | [GenAI & LLM Features](08-genai-features/README.md) | 1.5 hr | LLMInferenceService, vLLM, model caching, GPU serving | &#9744; |
| 9 | [Build, Test & Contribute](09-build-test/README.md) | 1.5 hr | Makefile, Go tests, envtest, e2e, CI/CD, PR workflow | &#9744; |

## Day 3 — Observability, Production & Advanced

| # | Session | Time | What You'll Learn | Status |
|---|---------|------|-------------------|--------|
| 10 | [Observability & Monitoring](10-observability/README.md) | 2.5 hr | Prometheus, qpext, OpenTelemetry, payload logging, dashboards | &#9744; |
| 11 | [Production Operations](11-production-ops/README.md) | 3 hr | Security hardening, Helm charts, troubleshooting, HA, upgrades | &#9744; |
| 12 | [Advanced Features](12-advanced-features/README.md) | 2.5 hr | Batching, ModelMesh, canary, GIE, credentials, OCI, multi-node | &#9744; |

---

## Hands-On Tutorials

Practice what you learned with step-by-step walkthroughs.  
**Start here** once you've completed Sessions 1-5.

| # | Tutorial | What You'll Do | Time |
|---|----------|---------------|------|
| 1 | [Deploy Your First InferenceService](kserve-tutorial/01-deploy-first-isvc.md) | Deploy a model, send predictions, explore what KServe creates | 30 min |
| 2 | [Add a New Field to a CRD](kserve-tutorial/02-add-crd-field.md) | Edit Go struct, regenerate, update consumer code, test | 1 hr |
| 3 | [Write a Custom Python Model Server](kserve-tutorial/03-custom-model-server.md) | Build a predictor from scratch, containerize, deploy | 1 hr |
| 4 | [Add a New Sub-Reconciler](kserve-tutorial/04-add-reconciler.md) | Create a reconciler, wire it into the controller chain | 1.5 hr |
| 5 | [Run, Debug & Write Tests](kserve-tutorial/05-testing.md) | Go envtest, Python pytest, e2e tests, debugging | 1 hr |
| 6 | [Build Images & Deploy from Source](kserve-tutorial/06-build-deploy.md) | Build controller and server images, deploy to cluster | 45 min |
| 7 | [End-to-End Feature Development](kserve-tutorial/07-e2e-feature.md) | Full lifecycle: design, code, test, PR — ties everything together | 2 hr |
| 8 | [Set Up Monitoring for an InferenceService](kserve-tutorial/08-monitoring.md) | Prometheus, Grafana, dashboards, and alerts for a sklearn model | 45 min |
| 9 | [Canary Rollout with Traffic Splitting](kserve-tutorial/09-canary-rollout.md) | Canary percent, promote, rollback, Raw vs Knative | 30 min |

Full tutorial index: [kserve-tutorial/README.md](kserve-tutorial/README.md)

---

## Visual Diagrams

Interactive HTML diagrams you can open in a browser:

| Diagram | Covers |
|---------|--------|
| [Operator Pattern](diagrams/operator-pattern.html) | Reconciliation loop, Kubebuilder stack, webhooks, manager wiring |
| [KServe Overview](diagrams/kserve-overview.html) | Full architecture — control plane + data plane |
| [Reconciliation Flow](diagrams/reconciliation-flow.html) | InferenceService from YAML to running pods |
| [CRD Hierarchy](diagrams/crd-hierarchy.html) | All KServe CRDs and their relationships |
| [InferenceService Lifecycle](diagrams/inference-service-lifecycle.html) | Step-by-step lifecycle from create to serving |
| [Networking Modes](diagrams/networking-modes.html) | Istio vs Gateway API vs Knative vs Raw K8s |
| [Data Plane Flow](diagrams/data-plane-flow.html) | Request flow through predictor, transformer, explainer |
| [Model Storage Flow](diagrams/model-storage-flow.html) | Cloud storage to init container to model server |

---

## KServe API Versioning

| Version | Maturity | CRDs | Meaning |
|---------|----------|------|---------|
| **v1beta1** | Pre-stable | InferenceService | Well-tested, mostly stable API |
| **v1alpha1** | Experimental | ServingRuntime, InferenceGraph, TrainedModel, LocalModelCache, ClusterStorageContainer | API may change between releases |
| **v1alpha2** | Newest | LLMInferenceService | Actively evolving, expect changes |

---

## Codebase Quick Reference

```
model-serving/kserve/
├── cmd/                        # Go binaries
│   ├── manager/                #   Controller manager (main binary)
│   ├── agent/                  #   Model download sidecar
│   ├── router/                 #   InferenceGraph request router
│   ├── llmisvc/                #   LLMInferenceService controller
│   └── localmodel/             #   LocalModelCache controller
│
├── pkg/                        # Go libraries
│   ├── apis/serving/           #   CRD type definitions
│   │   ├── v1beta1/            #     InferenceService
│   │   ├── v1alpha1/           #     ServingRuntime, InferenceGraph, etc.
│   │   └── v1alpha2/           #     LLMInferenceService
│   ├── controller/             #   Reconciliation logic
│   │   ├── v1beta1/            #     InferenceService controller + sub-reconcilers
│   │   └── v1alpha1/           #     InferenceGraph, TrainedModel, LocalModel
│   ├── webhook/                #   Pod mutation (inject init containers, sidecars)
│   ├── constants/              #   Annotations, labels, defaults
│   ├── credentials/            #   Cloud credential injection (S3, GCS, Azure)
│   └── client/                 #   Generated K8s client (clientset, informers)
│
├── python/                     # Python SDK + model servers
│   ├── kserve/                 #   Core SDK (Model, ModelServer, KServeClient)
│   ├── huggingfaceserver/      #   HuggingFace / vLLM server
│   ├── sklearnserver/          #   scikit-learn server
│   ├── xgbserver/              #   XGBoost server
│   ├── lgbserver/              #   LightGBM server
│   └── storage/                #   Storage initializer (model download)
│
├── config/                     # Kubernetes manifests
│   ├── crd/                    #   Generated CRD YAML
│   ├── rbac/                   #   RBAC roles
│   ├── webhook/                #   Webhook configuration
│   └── storagecontainers/      #   Default ClusterStorageContainer
│
├── charts/                     # Helm charts
├── test/e2e/                   # End-to-end tests (Python/pytest)
├── hack/                       # Build/release scripts
├── Makefile                    # Build orchestration
└── go.mod                      # Go dependencies
```

---

## Essential Commands

```bash
# Build
make all                    # Test + build manager, agent, router
make manager                # Build controller binary only
make docker-build-manager   # Build controller container image

# Generate (after editing CRD types)
make generate               # Regenerate deepcopy, client code
make manifests              # Regenerate CRD YAML, RBAC

# Test
make test                   # All Go unit tests
go test ./pkg/... -v        # Verbose Go tests
pytest test/e2e/ -v         # E2E tests (needs running cluster)

# Lint
make fmt && make vet        # Format + static analysis
make go-lint                # golangci-lint
make py-fmt && make py-lint # Python format + lint
```

---

## Learning Path Map

```mermaid
flowchart LR
    S1("Session 1<br/>Prerequisites")
    S2("Session 2<br/>Operator Pattern")
    S3("Session 3<br/>Architecture")
    S4("Session 4<br/>CRDs")
    S5("Session 5<br/>Control Plane")
    S6("Session 6<br/>Data Plane")
    S7("Session 7<br/>Networking")
    S8("Session 8<br/>GenAI")
    S9("Session 9<br/>Build & Test")
    S10("Session 10<br/>Observability")
    S11("Session 11<br/>Production Ops")
    S12("Session 12<br/>Advanced")
    TUT("Tutorials<br/>1-9")

    S1 --> S2 --> S3 --> S4 --> S5
    S5 --> S6 --> S7 --> S8 --> S9
    S9 --> S10 --> S11 --> S12
    S5 --> TUT
    S12 --> TUT

    style S1 fill:#6366f1,stroke:#4f46e5,color:#fff
    style S2 fill:#6366f1,stroke:#4f46e5,color:#fff
    style S3 fill:#6366f1,stroke:#4f46e5,color:#fff
    style S4 fill:#6366f1,stroke:#4f46e5,color:#fff
    style S5 fill:#6366f1,stroke:#4f46e5,color:#fff
    style S6 fill:#10b981,stroke:#059669,color:#fff
    style S7 fill:#10b981,stroke:#059669,color:#fff
    style S8 fill:#10b981,stroke:#059669,color:#fff
    style S9 fill:#10b981,stroke:#059669,color:#fff
    style S10 fill:#ef4444,stroke:#dc2626,color:#fff
    style S11 fill:#ef4444,stroke:#dc2626,color:#fff
    style S12 fill:#ef4444,stroke:#dc2626,color:#fff
    style TUT fill:#f59e0b,stroke:#d97706,color:#fff
```

**Purple** = Day 1 (Foundations + Control Plane) | **Green** = Day 2 (Data Plane + GenAI) | **Red** = Day 3 (Observability + Production + Advanced) | **Amber** = Tutorials
