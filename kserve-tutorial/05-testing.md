# Tutorial 5: Run, Debug & Write Tests

| | |
|---|---|
| **Time** | ~1 hour |
| **Goal** | Master KServe’s testing stack: Go unit tests with `envtest`, Python `pytest`, cluster E2E flows, and practical debugging |

**Prerequisites:** Go toolchain, Python 3 + `uv` (or the repo’s documented env), and optional access to a cluster for E2E. This tutorial assumes the checked-out KServe tree at `model-serving/kserve/` in this workspace.

**Previous:** [Tutorial 4: Add a New Sub-Reconciler](04-add-reconciler.md)  
**Next:** [Tutorial 6: Build Images & Deploy from Source](06-build-deploy.md)

---

## How the pieces fit together

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#4ECDC4', 'primaryTextColor': '#1a1a2e', 'lineColor': '#6C5CE7', 'secondaryColor': '#FFEAA7', 'tertiaryColor': '#FD79A8'}}}%%
flowchart LR
  subgraph local["Local / CI"]
    A["Go tests<br/>envtest + table tests"] --> B["Python tests<br/>pytest"]
    B --> C["make test"]
  end
  subgraph cluster["Cluster"]
    D["test/e2e<br/>pytest + KServeClient"]
  end
  local --> cluster
```

---

## Part A: Go unit tests

Work from the KServe repository root:

```bash
cd model-serving/kserve
```

### A.1 Run the full Go test pipeline

`make test` runs formatting, vet, manifest preparation, downloads `envtest` assets, runs `qpext` tests, then the main Go test suite:

```bash
make test
```

Under the hood, tests use `KUBEBUILDER_ASSETS` pointing at binaries from `setup-envtest` (see the `test` target in the root `Makefile`).

### A.2 Run specific packages or tests

**Single package:** ensure `bin/setup-envtest` exists (run `make setup-envtest` once). The `Makefile` sets `ENVTEST_K8S_VERSION` from your `k8s.io/api` module version — mirror that when invoking the binary:

```bash
cd model-serving/kserve
export ENVTEST_K8S_VERSION="$(go list -m -f '{{ .Version }}' k8s.io/api | awk -F'[v.]' '{printf "1.%d", $3}')"
KUBEBUILDER_ASSETS="$(./bin/setup-envtest use "${ENVTEST_K8S_VERSION}" -p path)" \
  go test -v ./pkg/webhook/admission/pod/...
```

**Single test function:**

```bash
KUBEBUILDER_ASSETS="$(./bin/setup-envtest use "${ENVTEST_K8S_VERSION}" -p path)" \
  go test -v ./pkg/webhook/admission/pod/... -run TestStorageInitializerInjector
```

**Sub-tests (table-driven):**

```bash
go test -v ./pkg/some/package -run 'TestFoo/edge_case_empty_uri'
```

### A.3 Disable cache and collect coverage

Disable the Go build/test cache when you suspect stale results or flaky timing:

```bash
go clean -testcache
KUBEBUILDER_ASSETS="..." go test -count=1 ./pkg/...
```

Coverage (mirrors `make test`):

```bash
KUBEBUILDER_ASSETS="..." \
  go test ./pkg/... ./cmd/... \
    -coverprofile=coverage.out -coverpkg=./pkg/...,./cmd/...
go tool cover -html=coverage.out
```

### A.4 Table-driven tests

Prefer one `*testing.T` entry point with a slice of cases: name, inputs, `wantErr`, expected patches, etc. This keeps branching obvious and makes sub-test names show up in `-run` filters and failure output.

Pattern:

```go
tests := []struct {
    name string
    in   string
    want string
}{
    {"happy path", "a", "b"},
    {"empty", "", ""},
}
for _, tt := range tests {
    t.Run(tt.name, func(t *testing.T) {
        // assert
    })
}
```

### A.5 Ginkgo + envtest suites (recommended pattern in tree)

Many controller packages use **Ginkgo v2 + Gomega** with shared `envtest` setup via `github.com/kserve/kserve/pkg/testing`:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#A29BFE', 'primaryTextColor': '#2d3436', 'lineColor': '#00B894', 'secondaryColor': '#FAB1A0'}}}%%
sequenceDiagram
  participant T as Test process
  participant BS as BeforeSuite
  participant ET as envtest<br/>API server + etcd
  participant TC as Spec / It blocks
  participant AS as AfterSuite
  T ->> BS: Start control plane + schemes + CRDs
  BS ->> ET: Install CRDs, build mgr client
  loop Each spec
    TC ->> ET: Create objects, Reconcile, assert
    TC ->> TC: Eventually(...) until status matches
  end
  T ->> AS: Stop envtest
```

Concrete reference: `pkg/controller/v1alpha2/llmisvc/suite_test.go` wires `BeforeSuite` with `fixture.SetupTestEnv`. Use **`Eventually`** (Gomega) for async controller behavior instead of fixed `sleep`.

**`Eventually` sketch:**

```go
Eventually(func(g Gomega) {
    g.Expect(k8sClient.Get(ctx, key, obj)).To(Succeed())
    g.Expect(obj.Status.Conditions).To(ContainElement(...))
}).WithTimeout(time.Minute).WithPolling(time.Second).Should(Succeed())
```

**Cleanup:** With envtest there is **no real garbage collector**; tests should delete what they create (or use shared helpers like `pkg/testing/cleaner.go` patterns). Namespace-scoped fixtures often create a dedicated namespace per spec.

