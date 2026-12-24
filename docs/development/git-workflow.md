# GitHub Collaboration and Git Workflow — StayBook

> **Status:** Project convention for all team work in this repository. This document is documentation only: GitHub repository settings, labels and Project Board configuration must be applied manually by the project lead and are not changed by this document.
> **Related:** [Development guidelines](development-guidelines.md) · [Definition of Done](definition-of-done.md) · [Team responsibilities](team-responsibilities.md) · [CI strategy](ci-strategy.md) · [Issue templates](../../.github/ISSUE_TEMPLATE/) · [PR template](../../.github/PULL_REQUEST_TEMPLATE.md)

## 1. Principles

1. **Every task starts as a GitHub Issue** and is registered **before implementation**. Issues are the official source of truth for task definition and tracking.
2. **`main` is always working and demonstrable.** Direct pushes to `main` are prohibited; every change arrives through a reviewed pull request.
3. **Short-lived branches tied to one issue**, merged within days rather than sprints.
4. **Review before merge** — at least one approval from another team member is required; changes affecting multiple teams are reviewed by relevant team members.
5. **Conventional Commits, clear messages, no secrets.**
6. **Pull requests are the official mechanism** for reviewing and integrating changes; **the StayBook Project Board provides the overall view of project progress**.
7. **Labels classify Issues; Project fields organize and track tasks; Status is managed through the Project Board, not through labels.**

## 2. Issue management

### 2.1 Mandatory issue registration

- **Every task must be registered as a GitHub Issue before implementation starts.** Do not create a branch, write code or open a PR without a corresponding Issue.
- **Every Issue must have a clear title, description and acceptance criteria** (plus context, dependencies and related requirements where applicable; see §2.2).
- **Every Issue must have appropriate labels** — at least one Team label, one Type label and one Priority label (§5).
- **Issues are the official source of truth** for task definition and tracking. If scope, acceptance criteria or dependencies change, update the Issue; link any related decision or discussion.

### 2.2 Issue templates

Use the template that matches the task:

| Template | Use for | Type label applied | Notes |
|---|---|---|---|
| [Bug report](../../.github/ISSUE_TEMPLATE/bug_report.yml) | Defects or incorrect behaviour | `type:bug` | Include steps to reproduce and expected vs actual behaviour |
| [Feature request](../../.github/ISSUE_TEMPLATE/feature_request.yml) | New user-facing capabilities | `type:feature` | Link existing `FR` IDs rather than redefining requirements |
| [Technical task](../../.github/ISSUE_TEMPLATE/technical_task.yml) | Engineering work: schema, constraints, tests, CI, Docker, docs, research, refactoring, tooling | `type:task` | For documentation-only work change the type label to `type:docs`; for research/investigation work change it to `type:research` |

All templates collect: **Description, Context, Acceptance criteria, Relevant team, Related requirements (`FR`/`BR`/`OQ`), Dependencies**.

> Issue forms pre-apply the type label only. **After creating the Issue, apply the matching Team and Priority labels manually** (for example `team:backend`, `priority:high`). GitHub issue forms cannot apply labels conditionally from form answers.

### 2.3 Issue management rules

- **One deliverable per Issue.** Split a requirement into backend, frontend and database Issues (linked as dependencies) rather than one giant Issue.
- **Readiness (Definition of Ready):** an Issue may move to **Todo** on the Project Board only when acceptance criteria are testable, dependencies and the relevant team are known, required labels are applied, and blocking `OQ` items are resolved or explicitly deferred (see [Definition of Done](definition-of-done.md) §1).
- **Traceability:** every Issue names the affected `FR`/`BR`/`OQ` IDs from [requirements traceability](../requirements/requirements-traceability.md). If none fit, raise it with the project lead before proceeding.
- **Ownership:** assignment to a person happens at planning time on the Project Board, not in the repository docs.
- **Linking:** PRs reference their Issue with `Closes #<issue>` or `Refs #<issue>`; sub-issues link to the parent Issue.
- **Blocked / discussion:** apply `blocked` and comment what dependency/obstacle is needed; apply `needs-discussion` when a team decision or discussion is required before implementation or continuation. These are classification labels, not statuses.
- **Closing:** an Issue is closed only when its acceptance criteria and the relevant DoD are met (PR merged via Squash Merge, verification evidence present, board status **Done**) — not merely when a branch is merged.
- **Status is never represented by labels.** Use the Project Board statuses in §7.

