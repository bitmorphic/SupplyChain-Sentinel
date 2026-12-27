# 05 — Future Scope & Roadmap to 9+/10 (Interview Prep)

Prioritized engineering upgrades that turn SupplyChain Sentinel from a strong **8/10** portfolio project into a **9+/10** production-grade AI system.

---

## Tier 1 — Highest Immediate Impact

### 1. Lightweight API / ONNX Embeddings (Fixes 512 MB OOM)
- **Problem:** Loading `sentence-transformers/all-MiniLM-L6-v2` + PyTorch locally exceeds Render free tier's 512 MB RAM limit during document ingestion.
- **Upgrade:** Add `EMBEDDING_PROVIDER` (`gemini` | `openai` | `fastembed` | `local`) behind `embedding_service`, calling API embeddings via `httpx` or running ONNX-quantized `fastembed`.
- **Outcome:** Zero OOMs on free-tier hosting, much faster Docker/Render builds, and smaller container images.

### 2. Automated RAG Evaluation Harness (`backend/evals/eval_rag.py`)
- **Problem:** No quantitative metrics proving RAG retrieval or answer quality.
- **Upgrade:** Curate 20–30 labeled Q&A pairs over `data/sample_docs/` and seeded suppliers. Measure:
  - Retrieval: **Recall@k**, **Hit Rate**, **MRR**
  - Generation: **Citation Accuracy**, **Groundedness / Faithfulness** (LLM-as-a-judge)
- **Outcome:** Lets you cite real before/after numbers (e.g., pure vector vs. hybrid retrieval) in interviews and `README.md`.

### 3. Real Public Dataset Benchmark
- **Problem:** Synthetic data (`seed=42`, 2,400 rows) is clean and transparent, but lacks real-world noise.
- **Upgrade:** Add an optional training mode benchmarking against a public supply chain dataset (e.g., **DataCo Smart Supply Chain**) and compare ROC-AUC, PR-AUC, F1, and calibration alongside the synthetic dataset.

---

## Tier 2 — Production Engineering Hygiene

### 4. GitHub Actions CI/CD
- Add `.github/workflows/ci.yml`:
  - Backend: `ruff`/lint, `pytest` (unit + API smoke tests)
  - Frontend: `npm ci && npm run build`
  - Optional: verify `init_db` runs cleanly against a `pgvector/pgvector:pg16` service container.

### 5. Alembic Database Migrations
- Replace `Base.metadata.create_all()` with versioned **Alembic** migrations so schema changes (e.g., adding columns, changing embedding dimensions) are safe and repeatable in production.

### 6. Model Calibration & Cost-Sensitive Thresholding
- Add `CalibratedClassifierCV` (Platt scaling or isotonic regression) + **Brier score** tracking.
- Choose classification thresholds based on explicit business cost (missing a critical supplier failure vs. investigating a false positive) instead of defaulting to `0.50`.

---

## Tier 3 — Horizontal Scale & Advanced AI

### 7. Native PostgreSQL Hybrid Search (`tsvector` + RRF)
- Replace the Python `_keyword_score()` overlap function in `vector_store.py` with PostgreSQL `tsvector` + GIN index combined with `pgvector` cosine distance via **Reciprocal Rank Fusion (RRF)** — scales cleanly to >100k chunks.

### 8. Async Job Queue & Distributed Cache
- Move document ingestion from FastAPI `BackgroundTasks` to **Celery / ARQ / Redis Queue**.
- Replace in-process `TTLCache` with **Redis** so cache invalidation stays consistent across multiple API replicas.

### 9. Observability, Drift Monitoring & Agentic Extensions
- Add **OpenTelemetry / Prometheus** metrics (request latency, LLM token usage, retry counts, cache hit rate).
- Monitor ML feature/prediction drift (PSI / KS-test) and schedule offline retraining alerts.
- Optional **AI Agent workflow:** Automatically ingest live RSS/GDELT disruption feeds, map events to affected suppliers via entity extraction, re-score risk, and draft mitigation playbooks (switch to backup supplier / increase safety stock) with human-in-the-loop approval.