---

## Part B: Python tests

KServe splits Python testing into **library / SDK**, **model server implementations**, and **storage** helpers.

### B.1 Model server unit tests

Examples:

- `python/sklearnserver/sklearnserver/test_model.py` — server behavior.
- `python/kserve/test/` — generated OpenAPI model tests for the Python client.

Run tests from the component that owns `pyproject.toml` (often via `uv run pytest` after syncing the workspace per repo docs):

```bash
cd model-serving/kserve/python/kserve
uv run pytest test -q
```

```bash
cd model-serving/kserve/python/sklearnserver
uv sync --group test
uv run pytest sklearnserver -q
```

### B.2 Writing pytest fixtures

Reuse session-scoped clients for expensive setup (HTTP clients, event loops). The E2E tree shows the pattern in `test/e2e/conftest.py`: `rest_v1_client` / `rest_v2_client` with `pytest_asyncio.fixture(scope="session")`, plus `pytest_addoption` for CLI flags like `--network-layer`.

For unit tests, prefer:

- `pytest.fixture` for **per-test** isolation (temp dirs, fake configs).
- **`autouse`** only when every test in the module needs the same side effect (e.g. logging config).

---

## Part C: E2E tests (`test/e2e/`)

### C.1 Location and structure

Cluster E2E tests live under `model-serving/kserve/test/e2e/`:

- `conftest.py` — shared fixtures, REST/gRPC clients, markers.
- `predictor/`, `transformer/`, `graph/`, `llmisvc/`, etc. — feature areas.
- `pytest.ini` — markers (`predictor`, `raw`, …), defaults.

CI runs them via `test/scripts/gh-actions/run-e2e-tests.sh`, which `cd`s into `test/e2e` and invokes `pytest -m <marker> ...`.

### C.2 Typical test flow

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#FF7675', 'lineColor': '#74B9FF', 'secondaryColor': '#55EFC4'}}}%%
flowchart TD
  A[Build / load images + deploy KServe] --> B[create InferenceService]
  B --> C[wait_isvc_ready]
  C --> D[predict_isvc or gRPC]
  D --> E[assert response]
  E --> F[kserve_client.delete + namespace cleanup]
```

Example pattern (abridged from `test/e2e/predictor/test_sklearn.py`):

1. Construct `V1beta1InferenceService` with predictor spec.
2. `KServeClient.create(isvc)`.
3. `wait_isvc_ready(name, namespace)`.
4. `predict_isvc(...)` / `predict_grpc(...)`.
5. `assert` on predictions.
6. `delete` the service.

### C.3 Running E2E locally

You need a working cluster, correct `KUBECONFIG`, KServe installed, and usually pre-built images referenced by your runtimes. Then, from repo root after activating the Python env the script expects:

```bash
cd model-serving/kserve
source python/kserve/.venv/bin/activate
cd test/e2e
pytest -m predictor --log-cli-level=INFO -vv -s
```

Pass `--network-layer` to match your ingress (see `conftest.py` for allowed values).

---

## Part D: Debugging

### D.1 Controller not reconciling

- Confirm the **manager pod** is running and not crash-looping: `kubectl logs -n kserve deployment/kserve-controller-manager`.
- Check **leader election** and RBAC: can the controller `get/list/watch` the types you added?
- Raise log level if supported; look for **requeue** reasons and errors from `Reconcile`.
- For webhooks: verify **Validating/MutatingWebhookConfiguration** endpoints and **certificates** (common failure after fresh installs).

### D.2 InferenceService stuck `READY=False`

- `kubectl describe inferenceservice <name> -n <ns>` — conditions and events.
- Inspect **predictor deployment**: image pull, init container (storage initializer), resource limits, and **readiness probes**.
- Confirm **ServingRuntime** / **ClusterServingRuntime** exists and matches the model format.

### D.3 Test failures

| Symptom | Likely cause |
|--------|----------------|
| `envtest` fails to start | Missing `KUBEBUILDER_ASSETS` or wrong Kubernetes version asset |
| Flaky `Eventually` | Timeout too low; need longer `WithTimeout` or faster polling |
| Webhook tests fail with TLS | Stale certs or wrong service name in webhook config |
| E2E: image pull errors | Image not built or registry secret missing |
| E2E: connection refused on predict | Wrong host, ingress not ready, or wrong `network-layer` flag |
| Stale Go results | Run `go clean -testcache` and `-count=1` |

---

## Quick reference: test commands

| Task | Command / note |
|------|----------------|
| Full Go pipeline | `make test` |
| envtest assets only | `make setup-envtest` |
| Single Go package | `KUBEBUILDER_ASSETS="..." go test -v ./pkg/.../subpackage` |
| Single Go test | `-run TestName` or `-run TestName/case` |
| No cache | `go clean -testcache` and/or `-count=1` |
| Coverage | `-coverprofile` + `go tool cover` |
| qpext only | `make test-qpext` |
| Python SDK tests | `cd python/kserve && uv run pytest ...` |
| E2E (example) | `cd test/e2e && pytest -m predictor -vv` |
| CI-style E2E entry | `./test/scripts/gh-actions/run-e2e-tests.sh "<marker>" <parallelism> "<network_layer>"` |

---

## Deliverable

Run `make test` once from a clean shell, pick **one** failing or slow package, and practice narrowing it with `-run` and `-count=1`. If you have a cluster, run **one** E2E file under `test/e2e/predictor/` and trace the create → ready → predict → delete path in logs.
