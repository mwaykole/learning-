# Session 12: Advanced Features

> **Duration**: ~2.5 hours  
> **Goal**: Understand KServe’s optional and platform-integrated capabilities — request batching, ModelMesh, canaries, Gateway Inference Extension, credential injection, OCI model storage, and multi-node LLM serving — and where they live in the codebase.

---

## 12.1 Request Batching

### What it is

The **batcher** is a small HTTP middleware used by the **model agent** sidecar. It coalesces multiple client `predict` requests (TensorFlow-style **`instances`** payloads) into **one batched call** to the model container, then **fans results back** to each client. Core logic lives in `model-serving/kserve/pkg/batcher/handler.go`.

### How `pkg/batcher/` works

- **`BatchHandler.ServeHTTP`** only intercepts URLs whose path matches **`:predict`** (regex `predict$`). Other paths pass straight through to the next handler.
- Each accepted request parses JSON `{"instances":[...]}` and enqueues an **`Input`** on **`channelIn`** with the caller’s instance slice and a reply channel.
- A background loop in **`batch()`** accumulates instances until either:
  - **`len(instances) >= MaxBatchSize`**, or
  - **elapsed time since first instance in window ≥ MaxLatency (milliseconds)** and there is at least one pending instance.
- The loop uses a short **`SleepTime`** (`100µs`) tick so it can wake to check the latency condition (not a user-facing “timeout” knob in this loop).
- **`batchPredict()`** marshals **`Request{Instances: merged}`**, issues an internal `POST` to the same path against **`handler.next`** (the model server), validates **`predictions` length matches merged `instances`**, then **splits predictions** back per original request using tracked indices in **`ContextMap`**.

Defaults if unset: **`MaxBatchSize = 32`**, **`MaxLatency = 5000`** ms (see `MaxBatchSize` / `MaxLatency` constants in the same file).

### Batcher pod mutator (agent injection)

Batching is not a standalone pod; it is enabled by the **agent injector**:

1. **`addBatcherAnnotations`** (`pkg/controller/v1beta1/inferenceservice/components/component.go`) copies `InferenceService` **`spec.predictor.batcher`** (and transformer’s batcher) into **internal annotations** when batching is configured:
   - `internal.serving.kserve.io/batcher` → `"true"`
   - optional `.../batcher-max-batchsize` and `.../batcher-max-latency` as strings  
   (see `pkg/constants/constants.go`: `BatcherInternalAnnotationKey`, etc.)
2. **`AgentInjector.InjectAgent`** (`pkg/webhook/admission/pod/agent_injector.go`) sees the batcher annotation and appends **`BatcherEnableFlag`** plus **`--max-batchsize`** / **`--max-latency`** CLI args to the **agent** container. The agent image implements the batcher + optional logger + multi-model puller behavior.
3. The injector may adjust **`USER_PORT`** on **queue-proxy** so traffic flows through the agent’s listener when Knative queue-proxy is present.

**API nuance:** `Batcher` in `pkg/apis/serving/v1beta1/inference_service.go` also declares a **`timeout`** field. The predictor/transformer reconciler’s **`addBatcherAnnotations` currently maps only `maxBatchSize` and `maxLatency`** into annotations; treat **`timeout`** as API surface that may evolve separately from the batcher loop and agent flags.

### When to use

- **High throughput**, many small `instances`-based requests where the framework can **vectorize or batch inference** on GPU/CPU.
- **GPU utilization**: amortize fixed launch cost by widening batch width within your **latency SLO** (`maxLatency` caps wait time for stragglers).
- **Caveats**: Only helps for predictors that correctly implement **batched** `predict` and return **one prediction per input row**. Does not replace framework-native continuous batching (e.g. vLLM) for LLM token streaming.

### Batching flow

```mermaid
flowchart LR
  C1["Client 1<br/>POST :predict"]
  C2["Client 2<br/>POST :predict"]
  AG["Agent + batcher<br/>pkg/batcher"]
  MS["Model server<br/>single batched call"]
  R1["Response 1<br/>slice of preds"]
  R2["Response 2<br/>slice of preds"]

  C1 --> AG
  C2 --> AG
  AG -->|"merge instances<br/>flush on size or latency"| MS
  MS -->|"predictions[]"| AG
  AG --> R1
  AG --> R2

  style C1 fill:#e3f2fd,stroke:#1565c0
  style C2 fill:#e3f2fd,stroke:#1565c0
  style AG fill:#fff8e1,stroke:#ff8f00
  style MS fill:#e8f5e9,stroke:#2e7d32
  style R1 fill:#f3e5f5,stroke:#7b1fa2
  style R2 fill:#f3e5f5,stroke:#7b1fa2
```

