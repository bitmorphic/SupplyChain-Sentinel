# 04 — Features & Project Scope (Interview Prep)

Clear breakdown of what is **in scope and built**, what is **intentionally out of scope**, and the target user workflows.

---

## Target Users & Problem Statement
Supply chain analysts and procurement managers struggle with fragmented visibility: ERP tables show current stock, separate PDFs/bulletins contain port or supplier disruptions, and spreadsheets miss cascading multi-tier failures. **SupplyChain Sentinel** unifies predictive risk, explainability, dependency blast-radius, inventory forecasting, and document Q&A in one authenticated platform.

---

## Implemented Features (In Scope)

### 1. Authentication & Role Foundation
- User registration (`POST /auth/register`), login (`POST /auth/login`), and session hydration (`GET /auth/me`).
- Protected frontend routes with automatic token expiry logout.
- Demo admin account seeded idempotently: `admin@sentinel.example.com` / `SentinelAdmin123!`.
- Multi-user document isolation (`uploaded_by` ownership filtering).

### 2. Executive Risk Dashboard
- Live KPI cards backed by PostgreSQL (suppliers, high/critical risk count, inventory stockout risks, active disruptions).
- Recharts visualizations of risk distribution, regional exposure, and recent alerts.
- TTL-cached aggregates invalidated on writes.

### 3. Supplier Management, ML Risk Scoring & SHAP
- Searchable, paginated supplier directory and detail views.
- Create/edit/delete suppliers and trigger single-supplier or batch ML risk scoring.
- Global feature importance (`GET /ml/global-importance`) and held-out ML metrics (`GET /ml/metrics`).
- Per-supplier local SHAP explanation bar chart (`ShapChart.jsx`) showing *why* a supplier scored high or low.

### 4. Inventory Intelligence
- Stock health classification (`stockout_risk`, `low_stock`, `overstock`, `healthy`) and `days_of_cover`.
- Record inbound/outbound inventory movements.
- Statistical z-score anomaly detection highlighting unusual spikes/drops.
- 14-day demand forecast using Holt-Winters Exponential Smoothing (with 7-day moving average fallback).

### 5. Dependency Graph & Blast-Radius Analysis
- Interactive visualization of multi-tier supplier → supplier → production unit edges.
- Automatic Single Point of Failure (SPOF) identification.
- BFS downstream impact analysis estimating affected suppliers, units, and revenue at risk.

### 6. Disruption Intelligence & Hybrid RAG Chat
- Upload PDF, Markdown, or plain-text disruption reports (or paste raw text).
- SHA-256 deduplication and background indexing into `pgvector` with status tracking (`pending` → `processing` → `indexed` / `failed`).
- Hybrid semantic + keyword retrieval with numbered citations and expandable excerpts.
- Persistent multi-turn conversations (create, rename, delete, reopen) with automatic supplier context resolution.
- Graceful `retrieval_only` fallback when no LLM API key is configured.

### 7. Trustworthy AI Guardrails
- `FactVsModelBanner` separating verified historical facts from model predictions.
- Synthetic training data explicitly labeled in README, docs, and UI.

---

## Explicitly Out of Scope (Current Version)
- Real ERP/WMS live integrations (SAP, Oracle, NetSuite).
- Real-time automated web scraping/ingestion of news feeds or AIS vessel telemetry.
- Procurement automation (auto-generating POs or emailing suppliers).
- Real historical enterprise supplier failure datasets (currently uses a transparent synthetic benchmark).
- Production horizontal scaling infrastructure (Redis, Celery/ARQ, Kubernetes).

---

## Demo Data Seeded (`backend/app/database/seed.py`)
- 1 demo admin user (`admin@sentinel.example.com`)
- 14 suppliers across 5 regions (`APAC`, `Europe`, `North America`, `Latin America`, `Middle East & Africa`) and 3 tiers
- 14 dependency edges (engineered with realistic SPOFs)
- 14 inventory SKUs with 35-day movement histories
- 28 purchase orders
- 10 verified historical disruption events
- ML risk predictions + SHAP explanations for all 14 suppliers
- 3 sample markdown disruption bulletins in `data/sample_docs/`
