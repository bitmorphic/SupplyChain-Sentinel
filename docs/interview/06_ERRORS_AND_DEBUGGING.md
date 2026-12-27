# 06 — Errors Encountered & How We Solved Them (Interview Prep)

Real production, deployment, and environment errors encountered while testing and deploying **SupplyChain Sentinel** — formatted as crisp debugging stories for interviews.

---

## Error 1: Frontend Login Showed `Failed to fetch` (CORS Rejection)
- **Symptom:** Opening `https://supplychain-sentinel-five.vercel.app/login` and clicking **Sign In** immediately displayed `Failed to fetch`.
- **How we diagnosed it:**
  1. Fetched the live Vercel JS bundle to confirm the exact API URL compiled in (`VITE_API_BASE_URL`).
  2. Probed `GET /api/v1/health` → `200 OK` (backend and DB were healthy).
  3. Sent a browser-style CORS preflight `OPTIONS /api/v1/auth/login` with `Origin: https://supplychain-sentinel-five.vercel.app` → returned **`400 Bad Request: Disallowed CORS origin`**.
- **Root Cause:** The deployed Render service's `CORS_ORIGINS` did not match the exact Vercel origin. Also, `Settings.cors_origins_list` didn't strip trailing slashes (a common config mistake like `https://app.vercel.app/`).
- **Fix:**
  - Updated `cors_origins_list` in `backend/app/core/config.py` to normalize origins: `[o.strip().rstrip("/") for o in self.CORS_ORIGINS.split(",") if o.strip()]`.
  - Set `CORS_ORIGINS` in Render's Environment tab to the exact deployed Vercel URL.
  - Clarified `render.yaml` comments about exact origins without trailing slashes.

---

## Error 2: Login Returned `422 Unprocessable Entity` on `admin@sentinel.local`
- **Symptom:** Calling `POST /api/v1/auth/login` directly (bypassing browser CORS) returned:
  > `"value is not a valid email address: The part after the @-sign is a special-use or reserved name that cannot be used with email."`
- **Root Cause:** Pydantic's `EmailStr` uses `email-validator`, which rejects the reserved `.local` TLD. Both `UserLogin` and `UserOut` (and `UserRegister`) used `EmailStr`.
- **Fix:**
  1. Replaced `admin@sentinel.local` with `admin@sentinel.example.com` (RFC 2606 valid domain, matching the seed script's existing `example.com` supplier emails) across `seed.py`, `LoginPage.jsx`, `README.md`, and `ASSEMBLY_CHECKLIST.md`.
  2. Relaxed `UserLogin.email` and `UserOut.email` from `EmailStr` to `str` in `backend/app/schemas/auth.py` while keeping `EmailStr` on `UserRegister` — preserving strict validation for new sign-ups without breaking logins for any existing DB rows containing `.local`.

---

## Error 3: `500 Internal Server Error` on Login After Fresh Render Deploy
- **Symptom:** `GET /api/v1/health` returned `200 OK {"status":"ok","database":"ok",...}`, but `POST /api/v1/auth/login` returned `500`.
- **Root Cause:** `/health` only runs `SELECT 1`, which succeeds even on an empty database. The Neon database tables hadn't been created or seeded yet (`init_db` and `seed` had never been run against the new DB).
- **Fix:** Ran `python -m app.database.init_db && python -m app.database.seed` on Render's Python 3.11 environment (since both scripts are idempotent).

---

## Error 4: `sqlalchemy.exc.ArgumentError: Could not parse SQLAlchemy URL`
- **Symptom:** Running `init_db.py` locally crashed with `Could not parse SQLAlchemy URL from given URL string`.
- **Root Cause:** The literal placeholder `"YOUR_NEON_CONNECTION_STRING"` was passed into `$env:DATABASE_URL`.
- **Fix:** Replaced it with the actual Neon connection string copied from Render's `DATABASE_URL` environment variable.

---

## Error 5: `ModuleNotFoundError: No module named 'psycopg2'` (Local Python 3.14)
- **Symptom:** Running `python -m app.database.init_db` locally failed with `ModuleNotFoundError: No module named 'psycopg2'`.
- **Root Cause:** Local machine only had **Python 3.14** globally without a virtual environment, while `render.yaml` pins **Python 3.11.11** (where binary wheels for `psycopg2-binary`, `torch`, `xgboost`, and `shap` install cleanly).
- **Fix:** Temporarily prefixed Render's Start Command with `python -m app.database.init_db && python -m app.database.seed && uvicorn ...` so initialization ran directly inside Render's Python 3.11 environment where all dependencies were already installed.

---

## Error 6: Render Free-Tier `Out of memory (used over 512Mi)` During Seeding
- **Symptom:** During the combined Render deploy, `init_db` and all structured data seeding **succeeded** (demo user, 14 suppliers, 14 edges, 14 SKUs, 28 POs, 10 disruptions, ML scoring), then the container crashed on:
  `Loading SentenceTransformer model: sentence-transformers/all-MiniLM-L6-v2` → **`Out of memory (used over 512Mi)`**.
- **Root Cause:** Loading PyTorch + `sentence-transformers` locally exceeds Render free tier's 512 MB RAM ceiling.
- **Fix:** Switched Render's Start Command back to `uvicorn app.main:app --host 0.0.0.0 --port $PORT` (since all DB tables and data were already committed before the OOM). Documented switching to API-based or ONNX/FastEmbed embeddings as the long-term architectural fix.

---

## Error 7: Vercel Monorepo Misdetection (`Application Preset: Services`)
- **Symptom:** Importing the repo in Vercel defaulted to **Root Directory: `./`** and **Application Preset: `Services`**, showing both `backend` (inferred from `render.yaml`) and `frontend` — making it look like `vercel.json` was missing.
- **Root Cause:** `vercel.json` lives at `frontend/vercel.json`, not the repo root, because this is a monorepo.
- **Fix:** Selected **`Import single project →`** next to **`frontend` (Vite)** (setting Root Directory to `frontend`), so Vercel detects both `frontend/package.json` and `frontend/vercel.json`.

---

## Quick Lesson Summary for Interviews
- **Always test preflight `OPTIONS` requests**, not just `curl` GET/POST, when debugging browser `Failed to fetch` errors.
- **Keep `/health` checks honest** — `SELECT 1` proves DB connectivity, not schema readiness.
- **Know your runtime memory budget** — local PyTorch embedding models need >512 MB RAM; prefer API/ONNX embeddings on constrained free tiers.
- **Use RFC-safe test domains** (`example.com`, `example.org`) instead of `.local` when strict email validators are enabled.
- **Never commit/share live DB passwords** — rotate Neon credentials immediately if pasted in logs or chat.