---

## 12.2 ModelMesh (Multi-Model Serving at Scale)

### What ModelMesh is

**ModelMesh** is a **multi-model serving control plane** (originally from IBM, integrated with KServe) optimized for **many models per cluster** with **dynamic load/unload**, **shared runtimes**, and a **routing sidecar** that picks which model replica handles a request. It targets **high model density** and **fast churn** (many models, sparse traffic each) rather than “one huge deployment per InferenceService”.

### When to use vs standard KServe

| Concern | Standard KServe (`Standard` / `Knative`) | ModelMesh |
|--------|------------------------------------------|-----------|
| Models per footprint | Often one primary model per revision | Many models sharing pools |
| Scaling unit | Knative Service / Deployment per ISVC | ModelMesh **routing + runtime pool** |
| Cold start | Pull/init per revision | **LRU** style loading into runtimes |
| Ops model | Familiar ISVC YAML | Requires **ModelMesh** stack + **Predictor** CRs |

Use **standard KServe** for typical single-model services, canaries, and simple paths. Use **ModelMesh** when you need **centralized multi-tenancy for hundreds/thousands of models** with **shared GPUs/CPUs** and **central routing**.

### `deploymentMode: ModelMesh`

Deployment mode is chosen in **`pkg/controller/v1beta1/inferenceservice/utils/utils.go`** (`GetDeploymentMode`). An explicit annotation **`serving.kserve.io/deploymentMode: ModelMesh`** sets **`constants.ModelMeshDeployment`** (`pkg/constants/constants.go`). Status **records** `deploymentMode` and **wins over** annotations once persisted — so clusters can lock mode per ISVC after first reconcile.

### Architecture (conceptual)

- **Routing layer**: lightweight **router** processes select target model + backend; handles fan-out and metadata.
- **Runtime adapters**: per-framework **model servers** (TRTorch, ONNX, etc.) run inside **shared** pods; adapters conform to ModelMesh’s dynamic loading contract.
- **LRU / memory pressure**: models are **loaded on demand** and **evicted** under constraints so aggregate memory fits cluster budgets.
- **Predictor vs InferenceService**: in ModelMesh mode, routing typically keys off **Predictor** resources and ModelMesh’s **internal endpoints**, instead of each ISVC owning a full Knative Service stack.

### Advantages

- **Density**: pack more models onto the same nodes.
- **Fast load/unload**: better for intermittent traffic per model.
- **Shared runtimes**: reuse heavy JVM/CPU/GPU processes across models of a class.

### ModelMesh architecture

```mermaid
flowchart TD
  R["Router / control plane<br/>model id to backend"]
  P["Predictor CRs<br/>model metadata + routing hints"]
  RT["Runtime adapters<br/>shared model server pools"]
  LRU["LRU load / eviction<br/>memory-aware placement"]
  ST["Object storage<br/>model weights"]

  P --> R
  ST --> LRU
  R --> RT
  LRU --> RT

  style R fill:#e3f2fd,stroke:#1565c0
  style P fill:#fff8e1,stroke:#ff8f00
  style RT fill:#e8f5e9,stroke:#2e7d32
  style LRU fill:#fce4ec,stroke:#c2185b
  style ST fill:#eceff1,stroke:#546e7a
```

---

## 12.3 Canary Rollouts & Traffic Splitting

### `canaryTrafficPercent`

`CanaryTrafficPercent` is part of **`ComponentExtensionSpec`** (`pkg/apis/serving/v1beta1/component.go`) and appears on **`spec.predictor`** (and other components). It is an **integer percent (0–100)** describing how much traffic should go to the **candidate (latest) Knative revision** versus the **last rolled-out stable revision**.

### How Knative revisions enable canary

`KsvcReconciler` (`pkg/controller/v1beta1/inferenceservice/reconcilers/knative/ksvc_reconciler.go`) builds **`TrafficTarget[]`** for the Knative Service:

