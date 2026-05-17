# Tutorial 2: Add a New Field to a KServe CRD

| | |
|---|---|
| **Time** | ~1 hour |
| **Goal** | Extend **ClusterStorageContainer** / `StorageContainerSpec` with a new field (`downloadRetries`) and plumb it into the storage-initializer webhook—one of the most common KServe contributor tasks |

**Workspace reference checkout:** `model-serving/kserve/` (see [learning README](../README.md)).

**Previous:** [Tutorial 1](01-deploy-first-isvc.md) · **Next:** [Tutorial 3](03-custom-model-server.md)

---

## Why this scenario?

`ClusterStorageContainer` defines **which container image** downloads models for which `storageUri` prefixes. Platform teams often need a **new knob** (retries, timeouts, parallelism) on that spec so clusters can tune behavior **without** rebuilding the controller—only **CRD + injector** change.

---

## 1. Before / after: Go struct + kubebuilder markers

**File (today):** `model-serving/kserve/pkg/apis/serving/v1alpha1/storage_container_types.go`

Today, `StorageContainerSpec` embeds a `corev1.Container` plus URI match rules:

```27:40:model-serving/kserve/pkg/apis/serving/v1alpha1/storage_container_types.go
// StorageContainerSpec defines the container spec for the storage initializer init container, and the protocols it supports.
// +k8s:openapi-gen=true
type StorageContainerSpec struct {
	// Container spec for the storage initializer init container
	Container corev1.Container `json:"container" validate:"required"`

	// List of URI formats that this container supports
	SupportedUriFormats []SupportedUriFormat `json:"supportedUriFormats" validate:"required"`
	// +kubebuilder:default="initContainer"
	WorkloadType WorkloadType `json:"workloadType,omitempty"`

	// +kubebuilder:default=false
	SupportsMultiModelDownload *bool `json:"supportsMultiModelDownload,omitempty"`
}
```

### Tutorial change (illustrative “after”)

Add an optional retry count surfaced to the init container as an environment variable:

```go
	// DownloadRetries is the number of times the storage initializer should retry
	// failed download operations. Zero means use the initializer's default.
	// +optional
	// +kubebuilder:validation:Minimum=0
	// +kubebuilder:validation:Maximum=10
	DownloadRetries *int32 `json:"downloadRetries,omitempty"`
```

**Markers you should understand:**

| Marker | Role |
|--------|------|
| `+optional` | Field may be omitted; affects OpenAPI / CRD schema. |
| `+kubebuilder:validation:Minimum/Maximum` | CRD validation for integers. |
| `+kubebuilder:default=...` | Default in the CRD when not set (you can add one if product wants a nonzero default). |
| `+k8s:openapi-gen=true` (on the type) | OpenAPI generation for aggregated API specs. |

---

## 2. Regenerate code and manifests

From the **KServe repo root** (`model-serving/kserve/`):

```bash
cd model-serving/kserve
make generate
make manifests
```

**What typically updates:** deepcopy / client / openapi stubs under `pkg/apis/...`, and CRD YAML under `config/crd/` (paths vary slightly by repo layout—search for `clusterstoragecontainers` in `config/crd`).

---

## 3. Verify the CRD YAML contains the field

```bash
grep -R "downloadRetries" config/crd --line-number
```

You should see the property nested under `StorageContainerSpec` (OpenAPI name may be `spec.versions[].schema.openAPIV3Schema`).

---

## 4. Update sample / default `ClusterStorageContainer`

**File:** `model-serving/kserve/config/storagecontainers/default.yaml`

Add the field under `spec` (tutorial example):

```yaml
spec:
  downloadRetries: 3
  container:
    name: storage-initializer
    # ...
```

This keeps **dev clusters** and **helm/kustomize** baselines aligned with the new API.

---

## 5. Plumb the field in the pod webhook

**File:** `model-serving/kserve/pkg/webhook/admission/pod/storage_initializer_injector.go`

The injector builds the **init container** that downloads artifacts. After you resolve the active `StorageContainerSpec` (see `GetStorageContainerSpec` in the same file), **merge** or **append** an `EnvVar` when `DownloadRetries` is non-nil:

**Pattern:**

1. Add a constant in `pkg/constants/constants.go`, e.g. `StorageDownloadRetriesEnvVarName = "KSERVE_STORAGE_DOWNLOAD_RETRIES"`.
2. Where the init container env slice is finalized, set:

```go
if spec.DownloadRetries != nil {
    initContainer.Env = append(initContainer.Env, corev1.EnvVar{
        Name:  constants.StorageDownloadRetriesEnvVarName,
        Value: fmt.Sprintf("%d", *spec.DownloadRetries),
    })
}
```

If the injector already loops env vars to avoid duplicates, follow that pattern instead of blind `append`.

**Important:** The **storage-initializer binary** must **read** that env var for this to have runtime effect. This tutorial focuses on the **KServe API + webhook plumbing**; wiring the actual retry loop belongs in the initializer image repo or shared downloader library.

