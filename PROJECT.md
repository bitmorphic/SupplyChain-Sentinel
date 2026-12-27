# SupplyChain Sentinel — Interview Preparation & Engineering Deep Dive

A complete technical reference for explaining, defending, and extending **SupplyChain Sentinel** in AI, Applied ML, GenAI/RAG, and Full-Stack AI Engineering interviews.

---

## 1. Elevator Pitch

### 30-Second Version
> "SupplyChain Sentinel is a full-stack AI-powered supply chain risk intelligence platform built with **FastAPI, PostgreSQL + pgvector, XGBoost/Scikit-learn, SHAP, and React**. It predicts supplier disruption risk with local and global SHAP explanations, detects inventory anomalies and forecasts demand, analyzes multi-tier single points of failure with BFS blast-radius traversal, and answers analyst questions using a hybrid RAG assistant that combines structured SQL records, ML predictions, and cited document excerpts."

### 2-Minute Version
> "Most supply chain dashboards tell you what *already* broke. SupplyChain Sentinel combines four complementary intelligence layers in one production-structured app:
> 1. **Predictive Risk + Explainability:** An offline training pipeline compares Logistic Regression, Random Forest, and XGBoost on engineered supplier features with a leakage-free stratified split. The winning `joblib` artifact is loaded once at FastAPI startup and paired with SHAP (`TreeExplainer` / `LinearExplainer`) for both global importance and per-supplier attribution.
> 2. **Graph Blast-Radius Analysis:** Supplier dependencies are modeled as a directed graph. We flag single points of failure (SPOFs) and run BFS traversal to quantify downstream revenue and production units at risk.
> 3. **Inventory Intelligence:** Tracks stock health (`days_of_cover`), detects unusual movements via z-score anomaly detection, and forecasts 14-day demand using Holt-Winters Exponential Smoothing with a moving-average fallback.
> 4. **Hybrid RAG Disruption Assistant:** Documents are ingested asynchronously with SHA-256 deduplication, chunked, embedded with `all-MiniLM-L6-v2` (384-dim) into PostgreSQL `pgvector` with an HNSW cosine index, and retrieved using a `0.80` semantic + `0.20` keyword hybrid score. Answers combine SQL supplier context, latest ML predictions, historical disruptions, and cited chunks — and gracefully fall back to `retrieval_only` mode when no LLM key is configured.
>
> Crucially, the UI explicitly separates **verified historical facts** from **statistical model predictions** (`FactVsModelBanner`) to build analyst trust."

---

## 2. System Architecture

```mermaid
flowchart LR
    U["React 18 + Vite Frontend\n(Vercel)"] -->|"REST + JWT"| API["FastAPI Backend\n(Render)"]
    API -->|"SQLAlchemy 2.0"| DB[("PostgreSQL 16 + pgvector\n(Neon)")]
    API -->|"Startup lifespan load"| ML["Joblib Model + SHAP\n(Offline trained)"]
    API -->|"BackgroundTasks"| ING["Ingest Pipeline\n(clean -> chunk -> embed)"]
    ING --> DB
    API -->|"Hybrid search\n(0.80 cosine + 0.20 kw)"| DB
    API -->|"httpx + backoff/jitter"| LLM["LLM API\n(Gemini / OpenAI / Anthropic)"]
```

### Tech Stack
| Layer | Stack | Key Files |
| :--- | :--- | :--- |
| **Frontend** | React 18, Vite, Tailwind CSS, Recharts, Lucide React, React Router | `frontend/src/App.jsx`, `frontend/src/services/api.js`, `frontend/src/pages/` |
| **Backend** | FastAPI, SQLAlchemy 2.0, Pydantic v2, `httpx`, TTL in-memory cache | `backend/app/main.py`, `backend/app/api/router.py`, `backend/app/core/` |
| **Auth** | Direct `bcrypt` (rounds=12) + `PyJWT` (HS256) | `backend/app/core/security.py`, `backend/app/api/auth.py` |
| **Database** | PostgreSQL 16 + `pgvector` (`Vector(384)` + HNSW index) | `backend/app/database/init_db.py`, `backend/app/models/` |
| **ML & XAI** | Scikit-learn, XGBoost, SHAP, `joblib`, `statsmodels` | `backend/app/ml/`, `backend/app/services/inventory_service.py` |
| **RAG** | `langchain-text-splitters`, `sentence-transformers/all-MiniLM-L6-v2`, `pypdf` | `backend/app/rag/` |
| **Deployment** | Neon (DB), Render (API), Vercel (Frontend), Docker Compose (local DB) | `render.yaml`, `frontend/vercel.json`, `docker-compose.yml` |

---

## 3. Subsystem Deep Dives