## 3. Branch naming convention

**All development branches must be created from `main`.** Use this format:

```text
<type>/<team>/<issue-number>-<short-description>
```

| Part | Values / rule |
|---|---|
| `<type>` | `feature`, `fix`, or `docs` (see table below) |
| `<team>` | `backend`, `frontend`, `database`, or `cross-team` |
| `<issue-number>` | The GitHub Issue number for the task (for example `12`) |
| `<short-description>` | Lower-case kebab-case, short and descriptive (for example `user-auth`) |

### Branch types

| Type | Use for | Example |
|---|---|---|
| `feature` | New capability or feature work | `feature/backend/12-user-auth` · `feature/frontend/15-search-page` · `feature/database/18-booking-schema` |
| `fix` | Defect fix or correction | `fix/backend/21-date-validation` |
| `docs` | Documentation-only change | `docs/cross-team/25-api-guidelines` |

### Examples

- `feature/backend/12-user-auth`
- `feature/frontend/15-search-page`
- `feature/database/18-booking-schema`
- `fix/backend/21-date-validation`
- `docs/cross-team/25-api-guidelines`

### Branch rules

- Create every branch from an up-to-date `main`; target `main` with the PR.
- One branch per Issue; keep it short-lived and rebase/merge current `main` as needed.
- Use `cross-team` as the team segment for shared/cross-team work; split work into separate team branches/PRs where practical.
- **Direct pushes to `main` are prohibited.** Never force-push `main`.
- Delete the branch after merge. Do not force-push a branch while someone else is reviewing it.
- Only the three branch types above are defined. If another type is genuinely needed, agree it with the project lead and update this document before using it.

## 4. Commit convention

Use **Conventional Commits** with an **optional scope**:

```text
<type>(<scope>): <summary>
<type>: <summary>
```

Examples:

- `feat(backend): add user registration`
- `fix(database): correct booking date constraint`
- `docs: update API guidelines`
- `test(backend): add booking service tests`
- `refactor(backend): simplify authentication service`

Guidance:

- **Types:** use standard Conventional Commit types where they fit — for example `feat`, `fix`, `docs`, `test`, `refactor` (as in the examples above); other standard types such as `chore`, `ci`, `build`, `perf` may be used when they describe the change accurately.
- **Scope (optional):** when included, prefer the team (`backend`, `frontend`, `database`, `cross-team`) or the affected area/module (for example `auth`, `booking`, `wallet`, `ci`).
- **Summary:** imperative, concise, lower-case; explain the what.
- **Body:** explain **why** and anything non-obvious; reference open questions/limitations where relevant.
- **Footer:** `Refs #12` / `Closes #12`; breaking changes must say `BREAKING CHANGE:`.
- **Atomic commits:** one logical change per commit; avoid `wip` / `fix typo` noise in merged history.
- **Squash title:** the PR squash-merge title must follow this convention.
- **No secrets** in commits or history. If a secret is committed by accident, notify the project lead immediately; deleting the next commit is not enough.
- Line endings are handled by `.gitattributes`; do not commit generated build output, local env files, caches or binaries.

## 5. Issue labels

Labels **classify Issues**. They are not statuses. Use the following label set exactly:

### Team labels

| Label | Use for |
|---|---|
| `team:backend` | Backend team work |
| `team:frontend` | Frontend team work |
| `team:database` | Database team work |
| `team:cross-team` | Work affecting multiple teams, shared documentation or cross-team coordination |

### Type labels

| Label | Use for |
|---|---|
| `type:feature` | New feature or capability |
| `type:bug` | Defect or incorrect behaviour |
| `type:task` | Technical or engineering task |
| `type:docs` | Documentation change |
| `type:research` | Research, investigation, spike or evaluation |

### Priority labels

| Label | Use for |
|---|---|
| `priority:high` | High-priority task |
| `priority:medium` | Medium-priority task |
| `priority:low` | Low-priority task |

### Additional labels

| Label | Meaning |
|---|---|
| `blocked` | The task is blocked by a dependency or external/internal obstacle. |
| `needs-discussion` | The task requires discussion or a team decision before implementation or continuation. |

