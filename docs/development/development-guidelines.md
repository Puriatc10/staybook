# Development Guidelines — StayBook

> **Status:** Proposed cross-team engineering rules for the implementation phase. Nothing is implemented yet; details that depend on the chosen stack are marked "stack-dependent".
> **Source:** Assignment §2 p. 4 (rules in database), §19 p. 19 (integrity), §20 p. 19 (design freedom), §22 p. 22 (grading), §24 p. 24 (live defence).
> **Related:** [Git workflow](git-workflow.md) · [Definition of Done](definition-of-done.md) · [Team responsibilities](team-responsibilities.md) · [Database team guidelines](../database/database-team-guidelines.md) · [API guidelines](../api/api-guidelines.md) · [Testing strategy](../testing/testing-strategy.md)

## 1. Team ground rules

1. **Every task starts as a GitHub Issue.** Register it before implementation with a clear title, description, acceptance criteria and appropriate labels; Issues are the official source of truth for task definition and tracking. Every Issue names its `FR`/`BR`/`OQ` links, and you should read the relevant requirements/rules before implementing.
2. **Do not silently resolve ambiguity.** Open questions go in [open-questions.md](../requirements/open-questions.md); design choices go in `docs/decisions/`. A missing answer is not permission to invent behavior.
3. **No direct commits or pushes to `main`.** Create branches from `main` using the branch naming convention and integrate changes via reviewed PRs using **Squash Merge** ([GitHub workflow](git-workflow.md)).
4. **No secrets in the repository.** No real credentials, tokens, private keys, `.env` files, production connection strings or real personal data. Use environment variables and test-only values.
5. **Do not break other teams' contracts.** Schema and API changes are reviewed by the affected owners before merge.
6. **Tests and documentation are part of the change**, not a later phase. See [Definition of Done](definition-of-done.md) and [testing strategy](../testing/testing-strategy.md).
7. **Stay in scope.** Optional features and "nice to have" additions wait until mandatory requirements and §24 scenarios pass (OQ-18).
8. **Keep the repository clean.** No generated artifacts, caches, local databases or build outputs committed; `.gitignore` covers common cases and each team extends it if needed.

## 2. Architecture and boundaries (proposed)

- Architecture proposal: Modular Monolith; see [architecture overview](../architecture/architecture-overview.md). Do not create new services, message brokers or external dependencies without a recorded decision.
- **Database is the final authority for integrity.** Business rules in [business-rules.md](../requirements/business-rules.md) must be enforced in the database where possible (BR-21, BR-22, BR-26–BR-28, BR-08, etc.). Application-level checks improve UX and error clarity; they do not replace DB constraints/transactions.
- **One source of truth per rule/field.** Do not duplicate price/discount/commission/refund calculations in frontend and backend; frontend displays amounts returned by backend, which uses the single pricing logic and snapshots financial facts.
- **Schema ownership:** Database team owns/approves schema and migrations; Backend maps to it; if ORM migrations are used, the Database team reviews every change. Only one migration history exists.
- **Data ownership per module:** cross-module access goes through interfaces/queries/views, not ad-hoc writes to another module's tables. Keep module boundaries meaningful (the module list itself is a proposal until approved).

## 3. Code quality expectations (stack-dependent details to be set by each team)

Each team will add a short stack-specific guide (linters/formatters, project structure, test commands) after the stack decision. Until then, the baseline expectations are:

- Configure the standard formatter/linter for the chosen stack and commit the config; format changed files consistently (`.editorconfig` is the baseline).
- Prefer clarity over cleverness; name things using domain vocabulary from the [glossary](../architecture/domain-glossary.md).
- Keep functions/use-cases focused; avoid duplication (DRY) but don't over-abstract early.
- Validate inputs at boundaries; fail clearly; handle errors centrally where the stack supports it.
- No commented-out code or dead branches in merged PRs; no debug output in production paths.
- Dependency discipline: add a library only when it earns its cost; pin/lock versions using the stack's lockfile; check licence and maintenance; record notable dependencies/why in the PR.
- Configuration via environment variables/config files; no hard-coded URLs, credentials or environment assumptions.
- Avoid N+1 queries and unbounded result sets; use pagination limits for list endpoints; review query plans for hot paths.

## 4. Database interaction rules

- All constraints and indexes are created through reviewed migrations in `database/`; no ad-hoc schema changes.
- Use parameterised queries/bound parameters only; never concatenate user input into SQL.
- Wrap multi-step sensitive operations in transactions; follow [transaction-and-concurrency.md](../database/transaction-and-concurrency.md) for idempotency, locking and retry rules.
- Do not swallow database errors. Map known violations (unique/foreign-key/check/exclusion/insufficient funds/state conflicts) to stable API errors with safe messages; log the technical detail server-side without sensitive data.
- Do not disable or bypass constraints in application code, ORM configuration or tests. If a constraint blocks a valid use case, the schema or rule model is wrong — raise an issue.
- Use the Database team's views/routines/report queries where defined; don't duplicate report logic in application code (BR-48).
- Seed/test data only through documented scripts; never point dev/test at real data.
- Every developer should be able to recreate the database from migrations + seed (once available). No manual shared-database state.

