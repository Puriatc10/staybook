# Testing Strategy — StayBook

> **Status:** Planned approach only. **No tests exist yet.** Test tools and commands are stack-dependent and will be confirmed by each team after the technology decision.
> **Source:** Assignment §19 p. 19 (integrity), §22 pp. 22–23 (grading), §24 p. 24 (final test evidence and live defence scenarios).
> **Related:** [Definition of Done](../development/definition-of-done.md) · [CI strategy](../development/ci-strategy.md) · [Transaction and concurrency](../database/transaction-and-concurrency.md) · [Requirements traceability](../requirements/requirements-traceability.md)

## 1. Objectives

1. Prove that every mandatory requirement (`FR`) and business rule (`BR`) works — not just the happy paths.
2. Prove that **the database enforces invariants even when application checks are bypassed** (Assignment §2 p. 4; §19 p. 19).
3. Prove concurrency correctness and idempotency for booking, wallet, cancellation, refund and escrow release (BR-21–BR-41).
4. Keep the mandatory defence scenarios (§24 p. 24) reproducible from a seeded database.
5. Give every team fast feedback locally and through CI; provide evidence for the [Definition of Done](../development/definition-of-done.md).

## 2. Test levels and ownership

| Level | What it verifies | Owner | Examples | Tools / when |
|---|---|---|---|---|
| **Database constraint tests** | Schema rejects invalid data; keys/FKs/checks/uniques/no-overlap work; history protected | Database | Duplicate city/type/code, checkout before checkin, overlapping reservation, blocking reserved dates, negative balance, duplicate transaction/idempotency key, invalid status value | Stack-specific DB test runner/SQL test scripts; every DB PR + CI |
| **Migration & seed tests** | Full migration chain builds from empty; seeds deterministic/idempotent; demo data covers roles and statuses | Database | Apply all migrations to empty DB, run seed twice where applicable, verify counts/invariants | CI database workflow; every migration PR |
| **Database privilege tests** | Each DB role has only allowed operations; history cannot be updated/deleted by app/guest roles | Database (+Backend) | Connect as each role; attempt forbidden writes/reads; expect permission errors | CI; before delivery |
| **Transaction & concurrency tests** | Atomic operations, race outcomes and idempotency under concurrent connections | Database + Backend | Two simultaneous bookings; concurrent wallet debits; duplicate cancel/refund; release job rerun | Real DB engine, parallel connections; every financial/booking PR + CI |
| **Report tests** | Required 13 reports produce correct results from known seed data; formulas defined | Database + Backend | Booking counts, occupancy, top cities/types, income/commission/refund totals, discount usage | Seed fixture with expected values; CI/report PRs |
| **Backend unit tests** | Pure logic: pricing resolution, discount eligibility, refund tier math, rounding, validators, state-transition helpers, mappers | Backend | Price with overlapping rules; 24/48/72h boundaries; cap/min/max; status transition matrix | Test framework TBD; fast, every backend PR |
| **Backend integration tests** | API/use cases against real database: transaction boundaries, auth/ownership, constraints, error mapping, idempotency replay | Backend (+Database for DB behaviour) | Book → wallet/ledger/booking rows; insufficient funds; cancel; duplicate request returns same result; cross-host access forbidden | Test DB/transaction rollbacks; every backend PR + CI |
| **API contract / endpoint tests** | Status codes, request/response shapes, validation errors, authorization, pagination/filter/sort, stable error codes | Backend + Frontend review | 400/401/403/404/409/422 cases; unknown field; invalid filter; error envelope | Contract test/OpenAPI validation when contract exists; CI |
| **Frontend unit / component tests** | Components, forms, validation display, role-based UI, loading/empty/error states, amount display from API | Frontend | Login form; booking summary; wallet list; error for insufficient funds; admin approval action | Runner TBD; every frontend PR + CI |
| **End-to-end (E2E) tests** | Real browser through full integrated flows with real backend + seeded DB | Frontend + Backend + Database | Guest search → book → wallet; host approve listing / check-in; admin approve accommodation; four cancellation flows | Browser automation TBD; integration pipeline / before demo |
| **Performance/load checks** | Basic responsiveness of key queries and booking concurrency under small load | Database + Backend | `EXPLAIN` on key queries; concurrent booking attempts; listing/search response on seed data | No numeric target in assignment (OQ-20); proposed lightweight goals; manual/CI optional |
| **Security checks** | AuthN/AuthZ, password handling, no sensitive data leak, input validation, CORS/CSRF/session settings, dependency scan | All teams | Role tries other role's endpoints; IDOR attempts; password not returned; SQL injection inputs; review of secrets | Manual review/testing; optional automated dependency scan in CI |

