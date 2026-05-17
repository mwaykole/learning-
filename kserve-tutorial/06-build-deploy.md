# Tutorial 6: Build Images & Deploy from Source

| | |
|---|---|
| **Time** | ~45 minutes |
| **Goal** | Build KServe controller and model-server images from source and deploy them to a cluster using the same targets maintainers use |

**Prerequisites:** Docker **or** Podman with `buildx`, `kubectl` configured, and optional [kind](https://kind.sigs.k8s.io/) for local clusters. KServe tree at `model-serving/kserve/`.

**Previous:** [Tutorial 5: Run, Debug & Write Tests](05-testing.md)  
**Next:** [Tutorial 7: End-to-End Feature Development Walkthrough](07-e2e-feature.md)

---

## Mental model

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#6C5CE7', 'primaryTextColor': '#2d3436', 'lineColor': '#00CEC9', 'secondaryColor': '#FDCB6E', 'tertiaryColor': '#E17055'}}}%%
flowchart TB
  subgraph build["Build"]
    B1["make manager / agent / router<br/>(Go binaries)"]
    B2["make docker-build<br/>(controller image)"]
    B3["make docker-build-sklearn<br/>docker-build-storageInitializer<br/>(model + init images)"]
  end
  subgraph ship["Ship"]
    S1["registry: push"]
    S2["kind: load image into nodes"]
  end
  subgraph deploy["Deploy"]
    D1["kustomize overlays"]
    D2["helm (local charts)"]
    D3["patch ClusterServingRuntime /<br/>ClusterStorageContainer"]
  end
  build --> ship --> deploy
```

---

## Step 1 — Discover build targets

From `model-serving/kserve`:

```bash
cd model-serving/kserve
make help
```

Scan for **`manager`**, **`agent`**, **`router`**, **`docker-build*`**, **`deploy`**, **`deploy-dev`**, and **`ENGINE`**.

---

## Step 2 — Build Go binaries locally (fast feedback)

These targets compile binaries into `bin/` without building images:

```bash
make manager
make agent
make router
```

Use them to catch compile errors before paying for container builds.

---

## Step 3 — Build container images

The root `Makefile` uses **`ENGINE`** (default `docker`). For Podman:

```bash
export ENGINE=podman
# If your setup needs explicit arch mapping:
# export ARCH="--arch x86_64"
```

### Controller (manager) image

There is **no** `docker-build-manager` target name upstream. The **controller image** is built with:

```bash
make docker-build
```

This tags `${KO_DOCKER_REPO}/${CONTROLLER_IMG}` and can rewrite `config/default/manager_image_patch.yaml` — inspect that file after a build if kustomize image digests look wrong.

### Model server and storage initializer

Examples from the Makefile:

```bash
make docker-build-sklearn
make docker-build-storageInitializer
```

Other runtimes have matching `docker-build-*` targets (XGBoost, PMML, Hugging Face, etc.).

---

## Step 4 — Push or load images

**Registry workflow:** set `KO_DOCKER_REPO` to a repository you can push to, then:

```bash
make docker-push              # controller
make docker-push-sklearn
make docker-push-storageInitializer
```

**kind workflow:** build with `--load` where needed, then load tarballs or use `kind load docker-image <image:tag>` (same for Podman-compatible flows).

---

## Step 5 — Deploy the controller

Pick one path:

| Method | When to use |
|--------|-------------|
| **`make deploy`** | Applies `config/crd/full*`, `config/default`, then cluster resources; good for a cluster you own |
| **`make deploy-dev`** | Development overlay with extra infra hooks (cert-manager, LWS, etc.) — heavier, closer to production parity |
| **Helm** | `make deploy-helm` with `USE_LOCAL_CHARTS=true` (see script in Makefile) |
| **Manual kustomize** | `kubectl apply -k config/overlays/<your-overlay>` after editing patches |

After deploy, verify:

```bash
kubectl get pods -n kserve
kubectl get validatingwebhookconfigurations | grep kserve
```

---

## Step 6 — Point runtimes at your images

### ClusterServingRuntime

Patch or apply YAML so **`kserve-sklearnserver`** (and friends) reference your pushed image. The repo includes helpers such as:

- `make deploy-dev-sklearn` (wraps `hack/serving_runtime_image_patch.sh`)

Pattern: update the `containers[].image` field on the relevant `ClusterServingRuntime`.

### ClusterStorageContainer

For the storage initializer image, see for example:

- `make deploy-dev-storageInitializer` → uses `hack/storageInitializer_patch_dev.sh` and reapplies `config/overlays/dev-image-config`

### Quick patch (`kubectl` example)

Replace placeholders with your image:

```bash
kubectl patch clusterservingruntime kserve-sklearnserver \
  --type='json' \
  -p='[{"op": "replace", "path": "/spec/containers/0/image", "value": "YOUR_REGISTRY/kserve-sklearnserver:YOUR_TAG"}]'
```

---

## Step 7 — Verify end-to-end

```bash
kubectl get pods -A | grep kserve
kubectl logs -n kserve deployment/kserve-controller-manager --tail=50
```

Deploy a minimal `InferenceService` (Tutorial 1) and confirm the predictor pod uses your **runtime** and **storage** images.

---

## Step 8 — Development iteration loop

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#00B894', 'lineColor': '#636E72', 'secondaryColor': '#FD79A8'}}}%%
flowchart LR
  E["Edit Go / Python"] --> T["make test<br/>or targeted go test"]
  T --> I["make docker-build / docker-build-*"]
  I --> L["push or kind load"]
  L --> R["rollout restart deployment<br/>or make redeploy-dev-image"]
  R --> V["kubectl logs + E2E / manual predict"]
  V --> E
```

For rapid controller iteration, `make redeploy-dev-image` (when using the development overlay) rebuilds image references and restarts core deployments — pair it with your overlay workflow.

---

## Checklist

- [ ] `make help` reviewed
- [ ] `make manager` (and optionally `agent` / `router`) succeed
- [ ] `make docker-build` produces controller image
- [ ] `make docker-build-sklearn` and `docker-build-storageInitializer` succeed
- [ ] Images pushed **or** loaded into kind
- [ ] Controller deployed and webhooks healthy
- [ ] Runtimes and storage initializer YAML reference your tags
- [ ] Sample `InferenceService` reaches **Ready**

---

## Deliverable

Document in your notes: **image names**, **registry prefix**, and the exact **`kubectl` or `make`** targets you used. That short breadcrumb saves hours the next time you iterate on a feature branch.
