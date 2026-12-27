<div align="center">

# 🛡️ SupplyChain Sentinel

**AI-Powered Supply Chain Risk Intelligence Platform**

Predict supplier disruptions with **SHAP Explainable AI**, detect inventory anomalies & forecast demand, map multi-tier single points of failure with **BFS blast-radius analysis**, and investigate risks through a **Hybrid RAG Assistant** backed by `pgvector` and Gemini.

[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![XGBoost](https://img.shields.io/badge/ML-Scikit--learn_%7C_XGBoost-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://xgboost.readthedocs.io/)
[![SHAP](https://img.shields.io/badge/XAI-SHAP-0F172A?style=flat-square)](https://shap.readthedocs.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/Security-Hardened-16A34A?style=flat-square)](#security-posture)

**[Architecture](#-architecture) · [Screenshots](#-product-screenshots) · [ML Benchmarks](#-ml-benchmarks--explainability) · [Security](#-security-posture) · [Quick Start](#-quick-start) · [Interview Prep](#-documentation--interview-prep)**

</div>

---

## Why SupplyChain Sentinel?

Traditional supply chain dashboards are **backward-looking** — they report failures after shipments are already delayed. **SupplyChain Sentinel** unifies four intelligence layers into one production-structured platform that explicitly separates **verified historical facts** from **statistical model predictions**:

- **Predictive Risk + Explainability (ML & XAI):** Offline-trained Logistic Regression / Random Forest / XGBoost benchmark loaded once in FastAPI `lifespan`, paired with global & per-supplier **SHAP** attributions.
- **Hybrid RAG Disruption Intelligence:** Async PDF/Markdown/Text ingestion with SHA-256 deduplication → `pgvector` HNSW cosine index → `0.80` semantic + `0.20` keyword hybrid retrieval → multi-turn grounded answers with inline citations and `retrieval_only` fallback.
- **Dependency Graph & Blast-Radius Analysis:** Multi-tier supplier network modeling that flags **Single Points of Failure (SPOFs)** and runs **BFS traversal** to quantify downstream revenue and production units at risk.
- **Inventory Anomaly Detection & Forecasting:** Tracks `days_of_cover` stock health, flags outlier movements via **z-score (`|z| >= 2.4`)**, and forecasts 14-day demand with **Simple Exponential Smoothing (`statsmodels`)** + moving-average fallback.

---

## 📸 Product Screenshots

### Executive Risk Dashboard
Live operational health score (`53.1/100`), supplier risk tier distribution, active order delays, stockout exposure, and monthly disruption trend backed by PostgreSQL + persisted ML scores.

![SupplyChain Sentinel Dashboard](docs/assets/dashboard.png)

### Risk Analysis, Model Benchmarks & Global SHAP Importance
Transparent side-by-side comparison of Logistic Regression, Random Forest, and XGBoost with held-out confusion matrix and global mean `|SHAP|` feature importance — clearly labeled as synthetic benchmark estimates.

![Risk Analysis and Global SHAP](docs/assets/risk-analysis.png)

### Inventory Intelligence, Anomaly Detection & 14-Day Forecast
Exponential smoothing demand forecast with projected stockout day alongside real-time movement anomaly detection (`|z-score| >= 2.4`) and SKU-level stock health classification.

![Inventory Intelligence and Forecasting](docs/assets/inventory.png)

### Supplier Risk Scoring & Filtering
Searchable, paginated supplier directory filtered by region and ML risk tier (`Pacific Wafer Corp: 99.6% Critical`, `Shenzhen CircuitWorks: 97.8% Critical`), with one-click batch re-scoring.

![Suppliers Directory](docs/assets/suppliers.png)

### Disruption Intelligence (Hybrid RAG Chat)
Persistent multi-turn conversations powered by Gemini + `pgvector` hybrid retrieval + live supplier ML scores, with async document ingestion and automatic supplier context resolution.

![Disruption Intelligence RAG Chat](docs/assets/rag-chat.png)

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U["React 18 + Vite + Recharts\n(Vercel)"] -->|"REST + JWT"| API["FastAPI Backend\n(Render)"]
    API -->|"SQLAlchemy 2.0 + TTL Cache"| DB[("PostgreSQL 16 + pgvector\nHNSW Cosine Index (Neon)")]
    API -->|"Startup lifespan load"| ML["Joblib Pipeline + SHAP\n(Offline Trained)"]
    API -->|"BackgroundTasks\nSHA-256 dedup"| ING["Ingest Pipeline\n(clean → chunk → embed)"]
    ING --> DB
    API -->|"Hybrid Retrieval\n0.80 cosine + 0.20 kw"| DB
    API -->|"httpx + backoff / jitter"| LLM["LLM API\n(Gemini / OpenAI / Anthropic)"]
```

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, Vite 6, Tailwind CSS, Recharts, Lucide React, `react-markdown` + `remark-gfm` |
| **Backend** | FastAPI, SQLAlchemy 2.0, Pydantic v2, `httpx`, thread-safe `TTLCache`, `BackgroundTasks` |
| **Database** | PostgreSQL 16 + `pgvector` (`Vector(384)`, HNSW index `m=16, ef_construction=64`) |
| **ML & XAI** | Scikit-learn, XGBoost, SHAP (`TreeExplainer` / `LinearExplainer`), `joblib`, `statsmodels` |
| **RAG** | `langchain-text-splitters`, `sentence-transformers/all-MiniLM-L6-v2`, `pypdf`, hybrid cosine + keyword search |
| **Hosting** | Neon (PostgreSQL), Render (FastAPI API), Vercel (React SPA), Docker Compose (local DB) |

---

## 📊 ML Benchmarks & Explainability

Held-out test evaluation persisted transparently to `models/metrics.json` (rendered live in the Risk Analysis dashboard):

| Model | ROC-AUC | Precision | Recall | F1 Score | Selected |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** (`balanced`) | **0.802** | **0.804** | 0.732 | 0.766 | ✅ Winner |
| Random Forest (`balanced`) | 0.782 | 0.771 | **0.763** | **0.767** | Baseline |
| XGBoost (`scale_pos_weight`) | 0.776 | 0.767 | 0.746 | 0.756 | Baseline |

**Held-out Confusion Matrix (`logistic_regression`):** `TN = 137` · `FP = 52` · `FN = 78` · `TP = 213`

### Data Integrity & ML Leakage Safeguards
- **Zero test-set leakage:** Stratified 80/20 split runs **before** fitting imputers, scalers, or encoders.
- **Unbiased model selection:** Winning model is selected strictly by **5-fold training CV ROC-AUC** (`cv_roc_auc_mean`), reserving `X_test` purely for final evaluation.
- **Leakage-free SHAP background:** Global SHAP importance and the saved `background_sample` are drawn strictly from **`X_train`**, never `X_test`.
- **Single source of truth:** `engineer_features()` (`delay_to_lead_ratio`, `financial_fragility`, `unhedged_dependency`, `log_annual_spend`) runs identically at training and runtime inference to prevent training-serving skew.
- **Trustworthy AI UX:** The UI explicitly separates verified historical records from statistical estimates (`FactVsModelBanner`).

> **Important Disclaimer:** The training dataset generated by `app.ml.generate_data` (`seed=42`, 2,400 rows) is **clearly labelled SYNTHETIC**. Do not use synthetic-trained scores for real procurement decisions without retraining on verified historical supplier logs.

---

## 🔐 Security Posture

Built with practical application-security controls across auth, API, RAG, and frontend rendering:

- **Direct `bcrypt` (rounds=12) + `PyJWT` (HS256):** Avoids legacy `passlib` breakage on Python 3.12+.
- **Fail-fast production secret guard:** Backend refuses to boot if `ENVIRONMENT=production` with the default insecure `SECRET_KEY`.
- **RBAC enforcement:** Destructive routes (`DELETE /suppliers/{id}`) require `admin` privileges via `require_admin`.
- **Upload DoS protection:** Enforces a **10 MB** file upload limit (`HTTP 413`), extension allowlist (`.pdf`, `.md`, `.txt`, `.csv`, `.log`), and `200,000` character cap on `raw_text`.
- **Multi-tenant RAG isolation:** Document queries/deletes and conversation history filter strictly by `user_id` ownership (plus shared read-only system documents).
- **SQL injection & XSS defense:** Parameterized SQLAlchemy ORM queries everywhere; LLM Markdown output rendered safely via `react-markdown` (no `dangerouslySetInnerHTML`).
- **CORS origin normalization:** Strips whitespace and trailing slashes from `CORS_ORIGINS` to prevent silent preflight mismatches.
- **Resilient, secret-safe LLM client:** Bounded exponential backoff with equal jitter, `Retry-After` handling, 90s overall deadline, and zero logging of API keys, prompts, or document excerpts.

---

## 🚀 Quick Start

```bash
# 1. Start PostgreSQL + pgvector
docker compose up -d

# 2. Backend setup
cd backend
cp .env.example .env
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m app.database.init_db
python -m app.ml.generate_data
python -m app.ml.train
python -m app.database.seed
uvicorn app.main:app --reload --port 8000

# 3. Frontend setup (new terminal)
cd frontend
cp .env.example .env
npm install
npm run dev
```

**Default Seeded Demo Account**
- **Email:** `admin@sentinel.example.com`
- **Password:** `SentinelAdmin123!`

See [`ASSEMBLY_CHECKLIST.md`](./ASSEMBLY_CHECKLIST.md) for the exact step-by-step build order and [`render.yaml`](./render.yaml) + [`frontend/vercel.json`](./frontend/vercel.json) for cloud deployment.

---

## 📚 Documentation & Interview Prep

- **Full Project & Interview Overview:** [`PROJECT.md`](./PROJECT.md)
- **Focused Deep-Dive Guides:**
  - [01 — Backend Deep Dive](./docs/interview/01_BACKEND.md)
  - [02 — Frontend Deep Dive](./docs/interview/02_FRONTEND.md)
  - [03 — AI, ML & Hybrid RAG](./docs/interview/03_AI_ML_RAG.md)
  - [04 — Features & Scope](./docs/interview/04_FEATURES_AND_SCOPE.md)
  - [05 — Future Scope (Roadmap to 9+/10)](./docs/interview/05_FUTURE_SCOPE.md)
  - [06 — Errors Encountered & Debugging Stories](./docs/interview/06_ERRORS_AND_DEBUGGING.md)
- **Technical Specs:** [`ARCHITECTURE.md`](./docs/ARCHITECTURE.md) · [`API_REFERENCE.md`](./docs/API_REFERENCE.md) · [`DATABASE_SCHEMA.md`](./docs/DATABASE_SCHEMA.md) · [`ML_METHODOLOGY.md`](./docs/ML_METHODOLOGY.md)

---

<div align="center">
  <sub>Built with production engineering habits — explainable ML, hybrid RAG, strict security boundaries, and transparent benchmarks.</sub>
</div>
