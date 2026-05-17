# Session 11: Production Operations & Hardening

> **Duration**: 3–3.5 hours  
> **Goal**: Operate KServe safely at scale—secure clusters, ship Helm upgrades predictably, troubleshoot real incidents, and plan capacity for models and controllers.  
> **Companion code**: `model-serving/kserve/` (Helm under `charts/`, controllers under `pkg/controller/`).

---

## 11.1 Security Hardening

### Pod security context

Production pods should assume compromise of adjacent workloads and defend in depth.

- **`runAsNonRoot`**: Force processes to run as a non-zero UID so escapes do not inherit UID 0. Align `runAsUser` / `fsGroup` with the model server image’s documented user (many KServe runtimes expect a specific numeric user for writable cache dirs).
- **`readOnlyRootFilesystem`**: Mount the container root read-only; allow writes only on explicit `emptyDir` / PVC mounts for scratch, HF cache, or temporary weights. Pair with `securityContext` on init containers (e.g. storage-initializer) so download paths remain writable where required.
- **`seccompProfile`**: Use `RuntimeDefault` or a custom profile that allows only the syscalls your server needs. Custom profiles reduce syscall surface further but require validation per framework (vLLM, Triton, sklearn, etc.).
- **`capabilities.drop: ["ALL"]`** and **`allowPrivilegeEscalation: false`**: Baseline per [PSS restricted](https://kubernetes.io/docs/concepts/security/pod-security-standards/) alignment.

KServe’s Helm `values.yaml` already templates **storage-initializer** `containerSecurityContext` (non-root, capability drops). Extend the same pattern to **predictor** overrides in `InferenceService` or `ServingRuntime` so production cannot drift to overly permissive defaults.

### ServiceAccount token automount

Default ServiceAccounts auto-mount API tokens into every pod. Model server pods rarely need the Kubernetes API; leaving the token mounted expands blast radius if the workload is compromised.

- Set **`automountServiceAccountToken: false`** on the pod or ServiceAccount used for inference workloads when no in-cluster client is required.
- For controllers and agents that **do** need API access, use a dedicated SA with minimal RBAC and keep automount **true** only there.
- KServe chart values include **`kserve.security.autoMountServiceAccountToken`** (cluster-wide default for InferenceService-related behavior)—treat this as a policy knob you align with your Pod Security and compliance requirements.

### NetworkPolicies for model serving namespaces

Assume namespace-per-team or namespace-per-environment. Typical policy layers:

1. **Default deny ingress/egress** in the serving namespace, then allow:
   - Ingress from **ingress gateway / mesh** namespaces only (predictable labels).
   - Egress to **DNS** (`kube-system` or node-local DNS), **API server** only if the pod truly needs it (usually no).
   - Egress to **model registries** (HTTPS), **cloud object storage**, **OTLP** endpoints, and **OIDC** as needed.
2. **Isolate control plane namespaces** (`kserve`, `knative-serving`, `istio-system` or Gateway controller NS) so only operators and CI can reach webhooks and admin ports.
3. **Telemetry**: allow scrape from your Prometheus namespace; deny everyone else.

Knative / Istio add extra components (activator, autoscaler); policies must allow **data plane → activator** paths where required, or scale-from-zero breaks.

### RBAC least-privilege for the KServe controller

The controller’s ClusterRole should grant:

- **`get/list/watch`** on KServe CRDs and core workload types it reconciles.
- **`create/update/patch/delete`** only on resources it owns (Deployments, Services, VirtualServices, HTTPRoutes, etc.)—prefer **namespace-scoped** Roles where multi-tenant split is possible; cluster installs often still need cluster roles for cluster-scoped runtimes and webhooks.

Operational practices:

- Avoid binding **`cluster-admin`** to the controller SA.
- Separate **webhook** identity from **controller** identity if your distribution supports it (smaller token scope for admission).
- Audit **wildcard** verbs and `*` resources after every upgrade (`kubectl describe clusterrolebinding …`).

### Model supply chain security

- **OCI image signing**: Sign ServingRuntime and predictor images (cosign/sigstore). Enforce **`ClusterImagePolicy`** / admission (e.g. Kyverno, OPA Gatekeeper, Ratify) so only signed digests deploy.
- **Verify bundles**: Where models ship as **modelcars** or OCI artifacts, verify signatures and pinned digests in `storageUri` / image references.
- **Admission on CRDs**: Validating webhooks reject unsafe fields; pair with policy that enforces **resource limits**, **allowed registries**, and **forbidden volume/hostPath** patterns except for approved LocalModel paths.

### TLS everywhere

| Layer | What to enforce | Notes |
|--------|------------------|--------|
| **Admission webhooks** | TLS certs via cert-manager or Helm-managed certs | Watch **expiry**; apiserver fails closed if webhook TLS is invalid. |
| **Istio / mesh** | **STRICT** mTLS peer authentication | Enables encrypted east-west between gateway, sidecars, and multi-component graphs. |
| **Ingress / Gateway** | **TLS termination** at gateway with sensible ciphers, HSTS where external | Align `storage TLS` + client trust for cloud downloads. |
| **Storage** | HTTPS to S3/GCS/HTTPs endpoints | Use CA bundles (`caBundle` / trusted CM) when using private object storage with enterprise CAs. |

### Secrets management for cloud credentials

- Prefer **OIDC/IRSA/GKE Workload Identity** over long-lived static keys bound to ServiceAccounts.
- Where static secrets are required, use **Secrets Store CSI** or your cloud’s secret manager with rotation; mount as files or sync to Kubernetes Secrets with narrow RBAC.
- KServe annotations (e.g. `serving.kserve.io/secretName`, provider-specific annotations) map credentials into env for **storage-initializer**; ensure Secret **encryption at rest**, **auditing**, and **no logging** of env values in CI.

```mermaid
flowchart LR
  subgraph HARD["Defense layers"]
    A["Pod Security Context"]
    B["No SA token mount"]
    C["NetworkPolicy"]
    D["RBAC least privilege"]
    E["Signed images + admission"]
    F["TLS mesh + ingress"]
    G["Secrets: OIDC + CSI"]
  end
  A --> B --> C
  D --> E
  F --> G
  style HARD fill:#eceff1,stroke:#455a64,color:#263238
  style A fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style B fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style C fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style D fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style E fill:#fce4ec,stroke:#c2185b,color:#880e4f
  style F fill:#e0f7fa,stroke:#00838f,color:#006064
  style G fill:#efebe9,stroke:#5d4037,color:#3e2723
```

---

## 11.2 Helm Chart Management

### Chart structure (upstream layout)

The modular charts under `model-serving/kserve/charts/` separate **CRDs** from **runtime resources** and optional features:

| Chart | Role |
|-------|------|
| **`kserve-crd`** / **`kserve-crd-minimal`** | Install or upgrade **CustomResourceDefinitions** for core KServe APIs |
| **`kserve-resources`** | Controller manager, webhooks, default configs, RBAC, optional **LocalModel** controller hooks via values |
| **`kserve-llmisvc-crd`** / **`kserve-llmisvc-crd-minimal`** | CRDs for **LLMInferenceService**-style APIs |
| **`kserve-llmisvc-resources`** | Controllers and RBAC for LLM service reconcilers |
| **`kserve-localmodel-crd`** / **`kserve-localmodel-crd-minimal`** | CRDs for local model caching |
| **`kserve-localmodel-resources`** | Daemonsets / controllers for **LocalModel** node agents |
| **`kserve-runtime-configs`** | Bundled **ClusterServingRuntime** / config artifacts (optional profile) |

There is also **`charts/_common/`**: shared **`tpl`** helpers (`_common.tpl`, `_utils.tpl`, `_resources.tpl`), **`common-sections.yaml`**, chart-specific fragments like **`kserve-resources-specific.yaml`**, and **patches** under `common-patches/` reused across parent charts—this reduces drift when the same Deployment or ConfigMap shape is rendered in multiple top-level charts.

### Key `values.yaml` parameters (representative)

Tune these for production (names map to `charts/kserve-resources/values.yaml` and siblings):

- **`kserve.version`**: Image tag alignment across components.
- **`kserve.createSharedResources`**: Whether shared cluster-level resources are installed by this release.
- **`kserve.certManager.enabled`**: Delegate webhook certs to cert-manager vs bundled job.
- **`kserve.storage.*`**: **storage-initializer** image, **resource limits**, **securityContext**, **modelcar** settings, S3/GCS-style defaults.
- **`kserve.localmodel.enabled`**: Toggles **local model controller + node agent** subcomponents and related images.
- **`kserve.security.autoMountServiceAccountToken`**: Default automount policy for InferenceServices.
- **`kserve.inferenceservice.resources`**: Default CPU/memory for the predictor container when not overridden in the CR—set conservative prod defaults to avoid noisy neighbor.
- **Controller replica / HA flags** (as exposed in your chart version): align with leader election expectations below.

### Upgrade workflow: CRDs first, then resources

Helm 3 does not universally manage CRD upgrades on `helm upgrade` the way workloads upgrade; many operators treat CRDs as a **separate release** or **first-step job**.

Recommended order:

1. **Diff CRDs** against your cluster (`kubectl diff` or policy pipeline) to catch new fields or pruning defaults.
2. **Upgrade `*-crd` charts** (or `kubectl apply` CRD manifests) **before** controller upgrades so the apiserver accepts new spec shapes.
3. **Upgrade `*-resources` charts** (controller, webhooks, RBAC).
4. **Roll out optional** LLM / LocalModel charts if those API groups are in use.
5. **Verify webhooks** and run a **smoke InferenceService** in a canary namespace.

### Breaking changes across versions (v0.15 → v0.17 restructure)

Between mid-0.15.x and 0.17.x, operators typically hit:

- **Manifest/Helm split**: Movement from monolithic `kserve.yaml` bundles toward **modular charts** (`kserve-crd`, `kserve-resources`, optional LLM/LocalModel charts). Old “single release name” upgrades may **orphan** CRDs or duplicate cluster roles if chart IDs change.
- **ConfigMap shape** for inference defaults (`inferenceservice-config`): **JSON keys** and feature flags evolve (Ingress class, deployment mode, service annotation passthrough). Blind `helm upgrade` without porting `data.*` can flip **ingress modes** or queue proxy behavior.
- **API / maturity**: New **v1alpha2** surfaces (e.g. LLM-focused CRDs) land in **distinct charts**—CI must install matching CRD + controller pairs.
- **Knative / Gateway dependencies**: Minimum tested versions move; pinning only the KServe image without upgrading the mesh/gateway stack yields **RoutesReady/IngressReady** stalls.

Always read **release notes** and **version-skew** table for your exact jump; treat any two minor versions as requiring a **staging rehearsal**.

```mermaid
flowchart TD
  U0["Plan upgrade + read<br/>release notes"] --> U1["Upgrade CRD charts<br/>kserve-crd optional<br/>llmisvc-crd localmodel-crd"]
  U1 --> U2["Verify CRDs established"]
  U2 --> U3["Upgrade resource charts<br/>kserve-resources etc"]
  U3 --> U4["Webhook TLS +<br/>smoke InferenceService"]
  style U0 fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style U1 fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style U2 fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style U3 fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style U4 fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
```

---

## 11.3 Production Troubleshooting

Symptoms below map to **InferenceService** / Knative conditions (`IngressReady`, `PredictorReady`, `RoutesReady`, `LatestDeploymentReady`, etc.). Always collect: **`kubectl describe inferenceservice`**, **Revision / Pod events**, **storage-initializer logs**, **queue-proxy** logs (serverless), and **ingress controller** logs.

### IngressNotConfigured (messages) / `IngressReady` = False

Common causes:

- **No gateway** / no ingress controller handling your class (Istio ingressgateway not installed, Gateway API **Gateway** not programmed).
- **Wrong ingress class** or **`domainTemplate`** / ConfigMap mismatch—KServe cannot synthesize a route Host that your controller will honor.
- **`inferenceservice` ConfigMap** missing required JSON fragments (ingress placement, URL shape) after upgrade.
- **Raw deployment mode** expectations vs serverless: different reconcilers populate different network resources.

### RevisionMissing / revision never Ready

- **storage-initializer** exit non-zero: bad **`storageUri`**, missing bucket policy, wrong region/endpoint, wrong prefix, or model format mismatch.
- **Credentials**: annotated secret missing, wrong key names, expired STS, or IRSA trust policy gap.
- **Image pull**: private registry without `imagePullSecrets`, rate limits, or tag deleted.
- **Runtime mismatch**: selected **ServingRuntime** image does not support the declared **model format** or command args.

### Webhook rejections

- **Validation errors**: CRD schema rejects fields—compare applied YAML with the **stored version** the apiserver serves.
- **Certificate expiry** or CA bundle mismatch: apiserver logs show TLS handshake failures calling the webhook.
- **Timeout**: large CRs or slow cluster DNS; tune **timeoutSeconds** and webhook **failurePolicy** only with care (prefer fixing performance).

### Scale-to-zero stuck

- **Knative activator** cannot reach services: NetworkPolicy, misplaced `cluster-local` visibility, or broken mesh routes.
- **Probe failures**: readiness never passes so revisions never mark Ready; check **queue-proxy** and **user-container** ports.
- **Min-scale / HPA** interactions: verify **KPA / HPA** annotations and metric scrapes.

### OOM during scale-up

- **limits.memory** too low for framework overhead (CUDA context, tokenizer mmap, KV cache for LLMs).
- **`requests` = limits** overcommit missing: node pressure kills newest pods—watch **OOMKilled** in `kubectl describe pod`.
- **Model weights larger than expected** (extra adapters, embedding tables).

### GPU scheduling failures

- **Insufficient `nvidia.com/gpu`** or MIG capacity.
- **Node selectors / tolerations** on ServingRuntime not satisfied.
- **Topology** constraints: **NUMA**, **PCIe**, or **multi-instance GPU** labels prevent fitting the pod; **DDP**-style jobs need multiple GPUs on same node—check **`affinity`**.

### Troubleshooting decision tree

```mermaid
flowchart TD
  START["Symptom:<br/>Inference failing"] --> Q1{"Ingress / URL<br/>issue?"}
  Q1 -->|yes| A1["Check gateway<br/>ingress class<br/>ConfigMap"]
  Q1 -->|no| Q2{"Pod not<br/>scheduling?"}
  Q2 -->|yes| A2["GPU quota<br/>affinity taints<br/>topology"]
  Q2 -->|no| Q3{"Init / download<br/>failing?"}
  Q3 -->|yes| A3["storageUri<br/>IAM secrets<br/>pull secrets"]
  Q3 -->|no| Q4{"Webhook / API<br/>errors on apply?"}
  Q4 -->|yes| A4["certs schema<br/>timeouts"]
  Q4 -->|no| Q5{"Stuck scaled<br/>to zero?"}
  Q5 -->|yes| A5["activator<br/>probes NetPol"]
  Q5 -->|no| A6["OOM / crash<br/>raise mem limits<br/>right-size GPU"]
  style START fill:#64748b,color:#fff
  style Q1 fill:#fef3c7,color:#000
  style Q2 fill:#fef3c7,color:#000
  style Q3 fill:#fef3c7,color:#000
  style Q4 fill:#fef3c7,color:#000
  style Q5 fill:#fef3c7,color:#000
  style A1 fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style A2 fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style A3 fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style A4 fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style A5 fill:#fce4ec,stroke:#c2185b,color:#880e4f
  style A6 fill:#ffcdd2,stroke:#c62828,color:#b71c1c
```

---

## 11.4 Capacity Planning

### Controller manager (CPU / memory)

Sizing depends on **cluster cardinality**: count of InferenceServices, revisions, ConfigMaps, and watch fan-out.

- **Small** (low hundreds of ISVCs): start around **500m–1 CPU**, **512Mi–1Gi** memory; watch **watch connection** restarts and **client-go** reflector latency.
- **Large** (thousands+ ISVCs or high churn): **2+ CPU**, **2–4Gi** memory, dedicated **priority class**, and **Pod anti-affinity** across nodes.
- Enable **profiling** / **metrics** (`controller_runtime_*`) and alert on **reconcile latency** and **workqueue depth**.

### Model server estimation by framework

| Framework | Dominant footprint | Planning notes |
|-----------|-------------------|----------------|
| **Python sklearn / xgb** | Model size + single-threaded inference | CPU-bound; scale **horizontal** replicas |
| **Triton** | Concurrent models + dynamic batching | Account for **shared memory** / CUDA graph memory |
| **TorchServe** | JVM + per-worker Python | Heap + **python workers × model copy** |
| **vLLM / HF TGI** | **Weights + KV cache** | VRAM grows with **context length**, **batch**, **tensor parallelism** |

Always benchmark with **production tokenizer**, **max sequence**, and **expected RPS**.

### GPU memory planning (FP16-ish baseline — validate per checkpoint)

| Model class | Approx parameter count | **Order-of-magnitude VRAM** (weights alone) | Production note |
|-------------|------------------------|-----------------------------------------------|----------------|
| Small LLM | **7B** | **~14–16 GB** | Fits single **L4/A10** with modest overhead |
| Medium | **13B** | **~26–30 GB** | Often **A100 40GB** class |
| Large | **70B** | **~140+ GB** | Needs **80GB devices** or **tensor parallel ≥2** |
| Very large | **405B** | **~800+ GB** | **Multi-node / multi-GPU** sharding mandatory |

**Quantization** (INT4/AWQ/GPTQ) can cut weight footprint **~2–4×** but changes accuracy/latency—size **KV cache** separately for long contexts.

### Network bandwidth for model downloads

- Size **init container / modelcar pull** for **peak burst**: a **70B FP16** checkpoint can be **~140GB** on the wire; parallel ISVC rollouts on the same node contend for NIC throughput.
- Use **regional buckets**, **image layers cached on node**, or **LocalModelCache** to avoid repeat full downloads.
- For **private registries**, ensure **egress/NAT** caps won’t throttle cold start.

### LocalModelCache storage

- Plan **`hostPath` or dedicated disk** per node (`kserve.localmodel.agent.hostPath` in values) with **RAID/local SSD**; models are large sequential files.
- Account for **N × hottest models** × **replicas across nodes**; include **GC** / retention for obsolete revisions.
- Monitor **disk pressure**—node eviction can delete cached artifacts depending on setup.

```mermaid
flowchart LR
  subgraph CAP["Capacity inputs"]
    C1["# ISVCs + churn"]
    C2["Framework + batch"]
    C3["GPU tier + TP"]
    C4["Download NIC + cache"]
  end
  C1 --> CTRL["Controller CPU RAM"]
  C2 --> VRAM["GPU VRAM model"]
  C3 --> VRAM
  C4 --> DISK["Local cache disk"]
  style CAP fill:#eceff1,stroke:#455a64,color:#263238
  style C1 fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style C2 fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style C3 fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style C4 fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style CTRL fill:#b3e5fc,stroke:#0277bd,color:#01579b
  style VRAM fill:#ffe0b2,stroke:#ef6c00,color:#e65100
  style DISK fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
```

---

## 11.5 Upgrade Strategies

### Blue-green for KServe controller

- Run **two releases** in parallel only if API groups and webhooks do not conflict—usually you **pause** one controller’s reconciliation via scaledown or **leader election** migration, not literal dual-write.
- Practical pattern: **second cluster / second control plane** (management cluster style) with traffic cut at **ingress**, or **namespace-level** blue-green for workloads while keeping a **single** KServe install.
- Automate **Helm diff**, **CRD schema check**, and **smoke tests** per environment.

### CRD versioning and migration

- Watch **storage version** bumps; kubectl may default to a new **served** version while etcd still stores older—run **`kubectl get crd -o yaml`** and official migration jobs if the project ships conversion webhooks.
- For breaking field renames, use **server-side apply** with caution; prefer **GitOps** with reviewed transforms.

### Canary model server versions

- Introduce a **new ServingRuntime** image tag under a **new logical runtime name**; route a **canary InferenceService** or **traffic split** (Knative) to validate latency and errors.
- Combine with **metric gates** (error rate, saturation) before promoting tag to production runtime.

### Rollback procedures

- **Helm rollback** resource chart to prior revision **after** confirming CRDs remain compatible (forward-only CRD fields can block old controllers—keep CRD backup).
- If webhook certs were regenerated, snapshot **`Certificate` / Secrets** used by Helm.
- For workload-only failure, **rollback InferenceService** revision or **rollback Knative traffic** to previous revision.

```mermaid
flowchart TD
  BG["Upgrade rehearsal<br/>staging cluster"] --> CRD["CRD chart upgrade"]
  CRD --> CTL["Controller chart upgrade"]
  CTL --> CAN["Canary runtime<br/>smoke traffic"]
  CAN --> OK{"SLO OK?"}
  OK -->|yes| PROM["Promote wide"]
  OK -->|no| ROLL["Helm rollback +<br/>traffic revert"]
  style BG fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style CRD fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style CTL fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style CAN fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style OK fill:#fef3c7,color:#000
  style PROM fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style ROLL fill:#ffcdd2,stroke:#c62828,color:#b71c1c
```

---

## 11.6 High Availability

### Controller leader election

- Run **2+ controller replicas** with **leader election** enabled so only the leader reconciles; followers stand by for fast failover.
- Ensure **RBAC allows leases** coordination.k8s.io **leases** resource in the controller namespace.

### Multi-replica webhook serving

- Webhook **Service** should target **multiple backend pods**; use **PodDisruptionBudgets** and anti-affinity.
- Keep **TLS** stable across pod restarts (cert-manager rotation with overlapping validity).

### PodDisruptionBudgets for model servers

- Define **minAvailable** or **maxUnavailable** on predictor Deployments so voluntary drains do not take all replicas (critical during node upgrades).
- Align with **HP** autoscaling min replicas—PDB **cannot** violate feasible availability.

### Cross-zone / region

- **Zonal GPUs** are common—spread **Pod anti-affinity** carefully: too aggressive breaks latency-sensitive **tensor-parallel** placement.
- **Regional clusters**: expect **cross-AZ data transfer** costs for large model downloads; prefer **zonal buckets** or **LocalModel** warmth per zone.
- **RTO/RPO** for control plane: backup **GitOps** state and **CRD manifests**, not only etcd (multi-master is Kubernetes’ concern).

```mermaid
flowchart LR
  subgraph HA["HA building blocks"]
    L["Leader election"]
    W["Webhook replicas"]
    P["PDB on predictors"]
    Z["Zonal GPU aware<br/>affinity"]
  end
  L --> W --> P --> Z
  style HA fill:#eceff1,stroke:#455a64,color:#263238
  style L fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style W fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style P fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style Z fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
```

---

## 11.7 Key Files Reference

| Area | Path under `model-serving/kserve/` |
|------|-----------------------------------|
| Helm charts root | `charts/` |
| Shared templates | `charts/_common/` |
| Core resource values | `charts/kserve-resources/values.yaml` |
| Ingress / routing reconciler | `pkg/controller/v1beta1/inferenceservice/reconcilers/ingress/` |
| InferenceService conditions | `pkg/apis/serving/v1beta1/inference_service_status.go` |
| Domain / ingress config helpers | `pkg/controller/v1beta1/inferenceservice/reconcilers/ingress/domain.go` |
| Credentials injection | `pkg/credentials/` |
| LLM controllers | `pkg/controller/v1alpha2/llmisvc/` |

---

## 11.8 Self-Check

- [ ] Which pod security fields reduce container escape impact, and how does `readOnlyRootFilesystem` interact with model download paths?
- [ ] Why disable ServiceAccount token automount on inference pods, and when must it stay enabled?
- [ ] What are the main `charts/*` packages for CRDs vs controllers, and what lives under `charts/_common/`?
- [ ] What is the safe order for Helm upgrades involving CRDs?
- [ ] List five root causes for `IngressReady=False` or equivalent ingress symptoms.
- [ ] How do storage-initializer failures surface in revision readiness, and which logs confirm it?
- [ ] What differentiates webhook TLS expiry from validation errors?
- [ ] Why can scale-to-zero break under restrictive NetworkPolicy?
- [ ] How do GPU topology constraints differ from simple `nvidia.com/gpu` quotas?
- [ ] Build a rough GPU memory estimate for 7B vs 70B vs 405B at FP16; where does quantization change the plan?
- [ ] What steps constitute a conservative KServe controller upgrade and rollback?

---

**Previous**: [← Session 10](../10/README.md)  
**Next**: [Session 12 →](../12/README.md)
