# Technology Stack — Proposals Only

> **Status: PROPOSED — no technology stack has been selected.** Each team owns its choice and must record it in this folder with an explicit status before implementation.
> **Source:** Assignment §1 p. 3 says the document deliberately suggests no technical method; §2 p. 4 leaves language, framework, library and SQL database vendor free (database must be relational SQL). Team organisation: Backend 3, Frontend 2, Database 2.
> **Related:** [Architecture overview](../architecture/architecture-overview.md) · [Database design approach](../database/database-design-approach.md) · [CI strategy](../development/ci-strategy.md) · [Local development setup](../development/local-development-setup.md)

## 1. What this document is — and is not

This is a **discussion aid**. It lists candidate stacks so each team can compare options and decide quickly. Nothing here is implemented, scaffolded or accepted. There are no `.csproj`, `.sln`, `package.json`, `pyproject.toml`, `requirements.txt`, Django project, .NET solution or React project in this repository.

The assignment's original instruction forbids premature implementation; it also leaves technology choices open because the database design and correct operation are what is graded.

## 2. Evaluation criteria

Each team should judge candidates on:

1. **Team familiarity and learning value** — 7 members, short sprints (count disputed, OQ-01).
2. **Fit with database-centred requirements** — strong transaction support, easy parameterised SQL, ability to work with DB-owned constraints/views/procedures, ORM SQL visibility (bonus criterion §22 p. 22).
3. **Speed of delivery** — auth, admin, validation, testing and migrations without over-engineering.
4. **Integration simplicity** — REST/JSON with the frontend; one database.
5. **Local/demo feasibility** — Docker and GitHub Actions support; can run on a student laptop.
6. **Long-term support/version stability** — pin versions later; prefer versions supported for the project duration.
7. **No licence cost** — all candidates below are open source/free for this project; no paid services required.

## 3. Candidate baselines

Two coherent baselines are offered. Teams may also mix: for example, Backend chooses Django while Frontend keeps React; the database choice is independent but should be agreed with all teams.

| Area | Candidate A — Python-first | Candidate B — .NET-first | Other options allowed by assignment |
|---|---|---|---|
| Backend | **Django + Django REST Framework** (Python 3.12+) | **ASP.NET Core / C#** on **.NET 10 LTS** | Any backend language/framework |
| ORM / data access | Django ORM (with raw SQL where needed) | Entity Framework Core | Any ORM or query layer; raw SQL allowed |
| Database | **PostgreSQL** (suggested) | **PostgreSQL** (suggested) | MySQL, SQL Server, Oracle, any relational SQL database |
| Frontend | **React + TypeScript + Vite** | **React + TypeScript + Vite** | Vue, Angular, Svelte, plain TypeScript, server-rendered pages |
| Containers | Docker + Docker Compose (placeholders exist) | same | Any container/runtime tooling |
| Version control | Git + GitHub | same | — |
| CI | GitHub Actions (foundation only) | same | — |

> Two coherent candidate baselines follow. **Neither is selected**; each team remains free to propose another option permitted by the assignment.

## 4. Technology notes

For each area: purpose, reason for consideration, advantages, limitations, compatibility, status.

### 4.1 Backend — Candidate A: Django + Django REST Framework

- **Purpose:** Build the REST API, authentication, role-based panels' backend, business orchestration and admin tooling.
- **Reason for consideration:** Python's readability and Django's "batteries included" admin/auth/ORM make it fast for small teams; DRF gives serializers/validation and browsable API; very large community and examples.
- **Advantages:** Rapid scaffolding; built-in auth/permissions/admin supports the three-role admin panel early; ORM with migrations; strong PostgreSQL support; pytest ecosystem; easy to explain business logic in defence.
- **Potential limitations:** ORM-generated migrations can conflict with a DB-team-owned schema — migration ownership must be agreed and reviewed; heavy "magic" can hide generated SQL (bonus criterion expects SQL awareness); less explicit modular boundaries unless discipline is applied; async/sync model is fine here, no issue.
- **Compatibility:** Works with PostgreSQL/MySQL/SQL Server (vendor-supported backends); frontend consumes JSON REST; Docker and GitHub Actions have mature official images/actions; runs natively on Windows/Linux.
- **Status:** **Proposed** — not accepted.

