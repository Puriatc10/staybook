# Definition of Ready and Definition of Done — StayBook

> **Status:** Proposed baseline for team agreement. Applies from Sprint 1 onward.
> **Source:** Assignment §11 p. 12 (atomicity), §18 p. 18 (reports), §22 pp. 22–23 (grading), §24 p. 24 (final delivery and defence).
> **Related:** [Git workflow](git-workflow.md) · [Development guidelines](development-guidelines.md) · [Testing strategy](../testing/testing-strategy.md) · [Team responsibilities](team-responsibilities.md) · [Roadmap](../planning/roadmap.md)

## 1. Definition of Ready (DoR)

An issue may move from **Backlog** to **Todo** and be pulled into a sprint only when:

- [ ] The issue uses the correct template and has a clear title and description.
- [ ] Appropriate labels are applied: at least one Team label, one Type label and one Priority label (plus `blocked` or `needs-discussion` when applicable).
- [ ] Context and scope are stated; explicitly out-of-scope items are noted.
- [ ] Acceptance criteria are specific, testable and unambiguous.
- [ ] Relevant team and reviewer are known.
- [ ] Related `FR` / `BR` / `OQ` IDs are linked from the [requirements docs](../requirements/requirements-traceability.md) — see [traceability](../requirements/requirements-traceability.md).
- [ ] Dependencies (issues, schema, API contract, decisions) are listed; blocking items are resolved or explicitly deferred with a decision.
- [ ] For schema/API work: the affected contract change is described and cross-team review is arranged.
- [ ] Test approach is clear (which level, which scenario, which seed/fixture).
- [ ] The work is sized to fit comfortably inside one sprint (split otherwise).
- [ ] No unresolved blocking `OQ` item for the required behaviour.

If an issue is pulled before DoR is met, stop and refine it first; do not guess acceptance criteria.

## 2. Definition of Done (DoD) — common (every issue / PR)

An issue is **Done** only when all applicable boxes are true:

- [ ] Every acceptance criterion is demonstrably met (with evidence in the PR/issue).
- [ ] Code changes (if any) are merged through a GitHub PR to `main` using **Squash Merge**, after at least one approval from another team member; the author did not self-approve; all review conversations are resolved; relevant team members reviewed multi-team changes.
- [ ] No unrelated changes; diff is understandable; conventions in [development-guidelines.md](development-guidelines.md) followed.
- [ ] Tests exist and pass for the new/changed behaviour, including negative cases; regression test added for bug fixes.
- [ ] Required CI checks are green once CI is active; before that, local/run evidence is attached.
- [ ] Database invariants relevant to the change are enforced in the DB and covered by tests (not only application checks).
- [ ] Error handling and API error codes are consistent with [API guidelines](../api/api-guidelines.md) (when an API is touched).
- [ ] Documentation updated: affected requirements/rules/decisions, API contract, data dictionary/ERD, setup guide; open-question log updated if an ambiguity was resolved.
- [ ] No secrets, credentials, real personal data or generated artefacts committed.
- [ ] Issue and project-board status updated; affected teams notified of contract changes.
- [ ] If the change is user-visible, a quick demo/evidence (screenshot/recording or run steps) is attached.
- [ ] At least one other team member can understand/explain the change (knowledge sharing note or walkthrough if complex).

## 3. Additional DoD for Database work

- [ ] Logical design (relations/constraints/indexes/transactions) reviewed by both Database members and shared with affected teams.
- [ ] Migration(s) are forward-only, rebuild the schema from an empty database, and no already-merged migration was edited.
- [ ] Migration includes all keys, constraints and referential actions; no constraint disabled to make tests pass.
- [ ] Every relevant `BR` has a documented enforcement point; tests prove the DB rejects invalid operations (not just happy paths).
- [ ] Overlap/booking, wallet, escrow, cancellation and discount-limit invariants tested with concurrent execution where affected.
- [ ] New/changed queries and indexes have a rationale; plan evidence (`EXPLAIN`/`ANALYZE` or equivalent) attached for new indexes/hot queries.
- [ ] Data dictionary / ERD / normalization rationale updated.
- [ ] Seed/sample data updated deterministically (if needed) and tested from a fresh database.
- [ ] Privileges/roles updated and verified if objects/queries change.
- [ ] Views/functions/procedures/triggers documented (purpose, side effects, BR enforced).
- [ ] An internal walkthrough confirms the change can be explained at defence (both members).

## 4. Additional DoD for Backend work

- [ ] Endpoint/use-case implements its acceptance criteria and the linked business rules; business validation occurs server-side.
- [ ] Authorization is enforced: role and ownership checks; admin actions audit-logged where required.
- [ ] Sensitive operations are transactional and idempotent as required; database constraint errors are mapped to stable API errors; no blind retries.
- [ ] Request validation covers types, required fields, ranges, lengths, unknown/disallowed fields; no mass assignment.
- [ ] No prices, totals, commissions or refunds are trusted from client input; calculations use the single agreed logic.
- [ ] Unit tests and integration tests against a real database pass; concurrency/race tests pass where affected.
- [ ] API contract (if changed) is updated and reviewed with Frontend; response/error shapes follow the guidelines.
- [ ] Logs contain no passwords, tokens, secrets or sensitive personal data.
- [ ] Background/scheduled work (e.g. escrow release) is idempotent and tested for reruns (when introduced).