### Label rules

- **Every Issue must have at least:**
  - one **Team** label,
  - one **Type** label,
  - one **Priority** label.
- Apply `blocked` or `needs-discussion` in addition when applicable.
- **Status must NOT be represented using labels.** Do not create or use `status:*` labels; track status on the StayBook Project Board (§7).
- Label names are exact and lower-case, with no space after the colon (for example `team:backend`). Labels must exist in the GitHub repository before they can be applied; creating them is a manual repository setup step (§9).
- Templates pre-apply the Type label. Apply the matching Team and Priority labels after creating the Issue; change the Type label to `type:docs` or `type:research` when using the Technical task template for those kinds of work.

## 6. Pull request workflow

### 6.1 Required process

1. **Create a GitHub Issue** (registered before implementation; §2).
2. **Create a branch from `main`** using the naming convention in §3.
3. **Implement the assigned task**.
4. **Push the branch to GitHub**.
5. **Open a Pull Request targeting `main`**.
6. **Link the PR to its corresponding Issue** (`Closes #<issue>` / `Refs #<issue>`).
7. **Obtain at least one approval from another team member.**
8. **Resolve all review conversations.**
9. **Merge using Squash Merge.**

### 6.2 Additional rules

- **PR authors must not approve their own PRs.**
- **Changes affecting multiple teams should be reviewed by relevant team members** from the affected teams.
- **Authors are responsible for addressing review feedback.**
- **GitHub PRs are the official mechanism for reviewing and integrating changes.**
- Complete the [PR template](../../.github/PULL_REQUEST_TEMPLATE.md): related issue, scope/team, summary of changes, testing information, documentation updates, potential risks and reviewer checklist.
- Mark whether the PR touches database schema/migrations, the API contract or shared Docker/CI/repository files.
- You may open a Draft PR early for large or shared work, but the required process above still applies before merge.
- **CI:** once active, required checks must pass. Until CI is active, attach local test evidence in the PR's Testing information; reviewers confirm the evidence before approving.
- Delete the branch after merge; update the Issue and Project Board status.

### 6.3 Review expectations

**Author responsibilities**

- Keep the PR focused on one Issue; make it easy to review with a clear summary, rationale, testing evidence, screenshots/recordings for UI changes (when UI exists), migration notes and risks.
- Self-review the diff before requesting review; remove debug code and unrelated changes.
- Respond to feedback and address every review conversation; request re-review when changes are substantial.

**Reviewer responsibilities**

- Review within a reasonable time (target: next working day for normal PRs; same day for blocking/urgent changes).
- Prioritise correctness against acceptance criteria and `BR` rules; security/authorization; transaction/idempotency impact; data integrity; indexes and query plans for DB changes; tests; error handling; readability and maintainability; docs.
- Use clear prefixes: **blocking**, **suggestion**, **nit**; approve only when blocking issues are resolved.
- Do not rubber-stamp; if you cannot evaluate a change, ask the owning team for a walkthrough.
- Be specific, kind and evidence-oriented; attach a suggestion when helpful.
- For DB/API changes, check the cross-team contract and backward-compatibility impact.

**Reviewer guidance by scope** — at least one approval from another team member is required on every PR; changes affecting multiple teams should involve the relevant team members:

| Change affects | Review guidance |
|---|---|
| Single team/area | Another team member reviews; ideally someone familiar with that area |
| Multiple teams | Relevant team members from each affected team review the parts/contracts they own |
| Database schema / migration / constraint / routine | Database team reviews; Backend reviews data-access impact; Frontend consulted if API fields/enums change |
| API contract / DTOs / error codes | Backend and Frontend review; Database consulted if data shape changes |
| Docker / CI / repository files | Affected teams and project lead review; no secrets; disabled templates unchanged unless explicitly activating |
| Docs only | One teammate (any team) reviews clarity and consistency; links/anchors checked |

### 6.4 Merge policy

- **Squash Merge only**; keep linear history.
- **No direct pushes or direct commits to `main`** by anyone, including leads.
- Merge only after at least one approval from another team member, all review conversations are resolved and required checks pass (once CI is active).
- **Stale approvals:** re-review is required after substantial new commits; GitHub branch protection should dismiss stale reviews (manual setting).
- **Never force-push `main`; never delete `main`.**
- If a revert is needed, open a revert PR (or revert via GitHub) and notify affected teams.
- Do not merge with unresolved blocking comments.