### 3.1 ML Risk Scoring & SHAP Explainability
- **Files:** `backend/app/ml/features.py`, `backend/app/ml/train.py`, `backend/app/ml/inference.py`, `backend/app/ml/explainer.py`
- **Single Source of Truth for Features:** `engineer_features()` runs identically during offline training and single-row API inference to prevent training-serving skew.
- **Engineered Domain Features (4 on top of 10 raw numeric + 2 categorical):**
  1. `delay_to_lead_ratio` = `avg_delivery_delay_days / max(lead_time_days, 1.0)` — normalizes delay severity against expected lead time.
  2. `financial_fragility` = `(100 - financial_stability_score) / 100` — inverted financial health score.
  3. `unhedged_dependency` = `dependency_score * (1.0 + 0.5 * (1 - backup_supplier_available) + 0.35 * single_source)` — amplifies dependency risk when there is no backup or the supplier is single-source.
  4. `log_annual_spend` = `log1p(max(annual_spend_usd, 0))` — reduces right-skew for linear models.
- **Data Leakage Prevention:** Stratified 80/20 train/test split happens **before** fitting `SimpleImputer`, `StandardScaler`, or `OneHotEncoder(handle_unknown="ignore")`.
- **Class Imbalance:** Handled via `class_weight="balanced"` (Logistic Regression & Random Forest) and `scale_pos_weight` (XGBoost).
- **Model Selection & Evaluation:** 5-fold `StratifiedKFold` CV ROC-AUC + held-out Precision, Recall, F1, ROC-AUC, and Confusion Matrix persisted to `models/metrics.json`.
- **Explainability:** `shap.TreeExplainer` for tree models (handles RF list/3D output shapes safely) and `shap.LinearExplainer` for Logistic Regression, with graceful fallback to `feature_importances_` / `abs(coef_)`.
- **Operational Risk Tiers (`probability_to_category`):** `>= 0.75` critical, `>= 0.50` high, etc. (documented as tunable to business false-negative vs. false-positive cost matrix).
- **Important Caveat:** The training dataset (`app.ml.generate_data`, seed 42, 2,400 rows) is **synthetic** and explicitly labeled as such in the README and UI.

### 3.2 Hybrid RAG Disruption Intelligence
- **Files:** `backend/app/rag/cleaner.py`, `chunker.py`, `embeddings.py`, `vector_store.py`, `pipeline.py`, `llm_client.py`
- **Ingestion Flow (Async via FastAPI `BackgroundTasks`):**
  1. SHA-256 content hash deduplication prevents duplicate uploads.
  2. Text extraction (`pypdf` for PDFs, UTF-8 for markdown/text) and cleaning.
  3. Chunking via `langchain-text-splitters` (`RAG_CHUNK_SIZE=700`, `RAG_CHUNK_OVERLAP=120`).
  4. Embedding into 384-dim vectors using `sentence-transformers/all-MiniLM-L6-v2`.
  5. Stored in PostgreSQL `document_chunks` with an **HNSW cosine index** (`m=16, ef_construction=64`).
  6. Status state machine on `documents`: `pending` → `processing` → `indexed` (or `failed` with `error_message`).
- **Hybrid Retrieval (`vector_store.py`):**
  - Fetches `max(top_k * 3, 15)` candidates from `pgvector` using cosine distance.
  - Filters strictly by `Document.status == "indexed"` and user ownership (`uploaded_by == user_id OR uploaded_by IS NULL`).
  - Blends **`0.80 * semantic_similarity + 0.20 * keyword_overlap`**.
  - Why? Vector search handles paraphrases (*"shipping bottleneck"* ≈ *"port delay"*), while keyword overlap catches exact codes/entities (*"SUP-001"*, *"Shenzhen"*).
- **Multi-Turn Context Resolution (`pipeline.py`):**
  - Resolves which supplier the user means in priority order: explicit dropdown → supplier name/code in current query → last supplier on the `Conversation` → most recent supplier mentioned in prior chat turns.
- **Grounded Prompting:**
  - Combines structured SQL supplier attributes, latest ML risk score + SHAP factors, verified disruption events, and numbered document excerpts `[1]`, `[2]`, etc.
  - Instructs the LLM to cite sources inline and clearly separate verified facts from model predictions.
- **Production-Grade LLM Client (`llm_client.py`):**
  - Uses `httpx` directly (avoids installing 3 heavy vendor SDKs).
  - Supports `gemini`, `openai`, `anthropic`, and `none` (graceful `retrieval_only` fallback).
  - **Bounded exponential backoff with equal jitter** (max 3 attempts, 45s per-attempt timeout, 90s overall deadline) for HTTP `429/500/502/503/504`, connection errors, and timeouts.
  - Respects `Retry-After` headers (both numeric seconds and HTTP-date format).
  - Safely extracts and concatenates all non-thinking text parts from Gemini responses.
  - **Retries live strictly inside `llm_client.py`** so callers never persist duplicate chat messages in PostgreSQL on retry.
  - Never logs API keys, authorization headers, prompts, or document excerpts.