- If **`canaryTrafficPercent`** is set **and** **`LatestRolledoutRevision`** is known in component status:
  - **`latest`** target: `LatestRevision: true`, **`Percent: canaryTrafficPercent`**
  - **`prev`** target: `RevisionName: LatestRolledoutRevision`, **`Percent: 100 - canaryTrafficPercent`**, tag **`prev`**
- If **no** canary percent: **blue/green** style **100%** to latest revision only.

Knative creates an immutable **Revision** per spec change; the **Service**’s traffic block pointers (latest vs named revision) perform the split at the data plane.

### Step-by-step rollout narrative

1. **Deploy v1**: apply ISVC; wait until **Ready**; note **`LatestRolledoutRevision`** in predictor status (stable).
2. **Deploy v2 with canary**: change model image, env, or resources; set **`predictor.canaryTrafficPercent: 20`**. Controller sends **20%** to **latest** (v2), **80%** to **prev** (v1).
3. **Monitor**: watch error rates, latency, GPU memory, and **per-revision** metrics (Knative requests by revision tag where available).
4. **Promote to 100%**: set **`canaryTrafficPercent: 100`** (or remove canary and rely on default 100% latest once status catches up — operational preference varies). After stability, clear canary for clean blue/green semantics.

### Rollback

Set **`canaryTrafficPercent: 0`** so **no** traffic targets the **latest** revision branch (all to **`prev`**) **when** a valid previous rolled-out revision exists — effectively pinning to last good revision until you fix the new spec.

### Raw deployment mode

**Raw** (`ServerlessDisabled` / standard Deployment-based reconciliation) **does not use Knative Services**, so **`canaryTrafficPercent` is not applied** the same way — there is **no built-in revision traffic matrix**. You must implement traffic shifting with **multiple Deployments**, **Service weights**, or an **ingress/service mesh** canary pattern.

### Canary traffic flow

```mermaid
flowchart LR
  IN["Ingress / gateway"]
  KS["Knative Service<br/>traffic block"]
  L["Latest revision<br/>candidate v2"]
  P["Prev revision<br/>stable v1"]

  IN --> KS
  KS -->|"canary %"| L
  KS -->|"100 minus canary %"| P

  style IN fill:#e3f2fd,stroke:#1565c0
  style KS fill:#fff8e1,stroke:#ff8f00
  style L fill:#c8e6c9,stroke:#2e7d32
  style P fill:#ffccbc,stroke:#d84315
```

---

## 12.4 Gateway Inference Extension (GIE)

### What GIE is

The **Gateway API Inference Extension** is a **Kubernetes API extension** for **AI/ML inference** on top of **Gateway API**. It introduces CRDs such as **`InferencePool`** and **`InferenceModel`** so gateways can **discover**, **schedule**, and **route** inference traffic with semantics beyond generic HTTP routing.

### Core resources

- **`InferencePool`**: groups **backend endpoints** (often Kubernetes **Pod** IPs or ready **EndpointSlices**) that implement a compatible inference API; carries **pool-level** policy knobs.
- **`InferenceModel`**: binds a **model name** (and optional version/partition labels) to **routing intent** — which pool, priority, or weight; may capture **capacity** hints for schedulers.
- **Endpoint picking / scheduler sidecars**: infrastructure components (vendor- or reference-implementations) watch GIE resources and **program Gateway API** listeners or **custom filters** so each request is mapped to a **healthy** backend using **inference-aware** signals (queue depth, KV cache pressure, token routing), not just round-robin HTTP.

### KServe + GIE integration (`LLMInferenceService`)

KServe’s **`LLMInferenceService`** controller (`pkg/controller/v1alpha2/llmisvc/`) can integrate with GIE-style routing: when a **router** sidecar is present, the reconciler wires env such as **`INFERENCE_POOL_NAME`** (see `workload_multi_node.go`) so routers **register with** or **select** the pool backing external Gateway traffic.

Practically: **LLMISVC** may run **leader/worker** shards **behind** an **InferencePool** abstraction so a **Gateway** fronts many pods without hardcoding per-Pod routes.

### How it differs from plain `HTTPRoute`

| `HTTPRoute` | GIE |
|-------------|--------|
| Hostname/path header matching | **Model identity** + pool binding |
| Generic backend `Service` refs | **Inference-aware endpoints** + scheduling |
| Per-route static weights | **Dynamic** endpoint pickers / schedulers |

