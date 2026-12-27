# 02 — Frontend Deep Dive (Interview Prep)

Complete reference for explaining the React 18 + Vite + Tailwind + Recharts frontend architecture, state management, auth flow, data visualization, and UX engineering choices.

---

## Stack & Structure
- **Framework:** React `18.3.1` + Vite `6.0.3`
- **Routing:** `react-router-dom` `6.28.0`
- **Styling:** Tailwind CSS `3.4.16` (dark navy collapsible sidebar + crisp light analytical workspace)
- **Charts & Icons:** Recharts `2.14.1` + `lucide-react` `0.468.0`
- **Markdown Rendering:** `react-markdown` `10.1.0` + `remark-gfm` `4.0.1` (renders structured LLM responses, tables, lists, citations)
- **Deployment:** Vercel (`frontend/vercel.json` SPA rewrite rule)

```text
frontend/src/
├── App.jsx                        # Route table + ProtectedRoute guard
├── main.jsx                       # React root + AuthProvider wrapper
├── layouts/AppLayout.jsx          # Collapsible navy sidebar, global search, user header
├── hooks/
│   ├── useAuth.jsx                # AuthContext (token hydration, login, register, logout)
│   └── useApi.js                  # Lightweight data-fetching hook (loading, error, refetch)
├── services/
│   ├── api.js                     # Fetch wrapper (no Axios): JWT header, error normalization
│   └── endpoints.js               # Typed-style endpoint map mirroring /api/v1
├── pages/
│   ├── LoginPage.jsx              # Sign-in / Register toggle + demo credentials hint
│   ├── DashboardPage.jsx          # Executive KPIs & Recharts overview
│   ├── SuppliersPage.jsx          # Paginated/searchable table + batch risk scoring
│   ├── SupplierDetailPage.jsx     # Single supplier profile + SHAP local explanation
│   ├── InventoryPage.jsx          # Stock health, anomalies, demand forecast chart
│   ├── RiskAnalysisPage.jsx       # Dependency graph + SPOF table + ML model metrics
│   ├── DisruptionIntelligencePage.jsx # Multi-turn RAG chat + document upload sidebar
│   └── SettingsPage.jsx           # System status & configuration info
├── components/
│   ├── DependencyGraph.jsx        # Interactive supplier/unit blast-radius visualization
│   ├── ShapChart.jsx              # Local/global SHAP contribution bar chart
│   ├── FactVsModelBanner.jsx      # Trustworthy AI banner separating facts vs predictions
│   ├── RiskBadge.jsx              # Consistent severity/tier pill badges
│   ├── StatCard.jsx               # KPI summary card
│   └── StateViews.jsx             # Reusable loading, empty, and ErrorBanner states
└── utils/formatters.js            # Currency, percentage, date formatters
```

---

## Key Frontend Engineering Decisions

### 1. Lightweight `fetch` Wrapper Instead of Axios (`services/api.js`)
- Zero extra bundle dependency — handles everything cleanly in ~58 lines.
- Reads `BASE_URL = import.meta.env.VITE_API_BASE_URL || '/api/v1'`:
  - In **local dev**, `vite.config.js` proxies `/api` → `http://localhost:8000` (no CORS friction locally).
  - In **production**, Vercel injects `VITE_API_BASE_URL=https://<render-url>/api/v1` at **build time**.
- Automatically attaches `Authorization: Bearer <token>` from `localStorage` (`sentinel_access_token`).
- Detects `options.body instanceof FormData` and omits `Content-Type: application/json` so the browser sets the multipart boundary header automatically (critical for PDF uploads!).
- **Decoupled 401 handling:** On HTTP `401` (except during `/auth/login`), clears the stored token and dispatches a custom DOM event `window.dispatchEvent(new Event('sentinel:unauthorized'))`. `AuthContext` listens for it and logs out cleanly without circular imports between `api.js` and `useAuth.jsx`.
- **Safe JSON parsing:** Reads `response.text()` first and wraps `JSON.parse()` in `try/catch` so plain-text server errors (like `502 Bad Gateway` or `Disallowed CORS origin`) never crash with an unhandled parse error.

### 2. Auth Flow & Route Protection (`hooks/useAuth.jsx`, `App.jsx`)
- On mount, if a token exists in `localStorage`, calls `GET /auth/me` to verify it is still valid before rendering protected routes.
- While verifying, `ProtectedRoute` renders a clean loading state (avoids flashing `/login` on page refresh).
- Unauthenticated users redirect via `<Navigate to="/login" replace />`.

### 3. Multi-Turn RAG Chat Workspace (`DisruptionIntelligencePage.jsx`)
- Two-tab sidebar: **Chats** (list, create, rename, delete persistent conversations) and **Docs** (upload PDF/MD/TXT or paste raw text, view indexing status).
- Supports deep-linking via URL query param (`?supplierId=...`) so clicking "Ask AI about this supplier" from a supplier page pre-selects context automatically.
- Auto-scrolls smoothly (`endRef.current?.scrollIntoView`) as messages arrive.
- Renders assistant responses safely via `react-markdown` + `remark-gfm` with custom Tailwind styling (no `dangerouslySetInnerHTML`, protecting against XSS).

### 4. Trustworthy AI UX (`FactVsModelBanner.jsx`, `ShapChart.jsx`)
- Visually distinguishes **verified historical facts** (SQL disruption logs, delivery records) from **probabilistic ML outputs** (disruption probability, SHAP attribution, forecasts).
- Every dashboard chart renders live PostgreSQL data via Recharts with explicit loading, empty, and error states (`StateViews.jsx`).

### 5. SPA Routing on Vercel (`frontend/vercel.json`)
```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```
- Prevents `404 Not Found` errors when refreshing client-side routes like `/suppliers/3` or `/disruptions`.
- Because this is a monorepo (`backend/` + `frontend/`), Vercel's **Root Directory** must be set to `frontend` (and **Application Preset** to `Vite`) so it finds `vercel.json` and `package.json`.

---

## Frontend Interview Questions
1. **Why omit `Content-Type` when uploading `FormData`?**
   - Setting `Content-Type: multipart/form-data` manually strips the `boundary=...` parameter, causing FastAPI to fail parsing the uploaded file.
2. **Why use a custom `sentinel:unauthorized` window event instead of importing `logout` in `api.js`?**
   - Keeps `api.js` pure/framework-agnostic, avoids circular imports with React Context, and automatically logs out any tab/view when a JWT expires.
3. **Why does `VITE_API_BASE_URL` need to be set *before* building on Vercel?**
   - Vite statically replaces `import.meta.env.VITE_*` at build time into the JS bundle — changing the env var later requires a rebuild/redeploy.
4. **How do you prevent XSS when rendering LLM Markdown output?**
   - Using `react-markdown` with custom JSX component renderers (which escapes raw HTML by default) instead of `dangerouslySetInnerHTML`.