### 3.3 Dependency Graph & Blast-Radius Analysis
- **File:** `backend/app/services/dependency_service.py`
- Builds a directed graph of active suppliers (`sup-{id}`) and downstream production units (`unit-{name}`), cached for 60s via `app_cache`.
- **Single Point of Failure (SPOF) Rule:** Flagged when `(single_source OR not backup_supplier_available)` AND `len(outgoing) >= 1` AND `(any high/critical edge OR len(outgoing) >= 2)`.
- **Blast-Radius Impact:** Uses **BFS traversal** from a target supplier to quantify all downstream suppliers, production units, and revenue at risk from a disruption.

### 3.4 Inventory Health, Anomalies & Demand Forecasting
- **File:** `backend/app/services/inventory_service.py`
- **Stock Health:** Computes `days_of_cover = current_stock / avg_daily_demand` and classifies as `stockout_risk`, `low_stock`, `overstock`, or `healthy`.
- **Anomaly Detection:** Per-`(item_id, movement_type)` z-score check (minimum 6 movements, default `z_threshold=2.4`). Severity: `medium` (≥2.4), `high` (≥2.8), `critical` (≥3.5).
- **Demand Forecasting:** 14-day forecast using **Holt-Winters Exponential Smoothing (`statsmodels`)**, gracefully falling back to a **7-day moving average** when fewer than 14 daily observations exist.

### 3.5 Authentication & Security
- **Files:** `backend/app/core/security.py`, `backend/app/api/auth.py`
- Calls **`bcrypt` directly** (`rounds=12`) instead of `passlib` because modern `bcrypt >= 4.1` broke older `passlib` metadata checks on Python 3.12+.
- Issues HS256 JWTs (`PyJWT`) with `sub` (email), `role`, `iat`, and `exp`.
- Role guard helper (`require_admin`) protects admin-only operations.
- Multi-tenant isolation on RAG documents (`uploaded_by == user_id OR uploaded_by IS NULL`).

---

## 4. Key Engineering Tradeoffs ("Why This, Not That?")

| Decision | Chosen Approach | Alternative | Why |
| :--- | :--- | :--- | :--- |
| **Vector Store** | `pgvector` inside PostgreSQL | Pinecone / Qdrant / Chroma | Single database simplifies joins between vector chunks, document ownership, suppliers, and disruption events — zero extra infrastructure or dual-write sync issues. |
| **Retrieval** | Hybrid (`0.80` cosine + `0.20` keyword) | Pure vector search | Domain queries include exact IDs (`SUP-001`) and proper nouns where pure embeddings underperform. |
| **ML Execution** | Offline training + `lifespan` load | Train per request / in API | Predictable low-latency inference, reproducible `metrics.json`, zero request timeouts. |
| **LLM Integration** | Direct `httpx` client | 3 official SDKs / LangChain chains | Smaller dependency footprint, full control over retries/jitter/`Retry-After`/timeouts/logging. |
| **Password Hashing** | Direct `bcrypt` | `passlib` | Avoids known `passlib` + `bcrypt >= 4.1` breakage on Python 3.12+. |
| **LLM Failure Mode** | `retrieval_only` fallback | Hard 500 error | Analysts still get cited excerpts even without an API key or during provider outages. |
| **URL Normalization** | Auto-convert `postgres://` & `postgresql://` → `postgresql+psycopg2://` | Manual string edits | Render/Neon supply varying prefixes; SQLAlchemy 2.0 expects an explicit psycopg2 driver. |

---

## 5. Real Production Deployment Bugs Debugged (Great Interview Story!)

Talking through real debugging wins shows maturity far more than listing frameworks:

1. **CORS Preflight Failure (`Failed to fetch` on Vercel → Render)**
   - Browser sent `OPTIONS /api/v1/auth/login` from Vercel; Render returned `400 Disallowed CORS origin`.
   - Fixed by setting exact `CORS_ORIGINS` on Render and updating `Settings.cors_origins_list` to strip trailing slashes (`o.strip().rstrip("/")`).
2. **Reserved `.local` Domain Rejected by Pydantic `EmailStr` (`422 Unprocessable Entity`)**
   - The original demo account `admin@sentinel.local` failed `email-validator` because `.local` is a reserved special-use TLD.
   - Fixed in two places: migrated demo seed/UI/docs to `admin@sentinel.example.com`, and relaxed `UserLogin.email` / `UserOut.email` to `str` (keeping `EmailStr` on `UserRegister`) so legacy DB records still work.
