# Database Design Approach — StayBook

> **Status:** Approach proposal for the Database team; **no physical design is finalised**.
> **Owner:** Database team (2 members).
> **Source:** Original assignment §1–§2 (pp. 3–4), §7–§19 (pp. 8–19), §22–§24 (pp. 22–24).
> **Related:** [Normalization strategy](normalization-strategy.md) · [Transactions and concurrency](transaction-and-concurrency.md) · [Indexing strategy](indexing-strategy.md) · [Database team guidelines](database-team-guidelines.md) · [Conceptual domain model](../architecture/conceptual-domain-model.md)

## 1. Why this document exists

StayBook is a Database course project. The assignment's primary evaluation is the **quality of database design and implementation** (§1 p. 3; §22 pp. 22–23), and §2 p. 4 requires business rules, data-integrity conditions and sensitive operations (reservations, financial transactions) to be guaranteed **in the database as far as possible**, not only in application code.

This document sets out how the Database team will work and what it must investigate. It deliberately does **not** contain tables, columns, SQL, migrations or indexes — the conceptual model is still a draft and open questions remain.

## 2. How the Database team works

### 2.1 Phases and gates

| Phase | Activities | Output | Gate to next phase |
|---|---|---|---|
| **0. Requirements intake** | Read assignment; review FR/BR/OQ; clarify rules with Backend/Frontend/project lead; confirm data-driven requirements | List of entities, candidate attributes, invariants, unresolved questions | Every mandatory FR/BR has an owner/interpretation; blocking OQs (OQ-02, OQ-05, OQ-06, OQ-09, OQ-10, OQ-12) resolved or explicitly deferred |
| **1. Conceptual model** | Entity discovery from the 24 sections; relationship cardinalities; agree terminology; correct [conceptual-domain-model.md](../architecture/conceptual-domain-model.md) | Reviewed conceptual ERD | Teams agree the entity/relationship picture; uncertain edges resolved or marked |
| **2. Logical model** | Map conceptual model to relations; choose keys; list functional dependencies; normalise; define domain constraints; identify derived data and snapshots | Logical ERD, relational schema outline, constraint catalogue, normalization justification | Every BR has a proposed enforcement location; snapshot strategy agreed; NFR-07 addressed |
| **3. Physical design** | Choose data types, generate columns, primary/foreign/unique/check constraints; plan indexes; define views, routines, triggers; define DB roles/privileges; create migration files | DDL/migrations, seed/sample data, DB role scripts, index register, data dictionary | Schema builds cleanly from migrations on an empty database; constraints tested; DB review complete |
| **4. Verification & tuning** | Constraint tests, transaction/concurrency tests, data-quality checks, query plans (`EXPLAIN`/`ANALYZE`), report queries, access-privilege tests; iterate | Test evidence, query-plan notes, updated indexes/docs | All §24 mandatory scenarios pass for DB-owned behaviour; deterministic seed; documentation matches schema |
| **5. Delivery & defence** | Final migration/seed verification, data dictionary, normalization/index/transaction/access documentation, ERD for defence | Final DB artefacts + docs | A fresh environment can be created from scripts; every DB member can explain any object/query |

Phases may overlap slightly (Sprint 1 starts conceptual + logical; physical pieces arrive from Sprint 2), but **no DDL is written before the logical model for that area has been reviewed** by the Database team and shared with Backend.

### 2.2 The database is the last line of defence

The Backend may do early checks to give friendly errors, but every invariant listed in [business-rules.md](../requirements/business-rules.md) must have a database-level enforcement or a documented reason why it cannot be enforced there. "The backend checks it" is not sufficient (Assignment §2 p. 4).

For each rule the Database team must record:

| Question | Example |
|---|---|
| Which BR/FR does it enforce? | BR-26 (wallet never negative) |
| Where is it enforced? | Constraint, unique constraint, FK, trigger, stored routine, transaction + locking |
| What happens on violation? | Specific error/exception; backend maps it to a stable API error |
| How is it tested? | Positive + negative + concurrency test |
| Can it be bypassed? | Only by privileged users; documented and logged |

## 3. Guidance per domain area

These are **topics to investigate**, with the relevant requirements. No design is chosen here.

### 3.1 Identity, accounts and roles

- Accounts can be guests and hosts at once; administrators are role-scoped; passwords are never plaintext; activity/audit records exist.
- Investigate: how to model roles/capabilities (fixed vs data-driven); how to model authentication credentials securely; how to record user activity vs admin audit log; how to honour DB-level least privilege.
- Requirements: FR-01–FR-07, FR-60; BR-01–BR-03, BR-46; OQ-16, OQ-21.

### 3.2 Geography and catalogue

