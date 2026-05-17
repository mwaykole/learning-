# Session 2: Kubernetes Operator Pattern

> **Duration**: 1.5 hours  
> **Goal**: Understand the operator pattern that KServe is built on — CRDs, Controllers, Webhooks, and the Reconciliation loop.  
> **Diagram**: Open [diagrams/operator-pattern.html](../diagrams/operator-pattern.html) in your browser for colorful interactive versions of all diagrams below.

---

## 2.1 What is a Kubernetes Operator?

An operator is a **custom controller** that watches **Custom Resources** and automatically manages application-specific logic.

| Traditional K8s | Operator Pattern |
|-----------------|------------------|
| Human writes YAML | Human writes YAML (custom CRD) |
| kubectl apply | kubectl apply |
| K8s creates Pods | Operator watches the CRD |
| | Operator creates Pods, Services, ConfigMaps, etc. |
| | Operator monitors health |
| | Operator handles updates/rollbacks |

**KServe is an operator**: You write an `InferenceService` YAML, and the KServe controller automatically creates Deployments, Services, Ingress rules, autoscalers, and more.

---

## 2.2 The Reconciliation Loop

This is the **most important concept** in KServe development.

```mermaid
flowchart TB
  subgraph loop["RECONCILIATION LOOP"]
    direction LR
    W["Watch (K8s API)"] --> Q["Event Queue"]
    Q --> R["Reconcile() Function"]
    R --> C["Compare Desired vs Actual"]
    C --> U["Update K8s Resources"]
    U --> W
  end
  P["KEY PRINCIPLE: Reconcile is IDEMPOTENT<br/>Running it 100 times produces the same result as once"]
  U -.-> P
  style W fill:#4fc3f7,stroke:#01579b,color:#000
  style Q fill:#81d4fa,stroke:#0277bd,color:#000
  style R fill:#ffb74d,stroke:#e65100,color:#000
  style C fill:#fff59d,stroke:#f57f17,color:#000
  style U fill:#a5d6a7,stroke:#2e7d32,color:#000
  style P fill:#e1bee7,stroke:#6a1b9a,color:#000
  style loop fill:#eceff1,stroke:#455a64,color:#000
```

### How it works in code:

```go
// Every KServe controller implements this interface
func (r *InferenceServiceReconciler) Reconcile(
    ctx context.Context,
    req ctrl.Request,   // contains Name + Namespace of the changed object
) (ctrl.Result, error) {

    // 1. FETCH the current state of the InferenceService
    isvc := &v1beta1.InferenceService{}
    err := r.Get(ctx, req.NamespacedName, isvc)
    if err != nil {
        if apierrors.IsNotFound(err) {
            return ctrl.Result{}, nil  // deleted, nothing to do
        }
        return ctrl.Result{}, err
    }

    // 2. COMPUTE desired state (what resources should exist)
    desiredDeployment := buildDeployment(isvc)
    desiredService := buildService(isvc)

    // 3. COMPARE with actual state and CREATE/UPDATE/DELETE
    if err := r.reconcileDeployment(ctx, isvc, desiredDeployment); err != nil {
        return ctrl.Result{}, err
    }
    if err := r.reconcileService(ctx, isvc, desiredService); err != nil {
        return ctrl.Result{}, err
    }

    // 4. UPDATE STATUS on the InferenceService
    isvc.Status.SetCondition(readyCondition)
    if err := r.Status().Update(ctx, isvc); err != nil {
        return ctrl.Result{}, err
    }

    return ctrl.Result{}, nil
}
```

---

## 2.3 Kubebuilder — The Framework

KServe uses **Kubebuilder** (via `controller-runtime`) to scaffold and run its operator.

