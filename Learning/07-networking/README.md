# Session 7: Networking & Ingress Modes

> **Duration**: 1.5 hours  
> **Goal**: Understand how requests reach model servers through different networking stacks.  
> **Diagram**: Open [diagrams/networking-modes.html](../diagrams/networking-modes.html) in your browser.

---

## 7.1 The Networking Problem

When you deploy an InferenceService, clients need a URL to send predictions. KServe must:

1. Create an internal Kubernetes Service for each component
2. Create external routing (Ingress) so clients outside the cluster can reach it
3. Route requests to the correct component (predictor/transformer/explainer)
4. Handle TLS termination
5. Support canary traffic splitting

---

## 7.2 Networking Modes Overview

```mermaid
flowchart TD
  subgraph TOP["KServe networking modes"]
    subgraph M1["Mode 1: Istio VirtualService"]
      M1c["Client"]
      M1ig["Istio IngressGateway"]
      M1vs["VirtualService"]
      M1p["predictor"]
      M1x["transformer"]
      M1c --> M1ig --> M1vs
      M1vs --> M1p
      M1vs --> M1x
      M1pro["PROS: Full service mesh, mTLS, traffic policies"]
      M1con["CONS: Heavy dependency (Istio control plane)"]
    end
    subgraph M2["Mode 2: Gateway API HTTPRoute"]
      M2c["Client"]
      M2g["Gateway"]
      M2h["HTTPRoute"]
      M2p["predictor"]
      M2x["transformer"]
      M2c --> M2g --> M2h
      M2h --> M2p
      M2h --> M2x
      M2pro["PROS: Standard K8s API, vendor-neutral"]
      M2con["CONS: Needs Gateway API compatible controller"]
    end
    subgraph M3["Mode 3: Kubernetes Ingress"]
      M3c["Client"]
      M3ic["Ingress Controller (nginx/traefik)"]
      M3in["Ingress"]
      M3p["predictor"]
      M3x["transformer"]
      M3c --> M3ic --> M3in
      M3in --> M3p
      M3in --> M3x
      M3pro["PROS: Simplest, widely available"]
      M3con["CONS: Limited features (no traffic splitting)"]
    end
    subgraph M4["Mode 4: Knative built-in networking"]
      M4c["Client"]
      M4ki["Knative Ingress (Istio/Kourier/Contour)"]
      M4kr["Knative Route"]
      M4r1["Revision v1 (80%)"]
      M4r2["Revision v2 (20%)"]
      M4c --> M4ki --> M4kr
      M4kr --> M4r1
      M4kr --> M4r2
      M4pro["PROS: Scale-to-zero, canary, built-in traffic splitting"]
      M4con["CONS: Requires Knative Serving"]
    end
  end

  style TOP fill:#eceff1,stroke:#455a64,color:#263238
  style M1 fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style M2 fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style M3 fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style M4 fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style M1pro fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style M2pro fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style M3pro fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style M4pro fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style M1con fill:#ffcdd2,stroke:#c62828,color:#b71c1c
  style M2con fill:#ffcdd2,stroke:#c62828,color:#b71c1c
  style M3con fill:#ffcdd2,stroke:#c62828,color:#b71c1c
  style M4con fill:#ffcdd2,stroke:#c62828,color:#b71c1c
```

---

## 7.3 URL Structure

