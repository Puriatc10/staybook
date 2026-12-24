# CI Strategy and GitHub Settings — StayBook

> **Status: FOUNDATION ONLY — no active CI; repository settings are manual and not verified by this document.** The repository contains **no executed workflow**: only disabled templates (`*.yml.disabled`) and this strategy. All GitHub settings below are manual; this documentation update does not change or verify them.
> **Source:** Project brief (GitHub CI foundation to be improved by each team); Assignment §24 p. 24 (integrated, reproducible delivery). The assignment itself does not mandate CI; this is an engineering proposal.
> **Related:** [Git workflow](git-workflow.md) · [Testing strategy](../testing/testing-strategy.md) · [Technology stack](../decisions/technology-stack.md) · [Local development setup](local-development-setup.md)

## 1. Current state

| Item | State |
|---|---|
| Active GitHub Actions workflows | **None** |
| Disabled templates | `.github/workflows/backend-ci.yml.disabled`, `frontend-ci.yml.disabled`, `database-ci.yml.disabled` |
| Workflow directory README | `.github/workflows/README.md` explains activation rules |
| Repository remote | `origin` configured on GitHub; GitHub settings, labels, Project Board and protection rules are not verified/applied by this documentation update |
| Backend/frontend/database projects | Do not exist yet; pipelines cannot run meaningful builds/tests |
| Secrets/environments | None |

**Do not rename a `.disabled` file to `.yml` until the owning team has filled the placeholders and verified the steps locally.** Even then, activation goes through a reviewed PR and project-lead approval.

## 2. Pipeline architecture overview

| Workflow (future) | Owner | Path triggers (proposed) | Core checks (filled after stack choice) | Status |
|---|---|---|---|---|
| **Backend CI** | Backend (3) | `backend/**`, shared contract files, own workflow | lint/format → build/type check → unit tests → integration tests with ephemeral DB → API contract check (when exists) | Template only (`backend-ci.yml.disabled`) |
| **Frontend CI** | Frontend (2) | `frontend/**`, own workflow, API contract file | install from lockfile → lint → type-check → unit/component tests → build | Template only (`frontend-ci.yml.disabled`) |
| **Database CI** | Database (2) | `database/**`, migration/seed paths, own workflow | start ephemeral DB → apply migrations from empty → seed → constraint tests → transaction/concurrency tests → schema/privilege checks → key query plans | Template only (`database-ci.yml.disabled`) |
| **Integration / E2E** (future, no template yet) | Cross-team (lead coordinates) | PRs touching API/UI/DB/seed, nightly, manual | compose stack, seed, start services, smoke + §24 critical scenarios (booking, insufficient balance, concurrent booking, cancellation windows, duplicate refund, reports) | Not created — add after apps exist |
| **Docs checks** (optional, future) | Project lead/docs | `docs/**`, `README.md`, templates | Markdown links/anchors, YAML template validation, doc build if any | Not created |

All pipelines use `ubuntu-latest` runners (cheaper/faster than Windows; add a Windows matrix only if the application genuinely differs by OS). No deployment pipeline is required for the academic project.

## 3. Disabled templates — contents and activation

Each `.disabled` file is **inert** because GitHub Actions only executes `.yml`/`.yaml` files directly inside `.github/workflows/`. The templates currently:

- define an owner, trigger suggestions, permissions (`contents: read`), and a harmless placeholder step (`echo "… template — not active"`);
- contain **TODO comments** listing the steps the owning team must implement;
- never include real secrets, deployment steps or destructive commands.

**Activation procedure (per team, later):**

1. Stack decision accepted; project scaffold exists in the owning directory.
2. Team replaces TODO placeholders with verified commands and pins the runtime version(s).
3. Test the commands locally, ideally using the same database service version as CI.
4. Rename `backend-ci.yml.disabled` → `backend-ci.yml` (or choose the final workflow filename) in a PR; fill the PR template with CI plan/evidence.
5. Project lead adds the workflow's job/check as a **required status check** only after it has run successfully on a PR; updates branch protection manually.
6. Update this document's status table and [local setup](local-development-setup.md) if environment assumptions change.

**Do not** activate all three workflows before their projects exist; failing/no-op required checks would block merges. Teams can enable independently.

## 4. Detailed pipeline responsibilities

### 4.1 Backend pipeline