### 6.5 PR size guidance

- Prefer PRs under ~400 changed lines of meaningful code; split schema, backend, frontend and docs changes when they can be reviewed independently, but keep migration + schema tests + docs together.
- A PR should do one thing; unrelated refactors belong in another PR.
- Generated files (lockfiles, snapshots) should be clearly identified so reviewers inspect source changes.

## 7. StayBook Project Board

The **StayBook Project Board** is the official overview of project progress. It organizes and tracks tasks using Project fields and a single Status field. It is not a label system.

### 7.1 Board statuses

```text
Backlog → Todo → In Progress → Review → Done
```

| Status | Meaning | Entry / exit |
|---|---|---|
| **Backlog** | Registered task, not yet ready or scheduled | Enter: any new Issue. Exit: refined and meets Definition of Ready → **Todo** |
| **Todo** | Ready to be picked up; acceptance criteria, dependencies, labels and team are clear | Enter: meets DoR. Exit: work starts → **In Progress** |
| **In Progress** | Actively being implemented (branch and implementation work underway) | Enter: owner starts work. Exit: PR opened for review → **Review** |
| **Review** | PR is open and under review; approvals, review conversations and verification evidence are being completed | Enter: PR ready for review. Exit: PR merged with Squash Merge and DoD met → **Done** |
| **Done** | Acceptance criteria and DoD met; PR merged; Issue closed | Enter: all acceptance criteria and DoD satisfied |

- **Testing and verification are part of the task and the Definition of Done**; there is no separate Testing status.
- Change Status **only on the Project Board** — never by applying or removing labels.
- Blocked work keeps its actual Status and gets the `blocked` label plus a comment stating the obstacle; tasks needing a decision get `needs-discussion`.

### 7.2 Project fields

| Field | Purpose | Values / notes |
|---|---|---|
| **Status** | Current task status | `Backlog`, `Todo`, `In Progress`, `Review`, `Done` (managed on the Project Board) |
| **Team** | Responsible team | `backend`, `frontend`, `database`, `cross-team` — keep consistent with the Issue's Team label |
| **Priority** | Task priority | `high`, `medium`, `low` — keep consistent with the Issue's Priority label |
| **Sprint** | Assigned sprint or iteration | Sprint name/number from the [roadmap](../planning/roadmap.md); sprint count is provisional until OQ-01 is confirmed |

### 7.3 Labels vs Project fields vs Status

| Mechanism | Purpose |
|---|---|
| **Labels** | Classify Issues: Team, Type, Priority, plus additional `blocked` / `needs-discussion` |
| **Project fields** | Organize and track tasks on the Project Board (Status, Team, Priority, Sprint) |
| **Status** | Managed through the Project Board only — never represented by labels |

- The **Project Board provides the overall view of project progress**; every Issue should appear on the board.
- Keep the Project field Team and Priority consistent with the Issue labels so views and filters stay reliable.
- Labels are still required on every Issue even when the Project fields show the same information.
- Do not create labels such as `status:todo`, `in-progress` or `review`; use the Status field.

### 7.4 Board operation

- The board mirrors Issues; every PR links its Issue and the Issue's Status reflects its actual state.
- **WIP discipline:** each team limits work in progress to what its members can actively review; a team-level guide of ~2 active Issues per member (set by each team) prevents half-finished work. Do not start an Issue without moving it to **In Progress**.
- Update the board at least at each weekly planning/review for one-week sprints (adjust cadence if the sprint count changes).
- No assignee names are recorded in these docs; assignments happen on the Project Board at planning time once the roster and availability are confirmed.

## 8. Milestones and sprint planning