```mermaid
flowchart TD
  subgraph URL["URL patterns"]
    subgraph EXT["External URL — clients outside cluster"]
      E1["http://{isvc-name}.{namespace}.{domain}"]
      E2["Example: http://sklearn-iris.default.example.com"]
    end
    subgraph INT["Internal URL — services inside cluster"]
      I1["http://{isvc-name}.{namespace}.svc.cluster.local"]
      I2["Example: http://sklearn-iris.default.svc.cluster.local"]
    end
    subgraph PEP["Predict endpoints"]
      PE1["V1: POST {url}/v1/models/{model_name}:predict"]
      PE2["V2: POST {url}/v2/models/{model_name}/infer"]
      PE3["OpenAI: POST {url}/openai/v1/chat/completions"]
    end
    subgraph PATH["Path-based routing — path-based ingress"]
      PTH["http://{domain}/{namespace}/{isvc-name}/v1/models/..."]
    end
  end

  style URL fill:#eceff1,stroke:#455a64,color:#263238
  style EXT fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style INT fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style PEP fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style PATH fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style E1 fill:#90caf9,stroke:#1976d2,color:#0d47a1
  style E2 fill:#90caf9,stroke:#1976d2,color:#0d47a1
  style I1 fill:#a5d6a7,stroke:#388e3c,color:#1b5e20
  style I2 fill:#a5d6a7,stroke:#388e3c,color:#1b5e20
  style PE1 fill:#ffe0b2,stroke:#f57c00,color:#e65100
  style PE2 fill:#ffe0b2,stroke:#f57c00,color:#e65100
  style PE3 fill:#ffe0b2,stroke:#f57c00,color:#e65100
  style PTH fill:#e1bee7,stroke:#8e24aa,color:#4a148c
```

---

## 7.4 Ingress Configuration

Set via `inferenceservice-config` ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: inferenceservice-config
  namespace: kserve-system
data:
  ingress: |
    {
      "ingressGateway": "knative-serving/knative-ingress-gateway",
      "ingressService": "istio-ingressgateway.istio-system.svc.cluster.local",
      "localGateway": "knative-serving/knative-local-gateway",
      "localGatewayService": "knative-local-gateway.istio-system.svc.cluster.local",
      "ingressDomain": "example.com",
      "ingressClassName": "istio",
      "domainTemplate": "{{.Name}}-{{.Namespace}}.{{.IngressDomain}}",
      "urlScheme": "http",
      "disableIstioVirtualHost": false,
      "pathTemplate": "/serving/{{.Namespace}}/{{.Name}}"
    }
```

---

## 7.5 Istio Mode (Deep Dive)

```mermaid
flowchart TD
  subgraph ISTIO["Istio networking — EXTERNAL REQUEST"]
    CL["Client<br/>Host: sklearn-iris.default.example.com<br/>POST /v1/models/sklearn-iris:predict"]
    IG["Istio IngressGateway<br/>Envoy at edge<br/>LoadBalancer Service"]
    VS["VirtualService — created by KServe<br/>Match: host == sklearn-iris...<br/>Route: /v1/models/* to predictor svc<br/>Route: /v1/models/*:explain to explainer svc<br/>Traffic split: 80% stable revision, 20% canary revision"]
    KS["Kubernetes Service sklearn-iris-predictor"]
    ES["Envoy Sidecar in model server pod — injected by Istio"]
    MS["Model Server Container port 8080"]
    CL --> IG --> VS --> KS --> ES --> MS
  end

  style ISTIO fill:#eceff1,stroke:#455a64,color:#263238
  style CL fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style IG fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style VS fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style KS fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style ES fill:#ffccbc,stroke:#e64a19,color:#bf360c
  style MS fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
```

---

## 7.6 Gateway API Mode

```mermaid
flowchart TD
  subgraph GAPI["Gateway API networking"]
    GC["Client"]
    GW["Gateway — cluster-level, managed by admin, pre-existing"]
    HR["HTTPRoute — created by KServe<br/>parentRefs: name kserve-gateway<br/> hostnames: sklearn-iris.default...<br/> rules: matches path /v1/models/*<br/> backendRefs: name sklearn-predictor weight 100"]
    GF["File: reconcilers/ingress/httproute_reconciler.go"]
    GC --> GW --> HR
    HR -.-> GF
  end

  style GAPI fill:#eceff1,stroke:#455a64,color:#263238
  style GC fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style GW fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style HR fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style GF fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
