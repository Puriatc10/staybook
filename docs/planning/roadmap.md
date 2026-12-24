# Project Roadmap — StayBook

> **Status: PROVISIONAL.** The assignment contradicts itself on the number of sprints. The cover page (p. 1) says **five one-week sprints**; §21 (pp. 20–21) says **seven one-week sprints** and describes seven. This roadmap follows the detailed §21 plan for now and **must be re-confirmed with the instructor** — see [OQ-01](../requirements/open-questions.md#oq-01-sprint-count-contradiction).
> **Source:** Assignment §21 pp. 20–21 (sprint plan); §22–§24 pp. 22–24 (evaluation/delivery).
> **No calendar dates, durations beyond the assignment's "one-week sprint" wording, story points or capacity numbers are invented here.**
> **Related:** [Team responsibilities](../development/team-responsibilities.md) · [Definition of Done](../development/definition-of-done.md) · [Traceability](../requirements/requirements-traceability.md) · [Open questions](../requirements/open-questions.md)

## 1. Current phase (pre-sprint): repository bootstrap

This repository bootstrap is **not one of the assignment's sprints**. It prepares the team before Sprint 1:

- Repository layout, empty team directories and `.gitkeep` files.
- Requirements/rules/glossary/architecture/database/API/workflow/testing/roadmap documentation.
- GitHub issue templates, PR template and CI foundation (disabled templates + strategy).
- Comment-only Docker placeholders.
- **No implementation.** No tech stack or architecture decision is accepted yet.

**Exit criteria for this phase:** lead reviews this bootstrap with all teams; OQ-01 triaged with instructor; stack and architecture decisions accepted by teams; GitHub repository/settings configured when authorized; then Sprint 1 starts.

## 2. Sprint overview (as detailed in §21; provisional)

| Sprint | Theme | Main deliverable | Depends on |
|---|---|---|---|
| **1** | Analysis and initial design | ERD + initial runnable version | Bootstrap exit criteria; OQ-05/06/09/10/12 ideally by end of sprint; stack choices |
| **2** | Users and accommodations | End-to-end accommodation registration and admin approval | Sprint 1 schema/architecture; role model (OQ-21); account-blocking policy (OQ-16) |
| **3** | Calendar, pricing and discounts | Search and valid price calculation | Sprint 2 listings; pricing priority (OQ-05); discount rules (OQ-06/07); timezone (OQ-09); capacity/fee basis (OQ-12) |
| **4** | Wallet and booking | Successful booking, insufficient-balance test, concurrent-booking test | Sprint 3 pricing/search; confirmation model (OQ-02); lifecycle edges (OQ-03); money rounding (OQ-10); test wallet rules (OQ-15) |
| **5** | Cancellation, commission and income | Four-window cancellation tests and duplicate-refund prevention | Sprint 4 bookings/wallet; commission precedence (OQ-04); cancellation policy config (OQ-11) |
| **6** | Reviews, views and reports | All mandatory features executable; three complete dashboards | Sprints 2–5; view counting (OQ-08); review model (OQ-14); report definitions; optional feature decision (OQ-18) |
| **7** | Integration and delivery | Final version, source, documentation, defence readiness | Sprints 1–6; all blocking OQs resolved; CI/E2E green; delivery checklist |

Each sprint is described as **one week** in §21. The assignment provides no calendar start dates.

## 3. Sprint details

### Sprint 1 — Analysis and initial design

**Objective (Assignment §21 p. 20):** establish the data model and a runnable skeleton before building features.

| Team | Responsibilities |
|---|---|
| Database | Extract entities from §§3–19; ERD; cardinalities; normalization; initial table design; resolve or record OQs; publish draft data dictionary; plan constraints/transactions. |
| Backend | Choose architecture; scaffold backend; connect to the database; set up project conventions, migrations coordination, health check; API skeleton/contract approach. |
| Frontend | Design user flows and initial pages for guest/host/admin; scaffold frontend; set up routing/state/API client conventions. |

**Deliverable:** ERD and an initial runnable version (minimal skeleton connected to the database; not all features).  
**Definition of completion:** teams agree conceptual/logical model; architecture and stack decisions recorded (`Accepted` or explicit `Proposed` with lead approval to proceed); repository builds/runs from documented steps; initial pages/users flows reviewed; OQs needed for Sprint 2 resolved or deferred with decisions.  
**Key dependencies:** bootstrap exit; stack decisions; OQ-21 role composition; OQ-16 account blocking policy (for Sprint 2); environment availability.

### Sprint 2 — Users and accommodations

**Objective:** users, roles, geography and accommodation registration with admin approval.

| Team | Responsibilities |
|---|---|
| Database | Tables for users, roles/capabilities, geography (country/province/city), amenities, accommodation types, accommodations, images, constraints; migrations; seed for demo; DB tests for constraints/roles. |
| Backend | Registration, login, account management; accommodation create/edit/submit; admin approve/reject; role-based authorization; API contract; integration tests. |
| Frontend | Initial guest, host and admin panels; auth screens; accommodation form; approval screen; error/validation states. |

**Deliverable:** accommodation registration and admin approval working end-to-end (from listing creation to public visibility rules).  
**Definition of completion:** only approved+active listings are public; types/amenities are data-driven (add new type/amenity without schema change); passwords hashed; guest/host on one account; role isolation tested; demo seed for users/geography; [DoD](../development/definition-of-done.md) met.  
**Dependencies:** Sprint 1 model; OQ-21; OQ-16; admin geography/catalogue seed; frontend/backend API contract.

### Sprint 3 — Calendar, pricing and discounts

**Objective:** availability, dynamic pricing, discounts and search with correct price calculation.

| Team | Responsibilities |
|---|---|
| Database | Date-range/calendar model; pricing rules schema; discount schema (scopes, codes, limits); initial indexes; constraint tests for overlaps/blocks; seed scenarios. |
| Backend | Price calculation with documented priority; discount eligibility and usage; calendar operations; search/filter/sort; API endpoints; unit + integration tests. |
| Frontend | Accommodation detail page; search filters/results; calendar and pricing management for hosts; discount management; display of final price. |

**Deliverable:** search and valid price calculation (including overlapping pricing rules and discount eligibility).  
**Definition of completion:** all nine pricing rule kinds supported; exactly one nightly price per night; final amount never negative; availability for every night enforced; host cannot block reserved dates or book own listing; search sorts/filters per agreed semantics; indexes justified.  
**Dependencies:** Sprint 2 listings; OQ-05, OQ-06, OQ-07, OQ-09, OQ-12, OQ-13 decisions; seed data.

### Sprint 4 — Wallet and booking

**Objective:** wallet, atomic booking and concurrency correctness.

| Team | Responsibilities |
|---|---|
| Database | Financial transaction/ledger model; reservation model/snapshots; concurrency control; idempotency; no-overlap enforcement; DB tests including race scenarios; seed transactions. |
| Backend | Test wallet deposit; atomic booking from wallet; idempotency keys; error mapping (insufficient funds/conflict); check-in/out recording; integration + concurrency tests. |
| Frontend | Wallet view/test deposit; booking confirmation flow; booking history/current/upcoming; clear error handling; API integration. |

**Deliverable:** successful booking; insufficient balance test; concurrent booking test (only one succeeds; no negative wallet; no partial state).  
**Definition of completion:** mandatory §24 scenarios D1, D2, D3 pass; duplicate booking request is idempotent; wallet never negative; booking always transactional; tracking ID; status lifecycle valid; OQ-02/OQ-03/OQ-10/OQ-15 resolved and documented.  
**Dependencies:** Sprint 3 pricing/availability; OQ-02, OQ-03, OQ-10, OQ-15 decisions; Database migration/transaction design.

### Sprint 5 — Cancellation, commission and income

**Objective:** escrow, refunds, commission and host income.

| Team | Responsibilities |
|---|---|
| Database | Escrow model/state; refund and cancellation records; cancellation policy versioning/snapshot; commission rates/precedence snapshot; ledger tests for all refund tiers and release; seed scenarios. |
| Backend | Atomic cancellation; refund calculation; free calendar; host share/commission calculation; settlement release (scheduled or lazy, idempotent); commission rate definition; host income endpoint; tests. |
| Frontend | Cancel reservation flow; wallet refund display; earnings/commission/pending release view; transaction history; admin policy/commission settings UI if in scope. |

**Deliverable:** tests for the four cancellation time windows and prevention of duplicate refund; host income release.  
**Definition of completion:** mandatory §24 scenarios D5, D6, D7 pass; exact boundary timestamps handled; cancellation atomic/one-time/idempotent; booking-time policy/rate snapshots preserved; host income independent of stay completion; no bank settlement request needed; OQ-04, OQ-11 resolved.  
**Dependencies:** Sprint 4 wallet/booking; OQ-04, OQ-11; time-control test approach.

### Sprint 6 — Reviews, views and reports

**Objective:** reviews, view tracking, all dashboards and all required reports.

| Team | Responsibilities |
|---|---|
| Database | View-event and review storage; replies; aggregate queries/views; indexes for reports; 13 report queries/views; constraint tests; seed data covering review/view scenarios. |
| Backend | Review eligibility/creation/display/reply; view recording; all 13 reports from DB; review management; admin dashboard data; tests. |
| Frontend | Complete dashboards for guest, host and admin; reviews UI; favourites; view/performance stats; reports screens with filters. |

**Deliverable:** all mandatory features executable and integrated.  
**Definition of completion:** mandatory §24 scenarios D4, D8 and review/view tests pass; all 13 reports match seed-defined expected values; only completed-stay guests review once; host replies; view counting follows documented rule (OQ-08); report metrics (occupancy, popularity) defined; three dashboards complete; traceability shows every mandatory FR covered.  
**Dependencies:** Sprints 2–5; OQ-08, OQ-14; report definitions; optional feature decision OQ-18.

### Sprint 7 — Integration and delivery

**Objective:** polish, verify, document and prepare the live defence.

| Team | Responsibilities |
|---|---|
| Database | Re-check normalization; `EXPLAIN`/query-plan review; transaction/concurrency retests; privilege tests; final data dictionary/ERD/scripts; seed cleanup; documentation. |
| Backend | Fix defects; integration test pass; complete docs; verify APIs/error handling; support E2E; final security review; optional features only if ready. |
| Frontend | Fix UI/UX defects; full flow tests; consistency/RTL checks; screenshots/demo readiness; docs. |
| Project lead | Run final integration; verify fresh setup from repo; rehearse defence; close OQs/docs; confirm delivery package and that all §24 scenarios pass live. |

**Deliverable:** final version, source, documentation, sample data and all §24 live scenarios working; defence readiness.  
**Definition of completion:** final delivery DoD in [definition-of-done.md](../development/definition-of-done.md) §8; clean build from empty DB/migrations + seed; all mandatory features integrated; CI green; all required docs current; rehearsal completed.  
**Dependencies:** Sprints 1–6; CI active; all blockers resolved.

## 4. Cross-sprint dependency and decision deadlines

| Decision / dependency | Needed by | Owner | If unresolved |
|---|---|---|---|
| OQ-01 sprint count | Before roadmap approval | Project lead + instructor | Timeline/milestones provisional; risk of overlap/compression at end |
| Architecture + stack decisions | Sprint 1 | Each team + lead | Scaffolding and CI blocked |
| OQ-21 role composition; OQ-16 blocking effects | Sprint 2 | Backend + Database + lead | Auth/account model rework |
| OQ-05 pricing precedence; OQ-06 stacking; OQ-07 discount scope; OQ-09 timezone; OQ-12 capacity/fee | Sprint 3 | Backend + Database + lead | Price/availability wrong or inconsistent |
| OQ-02 confirmation; OQ-03 lifecycle; OQ-10 rounding; OQ-15 test deposits | Sprint 4 | Backend + Database + lead | Booking/wallet semantics blocked |
| OQ-04 commission precedence; OQ-11 cancellation policy | Sprint 5 | Database + Backend | Income/cancellation rules ambiguous |
| OQ-08 repeat views; OQ-14 review model | Sprint 6 | Frontend + Backend + Database | Reports/reviews under-defined |
| OQ-18 optional features; OQ-19 if installments | Sprint 6 | Project lead + all | No optional work; extra credit missed |
| OQ-20 performance targets | Before performance tuning | Database + Backend | No numeric target; lightweight goals |
| CI workflows activated + branch protection applied | Start of implementation / Sprint 2 | Each team + lead | Manual PR evidence only; risk to main |
| Canonical seed covering all demo scenarios | Sprint 4 onward | Database | Cannot demonstrate §24 scenarios |

## 5. Scope control and buffer

- **Mandatory scope first.** All `FR-01`–`FR-61` and `BR-01`–`BR-48` must be working before optional features (`FR-30`, `FR-62`–`FR-64`) or extra polish.
- **Bonus credit opportunities** (Assignment §22 pp. 22–23): stored procedures, triggers, core business logic in DB, ORM/SQL mastery, optional installments. Prefer bonus work that reinforces database quality and can be explained at defence; use only where justified (see [database design approach](../database/database-design-approach.md) §4).
- **No silent scope cuts.** If a sprint slips, move issues to the next sprint explicitly and notify the lead; do not drop mandatory requirements. Optional features can be dropped without penalty (they are bonus).
- **Protect integration time in Sprint 7.** Avoid starting new optional features in Sprint 7.

## 6. If the instructor confirms five sprints (OQ-01)

Do not assume this roadmap is final. If the cover page's five-sprint figure is confirmed:

- The team leads must re-baseline with the instructor/team, re-map the §21 deliverables into the confirmed number of sprints, and cut optional/bonus work first.
- Mandatory scope and §24 scenarios cannot be dropped; the Database ERD work from Sprint 1 must still happen before feature work.
- Record the confirmed plan and updated milestones in this document and the issue tracker; no dates or scope are invented here.

## 7. How sprint completion is judged

Use [Definition of Done](../development/definition-of-done.md) §7 (sprint increment) and the per-sprint definition above. At each sprint review, present:

- a runnable integrated increment (not slides only);
- test results for the sprint's mandatory scenarios;
- progress report: completed/moved/issues, blockers, OQ decisions, risks;
- updated traceability/docs.

No implementation has begun; this roadmap is a plan for the team to review and approve.