- One milestone per sprint: `Sprint 1` … `Sprint 7` (provisional; see [OQ-01](../requirements/open-questions.md#oq-01-sprint-count-contradiction)). Assign the matching **Sprint** Project field when planning.
- Each milestone description states the sprint objective, key deliverables and definition of completion from the [roadmap](../planning/roadmap.md).
- **No dates** are assigned until the sprint count/timeline is confirmed. Sprint fields/milestones are planning placeholders.
- Issues are added to the milestone and Sprint field during sprint planning; scope changes are recorded in the Issue and sprint notes.
- A milestone is closed when all its committed Issues are Done (or explicitly moved to a later milestone with a note) and the sprint increment meets the [Definition of Done](definition-of-done.md).

## 9. GitHub repository settings (manual, not applied by this document)

GitHub repository settings, labels, Project Board configuration and milestones are applied **manually** by the project lead with repository admin access. This documentation update does **not** change them. Do not claim a setting is applied unless it has been changed and verified; record the verification date in the relevant Issue/PR.

| Setting | Target | Status |
|---|---|---|
| Default branch | `main` | Verify manually |
| Branch protection on `main` | Require pull request before merging; no direct pushes | **Not applied by this update** |
| Required approvals | At least 1 approval from another team member; multi-team changes reviewed by relevant team members | **Not applied by this update** |
| Dismiss stale approvals | On new commits | **Not applied by this update** |
| Require conversation resolution | Enabled | **Not applied by this update** |
| Require status checks | Enabled once workflows are active; select backend/frontend/database required checks | **Not applied (no active CI)** |
| Require branches up to date | Enabled before merge (or documented equivalent) | **Not applied by this update** |
| Require linear history | Enabled (Squash Merge) | **Not applied by this update** |
| Disallow force pushes / deletions | Enabled for `main` | **Not applied by this update** |
| Restrict who can push to `main` | Project lead / no direct pushes | **Not applied by this update** |
| Include administrators | Recommended; team decision | **Not applied by this update** |
| Merge methods | Allow Squash Merge only (disable merge commit/rebase merge) | **Not applied by this update** |
| Labels | Create the label set in §5 (`team:backend`, `team:frontend`, `team:database`, `team:cross-team`; `type:feature`, `type:bug`, `type:task`, `type:docs`, `type:research`; `priority:high`, `priority:medium`, `priority:low`; `blocked`, `needs-discussion`) | **Not applied by this update** |
| StayBook Project Board | Create board with statuses `Backlog`, `Todo`, `In Progress`, `Review`, `Done` and fields Status, Team, Priority, Sprint; link Issues/PRs | **Not applied by this update** |
| Milestones | Create `Sprint 1`…`Sprint 7` placeholders | **Not applied by this update** |
| Actions permissions | Restrict to selected actions/repositories per team policy (once CI active) | **Not applied by this update** |
| Secrets | Repository/environment secrets only; no plaintext credentials; test-only values | **Not applied by this update** |
| Environment protection (if a demo env is added) | Manual approval / restricted branches | Not applicable yet |

> **Honesty rule:** do not claim a GitHub setting, label or board field is applied unless you have `admin` access, changed it, and verified it. Record the verification date in the Issue/PR.

## 10. Team lead responsibilities in this workflow

- **Project lead (also Backend lead):** facilitates sprint planning/review; owns milestones, Project Board hygiene and the GitHub settings/labels/board checklist; ensures Issue registration, label discipline and multi-team review happen; resolves/escalates open questions; guards scope; coordinates integration and final delivery.
- **Backend lead (project lead):** splits backend Issues; ensures API contract review with Frontend; reviews backend PRs; monitors Backend capacity (the project lead's dual role is a risk — see [team responsibilities](team-responsibilities.md)).
- **Database and Frontend teams:** each team agrees a point of contact for cross-team questions (not named in this repo) and reviews its own PRs and any PR touching its contract.
- **All leads:** enforce "no direct pushes to `main`", keep decisions recorded, apply the required labels and Project fields consistently, and close the loop on OQs. A lead's approval never replaces the required approval from another team member or relevant-team review for multi-team changes.

## 11. Current state and scope of this document

- This document defines conventions only. It does **not** create Issues, PRs, branches, commits, GitHub settings, labels, milestones or Project Board configuration, and it does **not** add or modify CI/CD workflows.
- No active CI exists; see [CI strategy](ci-strategy.md) and the disabled templates in `.github/workflows/`.
- The repository has an `origin` remote; whether branch protection, labels, Project Board fields and other settings have been applied must be verified manually in GitHub (see §9).
- No release/tagging policy is defined; the assignment does not require releases. Sprint demos use a labelled commit/tag chosen by the team once implementation exists.