```

---

## 7.7 Knative Serverless Mode

```mermaid
flowchart TD
  subgraph KN["Knative serverless networking"]
    KC["Client"]
    KI["Knative Ingress — net-istio / net-kourier<br/>Istio Kourier Contour adapter"]
    KR["Knative Route<br/>Traffic: revisionName rev-v1 percent 80<br/> revisionName rev-v2 percent 20"]
    QP["Queue Proxy — Knative sidecar<br/>Request queuing<br/>Concurrency enforcement<br/>Metrics collection<br/>Health checking"]
    MC["Model Server Container"]
    STZ["Scale-to-zero<br/>When no requests for ~60s (configurable)<br/>Pods go to 0 replicas<br/>Knative Activator catches next request<br/>Scales up to 1, buffers request, forwards when ready"]
    QPX["Queue Proxy Extension qpext/<br/>Custom KServe extension to Knative queue-proxy<br/>Exposes model-specific metrics for autoscaling"]
    KC --> KI --> KR --> QP --> MC
    MC -.-> STZ
    MC -.-> QPX
  end

  style KN fill:#eceff1,stroke:#455a64,color:#263238
  style KC fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style KI fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style KR fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style QP fill:#ffccbc,stroke:#e64a19,color:#bf360c
  style MC fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style STZ fill:#e0f7fa,stroke:#00838f,color:#006064
  style QPX fill:#ffe0b2,stroke:#f57c00,color:#e65100
```

---

## 7.8 Credential Injection for Storage

```mermaid
flowchart TD
  subgraph CRED["Credential injection — pkg/credentials/"]
    INTRO["ServiceAccount annotations tell KServe which creds to inject"]
    subgraph AWS["AWS S3"]
      A1["ServiceAccount annotations:<br/>serving.kserve.io/s3-endpoint: s3.amazonaws.com<br/>serving.kserve.io/s3-region: us-east-1<br/>serving.kserve.io/s3-useanoncredential: \"false\""]
      A2["Injects: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY env<br/>Or: IRSA (IAM Roles for Service Accounts) annotation"]
    end
    subgraph GCS["GCS"]
      G1["Secret with key: GOOGLE_APPLICATION_CREDENTIALS"]
      G2["Injects: Mounted as file + env var"]
    end
    subgraph AZ["Azure"]
      Z1["ServiceAccount annotations:<br/>serving.kserve.io/azure-secret: my-azure-secret"]
      Z2["Injects: AZURE_STORAGE_ACCESS_KEY env var"]
    end
    INTRO --> AWS
    INTRO --> GCS
    INTRO --> AZ
    A1 --> A2
    G1 --> G2
    Z1 --> Z2
  end

  style CRED fill:#eceff1,stroke:#455a64,color:#263238
  style INTRO fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
  style AWS fill:#fff8e1,stroke:#ff8f00,color:#5d4037
  style GCS fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  style AZ fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
  style A1 fill:#ffe0b2,stroke:#f57c00,color:#e65100
  style A2 fill:#ffe0b2,stroke:#f57c00,color:#e65100
  style G1 fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style G2 fill:#c8e6c9,stroke:#388e3c,color:#1b5e20
  style Z1 fill:#e1bee7,stroke:#8e24aa,color:#4a148c
  style Z2 fill:#e1bee7,stroke:#8e24aa,color:#4a148c
```

---

## 7.9 Key Files Reference

| Component | File |
|-----------|------|
| Ingress reconciler (main) | `pkg/controller/v1beta1/inferenceservice/reconcilers/ingress/ingress_reconciler.go` |
| HTTPRoute reconciler | `reconcilers/ingress/httproute_reconciler.go` |
| K8s Ingress reconciler | `reconcilers/ingress/kube_ingress_reconciler.go` |
| Knative reconciler | `reconcilers/knative/ksvc_reconciler.go` |
| Credentials | `pkg/credentials/` |
| Queue proxy extension | `qpext/` |
| Ingress config | `config/default/` (ConfigMap) |

---

## 7.10 Self-Check

- [ ] What are the four networking modes KServe supports?
- [ ] How does the URL pattern work for InferenceServices?
- [ ] What does a VirtualService do in Istio mode?
- [ ] What is an HTTPRoute in Gateway API mode?
- [ ] How does Knative achieve scale-to-zero?
- [ ] What is the Queue Proxy and what does it do?
- [ ] How are cloud storage credentials injected into pods?

---

**Previous**: [← Session 6 — Data Plane](../06-data-plane/README.md)  
**Next**: [Session 8 — GenAI & LLM Features →](../08-genai-features/README.md)
