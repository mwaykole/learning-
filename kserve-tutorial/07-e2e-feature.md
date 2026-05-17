# Tutorial 7: End-to-End Feature Development Walkthrough

| | |
|---|---|
| **Time** | ~2 hours |
| **Goal** | Walk the **full lifecycle** of a small API change — from reading existing code through tests, cluster verification, and a signed commit ready for a PR |

**Scenario (pedagogical):** Add an optional **`downloadTimeout`** field to `ClusterStorageContainer` / storage initializer behavior: expose seconds as `DOWNLOAD_TIMEOUT` in the init container, default **300**, valid range **0–3600**, type **`*int32`** so “unset” differs from zero.

This exercise teaches the *process* even if your branch does not merge this exact field names in this session.

**Prerequisites:** Tutorials [5](05-testing.md) and [6](06-build-deploy.md), Go, `controller-gen` flow via `make generate`, and `kubectl` access.

**Previous:** [Tutorial 6: Build Images & Deploy from Source](06-build-deploy.md)  
**Back to index:** [KServe tutorials README](README.md)

---

## Phase map

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#A29BFE', 'lineColor': '#FF9FF3', 'secondaryColor': '#48DBFB', 'tertiaryColor': '#FECA57'}}}%%
gantt
  title Notional timeline (adjust to your pace)
  dateFormat X
  axisFormat %s min
  section Read
  Phase 1 - understand code :done, p1, 0, 15
  section Design
  Phase 2 - API shape :active, p2, 15, 10
  section Implement
  Phase 3 - codegen + YAML :p3, 25, 30
  section Test
  Phase 4 - unit tests :p4, 55, 20
  section Verify
  Phase 5 - static checks :p5, 75, 15
  section Cluster
  Phase 6 - manual verify :p6, 90, 15
  section Ship
  Phase 7 - commit + PR :p7, 105, 15
```

---

## Phase 1 (~15 min): Understand existing code

Work in `model-serving/kserve`.

| Read first | Why |
|------------|-----|
| `pkg/apis/serving/v1alpha1/storage_container_types.go` | CRD structs for `ClusterStorageContainer` / `StorageContainerSpec` |
| `pkg/webhook/admission/pod/storage_initializer_injector.go` | Where init-container env vars and mounts are assembled |
| `config/clusterresources/` or charts under `charts/kserve-resources/files/common/storagecontainer*.yaml` | Default cluster storage container objects |
| `pkg/webhook/admission/pod/storage_initializer_injector_test.go` | Existing injector tables — extend here |

**Skim** generated CRD YAML under `config/crd/full/clusterstoragecontainer/` after you run codegen in Phase 3 (do not hand-edit generated fragments).

---

## Phase 2 (~10 min): Design checklist

| Decision | Choice for this walkthrough |
|----------|----------------------------|
| Field type | `*int32` (nil = “use default”) |
| Default | `300` seconds when nil |
| Validation | `0 <= value <= 3600` (reject outside range in validation webhook or CRD validation markers) |
| Consumption | Set env var `DOWNLOAD_TIMEOUT` on the storage initializer container |
| Markers / validation | `+kubebuilder:validation:Minimum` / `Maximum` if on CRD; or centralize in webhook `ValidateCreate/Update` |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#1DD1A1', 'lineColor': '#5F27CD'}}}%%
flowchart LR
  CSC["ClusterStorageContainer spec"] --> WH["Validation / mutation webhook"]
  WH --> POD["Pod with storage-initializer init container"]
  POD --> ENV["DOWNLOAD_TIMEOUT=<seconds>"]
```

---

## Phase 3 (~30 min): Implement

1. **Edit the Go struct** in `storage_container_types.go` — add `DownloadTimeout *int32` with kubebuilder comments.
2. **Regenerate** and refresh manifests:

   ```bash
   cd model-serving/kserve
   make generate
   make manifests
   ```