`HTTPRoute` is the **L7 envelope**; GIE adds the **inference object model** consumers and controllers use to keep routes aligned with **live model endpoints**.

### Install order (recommended)

1. **Install GIE CRDs** (Inference Extension manifests).
2. **Install the Gateway API–compliant data plane** (e.g. Istio, Envoy Gateway, etc.) with any **required GIE integration** or **watcher** components.
3. **Install or upgrade KServe** so `LLMInferenceService` / router integration matches your GIE version.

### GIE architecture

```mermaid
flowchart TD
  GW["Gateway API<br/>Gateway HTTPRoute"]
  GIE["GIE layer<br/>InferencePool InferenceModel"]
  SCH["Scheduler / picker<br/>sidecar or controller"]
  POOL["Inference pool pods<br/>LLM workers"]
  KS["KServe LLMInferenceService<br/>labels selectors env"]

  GW --> GIE
  GIE --> SCH
  SCH --> POOL
  KS --> POOL

  style GW fill:#e3f2fd,stroke:#1565c0
  style GIE fill:#fff8e1,stroke:#ff8f00
  style SCH fill:#f3e5f5,stroke:#7b1fa2
  style POOL fill:#e8f5e9,stroke:#2e7d32
  style KS fill:#fce4ec,stroke:#c2185b
```

---

## 12.5 Credential Systems Deep Dive

### `pkg/credentials/` layout

`model-serving/kserve/pkg/credentials/` is split **per backend** with small builders, plus orchestration:

| Package | Role |
|---------|------|
| `credentials.go` | **`CredentialBuilder`**, shared helpers, SA fetch, JSON config |
| `s3/` | Keys, optional **IRSA** detection, endpoint/region envs |
| `gcs/` | **GCS** key volume + `GOOGLE_APPLICATION_CREDENTIALS` |
| `azure/` | Storage keys + **service principal / token** env mapping |
| `hdfs/` | HDFS + **Kerberos keytab** mount |
| `hf/` | **`HF_TOKEN`** from Secret |
| `https/` | TLS material for HTTPS URIs |

`CredentialConfig` unmarshals from the **`inferenceservice-config` ConfigMap** key **`credentials`**.

### S3

- **Access keys**: `BuildSecretEnvs` maps secret keys **`awsAccessKeyID` / `awsSecretAccessKey`** (configurable names) to **`AWS_ACCESS_KEY_ID`** / **`AWS_SECRET_ACCESS_KEY`** (`pkg/credentials/s3/s3_secret.go`).
- **Regional / custom endpoints**: annotations on the Secret or ServiceAccount (e.g. `serving.kserve.io/s3-endpoint`, `.../s3-region`) merge into **`S3_ENDPOINT`**, **`AWS_ENDPOINT_URL`**, **`AWS_DEFAULT_REGION`**, etc. (`BuildS3EnvVars` in `s3/utils.go`).
- **IRSA**: `CreateSecretVolumeAndEnvFromServiceAccount` checks ServiceAccount annotation **`eks.amazonaws.com/role-arn`** and calls **`s3.BuildServiceAccountEnvs`** — KServe injects **S3-related configuration envs** from annotations; **short-lived AWS credentials** come from the **pod identity / OIDC** mechanism (no static keys required).
- **STS**: workloads relying on **session tokens** typically supply them via SDK defaults when using **IRSA** or via **secrets** extended with keys your runtime reads — KServe’s minimal secret mapping focuses on standard **access key pair + annotation-driven** settings.

### GCS

- Secrets mount as **`user-gcp-sa`** at **`/var/secrets/`** with default **`gcloud-application-credentials.json`**, and **`GOOGLE_APPLICATION_CREDENTIALS`** is set to that file (`gcs/gcs_secret.go`).
- **GKE Workload Identity**: often **no JSON key** in-cluster; prefer **SA annotation** + GKE metadata instead of mounted keys (KServe’s builder centers on **key file** secrets; WI commonly avoids that path entirely).

### Azure

- **`AZURE_STORAGE_ACCESS_KEY`** plus service-principal keys (`AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`) and token fields (`AZURE_ACCESS_TOKEN`, expiry) map from Secret data (`azure/azure_secret.go`).
- **Managed identity**: like WI, often handled by the **runtime** without explicit Secret env injection.

