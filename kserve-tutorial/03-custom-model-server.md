# Tutorial 3: Write a Custom Python Model Server

| | |
|---|---|
| **Time** | ~1 hour |
| **Goal** | Build a small **sentiment** model server using the KServe Python SDK, containerize it, deploy it as an `InferenceService`, and relate it to first-party servers like `sklearnserver` |

**Workspace reference checkout:** `model-serving/kserve/python/` contains `kserve` and built-in servers (e.g. `sklearnserver`).

**Previous:** [Tutorial 2](02-add-crd-field.md) · **Next:** [Tutorial 4](04-add-reconciler.md)

---

## 1. Understand `kserve.Model`

The public class lives in `model-serving/kserve/python/kserve/kserve/model.py`. Subclass **`Model`** and override:

| Method | Purpose |
|--------|---------|
| `load()` | Pull weights / lexicons from disk or `Storage.download`; set `self.ready = True` when healthy. |
| `predict(payload, headers=None)` | Run inference; return dict (V1) or `InferResponse` (V2). |
| `explain(...)` | Optional; SHAP / Alibi, etc. |
| `preprocess` / `postprocess` | Optional hooks; default implementations pass data through. |

The `Model.__call__` pipeline is **preprocess → validate → predict (or explain) → postprocess** with metrics hooks—see the same file for the full flow.

**Reference implementation:** `model-serving/kserve/python/sklearnserver/sklearnserver/model.py` shows `load()`, `predict()`, and error translation to `InferenceError`.

---

## 2. Project layout

Create a sibling directory **outside** the KServe tree (or under your own repo), e.g. `sentiment-server/`:

```text
sentiment-server/
  sentiment_server/
    __init__.py
    model.py          # SentimentModel
    __main__.py       # kserve.ModelServer entrypoint
  tests/
    test_model.py
  pyproject.toml
  Dockerfile
  README.md
```

---

## 3. Implement `SentimentModel`

**`sentiment_server/model.py`** — deterministic “toy” model (no ML training required for the exercise):

```python
from typing import Dict, Union

from kserve import Model
from kserve.errors import InferenceError
from kserve.protocol.infer_type import InferRequest, InferResponse
from kserve.utils.utils import get_predict_input, get_predict_response


class SentimentModel(Model):
    """Tiny lexicon-based sentiment demo; replace with transformers/sklearn in production."""

    POS = {"good", "great", "excellent", "happy", "love"}
    NEG = {"bad", "poor", "terrible", "sad", "hate"}

    def __init__(self, name: str):
        super().__init__(name)
        self.ready = False

    def load(self) -> bool:
        # Load real artifacts here, e.g. joblib or HF pipeline.
        self.ready = True
        return self.ready

    def _score_text(self, text: str) -> float:
        words = "".join(ch.lower() if ch.isalnum() or ch.isspace() else " " for ch in text).split()
        score = 0.0
        for w in words:
            if w in self.POS:
                score += 1.0
            elif w in self.NEG:
                score -= 1.0
        return score

    def predict(
        self, payload: Union[Dict, InferRequest], headers: Dict[str, str] = None
    ) -> Union[Dict, InferResponse]:
        try:
            texts = get_predict_input(payload)
            if isinstance(texts, list) and texts and isinstance(texts[0], str):
                scores = [[self._score_text(t)] for t in texts]
            else:
                scores = [[self._score_text(str(t))] for t in texts]
            return get_predict_response(payload, scores, self.name)
        except Exception as exc:
            raise InferenceError(str(exc)) from exc
```

---

## 4. Entrypoint: `__main__.py`

**`sentiment_server/__main__.py`:**

```python
import kserve
from sentiment_server.model import SentimentModel

if __name__ == "__main__":
    model = SentimentModel("sentiment")
    model.load()
    kserve.ModelServer().start([model])
```

`ModelServer` wires FastAPI/uvicorn, health endpoints, and V1/V2 routing—same class used by first-party servers.

---

## 5. `pyproject.toml`

Minimal modern packaging:

