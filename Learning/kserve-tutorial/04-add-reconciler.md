# Tutorial 4: Add a New Sub-Reconciler

| | |
|---|---|
| **Time** | ~1.5 hours |
| **Goal** | Add a **`NotificationReconciler`** that creates or updates a **ConfigMap** whenever an `InferenceService` is reconciled, using **owner references** for garbage collection—and wire it into the main KServe controller |

**Workspace reference:** `model-serving/kserve/pkg/controller/v1beta1/inferenceservice/controller.go`

**Previous:** [Tutorial 3](03-custom-model-server.md) · **Next:** Tutorial 5 (see [README](README.md))

---

## 1. Understand reconciler order in `InferenceServiceReconciler`

Open `Reconcile` in `controller.go`. The high-level sequence is:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#9B5DE5', 'primaryTextColor': '#fff', 'primaryBorderColor': '#5A189A', 'lineColor': '#F15BB5', 'secondaryColor': '#00BBF9', 'tertiaryColor': '#FEE440'}}}%%
flowchart TD
  A[Load InferenceService + configs] --> B{Deletion / finalizers}
  B -->|active| C[CaBundleConfigMap reconciler]
  C --> D[Component reconcilers: Predictor / Transformer / Explainer]
  D --> E[Ingress reconciler factory]
  E --> F[ModelConfig reconciler]
  F --> G[updateStatus]
```

**Pedagogy note:** KServe splits “big reconciliation” into **focused structs** with a `Reconcile(ctx, …)` method—see `cabundleconfigmap` and `modelconfig` under `pkg/controller/v1beta1/inferenceservice/reconcilers/`.

For this tutorial, you add **`NotificationReconciler`** in the same style, invoked **after** core components succeed (or **before** ingress—your product choice; below uses **after predictor components, before ingress** so notification reflects intended pod specs).

---

## 2. Create `notification_reconciler.go`

**New package (example path):**  
`pkg/controller/v1beta1/inferenceservice/reconcilers/notification/notification_reconciler.go`

```go
package notification

import (
	"context"
	"fmt"

	corev1 "k8s.io/api/core/v1"
	apierr "k8s.io/apimachinery/pkg/api/errors"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/runtime"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/controller/controllerutil"

	"github.com/kserve/kserve/pkg/apis/serving/v1beta1"
)

const (
	configMapNameFmt = "%s-kserve-notify"
	dataKey          = "lastReconciled"
)

type NotificationReconciler struct {
	client client.Client
	scheme *runtime.Scheme
}

func NewNotificationReconciler(c client.Client, scheme *runtime.Scheme) *NotificationReconciler {
	return &NotificationReconciler{client: c, scheme: scheme}
}

// Reconcile ensures a ConfigMap exists with ownerReferences pointing at the InferenceService.
func (r *NotificationReconciler) Reconcile(ctx context.Context, isvc *v1beta1.InferenceService) error {
	if isvc == nil {
		return fmt.Errorf("InferenceService is nil")
	}
	name := fmt.Sprintf(configMapNameFmt, isvc.Name)
	ns := isvc.Namespace

	desired := &corev1.ConfigMap{
		ObjectMeta: metav1.ObjectMeta{
			Name:      name,
			Namespace: ns,
		},
		Data: map[string]string{
			dataKey: isvc.ResourceVersion,
		},
	}

	if err := controllerutil.SetControllerReference(isvc, desired, r.scheme); err != nil {
		return fmt.Errorf("set controller reference: %w", err)
	}

	current := &corev1.ConfigMap{}
	key := client.ObjectKey{Name: name, Namespace: ns}
	err := r.client.Get(ctx, key, current)
	if apierr.IsNotFound(err) {
		return r.client.Create(ctx, desired)
	}
	if err != nil {
		return err
	}

	current.Data = desired.Data
	return r.client.Update(ctx, current)
}
```

**Idempotency:** repeated reconciles **update** the same ConfigMap. **Owner reference** ensures the ConfigMap is **deleted** when the `InferenceService` is deleted (Kubernetes GC).

---

## 3. Wire into `InferenceServiceReconciler`

**File:** `pkg/controller/v1beta1/inferenceservice/controller.go`

1. **Import** your package:

```go
	"github.com/kserve/kserve/pkg/controller/v1beta1/inferenceservice/reconcilers/notification"
```

2. **Instantiate** after component reconcilers succeed and **before** ingress (example insertion point—find the loop `for _, reconciler := range componentReconcilers` and add **after** it succeeds, ~line 295):

```go
	notificationReconciler := notification.NewNotificationReconciler(r.Client, r.Scheme)
	if err := notificationReconciler.Reconcile(ctx, isvc); err != nil {
		if updateErr := r.updateStatus(ctx, isvc, deploymentMode); updateErr != nil {
			r.Log.Error(updateErr, "Error updating status after notification reconcile failure")
		}
		return reconcile.Result{}, errors.Wrapf(err, "fails to reconcile notification configmap")
	}
