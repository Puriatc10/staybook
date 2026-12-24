# Git and GitHub Workflow — StayBook

> **Status:** Proposed collaboration workflow for the seven-member team; to be confirmed by the team leads.
> **Scope:** The intended working process only — no repository settings described here have been applied, and nothing has been committed or pushed.
> **Related:** [Development guidelines](development-guidelines.md) · [Definition of Done](definition-of-done.md) · [Team responsibilities](team-responsibilities.md) · [CI strategy](ci-strategy.md) · [Issue templates](../../.github/ISSUE_TEMPLATE/) · [PR template](../../.github/PULL_REQUEST_TEMPLATE.md)

## 1. Principles

1. **`main` is always working and demonstrable.** No direct pushes; every change arrives through a reviewed pull request.
2. **Small, short-lived branches** tied to a single issue, merged within days, not sprints.
3. **Everything traceable** — an issue references `FR`/`BR`/`OQ` IDs; a PR references its issue.
4. **Review before merge** — same-team review always; cross-team review for contract changes.
5. **Atomic commits, clear messages, no secrets.**
6. **GitHub is the collaboration system of record** for issues, milestones, PRs and the project board. Manual setup is required (see §9).

## 2. Branching model

Trunk-based with short-lived feature branches: branch from `main`, open a PR back to `main`.

| Branch prefix | Purpose | Example |
|---|---|---|
| `feature/BE-<n>-<slug>` | Backend feature or backend part of a feature | `feature/BE-001-register-login` |
| `feature/FE-<n>-<slug>` | Frontend feature | `feature/FE-001-register-login-ui` |
| `feature/DB-<n>-<slug>` | Database schema/queries/functions | `feature/DB-001-users-roles-schema` |
| `bugfix/<TEAM>-<n>-<slug>` | Defect fix | `bugfix/BE-002-fix-wallet-debit` |
| `docs/<slug>` | Documentation only | `docs/requirements-review` |
| `chore/<slug>` | Repo/CI/tooling not tied to a product feature | `chore/ci-templates` |
| `hotfix/<TEAM>-<n>-<slug>` | Urgent fix on `main` (rare; still needs review) | `hotfix/DB-003-fix-overlap-constraint` |

Rules:

- `<TEAM>` is `BE`, `FE` or `DB`; `<n>` is the issue number (preferred) or a team-local issue key; `<slug>` is lower-case kebab-case, 3–5 words.
- Cross-team work is split into one branch/PR per team where possible; if unavoidable, use the owning team's prefix and list all teams in the PR.
- Keep branches rebased/merged with current `main`; do not let them drift for a whole sprint.
- Delete branches after merge. Never force-push a branch someone else is reviewing on, and never force-push `main`.
- No personal long-running branches; no committing directly to `main`.

## 3. Issues

Every meaningful change starts as an issue, using one of the templates:

- **Bug report** — defect in existing behavior.
- **Feature request** — user-facing capability.
- **Technical task** — schema work, refactoring, CI, Docker, docs, tests, tooling.

### Issue content requirements

All templates collect: **Description, Context, Acceptance criteria, Relevant team, Related requirements (`FR`/`BR`/`OQ`), Dependencies**. Templates also include title/labels suggestions and fields such as priority/severity where useful.

### Issue management rules

- **One deliverable per issue.** Split a requirement into backend, frontend and database issues (linked as dependencies) rather than one giant issue.
- **Definition of Ready (DoR):** an issue may enter `Ready` only when acceptance criteria are testable, dependencies are known, and blocking `OQ` items are resolved or explicitly deferred (see [Definition of Done](definition-of-done.md) §1).
- **Traceability:** every issue names the affected `FR`/`BR`/`OQ` IDs from [requirements](../requirements/requirements-traceability.md). If none fit, raise it with the project lead before proceeding.
- **Ownership:** issues are assigned at planning time, not in the repository docs. Current docs use **teams**, not individual names.
- **Labels (proposed):**
  - Type: `type: bug`, `type: feature`, `type: technical-task`, `type: docs`
  - Team: `team: backend`, `team: frontend`, `team: database`, `team: shared`
  - Priority/severity: `priority: high|medium|low`, `severity: critical|high|medium|low` (bug)
  - State helpers: `blocked`, `needs-decision`, `good-first-task`
  - Labels must exist in the repository before templates can apply them; create them during project setup.