---

## 6. Add a helper on the type (optional, good practice)

In `storage_container_types.go`, you might add:

```go
func (spec *StorageContainerSpec) GetDownloadRetriesOr(defaultVal int32) int32 {
	if spec == nil || spec.DownloadRetries == nil {
		return defaultVal
	}
	return *spec.DownloadRetries
}
```

Keeps nil-safe logic out of the webhook.

---

## 7. Tests

### Type / API validation (optional)

If you add CRD validation markers, consider an **envtest** or **apimachinery** round-trip test; many teams rely on the generated OpenAPI + a single JSON patch example.

### Webhook tests

**File:** `model-serving/kserve/pkg/webhook/admission/pod/storage_initializer_injector_test.go`

Add a table-driven case that:

1. Supplies a `ClusterStorageContainer` (or injects `StorageContainerSpec`) with `downloadRetries: 5`.
2. Runs the injector.
3. Asserts the init container includes `KSERVE_STORAGE_DOWNLOAD_RETRIES=5`.

Follow existing patterns in that file for constructing pods and invoking `StorageInitializerInjector`.

---

## 8. Format, lint, and unit-test

```bash
make fmt
make vet
go test ./pkg/apis/serving/v1alpha1/... ./pkg/webhook/admission/pod/... -count=1
```

For a fuller signal before a PR:

```bash
make test
```

(Use whatever target your fork documents—CI is authoritative.)

---

## 9. Verify the full chain (local or dev cluster)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#7B68EE', 'primaryTextColor': '#fff', 'primaryBorderColor': '#483D8B', 'lineColor': '#FFB347', 'secondaryColor': '#20B2AA', 'tertiaryColor': '#F0F8FF'}}}%%
flowchart TB
  A[edit StorageContainerSpec in Go] --> B[make generate]
  B --> C[make manifests]
  C --> D[CRD applied to cluster]
  D --> E[ClusterStorageContainer updated]
  E --> F[Webhook reads spec on Pod create]
  F --> G[Init container env contains retries]
```

1. Build / load controller + webhook images **or** run locally against `kind`.
2. Apply updated CRD.
3. `kubectl apply` your `ClusterStorageContainer` with `downloadRetries`.
4. Create an `InferenceService` with a remote `storageUri`.
5. Inspect pod: `kubectl get pod ... -o yaml | grep -A2 KSERVE_STORAGE_DOWNLOAD_RETRIES`

---

## 10. Files touched — edited vs auto-generated

| Category | Examples (paths relative to KServe repo root) |
|----------|-----------------------------------------------|
| **Edited by you** | `pkg/apis/serving/v1alpha1/storage_container_types.go`, `pkg/constants/constants.go`, `pkg/webhook/admission/pod/storage_initializer_injector.go`, `pkg/webhook/admission/pod/storage_initializer_injector_test.go`, `config/storagecontainers/default.yaml` |
| **Auto-generated** | `pkg/apis/serving/v1alpha1/zz_generated.deepcopy.go`, OpenAPI / client artifacts under `pkg/...`, CRD YAML under `config/crd/...` (after `make generate` / `make manifests`) |
| **Maybe** | Helm charts or install bundles if your distro vendors CRDs separately—grep for `clusterstoragecontainers` |

Always run `make generate` after API edits so **deepcopy** stays consistent.

---

## 11. Seven-step reusable pattern (bookmark this)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#E63946', 'primaryTextColor': '#fff', 'primaryBorderColor': '#9D0208', 'lineColor': '#F4A261', 'secondaryColor': '#2A9D8F', 'tertiaryColor': '#F1FAEE'}}}%%
flowchart LR
  S1[1. API field + markers] --> S2[2. make generate]
  S2 --> S3[3. make manifests]
  S3 --> S4[4. Sample YAML / helm]
  S4 --> S5[5. Controller or webhook]
  S5 --> S6[6. Tests]
  S6 --> S7[7. Docs / changelog]
```

1. **Extend** the Go API type with correct **kubebuilder** / **openapi** markers.  
2. **`make generate`** — deepcopy, clients, typed lists.  
3. **`make manifests`** — CRD YAML OpenAPI schema.  
4. **Update** install samples (`config/`, Helm) so users discover the field.  
5. **Consume** the field where behavior changes (controller, **webhook**, admission policy).  
6. **Test** at unit level; add integration if crossing processes.  
7. **Document** migration / default behavior for end users.

---

## Reference pointers in this workspace

- API: `model-serving/kserve/pkg/apis/serving/v1alpha1/storage_container_types.go`  
- Injector: `model-serving/kserve/pkg/webhook/admission/pod/storage_initializer_injector.go`  
- Default cluster resource: `model-serving/kserve/config/storagecontainers/default.yaml`  

Continue to **[Tutorial 3: Custom Python model server](03-custom-model-server.md)**.
