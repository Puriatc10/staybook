# Team Responsibilities and Project Management — StayBook

> **Status:** Proposed organisation for the seven-member team; team composition is given, individual names/availability are intentionally not recorded.
> **Source:** Team structure from the project brief (Backend 3, Frontend 2, Database 2; project lead also leads Backend); process from Assignment §21 pp. 20–21 (Agile sprints) and §24 p. 24. Assignment-required team output is the integrated system and documentation.
> **Related:** [Git workflow](git-workflow.md) · [Definition of Done](definition-of-done.md) · [Roadmap](../planning/roadmap.md) · [Requirements traceability](../requirements/requirements-traceability.md) · [Architecture overview](../architecture/architecture-overview.md)

## 1. Team structure

| Role | Members | Scope |
|---|---:|---|
| **Backend team** | 3 | API, application/use-case logic, authentication/authorization enforcement, data-access integration, backend tests, API contract |
| **Frontend team** | 2 | Guest, host and admin panels; API client; client-side UX/validation; frontend tests |
| **Database team** | 2 | Schema, constraints, transactions/concurrency, indexes, views/routines/triggers, migrations, seeds, DB roles/privileges, DB tests, report queries |
| **Project lead** | also leads Backend | Roadmap, milestones, cross-team coordination, GitHub settings, decision log, integration, final delivery |

**Total:** 7 members. No individual names are assigned in this repository; each team maps its members to issues at sprint planning. The project lead's dual role (lead + Backend member) is a capacity risk — see §7.

## 2. Team charters

### 2.1 Backend team (3 members, led by the project lead)

**Owns**
- Backend architecture/scaffolding after approval; implementation of domain modules and REST API; request validation; server-side business logic; transaction orchestration and idempotency; authn/authz enforcement; integration with database queries/views/routines; API tests; API contract documentation; error-code mapping; scheduled/lazy escrow release if chosen.
- Backend CI workflow template after activation; backend-specific docs and run instructions.

**Must coordinate**
- Schema, constraints, migrations and transaction design with Database.
- Endpoint contract, error shapes and validation messages with Frontend.
- Business-rule interpretation and OQ resolution with the project lead and other teams.

**Does not own**
- Database schema/DDL (Database owns); frontend screens; final architecture/stack decision (team decision, lead coordinates).

### 2.2 Frontend team (2 members)

**Owns**
- Role-based UI flows for guest, host and admin panels; routing/state; forms and client-side validation; API client/error handling; display of server-computed amounts; responsive/localized presentation per OQ-17; frontend tests; frontend build and workflow template after activation.

**Must coordinate**
- API contract and error-code catalogue with Backend.
- Enum/status labels and report parameter/field needs with Backend/Database.
- UI flow review with all teams; screenshots/evidence in PRs.

**Does not own**
- Business rule enforcement (must come from Backend + DB); schema; pricing/discount/commission/refund formulas; backend endpoints.

**Capacity note:** only 2 members cover three panels; keep components shared and prioritise mandatory flows over polish; optional comparison UI only if selected.

### 2.3 Database team (2 members)

**Owns**
- Conceptual/logical/physical design; ERD; constraints; transactions and concurrency; indexes/query plans; views, stored functions/procedures, triggers; migrations; seed/test data; DB roles and privileges; report queries/views; normalization/index/transaction/access docs; DB tests; schema sign-off.

**Must coordinate**
- Schema/contract changes with Backend; field/enum and report semantics with Frontend/Backend; migration ownership with Backend; OQ resolution with project lead.

**Does not own**
- HTTP endpoints, UI, CI workflow itself (team advises), technology stack decision (team decides its DB engine).

**Key-person risk:** only 2 members; both must understand the whole schema (see [database team guidelines](../database/database-team-guidelines.md) §2).

### 2.4 Project lead (also Backend lead)

**Owns**
- Sprint planning and review facilitation; milestone/board hygiene; [open-questions](../requirements/open-questions.md) triage and escalation; maintaining `docs/decisions/` statuses; GitHub repository settings (when access exists) and branch protection; final integration check; delivery/defence coordination; representing the team to the instructor for OQ-01 etc.

**Must not**
- Make cross-team technical decisions alone without recording them and consulting affected teams; bypass PR review; claim unverified settings/tests as done.

## 3. Responsibility matrix (RACI proposal)

**R** = responsible (does the work), **A** = accountable (final owner of the outcome), **C** = consulted (review/advice required), **I** = informed.