```toml
[build-system]
requires = ["setuptools>=61", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "sentiment-server"
version = "0.1.0"
requires-python = ">=3.9"
dependencies = [
  "kserve>=0.14.0",  # pin to your cluster's KServe version
]

[tool.setuptools.packages.find]
where = ["."]
include = ["sentiment_server*"]

[project.optional-dependencies]
dev = ["pytest"]
```

Install editable locally:

```bash
pip install -e ".[dev]"
```

---

## 6. Tests

**`tests/test_model.py`** — keep tests offline-friendly:

```python
from sentiment_server.model import SentimentModel


def test_score_and_v1_predict():
    m = SentimentModel("sentiment")
    assert m.load() is True
    body = {"instances": ["I love this", "Terrible day"]}
    out = m.predict(body, {})
    preds = out["predictions"]
    assert preds[0][0] > 0
    assert preds[1][0] < 0
```

Run:

```bash
pytest -q
```

---

## 7. Dockerfile

Multi-stage pattern (adjust base images to your registry policies):

```dockerfile
FROM python:3.11-slim AS builder
WORKDIR /work
COPY pyproject.toml README.md ./
COPY sentiment_server ./sentiment_server
RUN pip install --no-cache-dir build && pip wheel --no-cache-dir -w /dist .

FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /dist /dist
RUN pip install --no-cache-dir /dist/sentiment_server*.whl && rm -rf /dist
ENV MODEL_NAME=sentiment
USER 1000
CMD ["python", "-m", "sentiment_server"]
```

Build:

```bash
docker build -t ${REGISTRY}/sentiment-server:0.1.0 .
```

---

## 8. Local smoke test (without Kubernetes)

Run the module and `curl` localhost (default KServe HTTP port is often `8080`; confirm with server logs):

```bash
python -m sentiment_server &
curl -s localhost:8080/v1/models/sentiment:predict \
  -H "Content-Type: application/json" \
  -d '{"instances": ["good vibe", "bad vibe"]}'
```

---

## 9. Push and deploy

```bash
docker push ${REGISTRY}/sentiment-server:0.1.0
```

**InferenceService** with a **custom container** (exact fields depend on your KServe minor version—align `apiVersion` with the CRD):

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sentiment
  namespace: kserve-demo
spec:
  predictor:
    containers:
      - name: kserve-container
        image: ${REGISTRY}/sentiment-server:0.1.0
        args:
          - python
          - -m
          - sentiment_server
```

Apply and wait for **Ready**, then call the same V1/V2 paths as Tutorial 1 with host `sentiment-kserve-demo...`.

---

## 10. Map to built-in servers

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#06D6A0', 'primaryTextColor': '#073B4C', 'primaryBorderColor': '#118AB2', 'lineColor': '#FFD166', 'secondaryColor': '#EF476F', 'tertiaryColor': '#F8F9FA'}}}%%
flowchart TB
  subgraph yours["Your image"]
    A[SentimentModel subclass]
    B[python -m sentiment_server]
  end
  subgraph upstream["KServe sklearnserver"]
    C[SKLearnModel subclass]
    D[prebuilt CMD in ServingRuntime]
  end
  subgraph isvc["InferenceService"]
    E[custom containers OR model.runtime + storageUri]
  end

  A --> B --> E
  C --> D --> E
```

| Approach | When to use |
|----------|-------------|
| **ServingRuntime + `model` stanza** | Standard frameworks with maintained images (sklearn, xgboost, torch, etc.). |
| **Custom `containers`** | Private code, unusual deps, nonstandard entrypoints, sidecars you control directly. |

---

## 11. Hardening checklist (production)

- Pin **`kserve` Python** version to the **server version** bundled in your cluster.
- Add **readiness**/`load()` failure paths and structured logging.
- Add **request size limits** and auth at ingress.
- Replace toy lexicon with a real model; use **`Storage.download`** if loading from `pvc://` or object storage.

Proceed to **[Tutorial 4: Add a sub-reconciler](04-add-reconciler.md)**.