3. **Update defaults** in packaged YAML (Helm `values` / `config/clusterresources/` assets as used in your install path) so the shipped `ClusterStorageContainer` documents the feature.
4. **Inject the env var** in `storage_initializer_injector.go`:

   - Resolve `effective := int32(300)` when pointer is nil.
   - If non-nil, use the provided value after validation.
   - Append `corev1.EnvVar{Name: "DOWNLOAD_TIMEOUT", Value: strconv.FormatInt(int64(effective), 10)}` (or set from `resource.FieldPath` only if appropriate — prefer literal string for clarity).

5. **Wire validation** where the project validates `ClusterStorageContainer` today (validating webhook or scheme validation). Match existing error style.

---

## Phase 4 (~20 min): Write tests

| Test | Location |
|------|----------|
| API default / validation | `storage_container_types` tests if present, or webhook suite |
| Injector behavior | `storage_initializer_injector_test.go` — table cases: nil → 300, custom value, invalid rejected earlier |

Patterns:

- Reuse existing injector test scaffolding and golden pod fixtures.
- Add an `Eventually` only if the test hits async paths (most injector tests are synchronous).

Run focused tests:

```bash
KUBEBUILDER_ASSETS="$(./bin/setup-envtest use <version> -p path)" \
  go test -v ./pkg/webhook/admission/pod/... -run TestStorageInitializerInjector
```

---

## Phase 5 (~15 min): Verify locally

```bash
cd model-serving/kserve
make fmt
make vet
make go-lint
make test
```

If `make generate` / `make manifests` produced diffs, commit them together with sources. Run `make check` or `make precommit` if you need the full “no drift” gate used before opening a PR.

---

## Phase 6 (~15 min): Manual test on cluster

1. Build and deploy the **controller** and webhook changes ([Tutorial 6](06-build-deploy.md)).
2. Apply or patch a `ClusterStorageContainer` object with `downloadTimeout: 600`.
3. Create an `InferenceService` that pulls a small public model so the **storage-initializer** init container runs.
4. Confirm env:

   ```bash
   kubectl get pod -l serving.kserve.io/inferenceservice=<name> -n <ns> -o json \
     | jq '.items[0].spec.initContainers[] | select(.name=="storage-initializer") | .env'
   ```

You should see `DOWNLOAD_TIMEOUT` with the resolved value.

---

## Phase 7 (~15 min): Commit and open a PR

Follow project DCO/sign-off rules:

```bash
git status
git add pkg/apis/serving/v1alpha1/storage_container_types.go \
        pkg/webhook/admission/pod/storage_initializer_injector.go \
        pkg/webhook/admission/pod/storage_initializer_injector_test.go \
        config/crd/... charts/...  # as applicable
git commit -s -m "Add download timeout to ClusterStorageContainer storage initializer"
git push -u origin <your-branch>
```

Then open a PR with:

- **What** — new optional timeout controlling model download deadline.
- **Why** — large artifacts / slow links need tunable deadlines.
- **How to test** — `make test` + manual pod env check steps above.

---

## Summary: phase → work → typical paths

| Phase | What you do | Files / areas (illustrative) |
|-------|----------------|------------------------------|
| 1 | Read types, injector, defaults | `storage_container_types.go`, `storage_initializer_injector.go`, `storagecontainer*.yaml` |
| 2 | Lock types, defaults, validation, env contract | Notes / design PR comment |
| 3 | Code + codegen | `*.go`, `make generate`, `make manifests`, YAML defaults |
| 4 | Tests | `*_test.go` next to webhook + any API tests |
| 5 | fmt, vet, lint, full test | `Makefile` targets |
| 6 | Cluster proof | `kubectl`, sample `InferenceService` |
| 7 | Sign, push, PR | `git commit -s`, Git hosting |

---

## Deliverable

A branch that (**a**) passes `make test`, (**b**) shows `DOWNLOAD_TIMEOUT` on a running init container when set, and (**c**) documents the validation rules in the PR body for reviewers.