### 4.2 Backend — Candidate B: ASP.NET Core / C# (.NET 10 LTS)

- **Purpose:** Build the REST API, authentication/authorization, business orchestration and backend services.
- **Reason for consideration:** Strong static typing, mature web framework, first-class dependency injection and testing; good fit if the Backend team already knows C#; long-term support release.
- **Advantages:** Performance; explicit architecture/DI; strong tooling in Visual Studio/Rider/VS Code; EF Core integrates well with relational databases; built-in auth/authorization and model validation; excellent documentation.
- **Potential limitations:** More ceremony/boilerplate for a small project; team must be comfortable with C# and the .NET toolchain; EF Core migrations vs DB-owned schema requires the same coordination; on some Windows setups the `dotnet` on PATH may be older than a newly installed .NET 10 SDK — verify the toolchain before committing to .NET 10.
- **Compatibility:** Works with PostgreSQL via Npgsql/EF Core; Docker images and GitHub Actions supported; Windows/Linux/macOS development.
- **Status:** **Proposed** — not accepted.

### 4.3 ORM / data access — Django ORM or Entity Framework Core

- **Purpose:** Map domain objects to relational tables, run queries, manage schema migrations.
- **Reason for consideration:** Both are mature, well-documented ORMs for their stacks. The assignment's bonus criterion (§22 p. 22) rewards using an ORM properly **and knowing the SQL it generates**, so the ORM is acceptable only with SQL awareness.
- **Advantages:** Less repetitive CRUD, parameterised queries, relationship handling, migration tooling, integration with their frameworks.
- **Potential limitations:** Schema ownership conflict between Database team and ORM migration generator (must decide one migration history); lazy loading/N+1 traps; generated SQL may not use indexes or may bypass intended constraints; complex pricing/availability logic often needs hand-written SQL/views/procedures; some database-level features (exclusion constraints, triggers, stored procedures) need raw SQL.
- **Compatibility:** Django ORM is designed for Django + supported relational DBs; EF Core supports PostgreSQL via a provider. Both can call raw SQL/views.
- **Status:** **Proposed** — not accepted. Open decision: who owns migrations (see [database team guidelines](../database/database-team-guidelines.md) §6). Recommendation for discussion: Database team owns/approves schema; ORM migrations are reviewed or replaced by DB-authored migrations.

### 4.4 Database — PostgreSQL (suggested; vendor not selected)

- **Purpose:** Persistent relational store enforcing schema, constraints, transactions, concurrency, views, routines and privileges.
- **Reason for consideration:** Strong relational integrity features (foreign keys, check/unique constraints, transactional DDL, strong concurrency control), excellent documentation, easy local Docker image, widely used with both Django and .NET/EF Core. It suits the assignment's heavy database emphasis.
- **Advantages:** Robust ACID transactions and isolation levels; rich constraints/indexing (including expression/partial indexes and range/exclusion support where needed for overlap prevention); stored procedures/functions/triggers/views; role-based privileges (`GRANT`/`REVOKE`); `EXPLAIN ANALYZE`; active community; free/open source.
- **Potential limitations:** Some team members may be more familiar with MySQL/SQL Server; ORM features differ (e.g. Django/EF provider details for advanced constraints); Docker Desktop on machines with limited free disk space needs care; a hosted database is not needed.
- **Compatibility:** Official Docker image; works with Django/DRF, EF Core/Npgsql, Node/React tooling; GitHub Actions service containers; Windows/Linux.
- **Alternatives allowed by assignment:** MySQL, SQL Server (including free editions), Oracle, MariaDB, SQLite (SQLite is relational SQL but may be too weak for required concurrency/server roles — DB team to judge). **The Database team decides**; document the choice and confirm all required features (transactions, constraints, roles, views, routines) are available.
- **Status:** **Proposed** — not accepted.