```mermaid
flowchart TD
  subgraph KB["KUBEBUILDER STACK"]
    YC["YOUR CODE (KServe)<br/>• CRD type definitions (Go structs)<br/>• Reconcile() logic<br/>• Webhook handlers"]
    CR["controller-runtime<br/>• Manager (runs controllers, webhooks, caches)<br/>• Client (CRUD operations on K8s objects)<br/>• Cache (in-memory watch cache)<br/>• Reconciler interface<br/>• Webhook server"]
    CG["client-go / api-machinery<br/>• REST client to Kubernetes API<br/>• Informers (watch + cache)<br/>• Work queues"]
    AP["Kubernetes API Server"]
    YC --> CR --> CG --> AP
  end
  style YC fill:#ffcc80,stroke:#e65100,color:#000
  style CR fill:#90caf9,stroke:#0d47a1,color:#000
  style CG fill:#a5d6a7,stroke:#1b5e20,color:#000
  style AP fill:#ce93d8,stroke:#4a148c,color:#000
  style KB fill:#eceff1,stroke:#37474f,color:#000
```

### Marker Comments (Code Generation)

KServe uses special comments that `controller-gen` reads to generate CRD YAML, RBAC, and webhooks:

```go
// +kubebuilder:object:root=true
// +kubebuilder:subresource:status
// +kubebuilder:printcolumn:name="URL",type="string",JSONPath=".status.url"
// +kubebuilder:printcolumn:name="Ready",type="string",JSONPath=".status.conditions[?(@.type=='Ready')].status"
type InferenceService struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec   InferenceServiceSpec   `json:"spec,omitempty"`
    Status InferenceServiceStatus `json:"status,omitempty"`
}

// +kubebuilder:rbac:groups=serving.kserve.io,resources=inferenceservices,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups=serving.kserve.io,resources=inferenceservices/status,verbs=get;update;patch
```

What these generate:
- `// +kubebuilder:object:root=true` → CRD registration
- `// +kubebuilder:subresource:status` → Separate `/status` endpoint
- `// +kubebuilder:printcolumn` → Columns in `kubectl get isvc` output
- `// +kubebuilder:rbac` → ClusterRole YAML in `config/rbac/`

---

## 2.4 Admission Webhooks

Webhooks intercept API requests **before** they're persisted to etcd.

```mermaid
flowchart TD
  T["API REQUEST FLOW"]
  A["kubectl apply"] --> S["API Server"]
  S --> AUTHN["Authentication"]
  AUTHN --> AUTHZ["Authorization"]
  AUTHZ --> MW["MUTATING WEBHOOKS (Defaulting)<br/>• Set default runtime<br/>• Add annotations<br/>• Inject sidecar spec"]
  MW --> VW["VALIDATING WEBHOOKS (Validation)<br/>• Check required flds<br/>• Validate storageUri<br/>• Verify resources"]
  VW --> E["etcd (stored)"]
  E --> C["Controller picks it up"]
  style T fill:#cfd8dc,stroke:#455a64,color:#000
  style A fill:#90caf9,stroke:#1565c0,color:#000
  style S fill:#81d4fa,stroke:#0277bd,color:#000
  style AUTHN fill:#fff9c4,stroke:#f9a825,color:#000
  style AUTHZ fill:#fff59d,stroke:#f57f17,color:#000
  style MW fill:#ffcc80,stroke:#ef6c00,color:#000
  style VW fill:#f48fb1,stroke:#c2185b,color:#000
  style E fill:#a5d6a7,stroke:#2e7d32,color:#000
  style C fill:#ce93d8,stroke:#6a1b9a,color:#000
```

### KServe's Webhooks

**Defaulting (Mutating):**
```go
// pkg/apis/serving/v1beta1/inference_service_defaults.go
func (isvc *InferenceService) Default() {
    // Sets default serving runtime if not specified
    // Sets default resource requests/limits
    // Applies config from inferenceservice-config ConfigMap
}
```

**Validation (Validating):**
```go
// pkg/apis/serving/v1beta1/inference_service_validation.go
func (isvc *InferenceService) ValidateCreate() error {
    // Checks predictor is specified
    // Validates storageUri format
    // Checks resource limits are valid
    // Validates runtime compatibility
}
```