- **Triggers:** pull requests (opened/synchronised/reopened) and pushes to `main` touching `backend/**`, the API contract file(s), or its own workflow; `workflow_dispatch` for manual runs. Path filters avoid running backend CI for docs-only PRs.
- **Runtime setup:** pin the language/SDK version (`.python-version`/`global.json`/`setup-node` as applicable) after the stack is chosen.
- **Dependency install** from the committed lockfile; cache dependencies keyed by lockfile hash.
- **Static checks:** format/lint, type-checking/static analysis as supported by the stack.
- **Build:** compile/package without relying on local machine state.
- **Unit tests:** fast, no external services.
- **Integration tests:** use an ephemeral database service container (PostgreSQL if selected; version pinned). Migrations/seed from `database/` applied to an empty test database; tests use test-only credentials. Do **not** point CI at any shared/persistent database.
- **Contract check (when API contract exists):** validate the contract/schema and, if practical, verify app implementation matches (contract test or schema check). Until a contract exists, skip cleanly.
- **Artifacts/evidence:** test report/coverage upload optional; logs should clearly identify failed step.
- **Secrets:** use GitHub secrets or ephemeral service credentials; no real secrets; do not expose secrets to pull requests from forks.
- **Placeholder note:** if migrations do not exist yet, the template's database service step remains TODO; do not fake passing integration tests.

### 4.2 Frontend pipeline

- **Triggers:** PRs/pushes touching `frontend/**`, shared API client/types, own workflow; manual dispatch.
- **Runtime:** pin Node LTS version (e.g. `.nvmrc` / `actions/setup-node`) once chosen; install with the committed lockfile (`npm ci`/`pnpm install --frozen-lockfile` equivalent).
- **Static checks:** lint/format check, TypeScript type-check.
- **Tests:** unit/component tests with a headless-friendly runner; coverage optional.
- **Build:** production build succeeds with a placeholder/CI API base URL (no reliance on localhost).
- **E2E:** critical browser flows belong to the integration pipeline once backend + seed exist; avoid heavy E2E on every frontend PR initially.
- **Caching:** package manager cache keyed by lockfile.
- **Artifacts:** build output and test reports optional (short retention).

### 4.3 Database pipeline

- **Triggers:** PRs/pushes touching `database/**` (migrations, seeds, views, functions, procedures, triggers, tests) or own workflow; manual dispatch.
- **Ephemeral database:** start a service container of the selected engine (e.g. PostgreSQL) with test-only credentials; each run starts from an empty database.
- **Migration verification:** apply full migration chain from empty in order; fail on error; verify schema matches expectations (drop/recreate again to catch non-idempotent migrations).
- **Seed verification:** run seed scripts; assert determinism/re-runnability and required coverage (roles, geography, listing states, bookings in various statuses).
- **Constraint and data-integrity tests:** tests that attempt invalid writes (duplicate, overlap, negative balance, invalid status transition, bad FK, invalid dates) and assert the database rejects them.
- **Transaction and concurrency tests:** two-connection tests for double booking, wallet races, duplicate requests/idempotency, cancellation/refund once-only, concurrent discount usage, escrow release rerun.
- **Access-control tests:** verify role privileges, especially protecting financial history from updates/deletes.
- **Query-plan checks:** run key queries/reports on seed data; capture `EXPLAIN`/`ANALYZE` output. Initially advisory (attach to logs); make specific ones blocking later if stable and useful.
- **Migration ownership:** if ORM migrations are used, this pipeline must still apply the canonical migration set from `database/` (or the agreed single source) so CI and delivery match.
- **Secrets:** local/test-only credentials defined in the workflow; no real data.

### 4.4 Future integration / E2E pipeline

Add only when backend and frontend can start together:

- Trigger on PRs touching API/DB/frontend integration points (or on a label), plus nightly/manual, to bound cost.
- Steps: build/start services via Docker Compose or process managers; apply migrations; load deterministic seed; health check; run API smoke and critical end-to-end scenarios from §24 p. 24 (successful booking, insufficient wallet, concurrent booking, four cancellation windows, duplicate refund prevention, invalid discount, reports from real data).
- Keep the scenario set small and stable; details in [testing-strategy.md](../testing/testing-strategy.md).
- Owned jointly; changes reviewed by all affected teams.

## 5. Quality gates (proposed)

| Gate | When | Blocking? |
|---|---|---|
| Backend lint/format/type/build | Backend PRs | Yes, once workflow active |
| Backend unit tests | Backend PRs | Yes |
| Backend integration tests with ephemeral DB | Backend PRs | Yes once stable; may start as required after first green PR |
| Frontend lint/type-check/build | Frontend PRs | Yes |
| Frontend unit/component tests | Frontend PRs | Yes |
| Database migrations from empty + seed | Database/DB-affecting PRs | Yes |
| Database constraint/integrity tests | Database/DB-affecting PRs | Yes |
| Database transaction/concurrency tests | Database/DB-affecting PRs | Yes (these are core grading criteria) |
| Database privilege tests | Database PRs | Yes once implemented |
| Query-plan/report checks | Database/report PRs | Start advisory; promote selected checks when stable |
| Cross-team E2E/smoke | Integration pipeline | Blocking before demo/sprint review once active |
| Docs link/YAML validation | Docs/template PRs | Advisory initially; may become blocking |
| Dependency/security scanning | Repo-wide | Optional/advisory initially; decide with team capacity |