### HDFS

- Kerberos material mounts under **`/var/secrets/kserve-hdfscreds`**; expected keys include **`KERBEROS_KEYTAB`**, **`KERBEROS_PRINCIPAL`**, plus optional TLS (`hdfs/hdfs_secret.go`).

### HuggingFace

- Secret key **`HF_TOKEN`** → env **`HF_TOKEN`** (`hf/hf_secret.go`).

### How the pod mutator wires credentials

1. **InferenceService reconcilers** attach **`storageUri`**, **`storageUris`**, `ModelStorageSpec`, and ServiceAccount choices to Pods.
2. **`CredentialBuilder`** loads the **`ServiceAccount`** and **`Secret`**, then **appends `Env`/`Volume`** to **storage init** or **runtime** containers (`CreateSecretVolumeAndEnv*` in `service_account_credentials.go`).
3. **Storage initializer injector** (`pkg/webhook/admission/pod/storage_initializer_injector.go`) merges URIs and credentials so downloads succeed.

### Credential injection chain

```mermaid
flowchart TD
  ISVC["InferenceService spec<br/>SA secrets URIs"]
  CFG["ConfigMap inferenceservice-config<br/>credentials json"]
  CB["CredentialBuilder<br/>pkg/credentials"]
  WH["Storage init mutator<br/>storage_initializer_injector"]
  POD["Pod spec<br/>env volumes args"]
  SA["ServiceAccount<br/>annotations keys"]

  ISVC --> CB
  CFG --> CB
  SA --> CB
  CB --> WH
  WH --> POD

  style ISVC fill:#e3f2fd,stroke:#1565c0
  style CFG fill:#eceff1,stroke:#546e7a
  style CB fill:#fff8e1,stroke:#ff8f00
  style WH fill:#f3e5f5,stroke:#7b1fa2
  style POD fill:#e8f5e9,stroke:#2e7d32
  style SA fill:#fce4ec,stroke:#c2185b
```

---

## 12.6 OCI Model Storage

### Concept

**OCI model storage** treats a **container image** as the artifact that carries **model weights and small assets**. Instead of pulling tarballs from S3 at init time only, you reference **`oci://registry/namespace/repo:tag`**, letting the **kubelet** pull layers via the standard **CRI** path your cluster already caches.

### `oci://` URI form

Example pattern (tests/docs): **`oci://<registry>/<path/to/repo>:<tag>`** combined with a **mount path** (often **`/mnt/models`** via `constants.DefaultModelLocalMountPath`).

### Runtime behavior

- KServe’s **storage initializer / “model car”** path mutates Pods so the image is **pulled and made available** as a volume (often alongside init containers that prepare **`/mnt/models`** for the server process).
- Effectively: **image pull → extract model layers to volume → server reads `/mnt/models`**.

### Advantages

- **Versioning**: immutable tags and digests map cleanly to deployed models.
- **Caching**: node-local image cache reduces repeated large object downloads.
- **Supply chain**: sign and attest **images** with **Sigstore/cosign**, **admission policies**, and registry governance — stronger alignment with **SLSA**-style pipelines than ad-hoc object storage ACLs alone.

---

## 12.7 Multi-Node LLM Serving

### `LeaderWorkerSet` (LWS)

For **tensor-parallel** or **pipeline-parallel** layouts spanning **multiple Pods**, KServe uses **`sigs.k8s.io/lws`** **`LeaderWorkerSet`** objects (`pkg/controller/v1alpha2/llmisvc/workload_multi_node.go`):

- **`Spec.Replicas`**: number of **groups** (often one model shard group per replica).
- **`LeaderWorkerTemplate.Size`**: **1 leader + (Size−1) workers** per group (from `llmSvc.Spec.Parallelism.GetSize()`).
- **`StartupPolicy`**: **`LeaderCreatedStartupPolicy`** — workers start after leader provisioning semantics from LWS.
- Optional **separate LWS** for **prefill vs decode** when disaggregated.

The controller **attaches model artifacts** to **leader templates**, preserves storage-init images across upgrades, and can inject a **routing sidecar** when `hasRoutingSidecar` detects GIE-style routing.

### Tensor parallelism across nodes

Each **group** spans **multiple Pods** (leader + workers). Frameworks (**vLLM**, **Megatron**, etc.) coordinate **tensor shards** with **NCCL** (or vendor equivalents) across NICs.

