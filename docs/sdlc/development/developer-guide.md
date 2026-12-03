# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `7afcafa` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
This repository is a generated full-stack scaffold called "simple note pad": a Vite + React 19 single-page frontend with approved, reviewed screens running on seeded sample data, paired with a FastAPI backend that currently exposes only a health check and a minimal auth flow (login/me), with all other routes present as typed stubs awaiting implementation. The backend uses SQLAlchemy models with Alembic migrations (SQLite by default locally, PostgreSQL in deployment/tests), and the frontend talks to it through a generated openapi-fetch client.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for Vite 6 / React 19 frontend tooling)
- Python 3.12 (matches backend/Dockerfile base image)
- pip
- PostgreSQL 16 (required for backend pytest per TESTING.md; not needed for local dev since SQLite is the default)
- Docker and Docker Compose (to run the bundled Postgres service in docker-compose.yml)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository.
2. Copy .env.example to .env and fill in any required values.
3. cd backend && pip install -r requirements.txt
4. (Optional) Run `docker-compose up -d` from the repo root to start the PostgreSQL 16 service defined in docker-compose.yml if you want to point DATABASE_URL at Postgres instead of the SQLite default.
5. cd frontend && npm install
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| backend dev | `cd backend && uvicorn app.main:app --reload` | Runs the FastAPI app locally; on startup it runs Alembic migrations and seeds initial users (app/seed.py). |
| frontend dev | `cd frontend && npm run dev` | Starts the Vite dev server for the React SPA. |
| db up | `docker-compose up -d` | Starts the PostgreSQL 16 container defined in docker-compose.yml. |
| frontend build | `cd frontend && npm run build` | Bundles the frontend with Vite (does not run tsc typechecking). |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `backend/` | FastAPI service: app code, Alembic migrations, tests, Dockerfile. |
| `backend/app/` | Application package: main.py (entrypoint), models.py, schemas.py, auth.py, database.py, seed.py, routers/. |
| `backend/alembic/` | Alembic migration environment and versioned migration scripts. |
| `backend/tests/` | Pytest unit and integration tests (e.g. auth, health). |
| `backend/scripts/` | Utility scripts: export_openapi.py (generates OpenAPI spec for the frontend client), smoke.py. |
| `frontend/` | Vite + React 19 single-page app. |
| `frontend/src/` | App source: api client (api/), shared lib (lib/), styles, entrypoint main.tsx. |
| `frontend/e2e/` | Playwright end-to-end acceptance tests. |
| `.devcontainer/` | Devcontainer configuration for a consistent development environment. |
| `docker-compose.yml` | Defines the local PostgreSQL 16 service used by the backend. |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend schemas use a shared ApiModel base so JSON request/response bodies are camelCase (app/api_model.py, schemas.py).
- Routers are organized one per architecture component that owns endpoints (backend/app/routers/).
- Unimplemented routes return a typed StubResponse (status 'not_implemented') rather than raising, keeping the service startable and its OpenAPI document complete.
- Database schema is managed exclusively via Alembic migrations, never via create_all; the app runs `alembic upgrade head` on startup (app/main.py).
- DATABASE_URL env var selects the database; defaults to local SQLite, overridden for Postgres in tests/deployment (backend/app/database.py).
- CORS allowed origins are controlled via the ALLOWED_ORIGINS env var, defaulting to the local Vite dev server origins.
- Frontend API calls go exclusively through the generated client in src/api/client.ts (via `npm run gen:api`), never raw fetch.
- Session auth token is stored in localStorage and sent as a bearer token ahead of the shared project bearer (frontend/src/lib/api.ts).
- Backend linting/formatting via ruff (ruff.toml); frontend via ESLint (eslint.config.js) and Prettier (.prettierrc).
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend tests | `cd backend && pytest` | Runs unit and integration tests; requires PostgreSQL per TESTING.md. Writes JUnit XML to reports/junit/pytest.xml. |
| backend lint | `cd backend && ruff check .` | Lints the backend Python code. |
| backend format check | `cd backend && ruff format .` | Formats backend Python code with ruff. |
| frontend unit tests | `cd frontend && npm test` | Runs Vitest component tests beside the components they cover; writes JUnit XML to reports/junit/vitest.xml. |
| frontend lint | `cd frontend && npm run lint` | Runs ESLint over the frontend app. |
| frontend e2e install | `cd frontend && npm run test:e2e:install` | Installs the Chromium browser needed for Playwright. |
| frontend e2e | `cd frontend && npm run test:e2e` | Runs Playwright acceptance tests from e2e/; boots backend and frontend locally unless E2E_BASE_URL is set. |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend fails to start with an error about alembic.ini being missing. | Ensure alembic.ini and the alembic/ directory sit beside backend/app/ (the Dockerfile copies both); do not remove them when deploying. |
| Frontend cannot reach the API due to CORS errors in the browser console. | Set the ALLOWED_ORIGINS environment variable on the backend to include the frontend's origin (comma-separated), or run the frontend on the default dev origins (http://localhost:5173 / http://127.0.0.1:5173). |
| `pytest` fails or cannot connect to a database. | Point DATABASE_URL at a running PostgreSQL 16 instance before running backend tests, per TESTING.md; use `docker-compose up -d` to start the bundled Postgres service. |
| `npm run build` succeeds but the app doesn't actually typecheck cleanly. | Run `npm run typecheck` (tsc --noEmit) separately; build does not typecheck by design. |
| Playwright e2e tests fail to launch Chromium. | Run `npm run test:e2e:install` first to fetch the Chromium browser binary. |
<!-- sdlc:auto:end troubleshooting -->