| Area / artifact | Lead | Backend | Frontend | Database |
|---|---|---|---|---|
| Requirements baseline & traceability | A | R | R | R |
| Open questions triage/resolution | A/R | C | C | C |
| Architecture proposal & approval | A | R | C | C |
| Technology selection (own area) | C | A/R | A/R | A/R |
| Conceptual model / ERD | C | C | I | A/R |
| Logical/physical schema, constraints, migrations | I | C | I | A/R |
| Seed/sample data | I | C | I | A/R |
| API contract & error codes | C | A/R | R | C |
| Backend modules/API implementation | C | A/R | I | C |
| Frontend panels/UI | I | C | A/R | I |
| Transaction/concurrency design | I | R | I | A/R |
| Index/query optimization | I | C | I | A/R |
| Views/routines/triggers | I | C | I | A/R |
| Report definitions/queries | C | R | C | A/R |
| Backend tests | I | A/R | I | C |
| Frontend tests | I | I | A/R | I |
| Database tests | I | C | I | A/R |
| Integration/E2E verification | A | R | R | R |
| CI workflow content (own area) | C | A/R | A/R | A/R |
| Branch protection, repo settings, secrets | A/R | C | C | C |
| Docker/Compose finalisation (after approval) | A | R | R | R |
| Documentation (own sections) | A | R | R | R |
| Final integration & delivery package | A/R | R | R | R |
| Defence rehearsal | A | R | R | R |

**Decision rule (proposal):** decisions inside a team's ownership belong to that team; cross-team contracts (schema ↔ API, API ↔ UI) need both affected teams' agreement and are recorded; unresolved disagreement is escalated to the project lead for facilitation (and to the instructor for assignment ambiguities such as OQ-01).

## 4. Cross-team dependencies

| Dependency | Producer | Consumer | When (provisional sprint) | Risk if late |
|---|---|---|---|---|
| Agreement on OQ-01 sprint count | Project lead + instructor | All | Before roadmap approval | Milestones/timeline invalid |
| Architecture and stack decisions | Each team + lead | All | Sprint 1 | Scaffolding blocked |
| Account/role model; admin vs guest/host capabilities (OQ-21) | Database + Backend | Frontend, Backend | Sprint 2 | Auth/panels rework |
| Geography, types, amenities, accommodation data model | Database | Backend, Frontend | Sprint 2 | Listing forms/API blocked |
| Accommodation review/approval workflow/status values | Backend + Database | Frontend | Sprint 2 | Admin/guest listing UI ambiguity |
| Pricing priority (OQ-05) and discount stacking (OQ-06) | Backend + Database + lead | Frontend | Sprint 3 | Price display/tests inconsistent |
| Timezone/night boundary (OQ-09) & capacity/fee basis (OQ-12) | Teams + lead | Frontend, Backend, DB | Sprint 3 | Wrong nights/amounts |
| Availability model & no-overlap constraint | Database | Backend, Frontend | Sprint 3–4 | Double booking |
| Wallet/ledger/idempotency contract | Database + Backend | Frontend | Sprint 4 | Double debit/refund, UI errors |
| Escrow release & cancellation policy snapshot | Database + Backend | Frontend | Sprint 5 | Wrong income/refunds |
| Report metric definitions (occupancy, popularity) | Backend + Database + Frontend | All | Sprint 6 | Reports not accepted |
| API contract for each feature | Backend + Frontend | Frontend/Database | Each feature before parallel work | Rework/stubs divergence |
| Seed/demo dataset covering all scenarios | Database | All, demo/defence | Sprints 4–7 | Can't demonstrate defence scenarios |
| CI templates filled & branch protection applied | Each team + lead | All | When scaffolding begins | Unprotected merges/no checks |
| Final docs/delivery package | All | Lead/defence | Sprint 7 | Grade/delivery gaps |

## 5. How to break requirements into issues

1. **Start from the roadmap and requirement IDs.** For the sprint objective, list the `FR`s and `BR`s in scope; resolve or explicitly defer blocking `OQ`s.
2. **Slice vertically or by contract layer.** A user-facing capability usually becomes:
   - a Database issue (schema/constraints/seed/DB tests) when data changes;
   - a Backend issue (contract/use-case/API/tests), depending on the DB issue where needed;
   - a Frontend issue (UI flow/API integration/tests), depending on the API contract;
   - a Docs/decision issue if rules or architecture change.
