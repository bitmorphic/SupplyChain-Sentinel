# 01 — Backend Deep Dive (Interview Prep)

Complete reference for explaining the FastAPI + PostgreSQL/`pgvector` backend architecture, API design, database layer, caching, auth, and security decisions.

---

## Stack & Entrypoint
- **Framework:** FastAPI `0.115.6` + Uvicorn `0.32.1`
- **ORM & DB:** SQLAlchemy `2.0.36` + `psycopg2-binary` + PostgreSQL 16 + `pgvector 0.3.6`
- **Validation & Settings:** Pydantic `2.10.3` + `pydantic-settings`
- **Auth:** Direct `bcrypt` (`4.2.1`) + `PyJWT` (`2.10.1`)
- **HTTP Client:** `httpx` (`0.28.1`) — used directly for LLM API calls
- **Entrypoint:** [main.py](../../backend/app/main.py)

### Application Lifespan (`main.py`)
```python
@asynccontextmanager
async def lifespan(_app: FastAPI):
    configure_logging()
    settings = get_settings()
    risk_model_service.load()  # Load joblib ML artifact ONCE at startup
    yield
```
- **Why?** Training or loading a model on every HTTP request destroys latency and risks timeouts. Loading once during `lifespan` guarantees predictable sub-100ms inference.
- Global exception handler catches unhandled exceptions, logs the traceback server-side, and returns a clean `500` JSON response without leaking internal stack traces to clients.

---

## Directory Structure
```text
backend/app/
├── main.py                  # FastAPI app, CORS, global error handler, lifespan
├── api/
│   ├── router.py            # /api/v1 prefix + /health check + sub-routers
│   ├── auth.py              # /auth/register, /auth/login, /auth/me
│   ├── dashboard.py         # /dashboard/overview
│   ├── suppliers.py         # CRUD + /predict, /explain, /batch-score
│   ├── inventory.py         # CRUD + /movements, /anomalies, /{id}/forecast
│   └── intelligence.py      # /dependencies/*, /ml/*, /disruptions, /rag/*
├── core/
│   ├── config.py            # Pydantic BaseSettings + URL & CORS normalization
│   ├── security.py          # bcrypt + PyJWT + get_current_user + require_admin
│   ├── cache.py             # Thread-safe in-memory TTLCache (default 45s)
│   └── logging.py           # Structured logging setup
├── database/
│   ├── session.py           # SQLAlchemy engine, SessionLocal, get_db dependency
│   ├── init_db.py           # CREATE EXTENSION vector + create_all + HNSW index
│   └── seed.py              # Idempotent seed script (admin, 14 suppliers, SKUs, orders)
├── models/                  # SQLAlchemy ORM tables
├── schemas/                 # Pydantic v2 request/response schemas
├── services/                # Business logic (dashboard, dependency, inventory, supplier)
├── ml/                      # Offline data gen, feature engineering, training, inference, SHAP
└── rag/                     # Cleaner, chunker, embeddings, pgvector store, LLM client, pipeline
```

---

## API Surface (`/api/v1`)
| Router | Key Endpoints | Purpose |
| :--- | :--- | :--- |
| **System** | `GET /health` | Checks DB (`SELECT 1`), ML artifact loaded state, active `llm_provider` |
| **Auth** | `POST /auth/register`, `POST /auth/login`, `GET /auth/me` | JWT authentication & user profile |
| **Dashboard** | `GET /dashboard/overview` | Aggregated KPIs, distributions, recent disruptions (cached) |
| **Suppliers** | `GET/POST /suppliers`, `GET/PUT/DELETE /suppliers/{id}`, `POST /{id}/predict`, `GET /{id}/explain`, `POST /batch-score` | Supplier management + live ML scoring & SHAP |
| **Inventory** | `GET/POST /inventory`, `PUT /inventory/{id}`, `POST /movements`, `GET /anomalies`, `GET /{id}/forecast` | Stock tracking, z-score anomalies, Holt-Winters demand forecast |
| **Dependencies** | `GET /dependencies/graph`, `GET /dependencies/impact/{supplier_id}` | Multi-tier graph, SPOF detection, BFS blast-radius |
| **ML** | `GET /ml/metrics`, `GET /ml/global-importance` | Held-out evaluation metrics & global SHAP importance |
| **Disruptions** | `GET/POST /disruptions` | Verified historical disruption events CRUD |
| **RAG** | `GET/POST /rag/documents`, `DELETE /rag/documents/{id}`, `GET /rag/search`, `POST /rag/query`, `/rag/conversations/*` | Async doc ingestion, hybrid search, multi-turn grounded Q&A |