- **Linking:** PRs use `Closes #<issue>` or `Refs #<issue>`; sub-issues link to the parent feature.
- **Blocked issues:** mark `blocked` and state the blocker (issue/decision). Do not sit on invisible blockers.
- **Closing:** an issue is closed only when its acceptance criteria and the relevant DoD are met — not merely when code is merged.

## 4. Commit conventions

Use **Conventional Commits** so history is readable and PR titles can become squash-commit messages.

Format: `<type>(<scope>): <summary>`

- **Types:** `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore`, `style`, `db` (use `feat(database):`/`fix(database):` if `db` is not accepted by tooling; agree one convention).
- **Scopes (proposed):** `backend`, `frontend`, `database`, `api`, `auth`, `booking`, `wallet`, `ci`, `docs`, `repo`, or a module name.
- **Examples:**
  - `feat(backend): add wallet balance retrieval use case`
  - `feat(database): add non-overlapping reservation constraint`
  - `fix(frontend): show insufficient-funds error on booking`
  - `docs(requirements): record OQ-05 pricing priority decision`
  - `ci: enable backend template workflow`
- **Body:** explain **why** and anything non-obvious; reference limitations/open questions.
- **Footer:** `Refs #12` / `Closes #12`; breaking changes must say `BREAKING CHANGE:`.
- **Atomic commits:** one logical change per commit; avoid "wip"/"fix typo" noise in merged history.
- **No secrets** in commits or history. If a secret is committed by accident, notify the project lead immediately — do not assume deleting the next commit is enough.
- Window line endings are handled by `.gitattributes`; do not commit generated build output, local env files, caches or binaries.

## 5. Pull request workflow

1. **Create the branch** from up-to-date `main` (see §2).
2. **Open a Draft PR early** for large or shared work; update it as you go.
3. **Fill the PR template completely:**
   - Related issue (`Closes #n`)
   - Summary of changes
   - Testing information (what ran, evidence; manual checks if applicable)
   - Documentation updates
   - Potential risks
   - Reviewer checklist
   - Mark whether the change touches DB schema/migrations or the API contract.
4. **Self-review the diff** before requesting review; remove debug code and unrelated changes.
5. **Request reviewers:**
   - At least **one teammate from the same team** must approve.
   - **Cross-team review required** when the PR changes: DB schema/migrations/constraints/views/routines; API contract/DTOs/error codes; shared Docker/CI files; cross-team business rules. Add the affected team as reviewer.
   - The author never approves their own PR.
6. **CI:** once active, all required checks for the affected paths must pass. Until CI is active, the author must paste/attach local test evidence in "Testing information"; reviewers confirm evidence before approving.
7. **Review iteration:** respond to comments, push fixes, resolve threads; request re-review when changes are substantial. Do not merge with unresolved blocking comments.
8. **Merge:** use **Squash and merge** after approvals + green checks; edit the squash title to the Conventional Commit format; ensure the PR description is accurate. Delete the branch.
9. **Post-merge:** update the issue/milestone; notify affected teams of schema/API changes in the issue and PR.

### PR size guidance

- Prefer PRs under ~400 changed lines of meaningful code; split schema, backend, frontend and docs changes when they can be reviewed independently, but keep migration + schema tests + docs together.
- A PR should do one thing; unrelated refactors belong in another PR.
- Generated files (lockfiles, snapshots) should be clearly identified so reviewers inspect source changes.

## 6. Code review expectations

**Author responsibilities**