## 5. Additional DoD for Frontend work

- [ ] Screen/flow covers its acceptance criteria for the relevant role(s): guest, host or admin.
- [ ] Uses API-returned authoritative states/prices; no duplicated financial computation.
- [ ] Handles loading, empty, error and validation states; shows localized, actionable messages using stable error codes.
- [ ] Enforces UI restrictions by role but does not rely on hidden elements for security.
- [ ] Works in the agreed browser/responsive scope (OQ-17) and respects RTL/localization decisions when they are set.
- [ ] Component/unit tests and critical-flow tests exist and pass; visual evidence attached for UI changes.
- [ ] Accessibility basics are respected (labels, keyboard reachability, contrast) as far as the chosen stack allows.
- [ ] No secrets, no client-side storage of sensitive auth material beyond the agreed mechanism.

## 6. Testing requirements summary

See [testing-strategy.md](../testing/testing-strategy.md) for levels, tools and test data. Minimum mandatory coverage for Done:

| Change | Must include |
|---|---|
| Bug fix | Regression test reproducing the bug (fails before, passes after) |
| New business rule / validation | Positive + negative tests at the appropriate level; DB-level test if rule is DB-enforced |
| Schema/migration | Migration-from-empty test, constraint tests, seed check, rollback/forward-fix note |
| Transactional/financial change | Integration test with real DB + concurrency/duplicate-request test |
| New API endpoint | Contract/validation/authorization/error tests + integration test |
| UI flow | Component test or end-to-end test for the happy path + key error states |
| Report | Test on seeded data with known expected values; definition of metric documented |
| Bug in §24 mandatory scenario | Automated test for that scenario added/updated |

Test tooling is stack-dependent and will be chosen by each team in Sprint 1; absence of a chosen tool is not a reason to skip tests.

## 7. Sprint increment DoD

A sprint is complete when the sprint increment (not just individual tasks) meets:

- [ ] A runnable, integrated increment exists on `main` (once an app exists) and can be demonstrated on a fresh setup from repository instructions.
- [ ] The sprint's committed issues are Done; any moved scope is explicitly carried to the next sprint and noted.
- [ ] Required modules/panels are integrated end-to-end for the sprint scope (not only isolated backend or frontend mocks).
- [ ] All mandatory §24 scenarios touched by this sprint are demonstrated/tested.
- [ ] Database migrations build from empty; seed data is current and deterministic.
- [ ] Docs are current: requirements traceability, API contract (if any), ERD/data dictionary, decisions/open-questions.
- [ ] Sprint review/demo held; test results and progress report produced (per §21 p. 20).
- [ ] CI (once active) is green on `main`; no unresolved critical security/integrity issue.
- [ ] Known risks and carry-over items are listed for the next sprint.

## 8. Final delivery DoD

Before the final defence (Assignment §24 p. 24):

- [ ] All mandatory capabilities (FR-01–FR-61) are implemented and live-demonstrable; optional features are clearly labelled as optional.
- [ ] All mandatory defence scenarios pass on a freshly seeded database: successful booking; insufficient balance; concurrent booking; invalid discount; invalid/expired/exhausted codes; four cancellation windows; duplicate refund; double cancellation; reports from real data; live query change/execution.
- [ ] Source, frontend, backend, database creation scripts, migration scripts (if used) and sample data are delivered.
- [ ] Documentation complete: ERD, table/relationship descriptions, normalization, architecture, business rules, indexes, transactions, access levels, install/run guide, optional-feature docs, test results.
- [ ] Repository clean (no secrets, no leftover placeholders where real files are expected, instructions match actual project).
- [ ] Every team member can explain their part and the cross-cutting rules; defence rehearsal done (at least one full run prior to defence).
- [ ] Bonus features (if any) do not break mandatory requirements and are documented/demonstrable.

## 9. Anti-patterns — not "done"

- "Works on my machine" without reproducible steps/evidence.
- Merged without review, or self-approved.
- Tests skipped/disabled or only happy-path tested for a rule-heavy change.
- Only frontend/backend validation; DB has no constraint/transaction enforcement.
- Migration edited after merge, or schema changed manually outside migrations.
- Docs promised "for later"; unresolved OQs silently decided in code.
- Reports computed by reading raw tables into application code instead of DB queries/views (BR-48).
- History deleted/overwritten to "fix" a balance or booking.
- Optional feature started before mandatory scope is stable.
- A demo using fake output or manually seeded state that is not reproducible from repo scripts.
