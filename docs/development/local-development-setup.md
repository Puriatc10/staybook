# Local Development Setup — StayBook

> **Status: NOTHING IS RUNNABLE YET.** This document describes the *planned* local environment for the implementation phase. There are no application projects, databases, schemas, migrations, commands, ports or containers to start during the repository bootstrap.
> **Source:** Assignment §2 p. 4 (stack free), §24 p. 24 (run guide deliverable); team stack proposals in [technology-stack.md](../decisions/technology-stack.md).
> **Related:** [Technology stack](../decisions/technology-stack.md) · [CI strategy](ci-strategy.md) · [Database design approach](../database/database-design-approach.md) · [Development guidelines](development-guidelines.md)

## 1. Current state (bootstrap phase)

| Item | Exists? | Notes |
|---|---|---|
| Backend project / code | **No** | Only `backend/src/.gitkeep`, `backend/tests/.gitkeep`, placeholder `backend/Dockerfile` |
| Frontend project / code | **No** | Only `frontend/src/.gitkeep`, `frontend/tests/.gitkeep`, placeholder `frontend/Dockerfile` |
| Database schema/migrations | **No** | Only empty folders with `.gitkeep`, placeholder `database/Dockerfile` |
| Docker Compose services | **No** | `docker-compose.yml` is comments only; **do not run it** |
| `.env` / config files | **No** | No secrets or environment files committed; future `.env.example` files will be added by teams |
| CI workflows | **No active ones** | Disabled templates in `.github/workflows/*.yml.disabled` |
| Package manifests / lockfiles | **No** | No `.csproj`, `package.json`, `pyproject.toml`, etc. |
| Demo accounts / seed data | **No** | Future Database team deliverable |

**Do not attempt `docker build` or `docker compose up` yet; the placeholders are deliberately non-executable.**

## 2. Prerequisites (to be confirmed after stack decisions)

Teams will confirm exact versions and write install steps into this document once decisions are accepted. Expected categories:

| Tool | Needed for | Proposed minimum / note |
|---|---|---|
| **Git** | Clone, branch, commit, PR | With GitHub account access; configure name/email |
| **A code editor** | All teams | VS Code / JetBrains / Rider / Visual Studio as appropriate |
| **Docker Engine + Compose** | Local PostgreSQL and (optionally) app services; parity with CI | Docker Desktop on Windows; confirm disk space before pulling large images; placeholder files are inert |
| **Database client** | DB work and inspection | `psql` (if PostgreSQL) or a GUI client (e.g. pgAdmin/DBeaver); depends on vendor decision |
| **Backend runtime** | Backend team | If Candidate A: Python 3.12+; if Candidate B: .NET SDK 10 LTS. Install/pin via the chosen stack's documented method. *(On some Windows setups the `dotnet` on PATH may be older than the installed .NET 10 SDK — verify the selected version.)* |
| **Frontend runtime** | Frontend team | Node.js LTS + package manager (npm/pnpm/yarn) if React/Vite is chosen; confirm registry access |
| **Browser** | Frontend/demo | Current Chrome/Firefox/Edge; test browser matrix per OQ-17 |
| **Test tooling** | All teams | Chosen per stack in Sprint 1 (e.g. pytest, xUnit, Vitest/Jest, Playwright); no decision yet |

## 3. Environment variables (names to be finalised by teams)

No environment file exists. Proposed categories the teams will define and document:

| Category | Example placeholder names (not final) | Notes |
|---|---|---|
| Application environment | `APP_ENV`, `APP_DEBUG` | `development`/`test`/`demo` values; never expose debug in demo |
| Database connection | `DATABASE_URL` or `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Local/test credentials only; secrets never committed |
| Backend secret | `SECRET_KEY` / token signing secret | Generated for local use; test value only in CI; never real production secret |
| Frontend → API base URL | `VITE_API_BASE_URL` (if Vite) or stack equivalent | Configured per environment; mock/proxy for local dev |
| CORS/CSRF origins | `CORS_ALLOWED_ORIGINS` or stack equivalent | Local frontend origin(s) only |
| Test database | Separate `DATABASE_URL` / schema per test run | Ephemeral/isolated; never share seeded dev DB across tests |

Rules: all real values live in untracked `.env`/secret stores; commit only `.env.example` templates (to be created by teams) with placeholder values; never put credentials in commands, screenshots or docs.

## 4. Planned local topology (proposal, not final)

Once implementation begins, a typical local run is expected to need:

1. **Database** — relational database instance (PostgreSQL suggested), created from migrations and seeded with sample data.
2. **Backend** — API process connected to that database using local env config.
3. **Frontend** — dev server or built static app calling the backend API.
4. Optional: Docker Compose wrapping the same services for a one-command demo/CI parity.

Ports, service names, database name and startup commands are **not assigned here**; each team will document defaults in this file and in the relevant README. Keep local defaults consistent across docs, Compose and CI templates.

## 5. What each team must add to make setup real

| Owner | Deliverable (future) | Target |
|---|---|---|
| **Database team** | Database engine decision; local run instructions (native or container); migration application from empty; seed script; reset/recreate instructions; test fixture instructions; DB role setup; sample env variables; verification queries | Sprint 1–2 |
| **Backend team** | Project scaffold and dependency manifest; `.env.example`; how to run API, lint/format, tests; how migrations are applied/owned; API base URL/port; CORS config; log/HTTP client notes; run instructions from a fresh clone | Sprint 2 |
| **Frontend team** | Project scaffold and manifest; `.env.example`; dev server/build/test commands; API base URL configuration; browser support; fonts/RTL notes (OQ-17); mock strategy until endpoints exist | Sprint 2 |
| **Project lead (with all teams)** | Replace comment-only Dockerfiles/Compose with working local setup **only after stacks and schema exist**; align ports/names with CI templates; ensure GitHub Actions/run guide consistency; verify fresh-clone setup | Sprints 2, 7 |
| **All** | Keep this file updated whenever commands/versions/env vars change; no undocumented setup steps | Every sprint |

## 6. Planned "fresh clone to running" checklist (to be filled in once commands exist)

The eventual setup guide must let a new member (and the instructor at defence) do all of this from a clone **without manual database edits**:

- [ ] Prerequisites installed (versions stated); Docker/DB available.
- [ ] Clone repository; create local env files from `.env.example`; values explained.
- [ ] Create/start the local database (container or native).
- [ ] Apply all migrations from an empty database (single documented command or compose startup).
- [ ] Load sample/demo seed data (deterministic; includes demo accounts for guest/host/admin — test-only credentials).
- [ ] Start backend; health/readiness check works.
- [ ] Start frontend; it reaches the backend through configured API URL.
- [ ] Log in as each role and complete one representative flow.
- [ ] Run the full test commands for backend, frontend and database.
- [ ] Reset database to clean state with documented steps.
- [ ] Stop services cleanly.
- [ ] Works on the team's OS (Windows; Unix notes if applicable); no hidden manual steps.

The final run guide must match the actual repository — verify commands by running them on a clean checkout before delivery (§24 p. 24).

## 7. Security and data notes

- Use only synthetic/demo data; no real customer/host data.
- Demo account passwords are test-only and documented as such; never reuse real passwords.
- `.env` files, database volumes/dumps and local data are ignored by `.gitignore`; verify before committing.
- Docker images should be lightweight; the shared workstation has limited free disk — avoid pulling multi-GB images unnecessarily and never delete another project's containers/volumes (e.g. keep existing unrelated database containers untouched).
- Do not expose local services to the public network; bind to localhost by default.
- No real bank/payment configuration is required or allowed for the academic system.

## 8. What this document intentionally does not contain

- No runnable commands, scripts or code for a stack that has not been chosen.
- No framework-specific setup steps (Django/ASP.NET/React) before team decisions.
- No committed secrets or real credentials.
- No claim that any setup step works — because no project exists yet.

When implementation starts, replace the placeholders in this document with verified, stack-specific instructions and link them from the root README.