3. **512 MB Free-Tier OOM on Render During Seeding**
   - Seeding committed all tables, users, suppliers, orders, disruptions, and ML predictions successfully, then OOM'd when loading `sentence-transformers/all-MiniLM-L6-v2` + PyTorch.
   - Root cause: ~500 MB+ RAM footprint of local PyTorch embedding inference.
   - Mitigation: separated DB seeding from runtime startup, and identified API-based embeddings (e.g., Gemini Embeddings API) or ONNX/FastEmbed as the proper free-tier architectural fix.
4. **Python Version Compatibility (3.14 local vs 3.11 Render)**
   - Local Windows machine had Python 3.14 without wheels for older pinned dependencies; Render was pinned to `3.11.11` in `render.yaml` and uses CPU-only PyTorch wheels to keep image builds lightweight.

---

## 6. Likely Interview Questions & Strong Answers

**Q: How did you prevent data leakage in your ML pipeline?**
> We run `train_test_split(..., stratify=y)` **before** fitting the `ColumnTransformer` (`SimpleImputer`, `StandardScaler`, `OneHotEncoder`). Every engineered feature is also computed strictly from attributes available at prediction time.

**Q: Why blend cosine similarity with keyword overlap in RAG?**
> Pure embeddings miss exact alphanumeric identifiers like `SUP-001` or rare place names. A `0.80 / 0.20` blend preserves semantic recall while boosting exact-match precision. At >50k chunks, I would replace the Python keyword scorer with PostgreSQL `tsvector` / `ts_rank` GIN indexes or Reciprocal Rank Fusion (RRF).

**Q: How do you reduce hallucinations in the RAG assistant?**
> Four layers: (1) strict system prompt grounding answers in numbered excerpts `[1]`, `[2]` and structured SQL data, (2) inline citations returned alongside excerpts so users can verify, (3) `FactVsModelBanner` separating historical facts from probabilistic ML outputs, and (4) explicit instruction to state when evidence is insufficient.

**Q: How do you handle flaky LLM APIs without corrupting conversation history?**
> All retry logic lives strictly inside `llm_client.py` (max 3 attempts, bounded exponential backoff with equal jitter, `Retry-After` respect, 90s overall wall-clock deadline). Callers only persist the final message once, so transient `429`/`503` retries never create duplicate DB rows.

**Q: Why didn't you use LangChain for the whole RAG orchestration?**
> We only used `langchain-text-splitters` for recursive chunking. Keeping retrieval, prompt construction, multi-turn supplier resolution, and HTTP calls in plain Python gave us tighter control over SQL filtering, latency, error handling, and debuggability.

**Q: What happens if a user uploads the same PDF twice?**
> `cleaner.py` computes a SHA-256 content hash of the document, so duplicates are caught before triggering redundant background chunking and embedding.

**Q: What would you change first if traffic grew 100x?**
> (1) Move embeddings off the API container to a dedicated worker or managed embeddings API (fixes the 512 MB OOM permanently).
> (2) Replace Python keyword scoring with PostgreSQL `tsvector` + RRF hybrid search.
> (3) Replace the in-memory TTL cache with Redis so cache invalidation works across multiple replicas.
> (4) Add Alembic migrations, Celery/ARQ for background ingestion instead of in-process `BackgroundTasks`, and a real observability stack (Prometheus/OpenTelemetry + Langfuse/RAG evals).

---

## 7. Honest Limitations & Roadmap to 9+/10

| Gap | Upgrade | Impact |
| :--- | :--- | :--- |
| Local PyTorch embeddings OOM on 512 MB RAM | Switch to Gemini Embeddings API or ONNX/FastEmbed behind `embedding_service` | Eliminates OOMs & cuts cold-start memory drastically |
| No automated RAG evaluation | Add `eval_rag.py` measuring Recall@k, citation precision, and groundedness on a fixed Q&A benchmark | Proves RAG quality with real numbers in interviews |
| Synthetic-only ML dataset | Add a benchmark run on a real public dataset (e.g., DataCo Supply Chain) alongside synthetic data | Realistic ROC-AUC/F1 metrics & stronger ML credibility |
| No DB migrations or CI | Add Alembic migrations + GitHub Actions CI (`pytest` + `npm run build`) | Standard production engineering hygiene |
| In-memory keyword boost & TTL cache | Upgrade to Postgres `tsvector` + RRF and optional Redis cache | True horizontal scalability |
| Uncalibrated risk thresholds | Add Platt/isotonic calibration + cost-sensitive threshold tuning | Connects ML probability to procurement dollar impact |