- Country → province → city hierarchy; accommodation coordinates + exact address; data-driven accommodation types and amenities.
- Investigate: uniqueness of names at each level; coordinate precision (and whether spatial extension is justified); many-to-many accommodation–amenity; whether amenity quantities/notes are needed (not specified — do not invent); rename propagation.
- Requirements: FR-08–FR-13; BR-05–BR-07.

### 3.3 Accommodations and approval

- Hosts own one-to-many accommodations; review status and activity status both required; only approved + active public/bookable; listing fields include capacity pair, check-in/out times, stay limits.
- Investigate: constraints between status fields; who can update what; what happens to historical bookings when a listing is edited or deactivated (snapshot requirement); image storage references; soft-delete vs status (history preservation).
- Requirements: FR-11–FR-15, FR-19, FR-56; BR-02, BR-04, BR-07; OQ-12.

### 3.4 Calendar, availability and stay limits

- Per-accommodation calendar; host-defined bookable dates, blocks, time limits; date-specific prices; every-night checks; no overlapping valid reservations; no blocking reserved dates; same-day turnover allowed; host cannot book own accommodation.
- Investigate: represent host blocks vs reservation occupancy (per-night rows vs date range, or both); enforce no-overlap with database constraints/logic; define what "host-defined bookable dates" means relative to default availability (opt-in dates vs blocked exceptions); check-in/out time vs night boundaries (OQ-09); stay-range validation (min/max); booking horizon/time limits; rescheduling/early checkout effects.
- Requirements: FR-16–FR-19; BR-08–BR-12; OQ-03, OQ-09.

### 3.5 Dynamic pricing

- Rule kinds: base, weekday, weekend, holiday/occasion, seasonal, specific date/range, extra-guest fee. Exactly one nightly price; final price = nightly sum + extra guest fees − discounts, never negative; financials frozen at booking.
- Investigate: common representation for rule scopes/date ranges; exclusions vs priorities; how to resolve overlapping rules deterministically (OQ-05); whether priority is explicit rank, specificity, or fixed hierarchy; precedence when a range rule covers multiple dates; extra-guest fee basis (OQ-12); rounding (OQ-10); how much pricing calculation belongs in DB (stored routines/views vs backend) given bonus criteria and maintainability.
- Requirements: FR-20–FR-22; BR-13–BR-15.

### 3.6 Discounts

- Host-created (own accommodations) and admin-created (whole platform); occasion/special/group; public vs private code; validity window; fixed/percentage with cap; total + per-user limits; active flag; eligibility verified before use; usage recorded after; host bears cost; post-discount amount is commission basis; final never negative; invalid/expired/exhausted codes rejected.
- Investigate: model for scope (accommodation, set/group, system-wide); audience (public, private user list); stacking and ordering (OQ-06); caps/rounding; usage counting and cancellation behaviour (OQ-07); concurrency on limited-use codes; how to record applied discounts on the booking for audit/history; automatic vs code-based discounts.
- Requirements: FR-23–FR-25; BR-16–BR-19; OQ-06, OQ-07, OQ-10.

### 3.7 Booking, wallet and ledger

- Atomic booking; wallet-only payments; balance never negative; no transaction applied twice; transaction references; no pending-payment state; unique tracking identifier; concurrent booking protection.
- Investigate: wallet balance as stored value vs derived from an immutable ledger (or both with reconciliation); concurrency mechanism for debits; idempotency-key storage and uniqueness; ledger transaction types and references (booking, cancellation, escrow release, test deposit, commission, host share); error mapping for insufficient funds/conflict; database-side functions/procedures for atomic operations if beneficial; generated identifiers vs natural keys.
- Requirements: FR-31–FR-41; BR-20–BR-30; OQ-02, OQ-10, OQ-15.

### 3.8 Escrow, commission and host income

- Payments held in escrow until earlier of refund-window expiry (72 h from payment by default) or stay start; host share + commission computed from amount actually paid after discount; on cancellation from the remaining amount; full refund → both zero; effective rate snapshotted with booking; no duplicate release; host income independent of stay completion; no bank settlement.
- Investigate: escrow representation (per-booking record vs ledger accounts/entries); state machine for held/released/refunded; how due-time is computed and indexed; idempotent release operation; race with cancellation and duplicate release; rounding; precedence of commission rates (OQ-04); what is stored on the reservation snapshot vs computed on release.
- Requirements: FR-42–FR-45, FR-48; BR-31–BR-36; OQ-04, OQ-10, OQ-11.

### 3.9 Cancellation and refunds

