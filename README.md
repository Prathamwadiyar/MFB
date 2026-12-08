# ReLoop Belagavi

**Circular-Materials Marketplace for Industrial By-Products**

ReLoop Belagavi connects industrial suppliers of recoverable by-products with buyers looking for secondary raw materials. Suppliers list available material, buyers post requirements, and both sides negotiate, exchange, ship, and trace material through to verified diversion.

---

## Key Capabilities

- **Material Marketplace** — Browse, filter, and search recoverable industrial by-products with structured specifications, pricing, and availability.
- **Buyer Requirements** — Buyers publish material requirements so suppliers can respond directly.
- **Negotiation & Offers** — Structured offer/counter-offer workflow with status tracking.
- **Orders, Logistics & Traceability** — End-to-end order lifecycle from acceptance to dispatch, delivery, and verified diversion.
- **Role-Based Access & Multi-Tenancy** — Organization-scoped data access, reviewer workflows, and JWT/dev/Supabase authentication modes.
- **Observability & Readiness** — Health checks, structured logging, Prometheus metrics, and Alembic database migrations.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4, GSAP, Motion, TanStack Query, Zustand, React Router, Radix UI |
| **Backend** | FastAPI, SQLAlchemy 2.0, Alembic, PostgreSQL 16 (`psycopg`), Pydantic v2, PyJWT, Prometheus Client |
| **Testing & QA** | Vitest + Testing Library (Frontend), Pytest + Ruff (Backend), Playwright (End-to-End) |

---

## Repository Layout

```text
src/                      React 19 + TypeScript frontend (Vite, Tailwind, GSAP landing & app)
public/                   Static assets served by Vite (including Background frames/ for scroll canvas)
assets_archive/           Archived raw/reference media kept out of the root directory
e2e/                      Playwright end-to-end supplier -> buyer journeys
backend/                  FastAPI service, SQLAlchemy models, Alembic migrations, pytest suite
docs/                     Architecture, deployment, operations, handover, and contract matrix docs
scripts/                  OpenAPI -> TypeScript type generation
.github/                  CI workflows (lint, tests, build, contract drift, migrations, E2E)
```

---

## Local Development

### Prerequisites

- **Node.js** 22+
- **Python** 3.11+
- **PostgreSQL** 16+

### 1. Backend Setup

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\pip install -e ".[dev]"
# macOS / Linux
# .venv/bin/pip install -e ".[dev]"

cp .env.example .env
alembic upgrade head

# Start API server
.venv\Scripts\python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

> **Note:** Install backend dependencies from `pyproject.toml` (`pip install -e ".[dev]"`).

### 2. Frontend Setup

In a second terminal from the repository root:

```bash
cp .env.example .env
npm install
npm run dev
```

Open **http://127.0.0.1:5173** in your browser.
Interactive API documentation is available at **http://127.0.0.1:8000/docs**.

Local sign-in uses the dev auth driver (`VITE_AUTH_MODE=dev`, `AUTH_MODE=dev`) so no password is required locally and tokens are minted by the API. Supabase is used in staging and production.

---

## Verification & Testing

### Frontend

```bash
npm run typecheck    # TypeScript check (tsc --noEmit)
npm test             # Vitest unit & component tests
npm run build        # Production build to dist/
```

### Backend

```bash
cd backend
python -m ruff check .   # Lint check
python -m pytest         # Backend test suite
```

### End-to-End (Playwright)

Requires PostgreSQL running (defaults to `postgresql+psycopg://reloop:reloop@127.0.0.1:5432/reloop` or `E2E_DATABASE_URL`) and `backend/.venv` (or `E2E_PYTHON=python`):

```bash
npm run e2e
```

### Regenerating API Types

After modifying backend Pydantic schemas or routes:

```bash
cd backend && python scripts/export_openapi.py && cd .. && npm run types:api
```

---

## Documentation

| Document | Purpose |
| --- | --- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Components, data flow, tenancy, and trust boundaries |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Environments, secrets, first deploy, migrations, and rollback |
| [docs/OPERATIONS.md](docs/OPERATIONS.md) | Monitoring, alerting, backups, restore, and incident response |
| [docs/HANDOVER.md](docs/HANDOVER.md) | Ownership transfer checklist and live walkthrough |
| [docs/PRODUCTION_READINESS.md](docs/PRODUCTION_READINESS.md) | Verified items, blockers, and known limitations |
| [docs/CONTRACT_MATRIX.md](docs/CONTRACT_MATRIX.md) | Frontend page to API endpoints and states |
| [docs/STAGING_REPORT.md](docs/STAGING_REPORT.md) | Staging gate verification results |
| [backend/docs/API_CONTRACT.md](backend/docs/API_CONTRACT.md) | Request/response contract per endpoint |
| [backend/docs/ER_DIAGRAM.md](backend/docs/ER_DIAGRAM.md) | Entity relationship diagram and schema notes |
| [backend/docs/Reloop-API.postman_collection.json](backend/docs/Reloop-API.postman_collection.json) | Importable Postman API collection |

---

## Deployment & Status

Staging has been validated end to end (see [docs/STAGING_REPORT.md](docs/STAGING_REPORT.md)). Production deployment is prepared with Docker, Vercel, Netlify, and Alembic configurations; see [docs/PRODUCTION_READINESS.md](docs/PRODUCTION_READINESS.md) for the remaining provider/credential checklist.
