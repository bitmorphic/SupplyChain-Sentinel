# 03 — AI, ML & Hybrid RAG Deep Dive (Interview Prep)

Complete reference for explaining every AI/ML component: tabular risk modeling, feature engineering, SHAP explainability, time-series forecasting, anomaly detection, graph blast-radius analysis, and hybrid RAG with resilient LLM orchestration.

---

## 1. Supplier Disruption Risk Prediction (Tabular ML)
- **Files:** `backend/app/ml/generate_data.py`, `features.py`, `train.py`, `inference.py`
- **Target:** `disrupted_next_90d` (binary classification)
- **Dataset:** Clearly labeled **synthetic** dataset (`seed=42`, 2,400 rows, ~24–30% positive class rate).

### Feature Engineering (`features.py` — Single Source of Truth)
10 raw numeric/boolean features + 2 categorical (`region`, `category`) + **4 domain-engineered features**:
| Feature | Formula | Intuition |
| :--- | :--- | :--- |
| `delay_to_lead_ratio` | `avg_delivery_delay_days / max(lead_time_days, 1.0)` | A 5-day delay on a 7-day lead time is far worse than on a 60-day lead time |
| `financial_fragility` | `(100 - financial_stability_score) / 100` | Monotonic risk signal (higher = more fragile) |
| `unhedged_dependency` | `dependency_score * (1 + 0.5*(1 - backup) + 0.35*single_source)` | Captures compounding risk when dependency has no backup |
| `log_annual_spend` | `log1p(max(annual_spend_usd, 0))` | Compresses heavy right-skew for linear models |

Because `engineer_features()` runs identically on batch training DataFrames and 1-row inference DataFrames, there is **zero training-serving skew**.

### Leakage-Free Training Pipeline (`train.py`)
1. **Stratified 80/20 split BEFORE preprocessing** (`SimpleImputer`, `StandardScaler`, `OneHotEncoder(handle_unknown="ignore")`).
2. **Class imbalance handling:**
   - Logistic Regression & Random Forest: `class_weight="balanced"`
   - XGBoost: `scale_pos_weight`
3. **Model comparison:** Logistic Regression vs. Random Forest vs. XGBoost evaluated with 5-fold `StratifiedKFold` CV ROC-AUC + held-out Precision, Recall, F1, ROC-AUC, and Confusion Matrix.
4. **Persistence:** Winning pipeline serialized via `joblib`; metrics + global SHAP importances saved to `models/metrics.json`.
5. **Risk Tier Thresholds:** `>= 0.75` `critical`, `>= 0.50` `high`, etc. (tunable to business false-negative vs. false-positive cost matrix).

---

## 2. Explainable AI (SHAP)
- **File:** `backend/app/ml/explainer.py`, `train.py`
- **Tree models (XGBoost / Random Forest):** Uses `shap.TreeExplainer`. Safely normalizes RF output shape (handles both `[class0, class1]` list and 3D `(n, f, 2)` arrays).
- **Linear models (Logistic Regression):** Uses `shap.LinearExplainer`.
- **Fallback:** If SHAP fails on any environment edge case, gracefully falls back to `feature_importances_` or `abs(coef_)`.
- **Global & Local:**
  - Global mean `|SHAP|` persisted in `models/metrics.json` for fast dashboard rendering.
  - Per-supplier local SHAP attribution computed at runtime on `GET /suppliers/{id}/explain`.

---

## 3. Hybrid RAG Disruption Intelligence
- **Files:** `backend/app/rag/cleaner.py`, `chunker.py`, `embeddings.py`, `vector_store.py`, `pipeline.py`, `llm_client.py`

### Ingestion Pipeline (Asynchronous)
1. **Deduplication:** SHA-256 hash of cleaned text (`compute_content_hash`) prevents duplicate document indexing.
2. **Extraction & Cleaning:** Handles PDF (`pypdf`), Markdown, and plain text.
3. **Chunking:** `langchain-text-splitters` (`RAG_CHUNK_SIZE=700`, `RAG_CHUNK_OVERLAP=120`).
4. **Embeddings:** `sentence-transformers/all-MiniLM-L6-v2` → 384-dim vectors.
5. **Vector Storage:** PostgreSQL `pgvector` (`Vector(384)`) with HNSW cosine index (`m=16, ef_construction=64`).