## 5. Financial, time and user-data rules

- **Money:** Toman only; use integer/Decimal-safe types as agreed (OQ-10), never floating-point arithmetic for money. Rounding rules must be shared by all code paths and documented. Backend computes; frontend displays backend values.
- **Time:** timestamps stored in UTC; business dates and display in the agreed timezone (OQ-09); use one clock source; boundary conditions (24/48/72 h, stay start, night definition) follow the team decision and tests.
- **Passwords:** never stored/returned/logged in plaintext; use the framework's standard secure hashing/password APIs (NFR-04, BR-03).
- **Personal data:** collect only what the assignment requires (identity, contact, booking details); minimise in logs; no real data in seeds; respect role-based visibility.
- **Authorization:** check on the server for every action; host owns only own accommodations/reservations/income; guest owns own bookings/wallet/reviews; admin actions are audited (FR-60). Hiding UI controls is not authorization.
- **History:** never delete or mutate reservation/financial history (BR-45). Use status changes and compensating ledger entries; no cascade deletes across history.

## 6. API and frontend integration rules

- Follow [API guidelines](../api/api-guidelines.md): versioned REST/JSON, consistent error envelope, stable error codes, `Idempotency-Key` for sensitive actions, server-authoritative calculations.
- Design the API contract before parallel frontend/backend work on a feature; review changes with both teams; record endpoint decisions in the issue/contract document.
- Frontend consumes the API; it never runs pricing, discount, commission or refund formulas independently. Display server-computed values and authoritative states.
- Use loading/empty/error states for all async flows; handle validation and conflict errors with clear localized messages (UI language OQ-17).
- Frontend must not rely on hidden fields for security or state; business state comes from the API.
- CORS/auth/cookie settings decided and documented once the stack is chosen (see API guidelines §8).

## 7. Security baseline

- Follow role-based access control (guest, host, admin) at API and database levels.
- Use secure defaults for authentication (password hashing, session/token lifecycle, CSRF/CORS as applicable). Do not build custom crypto.
- Validate and bound all input; avoid injection, mass assignment, insecure direct object references, and sensitive data in URLs/logs.
- Keep secrets out of git/history; use env vars/secrets; if a secret leaks, rotate/notify immediately.
- Add sensitive-action audit records (who/what/when) for admin operations and any additional action the team identifies.
- No real bank/card data is ever collected or stored (assignment excludes real payment gateway).

## 8. Documentation and traceability

- Update affected docs in the same PR: requirements/rules if interpretation is confirmed, API contract, data dictionary, ERD, decision records, setup instructions.
- Record decisions as ADR-style entries in `docs/decisions/` (template in [technology stack](../decisions/technology-stack.md) §7). Mark status `Proposed`/`Accepted`/`Rejected`; record date and owner.
- When an OQ is resolved, update the OQ entry and the resolution log in [open-questions.md](../requirements/open-questions.md).
- Link PRs to `FR`/`BR`/`OQ` IDs so traceability survives implementation.
- Keep documentation understandable to all seven members; explain domain terms, not only code details. Every member should be able to defend the system.

## 9. Testing and verification

- Follow [testing-strategy.md](../testing/testing-strategy.md): tests for new/changed behaviour, including negative, authorization and concurrency cases where relevant.
- Unit tests for logic; integration tests against a real database for data-access/transaction paths; UI tests for critical flows; API tests for contract/validation/conflict behavior.
- No merge with failing tests (once CI active, required checks; before that, paste evidence in the PR).
- Bug fixes include a regression test that fails before and passes after.
- Test data must be isolated and repeatable; no reliance on shared mutable state between tests.

## 10. Local environment and tooling

- Follow [local development setup](local-development-setup.md) once created by the teams; do not commit local overrides.
- Docker placeholders in this repo are **not runnable**; do not "just run" them before teams replace them.
- Keep line endings consistent via `.gitattributes`/`.editorconfig`.
- CI templates are disabled; do not rename/activate them until the owning team has filled and locally verified the steps.

## 11. When in doubt

1. Check the assignment, requirements, business rules and open questions.
2. If still unclear, raise the issue/comment, tag the owning team/lead, and record the question in OQ (if broader than the PR).
3. Prefer a small, reversible step with tests over a large speculative implementation.
4. Ask for a design walkthrough before long implementation work; do not guess sensitive financial behavior.

No implementation code exists at this stage; these guidelines apply from Sprint 1 onward (see [roadmap](../planning/roadmap.md)).