- Only before stay start and only while `Approved`; refund tiers by elapsed time since payment (<24 h 100%, 24–<48 h 50%, 48–<72 h 30%, ≥72 h 0%); atomic; once per reservation; no duplicate refund; policy snapshot at booking; cancellation after 72 h allowed with zero refund.
- Investigate: policy versioning (OQ-11); storing booking-time snapshot; calculating refund/remaining amounts and commission/host share from remaining; relation to escrow release timing; freeing calendar/occupancy; recording cancellation history; race between cancellation and settlement release; timezone/boundary handling (OQ-09).
- Requirements: FR-46–FR-49; BR-37–BR-41; OQ-09, OQ-11.

### 3.10 Reviews, views and favourites

- One review per completed reservation by that booking's guest; five rating criteria; averages; host reply; view events (accommodation, time, user if logged in); favourites.
- Investigate: rating storage (per-criterion columns vs rows; scale; aggregate maintenance via view/query vs stored aggregate); uniqueness constraints for one review per booking; host reply cardinality (OQ-14); view-event volume and repeat-view counting rule (OQ-08); how anonymous views are stored; average rating calculation including rounding; favourite uniqueness.
- Requirements: FR-29, FR-50–FR-54; BR-42; OQ-08, OQ-14.

### 3.11 Reports, audit and history

- At least 13 reports from recorded data using DB features; sensitive admin actions audited; history preserved and tamper-resistant; fees in Toman.
- Investigate: which reports can be plain SQL views/queries vs need materialised/precomputed data; define occupancy rate, popularity, averages, period comparisons; performance of date-range aggregations; audit log structure and write path; who can read reports; retention/immutability; how to prevent update/delete of financial history by application roles; report definitions documented and reproducible.
- Requirements: FR-58–FR-60; BR-43–BR-48.
- **Important:** occupancy-rate formula, "popularity" and the reporting period interface are not fully defined; agree with Backend/Frontend and record definitions.

### 3.12 Optional installment payment

