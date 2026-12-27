# DataVerse AI

> Upload a spreadsheet and get it cleaned, a dashboard, written insights, forecasts, natural-language answers, and a PDF report. No SQL or Python required.

**Version:** v1.0.6 · **Stack:** Python 3.12, Streamlit, pandas, statsmodels, scikit-learn, SQLAlchemy, OpenAI-compatible LLMs · **Tests:** 188 tests, 92% coverage

---

## The problem

Most people with business data in a spreadsheet can't write a `GROUP BY`, fit a forecasting model, or spot that a "revenue" column is full of text-formatted currency strings. DataVerse AI handles that analyst work from start to finish.

## The core rule: the AI never computes a number

Every number a user sees comes from deterministic pandas, statsmodels or scikit-learn code. The LLM is used for only two things:

1. **Writing prose** around facts it was handed (insights, forecast narratives).
2. **Translating a question** into a constrained JSON query plan. The plan is validated with Pydantic and run by a hand-written pandas interpreter, with no `eval` and no generated code.

As a result, the LLM can't make up figures, and its output can't run as code, which removes most prompt-injection risk.

---

## Features

| Area | What it does |
|---|---|
| **Ingestion** | CSV / XLSX / XLS, encoding detection, delimiter sniffing, multi-sheet picker, duplicate/blank column repair |
| **Profiling** | Semantic type inference (currency-as-text, dates-as-text, booleans, ID columns), missing values, duplicates, outliers (IQR, z-score, IsolationForest), Pearson/Spearman correlations, a 0–100 **Data Health Score** |
| **Cleaning** | User-reviewed fixes: dedupe, type coercion, per-column imputation, outlier keep/cap/remove (default **keep**), constant-column drop. Before/after view and an immutable audit log. The raw file is never changed. |
| **Dashboard** | Auto-generated KPI cards with period-over-period deltas, time series, top-N bars, donuts, histograms, box plots, correlation heatmap, date and category filters |
| **AI Insights** | Executive summary plus trend, segment, anomaly and recommendation cards, written from a precomputed `FactPack`. Falls back to templates when no LLM is configured. |
| **Chat with Data** | Question → `QueryPlan` (7 whitelisted operations) → validated → executed in pandas → answer sentence. The executed plan is shown for audit. |
| **Forecasting** | Seasonal-naive vs. damped Holt-Winters, chosen by holdout MAPE, with 80%/95% confidence bands and an AI narrative |
| **Reports** | PDF (ReportLab) with cover, summary, KPIs, charts (matplotlib), insights, and a cleaning-audit appendix; report history |
| **Platform** | bcrypt auth, signed server-side sessions, lockout after 5 failed logins, ownership-scoped queries, per-user storage quota, per-project LLM spend cap ($0.25 default) |

---

## How it works

```
Upload → Validate → Parse → Raw Parquet (immutable) → Profile
      → (optional) Clean → Cleaned Parquet
      → Dashboard · Insights · Chat · Forecast → PDF Report
```

Every later stage reads the cleaned dataset if it exists and the raw one otherwise. Nothing overwrites the raw upload.

## Architecture

DataVerse AI is a single Streamlit process split into layers. The layering is enforced in CI by `import-linter`:

```
ui → services → (core | repositories | storage | llm) → schemas / models → utils → config
```

| Layer | Responsibility |
|---|---|
| `ui/` | Streamlit pages and components. The only layer that imports `streamlit`. |
| `services/` | One module per user workflow. The only layer that opens a DB session. |
| `core/` | Business logic (profiling, cleaning, dashboard, forecasting, insights, chat). No Streamlit, SQLAlchemy or OpenAI SDK imports. |
| `repositories/` | SQLAlchemy queries, scoped to the owning user |
| `storage/` | `StorageBackend` protocol; local filesystem implementation |
| `llm/` | `LLMProvider` protocol: `OpenAIProvider` (any OpenAI-compatible API) and `NullProvider` (degraded mode) |

```mermaid
flowchart TD
    User[Browser] --> UI[ui/]
    UI --> Services[services/]
    Services --> Core[core/]
    Services --> Repos[repositories/]
    Services --> Storage[storage/]
    Services --> LLM[llm/]
    Core -.protocol via DI.-> LLM
    Repos --> DB[(SQLite / PostgreSQL)]
    Storage --> Files[(Parquet + PDF)]
    LLM --> API[OpenAI or Groq]
```

**Data storage:** datasets are stored as Parquet files. The database (10 tables, UUID keys) holds only metadata, profiles, logs, chat history, forecasts, and LLM usage.

---

## Key design decisions

| Decision | Reason |
|---|---|
| Streamlit monolith, not React + API | Fastest route for a solo build. Service functions have typed signatures shaped like REST routes, so a FastAPI layer could be added later. |
| Parquet for data, DB for metadata | Storing millions of spreadsheet rows in a relational database is slow and bloats it |
| LLM never computes | Removes made-up numbers and contains prompt injection |
| matplotlib for PDF charts | Kaleido (Plotly's static export) hung reproducibly during development |
| `LLM_BASE_URL` override | Supports Groq or any OpenAI-compatible provider with one config value and no new adapter |
| ReportLab over WeasyPrint | Pure Python, with no GTK dependency chain |

---

## Quick start

```bash
python -m venv .venv && .venv\Scripts\activate     # macOS/Linux: . .venv/bin/activate
pip install -e ".[dev]"
alembic upgrade head
python scripts/seed.py          # optional demo user + sample project
streamlit run app.py            # http://localhost:8501
```

With Docker (app + Postgres 16):

```bash
docker compose up --build
```

To turn on AI features, set `OPENAI_API_KEY` (and optionally `LLM_BASE_URL` / `LLM_MODEL`) in `.env`. Without a key, everything except chat still works, using template-based insights.

## Quality gates (CI)

```bash
ruff check src tests && ruff format --check src tests
mypy
lint-imports
pytest -m "not slow"
```

GitHub Actions runs lint → type-check → layer contracts → tests (≥80% coverage gate) → Docker build → gitleaks secret scan.

---

## Deployment

Hosted on **Render** through `render.yaml`. The live demo runs on SQLite (free-tier limit on Postgres databases) and uses Groq's `llama-3.3-70b-versatile`. There is no persistent disk on the free tier, so **demo data is reset on every redeploy**.

## Known limitations

- Only local storage exists; the S3 backend is a stub
- No HTTP/REST API
- No password reset, and no team or sharing features
- Chat needs a configured LLM (there is no template fallback)
- No Streamlit render caching; `MAX_CHART_POINTS` downsampling is defined but not used
- Forecast backtests use a single holdout split

## Roadmap

S3 storage · chart downsampling · `st.cache_data` caching · password reset · PowerPoint export · FastAPI + dedicated frontend · background job queue · live data connectors · teams and roles

---

**Further reading:** [README.md](README.md) (full reference) · [ARCHITECTURE.md](ARCHITECTURE.md) (original design doc) · [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) (notes for AI assistants)