- Make the PR easy to review: clear description, rationale, testing evidence, screenshots/GIFs for UI changes (when UI exists), migration notes, and risks.
- Keep the change scoped; flag known follow-ups as issues.
- Be responsive to feedback; discuss rather than silently ignore.

**Reviewer responsibilities**

- Review within a reasonable time (target: next working day for normal PRs; same day for blocking/urgent changes).
- Prioritise: correctness against acceptance criteria and `BR` rules; security/authorization; transaction/idempotency impact; data integrity; indexes and query plans for DB changes; tests; error handling; readability and maintainability; docs.
- Use clear prefixes: **blocking**, **suggestion**, **nit**; approve only when blocking issues are resolved.
- For DB/API changes, confirm the cross-team contract and backward-compatibility impact.
- Do not rubber-stamp; if you cannot evaluate a change, ask the owning team for a walkthrough.
- Be specific, kind and evidence-oriented. Do not rewrite code in comments without a reason; attach a suggestion when helpful.

**Review gates by change type**

| Change type | Reviewer(s) | Extra evidence |
|---|---|---|
| Frontend only | 1 Frontend teammate | Screenshots/recordings for UI; component/unit test evidence once tests exist |
| Backend only | 1 Backend teammate | Unit/integration test evidence; API contract diff if API-facing |
| Database schema/migration | 1 Database teammate **+** Backend; Frontend if API fields/enums change | Migration from empty DB, seed determinism, constraint/transaction tests, plan evidence for indexes, data dictionary update |
| Shared CI/Docker | 1 teammate + project lead | Dry-run/locally verified commands; no secrets; disabled templates unchanged unless activating |
| Docs only | 1 teammate (any team) | Links/anchors checked, no contradictions; OQ resolution log updated |
| Cross-team rule/policy | Leads of affected teams | Decision recorded in `docs/decisions/` or OQ log |

## 7. Merge policy

- **No direct commits to `main`** by anyone, including leads, except an emergency documented and reviewed after the fact.
- **Squash and merge** only; keep linear history; do not merge with failed/pending required checks.
- A PR needs **at least one approval** and **no unresolved blocking comments**; contract-affecting PRs need the affected team's approval.
- **Stale approvals:** re-review required after substantial new commits; GitHub branch protection should dismiss stale reviews (manual setting).
- **Never force-push `main`; never delete `main`.**
- If a revert is needed, open a revert PR (or revert via GitHub) and notify affected teams.
- **Do not commit, push, create a remote, or publish anything as part of repository bootstrap without explicit project-lead authorization.** The repository currently has no commits and no remote.

## 8. Milestones and project board (Kanban)

### Milestones