Do not design unless [OQ-18](../requirements/open-questions.md#oq-18-optional-features-scope) selects it. If selected, investigate plan/installment tables, down-payment confirmation, due dates, remaining balance, duplicate payment prevention, and the three policy choices in [OQ-19](../requirements/open-questions.md#oq-19-installment-policy-if-pursued). Requirements: FR-62–FR-64; BR-49.

## 4. Choosing the enforcement mechanism

For each rule, the Database team must choose the **lowest-complexity mechanism that guarantees it**. Use this decision guide as a starting point (final choices documented per rule):

| Need | Preferred mechanism | Notes |
|---|---|---|
| Uniqueness / no duplicates | Primary key, unique constraint | Simplest, index-backed |
| Valid value/range/status | `NOT NULL`, `CHECK`, domain/type, FK to a lookup table | Prefer declarative constraints over triggers |
| Referential integrity | Foreign key | Define delete/update behaviour deliberately; never cascade-delete financial history |
| Conditional data validity (e.g. check-out after check-in) | `CHECK` where cross-row not needed | Cross-row rules need triggers/routines or transactions |
| Multi-table invariant / automatic derived updates | Trigger or stored function/procedure | Justify in documentation; triggers must be tested and explainable |
| Cross-night non-overlap | Constraint/transaction/locking design | Evaluate options in [transaction-and-concurrency.md](transaction-and-concurrency.md) |
| Multi-step atomic operations (booking, cancellation, release) | Single transaction; database routine/procedure where it improves atomicity and performance | Backend invokes one logical operation; all-or-nothing |
| Reporting | Views, aggregate queries, joins | Avoid duplicating raw data in application code |
| Access restriction | DB roles + `GRANT`/`REVOKE` (or equivalent) | Map to app roles; least privilege; test as each role |

**Avoid duplication of logic:** if the database enforces a rule, the backend should not maintain an alternative copy of the truth. The backend may pre-validate for UX, but must handle DB errors gracefully and must not assume the check succeeded before commit.

**Bonus-credit awareness:** §22 (pp. 22–23) gives bonus credit for correct stored-procedure use and trigger use, ORM fluency, DB-implemented core logic, and optional installments. Do not add procedures or triggers for their own sake; use them where they genuinely enforce a business rule or make an atomic operation correct. Each must be explainable at defence.

## 5. Historical snapshots and immutability

The following must remain stable after the fact, so live values cannot be the source of truth for history:

| Historical fact | Must be snapshotted at | Source |
|---|---|---|
| Nightly prices and total paid | Booking finalisation | §8 p. 10 (BR-15) |
| Discounts applied and amounts | Booking finalisation | §9–§10 |
| Commission rate | Booking time | §13 p. 13 (BR-33) |
| Cancellation policy | Booking time | §14 p. 15 (BR-40) |
| Guest details shown on reservation | Booking time | §11 p. 12 |
| Refund/settlement amounts and dates | When cancellation/release occurs | §14–§15 |
| Host share and commission actually recorded | Release/cancellation time | §13 p. 14 |

Reservation and financial history must never be deleted or tampered with (BR-45); design append-only ledgers/records where possible and restrict update/delete privileges. Accommodation text/details may be edited by the host over time; decide what booking-display snapshots are needed so old reservations remain explainable.

## 6. Database access control

The assignment expects database-level access control (e.g. `GRANT`/`REVOKE` or equivalent) for different roles (§22 p. 22). The Database team must:

- define which database identities/roles exist (e.g. application runtime, read-only reporting, migration/owner, test role — final set decided with Backend);
- map them to application roles (guest, host, admin) and operations; the backend may use a single runtime identity but must still implement row-level authorization, or use DB roles/session settings — **design decision to investigate**;
- grant least privilege, especially protecting financial history from updates/deletes;
- test that each role lacks forbidden privileges;
- document the mapping in a privilege matrix for defence.

Do not assume PostgreSQL-specific features are mandatory; if another SQL database is chosen, implement equivalent mechanisms.

## 7. Migrations, seeds and sample data

- **Migrations:** all schema changes are versioned scripts, reviewed by the Database team, rebuildable from an empty database. Decide migration ownership and tooling (see [database-team-guidelines.md](database-team-guidelines.md)); if the Backend ORM generates migrations, the Database team still reviews every schema change.
- **Seed data:** representative, deterministic and safe (no real personal data); covers all roles, geography, accommodation types/amenities, pricing/discount rules, completed/cancelled/in-progress bookings across refund windows, transactions, reviews and view events. Enough to demonstrate reports and edge cases.
- **Sample data:** delivered with final project (§24 p. 24); keep a canonical seed plus scenario-specific fixtures for tests.
- **Rollback:** for destructive changes, document rollback or forward-fix strategy; test migration up from empty and from previous version where feasible.

## 8. Documentation deliverables

By final delivery the Database team must be able to show:

1. ERD — conceptual, logical and final physical diagram.
2. Data dictionary — every table, column, type, nullability, default, key, constraint and business meaning.
3. Table/relationship descriptions.
4. Normalization rationale (FDs and decomposition; any denormalization exceptions).
5. Business rules → enforcement map.
6. Index register — each index, purpose and supporting query/plan evidence.
7. Transaction map — operations, atomic steps, failures and retries.
8. Concurrency/race analysis and test results.
9. DB access/privilege matrix.
10. Views, functions, procedures and triggers documentation (purpose, inputs/outputs, side effects).
11. Report query definitions and how each of the 13 reports is produced.
12. Migration and seed/run instructions (with backend/lead).
13. Test evidence for mandatory scenarios (with Testing).

## 9. Coordination with Backend and Frontend

| Counterpart | What the Database team must agree |
|---|---|
| Backend | Schema/contract changes; migration ownership; ORM mapping and generated SQL review; error codes for constraint violations; transaction boundaries; idempotency-key storage; which operations live in DB routines; views used by API; report queries; seeding for dev/test |
| Frontend | Which enums/status labels are exposed; search/filter semantics and sort keys; date/time display conventions; validation messages; report parameters; pagination needs |
| Project lead | Resolving OQs; approving schema-affecting decisions; sprint sequencing; ensuring DB reviews happen before backend merges |

Any schema or API-contract change must be raised in an issue, reviewed by the Database team and (if the API contract changes) the Frontend, before merging. Schema is not changed ad hoc in backend code.

## 10. Open questions the Database team must track

| Topic | Question |
|---|---|
| Booking confirmation | Auto-confirm on payment vs host approval (OQ-02) |
| No-show | Lifecycle when guest never checks in (OQ-03) |
| Pricing precedence | Which rule wins on overlapping nights (OQ-05) |
| Discount stacking | Combination, order, caps, rounding (OQ-06) |
| Discount scope/cost | Automatic vs code, admin campaign cost, restore usage (OQ-07) |
| View counting | Repeat view rule (OQ-08) |
| Time | Timezone and night boundaries (OQ-09) |
| Money | Rounding and precision (OQ-10) |
| Cancellation policy | Configurability and versioning (OQ-11) |
| Capacity | Extra-guest fee basis (OQ-12) |
| Commission | Rate precedence and scope (OQ-04) |
| Test wallet | Deposit rules (OQ-15) |
| Accounts | Blocking effects (OQ-16) |
| Reviews | Scale/criteria/moderation (OQ-14) |
| Roles | Admin composition (OQ-21) |
| Reporting | Occupancy rate/popularity formulas (FR-58 notes) |

No schema is created until these are at least explicitly decided or deferred with a documented assumption.