---

## Key Backend Design Decisions

### 1. Configuration Normalization (`core/config.py`)
- **`sqlalchemy_database_url`:** Managed Postgres hosts (Render, Neon, Heroku) supply `postgres://` or `postgresql://`, while SQLAlchemy 2.0 expects `postgresql+psycopg2://`. Normalized automatically in one property.
- **`cors_origins_list`:** Splits comma-separated `CORS_ORIGINS`, strips whitespace, and strips trailing slashes (`o.strip().rstrip("/")`) so browser `Origin` headers always match exactly.
- **`@lru_cache` singleton:** Parses `.env` once instead of on every request.

### 2. Authentication & Authorization (`core/security.py`, `api/auth.py`)
- **Direct `bcrypt` (`rounds=12`)** instead of `passlib` (modern `bcrypt >= 4.1` broke older `passlib` attribute checks on Python 3.12+).
- **JWT (HS256)** via `PyJWT` with `sub` (email), `role`, `iat`, and `exp` (default 720 minutes).
- **Email validation:** `UserRegister` keeps `EmailStr` to enforce valid emails on new sign-ups, while `UserLogin` and `UserOut` use `str` so legacy/seeded accounts (like `.local`) never trigger `422`.
- **RBAC & Multi-Tenancy:** `require_admin` protects admin routes; RAG documents filter by `(Document.uploaded_by == user_id) | (Document.uploaded_by.is_(None))` so users only see their own uploads plus shared system documents.

### 3. Caching Strategy (`core/cache.py`)
- Thread-safe `TTLCache` using `threading.Lock()` and `time.monotonic()` (immune to wall-clock jumps).
- Caches expensive read endpoints (`deps:graph` for 60s, dashboard aggregates for 45s).
- Prefix invalidation (`app_cache.invalidate("dashboard:")`) clears stale reads on writes.
- **Scale-up note:** In multi-worker/multi-replica deployments, swap `TTLCache` for Redis so invalidation is shared across workers.

### 4. Background Ingestion (`BackgroundTasks` + `SessionLocal`)
- `POST /rag/documents` saves the `Document` row as `pending` and returns immediately.
- `ingest_document_background()` opens its **own** `SessionLocal()` (never reuses the request-scoped DB session, which closes when the HTTP response returns), tracks state (`processing` → `indexed` or `failed`), and always closes the session in `finally`.

### 5. Database Schema & Vector Index
- Tables: `users`, `suppliers`, `supplier_dependencies`, `risk_predictions`, `inventory_items`, `inventory_movements`, `orders`, `disruption_events`, `documents`, `document_chunks`, `conversations`, `chat_messages`.
- `init_db.py` enables `CREATE EXTENSION IF NOT EXISTS vector`, runs `Base.metadata.create_all`, and builds an **HNSW cosine index** (`m=16, ef_construction=64`) on `document_chunks.embedding`.

---

## Backend Interview Questions
1. **Why open a new `SessionLocal()` inside a FastAPI `BackgroundTask`?**
   - Request-scoped dependencies (`Depends(get_db)`) close as soon as the response is sent. Reusing that session causes detached/closed-session errors.
2. **Why `time.monotonic()` instead of `time.time()` in `TTLCache`?**
   - `time.monotonic()` never jumps backwards on NTP clock adjustments, preventing corrupted TTL expiry logic.
3. **Why does `GET /health` return `"database": "ok"` even on an unseeded DB?**
   - It runs `SELECT 1`, which verifies *connectivity*, not schema migration state. Checking table existence or running Alembic migrations during deploy addresses this gap.
4. **How would you scale this backend to 100x traffic?**
   - Replace in-process `TTLCache` with Redis, move `BackgroundTasks` ingestion to Celery/ARQ workers, add Alembic migrations, add read replicas/connection pooling (PgBouncer), and run multiple Uvicorn workers behind Gunicorn/containers.
