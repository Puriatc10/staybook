# StayBook

**StayBook** is the working name for an accommodation booking and management platform built as a university Database course project (7-member team). Hosts list accommodation units, guests search and book them, payments move through in-system wallets and an escrow account, and a system administrator oversees the platform.

> ## Phase: repository bootstrap only
>
> This repository is being prepared for implementation. It currently contains **documentation, collaboration templates, directory placeholders and non-executable DevOps placeholders only**.
>
> There is **no application code, no database schema, no migrations, no tests, no runnable containers and no active CI pipeline**. Technology choices are **proposals**, not decisions.

- [Original assignment (Persian PDF)](docs/project/original-assignment.pdf) — the authoritative source document (24 pages). All page/section citations in the docs refer to it.
- [Project overview](docs/project/overview.md) — scope, goals, stakeholders and boundaries.
- [Open questions](docs/requirements/open-questions.md) — unresolved ambiguities, including the sprint-count contradiction. **Read this before planning.**

## Current state

| Area | State |
|---|---|
| Assignment analysis & documentation | Created — baseline draft for team review |
| Requirements, rules & traceability | Created — no contradictions silently resolved |
| Backend / frontend / database implementation | **Not started** (explicitly out of scope for this phase) |
| Database design (ERD, tables, SQL) | **Not started** — analysis topics only |
| Dockerfiles and `docker-compose.yml` | Comment-only placeholders; not runnable |
| GitHub Actions | **No active workflow**; disabled templates + strategy only |
| Tech stack / architecture | Proposed for discussion; **not selected** |
| Git repository | Initialized on `main` with `origin` remote; initial bootstrap commit present |
| GitHub repository settings, labels & Project Board | **Not verified/applied by documentation**; checklists in [GitHub workflow](docs/development/git-workflow.md) and [CI strategy](docs/development/ci-strategy.md) |

## Repository layout

```text
staybook/
├── backend/                  # Backend team (3 members) — src/, tests/, Dockerfile placeholder
├── frontend/                 # Frontend team (2 members) — src/, tests/, Dockerfile placeholder
├── database/                 # Database team (2 members) — migrations/, scripts/, seeds/,
│                             #   views/, functions/, procedures/, triggers/, tests/
├── docs/
│   ├── project/              # Overview + original assignment PDF
│   ├── requirements/         # Functional, non-functional, business rules, traceability, open questions
│   ├── architecture/         # Glossary, conceptual domain model, architecture overview
│   ├── database/             # Design approach, normalization, transactions, indexing, team guidelines
│   ├── api/                  # API conventions (no endpoints defined yet)
│   ├── decisions/            # Technology stack proposal (status: Proposed)
│   ├── development/          # Workflow, guidelines, DoD, responsibilities, local setup, CI strategy
│   ├── testing/              # Testing strategy
│   └── planning/             # Roadmap (provisional, 7 sprints)
├── .github/
│   ├── ISSUE_TEMPLATE/       # Bug, feature request, technical task forms
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/            # README + *.yml.disabled templates (not executed)
├── docker-compose.yml        # Comment-only placeholder
├── .editorconfig
├── .gitattributes
└── .gitignore
```

## Documentation map

| Document | Purpose |
|---|---|
| [docs/project/overview.md](docs/project/overview.md) | What StayBook is, why it exists, who uses it, and what is in/out of scope |
| [docs/requirements/functional-requirements.md](docs/requirements/functional-requirements.md) | What the system must do, identified as `FR-xx` |
| [docs/requirements/non-functional-requirements.md](docs/requirements/non-functional-requirements.md) | Quality constraints and attributes (`NFR-xx`) |
| [docs/requirements/business-rules.md](docs/requirements/business-rules.md) | Invariants that must always hold (`BR-xx`) |
| [docs/requirements/requirements-traceability.md](docs/requirements/requirements-traceability.md) | Requirement → assignment source → sprint → rule matrix |
| [docs/requirements/open-questions.md](docs/requirements/open-questions.md) | Ambiguities, contradictions and decisions the team must make (`OQ-xx`) |
| [docs/architecture/domain-glossary.md](docs/architecture/domain-glossary.md) | Shared domain vocabulary (English + Persian terms) |
| [docs/architecture/conceptual-domain-model.md](docs/architecture/conceptual-domain-model.md) | Preliminary conceptual entities and relationships (not a database ERD) |
| [docs/architecture/architecture-overview.md](docs/architecture/architecture-overview.md) | Proposed Modular Monolith and team boundaries |
| [docs/database/database-design-approach.md](docs/database/database-design-approach.md) | How the database team will approach design and what it must own |
| [docs/database/normalization-strategy.md](docs/database/normalization-strategy.md) | Normalization targets, risks and how exceptions will be justified |
| [docs/database/transaction-and-concurrency.md](docs/database/transaction-and-concurrency.md) | Atomic operations, concurrency hazards, idempotency and test scenarios |
| [docs/database/indexing-strategy.md](docs/database/indexing-strategy.md) | Query workload, candidate index rationale and measurement approach |
| [docs/database/database-team-guidelines.md](docs/database/database-team-guidelines.md) | Ownership, conventions, change workflow and DB review checklist |
| [docs/api/api-guidelines.md](docs/api/api-guidelines.md) | REST, validation, errors, pagination, auth and versioning conventions |
| [docs/decisions/technology-stack.md](docs/decisions/technology-stack.md) | Candidate stacks and trade-offs; all statuses `Proposed` |
| [docs/development/git-workflow.md](docs/development/git-workflow.md) | GitHub collaboration conventions: issues, branch naming, commits, labels, PRs, reviews and the StayBook Project Board |
| [docs/development/development-guidelines.md](docs/development/development-guidelines.md) | Cross-team engineering rules and contract-first practices |
| [docs/development/definition-of-done.md](docs/development/definition-of-done.md) | Definition of Ready and Definition of Done |
| [docs/development/team-responsibilities.md](docs/development/team-responsibilities.md) | Team ownership, dependencies and project management (no individual names) |
| [docs/development/local-development-setup.md](docs/development/local-development-setup.md) | What will be needed later; no runnable setup exists yet |
| [docs/development/ci-strategy.md](docs/development/ci-strategy.md) | Future pipeline responsibilities, activation rules and manual GitHub settings |
| [docs/testing/testing-strategy.md](docs/testing/testing-strategy.md) | Planned test levels, critical scenarios, test data and CI gates |
| [docs/planning/roadmap.md](docs/planning/roadmap.md) | Provisional 7-sprint roadmap derived from assignment §21 |