- One milestone per sprint: `Sprint 1` … `Sprint 7` (provisional; see [OQ-01](../requirements/open-questions.md#oq-01-sprint-count-contradiction)).
- Each milestone description states the sprint objective, key deliverables and definition of completion from [roadmap](../planning/roadmap.md).
- **No dates** are assigned until the sprint count/timeline is confirmed. Sprint labels are planning placeholders.
- Issues are added to the milestone during sprint planning; scope changes are recorded in the issue/README of the sprint.
- A milestone is closed when all its committed issues are Done (or explicitly moved to a later milestone with a note) and the sprint increment meets the [Definition of Done](definition-of-done.md).

### Kanban columns

Use GitHub Issues/Projects or a board that mirrors these columns:

```text
Backlog → Ready → In Progress → Review → Testing → Done
```

| Column | Meaning | Entry / exit |
|---|---|---|
| **Backlog** | Captured idea/task, not yet ready | Enter: any issue. Exit: refined and meets DoR → Ready |
| **Ready** | Fully specified, acceptance criteria and dependencies clear, can be pulled | Enter: meets DoR. Exit: assigned and started → In Progress |
| **In Progress** | Actively being implemented | Enter: owner started work. Exit: PR open and ready for review → Review |
| **Review** | PR open; reviewers assigned | Enter: PR ready (not draft). Exit: approvals + checks pass → Testing |
| **Testing** | Verification / integration / UAT / acceptance check on the integrated build | Enter: merged or review-approved branch ready to verify. Exit: acceptance evidence satisfied → Done |
| **Done** | Meets DoD and closed | Enter: all acceptance criteria and DoD met |

- The board mirrors issues; every PR links its issue.
- **WIP discipline:** each team limits work in progress to what its members can actively review; a team-level guide of ~2 active issues per member (to be set by each team) prevents half-finished work. Do not start an issue without moving it to In Progress.
- Blocked work gets the `blocked` label and a comment stating what is needed; move it out of In Progress if it cannot progress.
- The board is updated at least at each weekly planning/review for one-week sprints (if the sprint count changes, adapt cadence accordingly).
- No assignee names are set in these docs; actual assignments happen on the board at planning time once the roster/availability is confirmed.

## 9. GitHub repository settings (manual, not yet applied)

**No remote GitHub repository is configured yet, and none of these settings has been applied or verified.** The project lead must configure them manually once the repo is hosted and access is available, then record the date/configuration.

| Setting | Target (proposal) | Current status |
|---|---|---|
| Default branch | `main` | Not configured (no remote) |
| Branch protection on `main` | Require pull request before merging | **Not applied** |
| Required approvals | At least 1; contract-affecting changes require the affected team's review | **Not applied** |
| Dismiss stale approvals | On new commits | **Not applied** |
| Require conversation resolution | Enabled | **Not applied** |
| Require status checks | Enabled once workflows are active; select backend/frontend/database required checks | **Not applied (no active CI)** |
| Require branches up to date | Enabled before merge (or documented equivalent) | **Not applied** |
| Require linear history | Enabled (squash merge) | **Not applied** |
| Disallow force pushes / deletions | Enabled for `main` | **Not applied** |
| Restrict who can push to `main` | Project lead / no direct pushes | **Not applied** |
| Include administrators | Recommended; team decision | **Not applied** |
| Merge methods | Allow squash merge only (disable merge commit/rebase merge if desired) | **Not applied** |
| Labels | Create the label set in §3 | **Not applied** |
| Milestones | Create `Sprint 1`…`Sprint 7` placeholders | **Not applied** |
| Actions permissions | Restrict to selected actions/repositories per team policy (once CI active) | **Not applied** |
| Secrets | Repository/environment secrets only; no plaintext credentials; test-only values | **Not applied** |
| Environment protection (if a demo env is added) | Manual approval / restricted branches | Not applicable yet |

> **Honesty rule:** do not claim a GitHub setting is applied unless you have `admin` access, changed it, and verified it. Record the verification date in the issue/PR.

## 10. Team lead responsibilities in this workflow

- **Project lead (also Backend lead):** facilitates sprint planning/review, owns milestones and board hygiene, maintains branch-protection/settings checklist, ensures contract review happens, resolves/escalates open questions, guards scope, coordinates integration and final delivery. Also does Backend leadership and review coverage.
- **Backend lead (project lead):** splits backend issues, ensures API contract review with Frontend, reviews backend PRs, monitors Backend capacity (the project lead's dual role is a risk — see [team responsibilities](team-responsibilities.md)).
- **Database and Frontend teams:** each team agrees a point of contact for cross-team questions (not named in this repo) and reviews its own PRs and any PR touching its contract.
- **All leads:** enforce "no direct main pushes", keep decisions recorded, and close the loop on OQs. A lead's approval never replaces cross-team review for schema/API changes.

## 11. What this workflow does not include yet

- No commits, branches, remotes, PRs, issues, milestones, labels or project board have been created.
- No active CI; see [CI strategy](ci-strategy.md) and disabled templates.
- No release/tagging policy is defined; the assignment does not require releases. Sprint demos use a labelled commit/tag chosen by the team once implementation exists.