```

3. **`SetupWithManager`:** no extra `Watches` required if you only create **owned** ConfigMaps—the existing `ControllerManagedBy(...).For(&InferenceService{})` is enough; owner refs enqueue parent reconciles when children change, but children should not fight the parent.

---

## 4. RBAC markers

The file header in `controller.go` already includes ConfigMap create in some form. Ensure **update** permission if missing:

```go
// +kubebuilder:rbac:groups=core,resources=configmaps,verbs=get;list;watch;create;update;patch;delete
```

After editing markers, regenerate RBAC bundles if your repo uses `controller-gen rbac:role`:

```bash
make manifests   # or the documented RBAC target for your fork
```

---

## 5. Tests with the fake client

Add `notification_reconciler_test.go` next to your reconciler:

**Ideas:**

- Use `sigs.k8s.io/controller-runtime/pkg/client/fake` with the KServe **scheme** (register `v1beta1` and `corev1`).
- Start with an `InferenceService` object in the fake store; call `Reconcile`.
- Assert a `ConfigMap` exists, has expected `Data`, and `metadata.ownerReferences[0].uid` matches the InferenceService.

Skeleton (imports: `context`, `testing`, corev1, metav1, `k8s.io/apimachinery/pkg/types`, `k8s.io/apimachinery/pkg/runtime`, `k8s.io/client-go/kubernetes/scheme` as `clientgoscheme`, `sigs.k8s.io/controller-runtime/pkg/client/fake`, `github.com/kserve/kserve/pkg/apis/serving/v1beta1`):

```go
func TestNotificationReconciler_CreatesConfigMap(t *testing.T) {
	scheme := runtime.NewScheme()
	_ = clientgoscheme.AddToScheme(scheme)
	_ = v1beta1.AddToScheme(scheme)

	isvc := &v1beta1.InferenceService{
		ObjectMeta: metav1.ObjectMeta{
			Name:            "demo",
			Namespace:       "default",
			ResourceVersion: "42",
		},
		Spec: v1beta1.InferenceServiceSpec{},
	}

	cl := fake.NewClientBuilder().WithScheme(scheme).WithObjects(isvc).Build()
	r := NewNotificationReconciler(cl, scheme)
	if err := r.Reconcile(context.Background(), isvc); err != nil {
		t.Fatal(err)
	}
	cm := &corev1.ConfigMap{}
	key := types.NamespacedName{Namespace: "default", Name: "demo-kserve-notify"}
	if err := cl.Get(context.Background(), key, cm); err != nil {
		t.Fatal(err)
	}
	if cm.Data["lastReconciled"] != "42" {
		t.Fatalf("unexpected data: %#v", cm.Data)
	}
}
```

Add a second test where the ConfigMap already exists and **ResourceVersion** changes—expect **Update** path exercised.

---

## 6. Verify with standard Go targets

```bash
cd model-serving/kserve
make fmt
make vet
go test ./pkg/controller/v1beta1/inferenceservice/... -count=1
```

---

## 7. Runtime check (cluster)

```bash
kubectl apply -f your-isvc.yaml
kubectl get configmap -n your-ns | grep kserve-notify
kubectl get configmap YOUR-isvc-kserve-notify -n your-ns -o yaml
kubectl delete inferenceservice YOUR-isvc -n your-ns
# ConfigMap should disappear automatically
```

---

## 8. Reusable reconciler template (copy-paste starting point)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#FF6B6B', 'primaryTextColor': '#fff', 'primaryBorderColor': '#C92A2A', 'lineColor': '#FFD43B', 'secondaryColor': '#51CF66', 'tertiaryColor': '#E9ECEF'}}}%%
flowchart LR
  T1[Struct holds client + scheme] --> T2[Constructor NewXReconciler]
  T2 --> T3[Reconcile ctx, isvc]
  T3 --> T4[Build desired child object]
  T4 --> T5[SetControllerReference]
  T5 --> T6[Get-or-Create-or-Update]
  T6 --> T7[Return wrapped errors for controller]
```

**Checklist:**

- **Single responsibility** — one child resource type per reconciler file (or tightly related set).
- **Idempotent** — safe to call every sync; compare semantic equality if updates are expensive.
- **Owner refs** — child lifecycle tied to parent unless cluster-scoped resource policy forbids it.
- **Errors** — bubble up; let the main controller `updateStatus` and requeue.
- **Tests** — fake client for CRUD paths; opt into envtest for multi-resource integration.

---

## Where this sits in real KServe

Compare your toy ConfigMap to **`CaBundleConfigMapReconciler`** (`reconcilers/cabundleconfigmap/`) for production-grade patching and **`ModelConfigReconciler`** for how KServe writes **model config** ConfigMaps. Your exercise isolates the **mechanics** so you can graduate to those patterns.

When you are ready for verification-heavy workflows, open **[Tutorial 5: Run, Debug & Write Tests](05-testing.md)** from the [tutorial index](README.md).