### 4.5 Frontend — React + TypeScript + Vite

- **Purpose:** Build the guest, host and administrator web panels and consume the REST API.
- **Reason for consideration:** Mature ecosystem, TypeScript safety for API contracts, fast dev server/build with Vite, large pool of examples for forms/tables/charts; frontend team of 2 can share components across panels.
- **Advantages:** Component model fits the three role panels and reusable UI; TypeScript helps keep API enums/fields consistent; Vite gives fast local feedback and a simple build; testing and linting ecosystems are mature; no backend lock-in.
- **Potential limitations:** State management/routing choices can sprawl; Persian RTL/i18n and date handling need deliberate setup (OQ-17); Node/npm installs have had network/registry issues on the project machine (fallback mirror known); native builds can fail on Windows for some packages (prefer pure-JS dependencies if a native build fails); SPA needs API-first development with mock data until endpoints exist.
- **Compatibility:** Works with any REST backend; builds static assets served by a web server or container; cross-platform; Docker and GitHub Actions support.
- **Alternatives:** Vue, Angular, Svelte, Next.js, server-rendered Django templates with HTMX/vanilla JS — permitted by the assignment. The frontend team selects.
- **Status:** **Proposed** — not accepted.

### 4.6 Containers — Docker + Compose

- **Purpose:** Reproducible local/dev/demo environment for the backend, frontend and database (future); align with CI.
- **Reason for consideration:** Team works on Windows machines and needs consistent database/runtime versions; Compose can start the stack for demos and integration tests; CI can reuse images/service containers.
- **Advantages:** Consistent environments; easy PostgreSQL service for tests; matches GitHub Actions Ubuntu runners; clear service boundaries for future deployment.
- **Potential limitations:** Development machines may have limited free disk space — multi-GB images must be chosen carefully; Docker Desktop/WSL pause/resume issues; no need to containerise everything for development; empty placeholders are intentionally non-runnable at bootstrap; team learning curve.
- **Compatibility:** Backend/frontend/database choices all work with Docker; GitHub Actions provides Ubuntu runners; local Docker Desktop needs enough disk/memory.
- **Status:** **Proposed** — placeholder files only (`backend/Dockerfile`, `frontend/Dockerfile`, `database/Dockerfile`, `docker-compose.yml`); no images or services exist.

### 4.7 Version control — Git + GitHub

- **Purpose:** Source control, collaboration, issues, pull requests, reviews and milestones.
- **Reason for consideration:** Required/suggested by the project brief and repository templates; supports teams, branch protection and standard workflows; the repository is hosted on GitHub.
- **Advantages:** Branch-based collaboration; PR review; issues/match; Actions integration; free for academic/private use; familiar.
- **Potential limitations:** Requires discipline (short branches, no direct pushes to `main`, reviews); teammates need GitHub accounts/permissions; Windows line-endings/credentials need care (`.gitattributes`, credential manager); repository settings/labels are not verified by these docs.
- **Compatibility:** Universal.
- **Status:** **Proposed/practice** — Git repository initialized on `main` with an `origin` remote and an initial bootstrap commit; GitHub settings/labels/Project Board are not verified by these docs.

### 4.8 CI — GitHub Actions

- **Purpose:** Automate checks/builds/tests for backend, frontend and database once projects exist.
- **Reason for consideration:** Native to GitHub; matrix/service-container support (PostgreSQL for DB tests); free minutes sufficient for a course project; no extra server to host.
- **Advantages:** YAML workflows next to code; PR status checks can gate merges; supports path filters per team; artifacts and test summaries; broad community actions.
- **Potential limitations:** Repository must be on GitHub with Actions enabled; secrets management and branch-protection setup are manual; pipelines must not be activated before teams fill the templates; workflow maintenance across three stacks; no active workflows at bootstrap.
- **Compatibility:** Supports Django/Python, .NET, Node/React and PostgreSQL service containers on ubuntu-latest; Windows runners available if needed (use Ubuntu for cost/speed).
- **Status:** **Proposed** — only disabled templates (`*.yml.disabled`) and documentation exist; no active pipeline.