No dedicated QA role exists (7 members: Backend 3, Frontend 2, Database 2). Each team tests its own layer and supports cross-layer verification; the project lead coordinates integrated verification.

## 3. Mandatory defence scenarios (must be automated and reproducible)

Assignment §24 p. 24 requires live demonstration of these. Each must have an automated test where feasible **and** a documented manual/demo script from a freshly seeded database.

| # | Scenario | Expected outcome | Primary test level | Owner |
|---|---|---|---|---|
| D1 | Successful booking end-to-end (guest selects accommodation/dates/guests, sees final amount, confirms) | Correct amount debited from wallet; booking record + tracking ID; payment transaction; escrow holds funds; calendar occupancy set; discount usage recorded if used | Backend integration + API + E2E | Backend + Frontend + Database |
| D2 | Insufficient wallet balance | Booking rejected with stable error; no booking row; wallet unchanged; no transaction; nothing partially written | DB constraint + backend integration | Backend + Database |
| D3 | Two concurrent reservations for the same accommodation and overlapping period | Exactly one succeeds; the other receives conflict; no double booking/negative wallet/inconsistent data | Transaction/concurrency test + optional E2E | Database + Backend |
| D4 | Invalid/expired/exhausted/private discount code | Rejected with clear error; no discount applied; booking fails cleanly if the discount was required for the shown price; nothing partially written | Backend unit/integration + DB constraint where applicable | Backend + Database |
| D5 | Cancellation in each of the four time windows (<24h, 24–<48h, 48–<72h, ≥72h) | Refund = 100%, 50%, 30%, 0% of amount actually paid; remainder split correctly into host share vs commission; status Cancelled; calendar freed; transactions recorded once | Backend unit (boundaries) + integration; DB tests on ledger | Backend + Database |
| D6 | Duplicate refund request / repeated cancellation of the same reservation | No second refund; no double credit; repeated request returns already-cancelled/idempotent result without side effects | Concurrency/idempotency test | Database + Backend |
| D7 | Escrow release at earlier of 72 h or stay start | Host share credited once; commission recorded once; rerun of release does not duplicate; cancellation after release gives correct result | Transaction/concurrency + time-control test | Database + Backend |
| D8 | Reports generated from real recorded data | All 13 required reports return values matching seed/known transactions; not hard-coded/mocked | Report tests on seed | Database + Backend |
| D9 | Optional live query change/execution at defence | Any team member can explain and run modified queries against the DB and get consistent results; indexes/plans understood | Rehearsal + documentation | All, led by Database |
| D10 | Host cannot reserve own accommodation; host cannot modify another host's listing | Rejected (authorization/business rule); no state change | Backend integration + API tests | Backend |
| D11 | Blocking dates of a valid reservation / overlapping block | Rejected; existing reservation untouched | DB constraint + backend integration | Database + Backend |
| D12 | One review per completed reservation; no review for non-completed/cancelled | Only eligible guest can submit once; duplicate rejected; others forbidden | Backend integration + DB unique constraint | Backend + Database |

Additional required rule tests (not all listed in §24 but graded/required):

- Price snapshot: changing host price/policy after booking does not alter existing booking/cancellation (BR-15, BR-33, BR-40).
- Overlapping pricing rules resolve to one nightly price per documented priority; discounts stack per documented rule; final amount never negative (BR-13–BR-18).
- Same-day turn-over allowed; every night checked; availability search hides unavailable listings (BR-10, BR-11, BR-20).
- Wallet: failed test deposit leaves balance unchanged; duplicate deposit request not double-credited; concurrent debits never negative (BR-26–BR-29).
- Discount usage limits (total and per-user) hold under concurrency (BR-16, BR-19).
- Admin approval: only approved+active listings public/bookable (BR-04).
- Passwords not stored plaintext; login/auth errors don't leak (BR-03).
- Sensitive admin actions audited with actor/time/details (BR-46).
- Database privileges: guest/host/app roles cannot perform admin/report-level or history-destroying operations (NFR-05).
- History immutability: attempted deletion/update of historical booking/transactions rejected (BR-45).
- View events recorded with required fields; repeat-view counting matches agreed rule (FR-53, FR-54, OQ-08).
- Optional installments (only if selected): down-payment confirmation, no pending state, duplicate payment prevented, missed-payment policy, commission/host-release policies (BR-49; OQ-19).