### Hybrid Retrieval (`vector_store.py`)
```text
blended_score = 0.80 * semantic_cosine_similarity + 0.20 * keyword_overlap
```
- Fetches `max(top_k * 3, 15)` nearest semantic candidates from `pgvector` first.
- Filters strictly by `Document.status == "indexed"` and user ownership (`uploaded_by == user_id OR uploaded_by IS NULL`).
- **Why hybrid?** Semantic embeddings understand paraphrases (*"shipping bottleneck"* ≈ *"port delay"*); keyword boost catches exact identifiers (`SUP-001`, `"Shenzhen"`, `"TSMC"`) where dense vectors alone struggle.

### Multi-Turn Supplier Context Resolution (`pipeline.py`)
Resolves which supplier the user is asking about in strict priority order:
1. Explicit dropdown `supplier_id`
2. Supplier code or name mentioned in current `question`
3. Last discussed `supplier_id` stored on the `Conversation`
4. Most recent supplier mentioned in prior chat history turns

### Grounded Synthesis & Resilient LLM Client (`llm_client.py`)
- Combines: **structured SQL supplier attributes** + **latest ML prediction & SHAP factors** + **verified disruption events** + **numbered excerpts `[1]`, `[2]`** + **conversation history**.
- **Provider-agnostic over raw `httpx`:** Supports `gemini`, `openai`, `anthropic`, and `none` (graceful `retrieval_only` fallback returning cited excerpts with zero hallucination).
- **Resilience:**
  - Max 3 attempts, 45s per-attempt timeout, 90s overall wall-clock deadline.
  - Bounded exponential backoff (`1s` → `8s`) with equal jitter for HTTP `429/500/502/503/504`, connection errors, and timeouts.
  - Honors `Retry-After` header (both integer seconds and HTTP-date format).
  - Safely extracts and concatenates all non-thinking text parts from Gemini responses (never assumes `parts[0]["text"]`).
  - **Retries live strictly inside `llm_client.py`** so callers never persist duplicate `ChatMessage` rows on transient failures.
  - Never logs API keys, auth headers, prompts, or document excerpts.

---

## 4. Statistical AI & Graph Algorithms

### Inventory Anomaly Detection (`inventory_service.py`)
- Groups movements by `(item_id, movement_type)` (requires ≥6 historical observations).
- Computes z-score: `z = (quantity - mean) / std(ddof=1)`.
- Flags `|z| >= 2.4` (`medium`), `>= 2.8` (`high`), `>= 3.5` (`critical`).

### Demand Forecasting (`inventory_service.py`)
- 14-day outbound demand forecast using **Holt-Winters Exponential Smoothing (`statsmodels`)**.
- Graceful fallback to **7-day moving average** when fewer than 14 daily observations exist.

### Dependency Graph & Blast-Radius BFS (`dependency_service.py`)
- Identifies **Single Points of Failure (SPOFs)**: `(single_source OR not backup_supplier_available)` with outgoing critical/high edges or ≥2 dependents.
- Runs **BFS traversal** from a disrupted supplier to quantify all downstream suppliers, production units, and revenue at risk.

---

## AI/RAG Interview Questions
1. **How do you prevent hallucination in your RAG system?**
   - Strict grounding system prompt, inline `[n]` citations mapped to real excerpts, `FactVsModelBanner` separating facts from predictions, and explicit `retrieval_only` fallback when no LLM is available.
2. **Why `0.80 / 0.20` hybrid weights instead of pure vector search?**
   - Preserves semantic recall while boosting exact-match codes/names. In production at scale, I would tune weights empirically against a labeled `Recall@k` / MRR eval set and switch to Postgres `tsvector` + RRF.
3. **Why did `all-MiniLM-L6-v2` fail on Render free tier?**
   - Local PyTorch + SentenceTransformers consumes >512 MB RAM during inference. Moving to an API embedding model (e.g., Gemini Embeddings) or ONNX/FastEmbed solves this cleanly.
4. **Why keep `engineer_features()` separate from `train.py`?**
   - To guarantee identical feature computation and column ordering between offline training and runtime SHAP explanations (zero training-serving skew).