## Team organisation

| Team | Members | Scope |
|---|---:|---|
| Backend | 3 | API, services, business logic, auth, integration, backend tests |
| Frontend | 2 | Guest, host and admin panels; API client; UI tests |
| Database | 2 | Schema, constraints, transactions, indexes, views/routines, migrations, DB tests |
| Project lead | (also leads Backend) | Coordination, cross-team decisions, GitHub settings, roadmap |

No individual names are assigned in the documentation; see [team responsibilities](docs/development/team-responsibilities.md).

## How to contribute (from the implementation phase onward)

1. Read the assignment and the relevant requirement/rule IDs before starting.
2. Register every task as a GitHub Issue before implementation, using the provided template. Include a clear title, description, acceptance criteria, links to `FR`/`BR`/`OQ` IDs, and at least one `team:*`, one `type:*` and one `priority:*` label. Issues are the official source of truth for task definition and tracking.
3. Create a branch from `main` using `<type>/<team>/<issue-number>-<short-description>` — for example `feature/backend/12-user-auth`, `feature/frontend/15-search-page`, `feature/database/18-booking-schema`, `fix/backend/21-date-validation` or `docs/cross-team/25-api-guidelines`. Types: `feature`, `fix`, `docs`; teams: `backend`, `frontend`, `database`, `cross-team`.
4. Commit using Conventional Commits with an optional scope (for example `feat(backend): add user registration`), push the branch, and open a pull request targeting `main`. Complete the PR template and link the Issue (`Closes #…` / `Refs #…`).
5. Obtain at least one approval from another team member, resolve all review conversations, and merge using **Squash Merge**. Do not approve your own PR; changes affecting multiple teams should be reviewed by relevant team members.
6. Do not push directly to `main`. Do not commit secrets or environment files.
7. Update the docs when behaviour, schema, API or decisions change. Track status on the StayBook Project Board (`Backlog → Todo → In Progress → Review → Done`); status is not represented by labels.

Full GitHub collaboration conventions: [GitHub collaboration and Git workflow](docs/development/git-workflow.md) · [development guidelines](docs/development/development-guidelines.md).

## Ground rules

- The assignment leaves architecture, language, framework and SQL database vendor free. **Nothing in this repo is an accepted technical decision** until the team records it in `docs/decisions/` with status `Accepted`.
- Database integrity is a first-class requirement: business rules, transactions and access control must be enforced in the database as far as possible ([assignment §2](docs/project/original-assignment.pdf), page 4).
- All amounts are in **Toman**. All sensitive operations are **atomic**.
- No real bank gateway, no bank settlement request for hosts, and no "waiting for payment" booking state.
- Unresolved items live in [open questions](docs/requirements/open-questions.md), not in silent assumptions.

## Immediate next steps

1. Project lead reads and triages [open questions](docs/requirements/open-questions.md); resolve `OQ-01` (sprint count) with the instructor.
2. Each team reviews the [technology stack proposals](docs/decisions/technology-stack.md) and records its own decision.
3. Review and approve the [architecture proposal](docs/architecture/architecture-overview.md) and the [conceptual domain model](docs/architecture/conceptual-domain-model.md).
4. Configure GitHub branch protection, labels, the StayBook Project Board and repository settings manually (checklists in [GitHub workflow](docs/development/git-workflow.md) and [CI strategy](docs/development/ci-strategy.md)); nothing is applied by these docs.
5. Only then start Sprint 1 from the [roadmap](docs/planning/roadmap.md).