---

## 2.5 The Manager — Wiring It All Together

The `cmd/manager/main.go` is the entrypoint that:

```mermaid
flowchart TD
  subgraph MGR["MANAGER (main.go)"]
    S1["1. Create Manager<br/>└─ Sets up K8s client, cache, scheme"]
    S2["2. Register CRD Schemes<br/>└─ InferenceService, ServingRuntime, etc."]
    S3["3. Setup Controllers<br/>├─ InferenceService controller<br/>├─ InferenceGraph controller<br/>├─ TrainedModel controller<br/>├─ ClusterServingRuntime controller<br/>└─ LocalModel controllers"]
    S4["4. Setup Webhooks<br/>├─ InferenceService defaulting + validation<br/>├─ ServingRuntime validation<br/>└─ Pod mutation (inject sidecars)"]
    S5["5. Start Manager<br/>└─ Runs all controllers + webhooks in parallel<br/>with leader election for HA"]
    S1 --> S2 --> S3 --> S4 --> S5
  end
  style S1 fill:#90caf9,stroke:#0d47a1,color:#000
  style S2 fill:#80cbc4,stroke:#00695c,color:#000
  style S3 fill:#fff59d,stroke:#f57f17,color:#000
  style S4 fill:#ffab91,stroke:#d84315,color:#000
  style S5 fill:#a5d6a7,stroke:#1b5e20,color:#000
  style MGR fill:#eceff1,stroke:#37474f,color:#000
```

---

## 2.6 envtest — Testing Without a Real Cluster

KServe tests controllers using `envtest` — a local API server + etcd:

```go
// In test suite setup
testEnv = &envtest.Environment{
    CRDDirectoryPaths: []string{
        filepath.Join("..", "..", "..", "config", "crd", "full"),
    },
}

// Start a real (but local) API server
cfg, err := testEnv.Start()

// Create a manager with real reconciliation logic
mgr, err := ctrl.NewManager(cfg, ctrl.Options{...})

// Register your controller
err = (&InferenceServiceReconciler{}).SetupWithManager(mgr)

// Now you can create CRDs and test reconciliation
isvc := &v1beta1.InferenceService{...}
Expect(k8sClient.Create(ctx, isvc)).To(Succeed())

// Verify the controller created expected resources
Eventually(func() bool {
    deployment := &appsv1.Deployment{}
    err := k8sClient.Get(ctx, key, deployment)
    return err == nil
}).Should(BeTrue())
```

---

## 2.7 Key Files in KServe

| What | File Path |
|------|-----------|
| Manager entrypoint | `cmd/manager/main.go` |
| CRD type definitions | `pkg/apis/serving/v1beta1/inference_service.go` |
| Defaulting webhook | `pkg/apis/serving/v1beta1/inference_service_defaults.go` |
| Validation webhook | `pkg/apis/serving/v1beta1/inference_service_validation.go` |
| DeepCopy (generated) | `pkg/apis/serving/v1beta1/zz_generated.deepcopy.go` |
| Generated defaults | `pkg/apis/serving/v1beta1/zz_generated.defaults.go` |
| RBAC markers → YAML | `config/rbac/role.yaml` |
| CRD YAML (generated) | `config/crd/full/` |
| Webhook config | `config/webhook/` |

---

## 2.8 Self-Check

Before moving to Session 3:

- [ ] Can you explain what a Reconcile() function does?
- [ ] Why must reconciliation be idempotent?
- [ ] What's the difference between a mutating and validating webhook?
- [ ] What does `controller-runtime` provide?
- [ ] What do `// +kubebuilder:` marker comments do?
- [ ] How does `envtest` work for testing?
- [ ] What is the Manager and what does it start?

---

**Previous**: [← Session 1 — Prerequisites](../01-prerequisites/README.md)  
**Next**: [Session 3 — KServe Architecture Overview →](../03-kserve-architecture/README.md)
