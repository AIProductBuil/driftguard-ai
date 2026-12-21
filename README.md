# DriftGuard AI

**An explainable ML reliability platform for detecting data drift and model degradation.**

DriftGuard demonstrates how to monitor a tabular ML system after deployment: generate a controlled production scenario, train a baseline model, measure feature-level drift, evaluate performance when labels are available, and inspect results through a CLI, REST API, or Streamlit dashboard.

## Why it stands out
- Reproducible reference/current data simulation with configurable drift.
- Numerical drift: Kolmogorov–Smirnov test and Population Stability Index (PSI).
- Categorical drift: total-variation distance, including unseen categories.
- Model evaluation: accuracy, precision, recall, F1, and ROC-AUC when labels exist.
- Feature-level findings, investigation recommendations, JSON reporting.
- CLI, FastAPI, Streamlit, Docker, tests, and GitHub Actions CI.

## Architecture

```mermaid
flowchart LR
 A[Reference data] --> B[Train baseline model]
 C[Production batch] --> D[Schema validation]
 B --> E[Persisted model]
 D --> F[Drift analysis]
 E --> G[Performance evaluation]
 D --> G
 F --> H[Monitoring report]
 G --> H
 H --> I[CLI / API / Dashboard]
```

## Quickstart

Python 3.10–3.12:

```bash
git clone https://github.com/YOUR_USERNAME/driftguard-ai.git
cd driftguard-ai
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\Activate.ps1
pip install -e ".[dev]"
driftguard demo --output-dir artifacts
```

Run the API and dashboard:

```bash
uvicorn driftguard.api:app --reload
streamlit run dashboard/app.py
```

API docs: http://127.0.0.1:8000/docs

## CLI workflow

```bash
driftguard generate --output-dir data
driftguard train --reference data/reference.csv --model-path artifacts/model.joblib
driftguard monitor --reference data/reference.csv --current data/current.csv \
  --model-path artifacts/model.joblib --output artifacts/report.json
```

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Service health |
| POST | `/monitor` | Upload reference and current CSVs |

```bash
curl -X POST http://127.0.0.1:8000/monitor \
  -F "reference=@data/reference.csv" -F "current=@data/current.csv"
```

## How to interpret results
- PSI measures distribution movement using bins derived from reference data.
- KS tests whether numerical samples plausibly share a distribution.
- Total-variation distance measures categorical frequency movement.
- Labels in the current batch enable retrospective model evaluation.

Drift is a warning signal, **not proof** of model failure. Statistical tests are sample-size sensitive; interpret p-values alongside effect sizes. Stable feature distributions do not guarantee stable input/target relationships.

## Repository layout

```text
src/driftguard/   # data generation, model, drift metrics, monitoring, CLI, API
dashboard/        # Streamlit dashboard
tests/            # unit and pipeline tests
.github/workflows # CI
```

## Tests

```bash
pytest
ruff check src tests dashboard
```

## Production hardening roadmap
- Delayed-label tracking and prediction logging
- SHAP explanations for flagged records
- Scheduled monitoring and alert routing
- Historical reports, model registry, and multi-model tenancy
- Schema contracts, authentication, access control, and privacy review

The included data is synthetic. Add the above controls before production deployment.

## License
MIT.