### 4.9 API style — REST/JSON

- **Purpose:** Contract between frontend and backend.
- **Status:** **Proposed** in [API guidelines](../api/api-guidelines.md); strongly aligned with the assignment but not mandated. GraphQL or RPC would also be possible; REST is recommended for simplicity and team familiarity.

## 5. Compatibility notes

| Combination | Assessment |
|---|---|
| Django + PostgreSQL | Excellent; mature driver, full constraint/transaction support. |
| ASP.NET Core + EF Core + PostgreSQL | Good; Npgsql provider; verify advanced constraint/trigger support and raw SQL usage. |
| Django + MySQL | Supported; verify database features needed (roles, procedures, constraints) before choosing. MySQL instead of PostgreSQL is allowed. |
| Any backend + React/TS/Vite + REST | No known blockers; CORS and auth configuration need agreement. |
| Any stack + Docker Compose | Supported; keep images lightweight due to disk constraints. |
| Any stack + GitHub Actions | Supported; active workflows only after teams fill the templates and project lead enables branch protection. |
| Windows dev machines | All candidates run on Windows; some setups have an older `dotnet` on PATH than the installed SDK — verify before selecting .NET 10. Native npm builds may fail on Windows for some packages; prefer pure-JS alternatives or verify the build early. |
| Persian RTL UI | All frontend candidates support it; extra setup needed for fonts, direction and date formatting (OQ-17). |

## 6. Recommendation without deciding

If a starting point is needed for discussion (not a decision): **Django + Django REST Framework + PostgreSQL + React/TypeScript/Vite** is a pragmatic baseline for a three-person backend, two-person frontend and database-centred course project: fast to build, easy to demo, strong DB integration, and easy to find help. The .NET/EF Core stack is a valid alternative if the Backend team already knows C#. **No recommendation is binding**; each team must weigh familiarity and interest.

## 7. How teams will decide (proposal)

1. Each team discusses options against §2 and the assignment; check the environment/version availability during Sprint 1.
2. Each team records its decision in `docs/decisions/` using the template below; the project lead ensures choices are compatible (API, database driver, container/CI).
3. Decisions are **Proposed** until reviewed by affected teams; then **Accepted**. Rejected options can be listed in the same record.
4. After acceptance, teams pin versions in their own manifests and update [local development setup](../development/local-development-setup.md) and CI templates.
5. No implementation scaffolding before decisions are accepted and Sprint 1 starts.

### Decision-record template (proposal)

```text
# Decision: <technology area>
- Status: Proposed | Accepted | Rejected
- Date: YYYY-MM-DD
- Owner / team: ...
- Context: ...
- Options considered: ... (with advantages/limitations)
- Decision: ...
- Consequences / trade-offs: ...
- Compatibility and migration notes: ...
```

## 8. Current status summary

| Area | Candidate | Status |
|---|---|---|
| Backend | Django + DRF (Python) | **Proposed** |
| Backend | ASP.NET Core / C# (.NET 10 LTS) | **Proposed** |
| ORM | Django ORM or EF Core | **Proposed** |
| Database | PostgreSQL (alternatives allowed) | **Proposed** |
| Frontend | React + TypeScript + Vite (alternatives allowed) | **Proposed** |
| Containers | Docker + Compose | **Proposed** (empty placeholders only) |
| Version control | Git + GitHub | **Proposed / repository in use** (GitHub remote configured; settings not verified) |
| CI | GitHub Actions | **Proposed** (disabled templates only) |
| API style | REST / JSON | **Proposed** |
| Accepted stack decisions | — | **None** |

No technology has been installed, initialised or configured into a runnable project in this phase.