**Rule:** required checks must exist and pass consistently before being made mandatory; never require a no-op placeholder check or a check that can be bypassed trivially. Until required checks are configured, reviewers must verify local evidence in the PR (see [Definition of Done](definition-of-done.md)).

## 6. Secrets, environments and security

- Use GitHub repository/environment secrets for test-only credentials if needed; prefer ephemeral per-run database credentials for CI (e.g. service containers) so few/no secrets are stored.
- Never echo secrets in logs; avoid printing env dumps; use `contents: read` default permissions; pin third-party actions to a known version (major or SHA) rather than `@master`.
- Do not run untrusted PR code with write tokens/secrets; for fork PRs, workflows get read-only tokens and no secrets by default — keep it that way.
- No deployment environment or production secrets are required for this academic project. If a hosted demo is added later, create a protected environment with manual approval and documented demo-only credentials.
- Restrict Actions to selected actions if the team wants tighter supply-chain control; record the choice.

## 7. GitHub repository settings — manual checklist (NOT VERIFIED BY THIS DOCUMENT)

**No repository setting below has been applied or verified by this documentation update.** The project lead must configure/verify them manually with admin access to the GitHub repository, then record who did it and when. See [GitHub workflow](git-workflow.md) §9 for the collaboration-related settings (labels, Project Board, approvals, Squash Merge).

| Setting / rule | Proposed target | Status |
|---|---|---|
| GitHub repository & `origin` remote | Repository hosted on GitHub; `main` exists | **Present** (not changed by this update) |
| Default branch | `main` | **Not applied** |
| Branch protection on `main` | Require PR before merging; no direct pushes | **Not applied** |
| Required approvals | At least 1 approval from another team member; multi-team changes reviewed by relevant team members | **Not applied** |
| Dismiss stale approvals | On new commits | **Not applied** |
| Require conversation resolution | Enabled | **Not applied** |
| Require status checks | Enable and select backend/frontend/database checks **after workflows are active and green** | **Not applied** |
| Require branches up to date | Enabled before merge | **Not applied** |
| Require linear history | Enabled | **Not applied** |
| Disallow force pushes/deletions on `main` | Enabled | **Not applied** |
| Restrict who can push to `main` | Project lead / nobody direct | **Not applied** |
| Merge methods | Squash Merge only (disable merge commit and rebase merge) | **Not applied** |
| Include administrators | Recommended | **Not applied** |
| Labels | Create the label set in [GitHub workflow](git-workflow.md) §5: `team:backend`, `team:frontend`, `team:database`, `team:cross-team`; `type:feature`, `type:bug`, `type:task`, `type:docs`, `type:research`; `priority:high`, `priority:medium`, `priority:low`; `blocked`, `needs-discussion` | **Not applied** |
| Milestones | Create provisional `Sprint 1`…`Sprint 7` milestones | **Not applied** |
| Actions enabled/permissions | Enabled once workflows are ready; least-privilege token permissions | **Not applied** |
| Required checks update | After each team's first successful workflow run | **Not applied** |
| Repository secrets | Only if needed; test-only; documented; never in repo | **Not applied** |
| StayBook Project Board | Create the board with statuses `Backlog → Todo → In Progress → Review → Done` and fields Status, Team, Priority, Sprint; link Issues/PRs (see [GitHub workflow](git-workflow.md) §7) | **Not applied** |

**Verification rule:** after applying, take a screenshot or record the settings page/API response in the relevant issue, and note the date. Do not state a setting is applied based only on intent or memory.

## 8. Ownership and governance

| Area | Owner |
|---|---|
| Backend workflow content and test commands | Backend team |
| Frontend workflow content and test commands | Frontend team |
| Database workflow content, migration/seed/DB test commands | Database team |
| Shared workflow conventions, runner versions, integration pipeline | Project lead + all teams |
| Branch protection, required checks, Actions settings, secrets | Project lead (GitHub admin) |
| Updating this strategy and status table | Project lead; teams update their rows via PR |

Changes to another team's workflow need that team's review. No one enables a workflow that runs destructive commands against shared resources; CI runs only against ephemeral/test environments.

## 9. Next steps

1. Accept stack decisions; teams replace TODO commands in their own `.yml.disabled` template with real steps.
2. Scaffold projects; verify pipeline commands locally on the same database/runtime versions.
3. Open an issue per workflow activation; PR renames the template and updates this doc.
4. Project lead enables branch protection and required checks manually; verifies and records.
5. Add the integration/E2E pipeline once backend, frontend and seed can run together; align with critical scenarios in [testing-strategy.md](../testing/testing-strategy.md).
6. Re-verify workflows and required checks before Sprint 7/final delivery.

**No CI is active today; no settings above have been applied.**