## 4. Test data management

- **Synthetic only** — no real personal data, real bank data or production data.
- **Deterministic seeds** — Database team maintains a canonical seed and smaller scenario fixtures; same input → same expected results; IDs/dates may be fixed or predictable for assertions.
- **Scenario fixtures** for time-sensitive rules: records with payment timestamps at exactly 24 h, 48 h, 72 h boundaries and at 23 h 59 min / 24 h 00 min; stays starting before/after deadlines; overlapping/non-overlapping ranges; same-day turnover; zero-balance/exact-balance wallets; expired/active/exhausted discounts; completed/in-progress/approved/cancelled bookings.
- **Time control** — tests must not sleep for hours. Use an injectable clock in backend logic and/or fixed timestamps in DB fixtures; define how "now" is supplied for expiry/release tests. The design must ensure production code uses a consistent time source (see OQ-09).
- **Isolation** — each test run uses a fresh ephemeral database/schema or transaction rollback; tests must not depend on execution order or share mutable state; no writing to the dev/demo seed database from automated tests.
- **Concurrency tests** — use real separate connections/threads/processes against the real database engine; repeat iterations to expose interleavings; assert both final state and absence of orphan rows.
- **Seed/demo separation** — demo seed for local/demo/defence; test fixtures are separate and can be smaller. Tests never mutate the canonical demo seed file.
- **Cleanup/reset** — documented command to reset local DB to seed (future); CI always creates a clean DB.

## 5. CI quality gates

Detailed pipeline responsibilities are in [ci-strategy.md](../development/ci-strategy.md). Testing gates:

**Blocking once active (per path):**
- DB: migrations from empty; seed determinism; constraint/integrity tests; transaction/concurrency tests; privilege tests once implemented.
- Backend: build, lint/type-check as configured, unit tests, integration tests against ephemeral DB.
- Frontend: build, lint/type-check, unit/component tests.
- Integration: smoke + critical §24 scenarios before sprint demo/final delivery.

**Advisory initially:**
- Test coverage percentages (no arbitrary target; track as information; critical scenarios and rule paths must be covered regardless).
- Performance/load and query-plan timings (report; promote specific checks once stable).
- Security/dependency scans; docs link checks.

**Not allowed:** skipping or disabling tests to get green; deleting a failing test without a recorded reason; marking a check required before it has passed on a real PR.

## 6. Test evidence and reporting

- Each PR records what was tested and how (commands, results, screenshots for UI); see [PR template](../../.github/PULL_REQUEST_TEMPLATE.md).
- Each sprint review reports test results and known gaps (Assignment §21 p. 20 expects a runnable version, test results and progress report at sprint end).
- Final delivery includes test results for the main scenarios and defence demos; keep a concise test matrix mapping `D1–D12` to test names/evidence.
- Bugs found during defence rehearsal get fixed and covered by a regression test.

## 7. Non-functional verification (lightweight)

The assignment gives no numeric performance targets (OQ-20). As engineering goals, teams should still:

- Measure key queries on representative seed data with `EXPLAIN`/`ANALYZE` (NFR-09).
- Run concurrent booking attempts (e.g. multiple parallel requests) and verify the invariant — not throughput promises.
- Manually check browser/RTL/responsive behavior in the agreed browser set (OQ-17).
- Review security basics: authz matrix per role, IDOR attempts, password hashing configuration, secret scanning, dependency audit as feasible.
- If time allows, run a small smoke load against listing/search endpoints and record observations; do not block delivery on arbitrary invented numbers.

## 8. Not yet decided

- Exact test frameworks, folder layout and commands (after stack selection).
- Whether DB tests use SQL scripts, a framework-specific DB test package, or application-level test harness (must still run against the real database engine).
- Performance targets and dataset size (OQ-20).
- Whether E2E runs on every PR or nightly/PR-label (CI cost trade-off).
- Whether optional features (comparison, installments) are selected; if so add dedicated tests.