3. **Register every task as a GitHub Issue before implementation** with one deliverable, a clear title and description, testable acceptance criteria, links to its `FR`/`BR`/`OQ` IDs, dependencies and appropriate labels. Issues are the official source of truth for task definition and tracking; use the [issue templates](../../.github/ISSUE_TEMPLATE/).
4. **Agree the contract before parallel work.** For a feature, Backend + Frontend agree the endpoint/fields/error codes (in the issue or contract doc); Database and Backend agree schema/constraints first.
5. **Apply Definition of Ready** (see [definition-of-done.md](definition-of-done.md) §1) and move the Issue to **Todo** on the Project Board when ready; split any issue that cannot finish in one sprint.
6. **Apply the required labels** — at least one Team label (`team:backend`, `team:frontend`, `team:database`, `team:cross-team`), one Type label (`type:feature`, `type:bug`, `type:task`, `type:docs`, `type:research`) and one Priority label (`priority:high`, `priority:medium`, `priority:low`); add `blocked` or `needs-discussion` when applicable. Status is tracked only on the StayBook Project Board, not with labels. Do not assign people in the repository docs; assign on the Project Board at planning.
7. **Add tests and docs as acceptance criteria**, not separate afterthoughts.
8. **Include the mandatory §24 scenario** in acceptance criteria where relevant (e.g. concurrent booking, duplicate refund, four cancellation windows).

*Illustrative slice only (no implementation decision):* a "Booking" feature could be split into DB (booking schema, no-overlap/wallet constraints, concurrency tests), Backend (pricing/availability check + atomic booking use case + idempotency + API + tests), Frontend (booking summary/confirm screen + error states + tests), and Docs (contract + traceability update). Dependencies show DB → Backend contract → Frontend integration.

## 6. Milestones and Project Board

- **Milestones:** one per sprint (`Sprint 1`…`Sprint 7`, provisional, OQ-01); description mirrors the roadmap objective/deliverables; no calendar dates until confirmed; close when issues Done and increment verified.
- **Board:** StayBook Project Board statuses `Backlog → Todo → In Progress → Review → Done`, with Project fields Status, Team, Priority and Sprint; see the status/field rules in [git-workflow.md](git-workflow.md) §7.
- **Planning:** At sprint start, select issues meeting DoR; confirm owners, dependencies and acceptance criteria. At sprint end, demo/review the increment, record carry-over and lessons; update roadmap if needed.
- **Tracking:** every member updates their issue status and blockers; the project lead checks board hygiene weekly (or per one-week sprint). Team-level WIP limits are agreed by each team (~2 active issues per member guide).

## 7. Working agreement and risks

### Cadence (proposal)

- Weekly sprint planning (~30–45 min) and sprint review/demo (~30–45 min) for the one-week sprint model; a short mid-sprint check-in or async update to surface blockers.
- Decisions and blockers are written in issues/decision docs, not only chat.
- Contract-affecting changes are raised early (not in a Friday merge).
- If the confirmed plan has fewer/more sprints (OQ-01), compress/extend by moving scope, not by dropping mandatory requirements.

### Risks and mitigations

| Risk | Mitigation (proposal) |
|---|---|
| Project lead also Backend lead → coordination overload | Keep ceremonies lean; Backend teammates share module ownership/reviews; DB/FE nominate points of contact; lead protects review/coordination time |
| Only 2 Frontend members cover 3 panels | Shared components; prioritise mandatory flows; avoid optional UI before core; pair on complex screens |
| Only 2 Database members own the highest-stakes area | Both learn whole schema; pair on core constraints; publish ERD/data dictionary early; no single-person knowledge |
| DB work blocks Backend/Frontend | Design schema in Sprint 1; agree contracts early; backend mocks/frontend states; Database publishes changes fast |
| Open questions unresolved too long | Named owners and "needed before" sprint in OQ summary; lead escalates deadline items; record decision or explicit deferral |
| Optional features consume core time | Gate optional work after mandatory scope and §24 scenarios (OQ-18) |
| Integration left to the end | Each sprint ends with integrated demo per sprint; CI/E2E foundation grows early |
| Git/GitHub permissions missing | Project lead creates repo/remote/branch protection early once authorized; every member verifies access |

### No individual assignments

The repository deliberately avoids names. Team leads should fill the RACI and assignments at sprint planning once names and availability are confirmed. The RACI above is by **team role**, not person.

## 8. Escalation path

1. Issue/PR discussion between affected members.
2. Team point of contact / team lead.
3. Project lead for cross-team priority, capacity or contract disputes.
4. Course instructor for assignment ambiguities/contradictions (e.g. OQ-01, OQ-02, OQ-03) — raise early, not after implementation.
5. Record every resolved decision in the relevant doc; never leave a verbal resolution unrecorded.