### NCCL networking

Requirements (cluster-dependent):

- **RDMA** / high-bandwidth NICs where available; **PCIe**/`PCIe` + multi-node **GPU-GPU** traffic must fit your **latency budget**.
- Consistent **MTU**, **`NetworkPolicy`** / firewall openings for **NCCL ports**, and often **privileged** or **`IPC_LOCK`** capabilities depending on allocator.
- **Same low-latency AZ** placement for all workers in a group; anti-affinity only where it doesn’t break bandwidth.

### Configuration in `LLMInferenceService`

- **`spec.parallelism`**: drives LWS **group size** / device layout expectations.
- **`spec.replicas`**: **parallel LWS replica count**.
- **`spec.template`** vs **`spec.worker`**: leader vs worker Pod templates; optional **prefill** template split.
- **`spec.router`**: participates in **external routing** env (`INFERENCE_POOL_NAME`, etc.).

### Multi-node diagram

```mermaid
flowchart TD
  LWS["LeaderWorkerSet<br/>replicas x group size"]
  LD["Leader pod<br/>coords NCCL"]
  W1["Worker pod 1<br/>tensor shard"]
  W2["Worker pod 2<br/>tensor shard"]
  R["Router sidecar<br/>optional GIE pool"]

  LWS --> LD
  LWS --> W1
  LWS --> W2
  R --> LD

  style LWS fill:#e3f2fd,stroke:#1565c0
  style LD fill:#fff8e1,stroke:#ff8f00
  style W1 fill:#e8f5e9,stroke:#2e7d32
  style W2 fill:#e8f5e9,stroke:#2e7d32
  style R fill:#f3e5f5,stroke:#7b1fa2
```

---

## 12.8 Key Files Reference

| Topic | Path |
|--------|------|
| Batcher algorithm | `model-serving/kserve/pkg/batcher/handler.go` |
| Batcher CRD fields | `model-serving/kserve/pkg/apis/serving/v1beta1/inference_service.go` (`type Batcher`) |
| Batcher → annotations | `model-serving/kserve/pkg/controller/v1beta1/inferenceservice/components/component.go` |
| Agent + batcher injection | `model-serving/kserve/pkg/webhook/admission/pod/agent_injector.go` |
| Canary traffic targets | `model-serving/kserve/pkg/controller/v1beta1/inferenceservice/reconcilers/knative/ksvc_reconciler.go` |
| Deployment mode resolution | `model-serving/kserve/pkg/controller/v1beta1/inferenceservice/utils/utils.go` |
| Credential orchestration | `model-serving/kserve/pkg/credentials/service_account_credentials.go` |
| S3 / Azure / GCS / HDFS / HF | `model-serving/kserve/pkg/credentials/*/` |
| OCI storage tests (mutator) | `model-serving/kserve/pkg/webhook/admission/pod/storage_initializer_injector_test.go` |
| Multi-node LWS | `model-serving/kserve/pkg/controller/v1alpha2/llmisvc/workload_multi_node.go` |
| Internal annotation keys | `model-serving/kserve/pkg/constants/constants.go` |

---

## 12.9 Self-Check

- [ ] How does the batcher decide to flush a batch (`maxBatchSize` vs `maxLatency`)?
- [ ] Which pod component implements batching, and which URL suffix does it intercept?
- [ ] What annotation puts an InferenceService into ModelMesh mode, and how does that differ operationally from `Standard`?
- [ ] How does `canaryTrafficPercent` map to Knative `TrafficTarget` entries, and what is `LatestRolledoutRevision`’s role?
- [ ] Why is canary traffic splitting not automatic in Raw deployment mode?
- [ ] Name the two primary GIE CRDs and one way `LLMInferenceService` ties into routing.
- [ ] For S3, what triggers IRSA-style env injection from the `ServiceAccount`?
- [ ] What env var does GCS mounting set for application credentials?
- [ ] What is the `oci://` idea, and one supply-chain benefit over anonymous object storage?
- [ ] What Kubernetes workload API does KServe use for multi-node LLM groups, and what does `Parallelism` influence?

---

**Previous**: [← Session 11 — Production Ops](../11-production-ops/README.md)  
**Back to Index**: [← Learning Guide Index](../README.md)
