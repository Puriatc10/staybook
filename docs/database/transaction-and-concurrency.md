# Transactions and Concurrency — StayBook

> **Status:** Analysis and design checklist for the Database and Backend teams. **No locking scheme, isolation level, constraint or SQL is finalised here.**
> **Source:** Assignment §11 p. 12; §12 p. 13; §13 pp. 13–14; §14 pp. 14–15; §19 p. 19; §22 p. 22; §24 p. 24.
> **Related:** [Business rules](../requirements/business-rules.md) · [Database design approach](database-design-approach.md) · [Indexing strategy](indexing-strategy.md) · [Testing strategy](../testing/testing-strategy.md)

## 1. What must always hold

The following invariants come from [business-rules.md](../requirements/business-rules.md). Each must survive failures, duplicate requests and concurrent users.

| Invariant | Rule |
|---|---|
| One accommodation never has two valid reservations with overlapping dates | BR-08 |
| Dates carrying a valid reservation cannot be blocked | BR-09 |
| Booking is all-or-nothing; failure leaves no partial reservation, no debit, no inconsistent data | BR-21, BR-22 |
| Insufficient balance / unavailable accommodation changes nothing | BR-23 |
| Concurrent requests for the same accommodation/period produce at most one success | BR-24 |
| Wallet balance never goes negative | BR-26 |
| Balance changes only with a recorded transaction | BR-27 |
| A transaction is never applied twice (duplicate request / retry / double click) | BR-28 |
| Failed test deposit leaves balance unchanged | BR-29 |
| Escrow splits host share and commission exactly once after the release condition | BR-31, BR-33, BR-34, BR-35 |
| Cancellation refund is correct for the elapsed-time tier, atomic, once only | BR-37–BR-41 |
| Discount usage limits (total and per-user) are not exceeded and usage is recorded only for successful bookings | BR-16, BR-19 |
| History (reservations, financial records) is preserved and not tampered with | BR-45 |

## 2. Operations that must be atomic

For each operation, the **whole step list is one transaction**. If any step fails, none of its effects may persist.

| Operation | Steps that must succeed or fail together | Idempotency needed? | Requirements |
|---|---|---|---|
| **Create booking** | Re-check eligibility (approved+active, not host's own, capacity/guest count, stay min/max), re-check availability for every night, resolve accepted price and discounts, verify discount conditions, verify sufficient wallet balance, debit wallet, write payment transaction + ledger, record discount usage, create reservation with tracking identifier and financial/commission/policy snapshots, mark the nights/dates unavailable | **Yes** — repeated clicks, retries, duplicate requests | FR-19, FR-31–FR-35, FR-37–FR-39, FR-41; BR-08, BR-20–BR-24, BR-26–BR-30 |
| **Test deposit** | Increase wallet balance, record deposit transaction with result. A failed deposit records the failure outcome without changing balance | **Yes** — duplicate request must not double-credit | FR-38; BR-27, BR-29 |
| **Cancel reservation** | Check status is `Approved`, check current time is before stay start, calculate refund from the snapshot and elapsed time since payment, update status to `Cancelled`, credit refund transaction to guest wallet, compute commission/host share from retained amount, write corresponding ledger entries (or reverse/substitute per design), free the dates, record cancellation event/history | **Yes** — repeated cancel returns already-cancelled; no second refund | FR-46–FR-49; BR-37–BR-41 |
| **Escrow release** | Re-check reservation state, verify not already released, credit host share to host wallet, record commission, mark escrow released with timestamps, write ledger entries | **Yes** — a scheduled job/lazy trigger may run more than once | FR-43–FR-44; BR-31–BR-36 |
| **Escrow release + cancellation at/after 72 h** | Release remains correct; cancellation after 72 h gives zero refund and does not credit host/commission twice; calendar freed; status becomes Cancelled | **Yes** | BR-31, BR-35, BR-41 |
| **Optional installment payment** | Debit wallet, record installment payment, update remaining debt/installment status, prevent duplicate payment; booking confirmed only after down payment | **Yes** | FR-62–FR-63; BR-49 |
| **Review submission** | Verify completed status and ownership, insert review once per reservation with scores | Unique constraint sufficient; no multi-step ledger effects | FR-50–FR-51; BR-42 |
| **Check-in / check-out** | Validate current status, record check-in/check-out timestamp/actor, move status atomically | Idempotent by status check; duplicate submissions should not create inconsistent state | FR-36; BR-25; OQ-03 |

**Placeholders:** "mark the nights/dates unavailable" may be implemented as per-night occupancy rows, by reservation date-range constraints, or by calendar entries updated in the transaction. The design choice belongs to the Database team; the invariant is that no partial state or overlap can exist.

## 3. Concurrency hazards and controls to evaluate

This table lists **hazards** and **candidate controls**. The Database team chooses and documents the final mechanism after prototyping with the real database engine. No mechanism below is accepted yet.

| Hazard | Example scenario | Candidate controls to evaluate | Required outcome / test |
|---|---|---|---|
| **Double booking** | Two guests submit the same accommodation for the same night at the same moment | Overlap-preventing constraint/logic (e.g. exclusion on date range); per-night row primary key; row-level lock on accommodation/calendar before insertion; serializable transaction with retry | Exactly one succeeds; other gets a conflict error; no orphan financial entries |
| **Wallet overdraw** | Two bookings debit the same wallet at the same time, or balance near zero | Conditional atomic update; row lock on wallet; balance check in same transaction; non-negative constraint as final guard | One or both succeed only if balance covers them; never negative; ledger matches balance |
| **Duplicate booking request** | Client retries after timeout; user double-clicks "Reserve" | Idempotency key stored with unique constraint; request returns the original result on replay; status-code conventions for replay vs new | Only one reservation, one debit; same tracking ID returned for replay |
| **Duplicate transaction / double refund** | Cancel request sent twice; retry after network timeout; release job reruns | Unique business key/idempotency constraint on operation; state transition guarded by current status; ledger unique references; transaction isolation | No second credit/debit; second cancel returns existing cancelled result or clear error without side effects |
| **Cancel vs release race** | Cancellation arrives exactly as escrow release runs at 72 h or stay start | Order via row lock/atomic state transition on reservation; release checks status; cancellation checks release state; deterministic rule based on authoritative timestamps | Exactly one consistent financial outcome: either cancellation with proper refund split or release + zero-refund cancel; never both release and refund of the same funds |
| **Two concurrent cancels** | Same reservation cancelled from two tabs/clients | Status transition guard (`Approved → Cancelled` once); unique cancellation record; row lock; re-check in transaction | One cancellation; one refund; calendar freed once |
| **Discount usage race** | Two bookings attempt to use the last allowed use of a code | Atomic usage count check+increment within booking transaction; lock on discount/usage scope; constraint that prevents exceeding hard limit if representable | Limit not exceeded; only successful bookings record usage |
| **Expired discount at booking time** | Code valid when page loaded, expires before click | Re-validate validity window/status inside the booking transaction against database time | Expired/invalid code rejected; no booking created |
| **Price/rule change during booking** | Host changes a price or discount while guest is booking | Resolve price and snapshot inside the booking transaction from current rules; snapshot amounts on reservation; later changes do not touch existing reservations | Booking either uses a consistent snapshot from its transaction or fails cleanly; historical bookings unchanged (BR-15) |
| **Ownership/role race** | Host/admin deactivated while acting | Re-check account status/role in the operation transaction or at authorization boundary; errors mapped clearly | Action either completes under valid authorization or is rejected; no partial effect |
| **Concurrent releases for one booking** | Two scheduler workers/lazy triggers both try to release | Idempotency unique key on release event; conditional state change; row lock; re-check | Host credited once; commission recorded once |
| **Lost update on balances/counters** | Two read-modify-write requests overwrite each other | Atomic UPDATE with predicate; row locking; optimistic version; append-only ledger and derived balance | Final state equals serial application of successful operations; no lost update |
| **Read skew in reports** | Report runs while booking is mid-transaction | Report queries read only committed data; accept snapshot/committed-read semantics; optionally run reports in a read-only transaction | Reports never show half a booking or a debit without its reservation |
| **Optional installment duplicate** | Same installment paid twice concurrently | Unique payment reference per installment; conditional status check; row lock | Single payment per installment; debt correct |

## 4. Transaction boundaries and isolation considerations

### Where transactions live (to decide with Backend)

- **Booking, cancellation, escrow release, deposit, installment payment** are backend use-cases that must run inside one database transaction. If a database stored procedure/function is used for an operation, it must still be one transaction with the same guarantees.
- **No external calls inside a transaction** — there is no payment gateway, email or SMS in the baseline. Logging/audit inserts that belong to the operation should be inside the same transaction where consistency matters; non-critical logging can be outside if failures are acceptable (decide which).
- **Validation before write is not enough**: every invariant that a concurrent request could break must be re-checked under the transaction's concurrency control, or enforced by a constraint. Avoid "check first, write later" across separate transactions.

### Isolation level and retries to evaluate

- **Read Committed + explicit locking / atomic conditional updates** is often sufficient and simpler; evaluate against each hazard above.
- **Serializable** gives strongest correctness but requires retry handling for serialization failures and careful transaction length; evaluate for booking/wallet/cancellation.
- Write down the chosen isolation level per operation, the locks/constraints used, lock ordering to avoid deadlocks, and retry policy.
- Retries must be **safe for idempotent operations**: retry only transient serialization/deadlock/connection failures; never retry after an ambiguous commit without an idempotency key; return deterministic validation errors (insufficient funds, unavailable) without retrying.
- Keep transactions short; do not hold locks while rendering responses or running reports.

### Database clock and boundary conditions

- Expiry checks (discount validity, stay start, 72-hour release, refund tiers) must use one authoritative time source (database time or backend clock consistently) and the timezone decision in OQ-09.
- Boundaries matter: "24 hours to less than 48" — exactly 24 h falls in the 50% tier; exactly 48 h in the 30% tier; exactly 72 h in the 0% tier. Test exact-boundary timestamps.
- Decide whether an escrow release is evaluated lazily (when host/guest reads income or a background check runs) or by a scheduled job; both must be idempotent and must not alter historical calculations.

## 5. Idempotency design considerations

The assignment says a transaction must never be applied twice, giving examples of a duplicate key or request repetition (§12 p. 13), and the defence tests duplicate refund/cancel attempts (§24 p. 24).

The teams must decide, document and test:

1. **Which operations require an idempotency key** — at minimum: create booking, cancel reservation, test deposit, escrow release, optional installment payment. Check-in/out and review use status/uniqueness guards.
2. **Where the key comes from** — client-generated key sent with the request (best for user-initiated actions) or server-derived operation key with uniqueness constraint (needed for release jobs).
3. **Storage and uniqueness** — unique constraint on (operation type, key) or equivalent; store outcome/response reference so retries can return the original result; scope to the user/operation so keys cannot collide across users.
4. **Behaviour on replay** — return the original success result (same tracking ID / reservation) or a defined idempotent response; never create a second effect. A reused key with a different request body must be rejected.
5. **Expiry/cleanup** — if keys expire, expired key reuse semantics must be documented; at review time the team must justify any expiry.
6. **Transaction ordering** — key reservation/effect in the same transaction as the operation so a crash cannot leave an idempotency record without its effect (or vice versa), unless a documented design handles it.

## 6. Race scenarios to walk through (design review checklist)

1. Two guests book the same accommodation for the same night — both payments must not succeed.
2. Two guests book overlapping (not identical) ranges — only one succeeds.
3. Two guests book different accommodations concurrently — both may succeed.
4. Guest books twice rapidly (same request) — one reservation, one debit, same tracking ID on replay.
5. Wallet has exactly the booking amount; two bookings race — one succeeds; balance never negative.
6. Guest cancels while the 72-hour release is executing — one consistent outcome, no double credit/refund.
7. Guest cancels twice concurrently — one refund.
8. Guest cancels after release but before stay start — 0% refund, no clawback, status cancelled, calendar freed (BR-41).
9. Release job reruns after a failure at any step — no duplicate host credit/commission.
10. Discount with one remaining use is submitted by two bookings — at most one succeeds with the discount.
11. Price/discount changes during booking — booking has one consistent snapshot; previous bookings unchanged.
12. Test deposit fails mid-operation — balance unchanged; result recorded.
13. Installment (if implemented) submitted twice — one payment per installment.

## 7. Verification plan

Every hazard above needs an automated concurrency/integration test (details in [testing-strategy.md](../testing/testing-strategy.md)). Tests must:

- run against the **real database engine** (same family/version as delivery), not mocks;
- use separate connections/threads/processes for concurrent requests;
- assert both **final state** and **absence of partial artifacts** (no orphan ledger rows, no extra reservations, balance invariance);
- repeat enough iterations to catch interleavings, with deterministic setup/teardown;
- verify the database rejects direct invalid operations even if application-level checks are bypassed.

## 8. Open questions

| Topic | Link |
|---|---|
| Reservation confirmation semantics | [OQ-02](../requirements/open-questions.md#oq-02-reservation-confirmation-model) |
| No-show and check-in/out edge cases | [OQ-03](../requirements/open-questions.md#oq-03-no-show-and-check-inout-edge-cases) |
| Pricing precedence | [OQ-05](../requirements/open-questions.md#oq-05-pricing-rule-precedence) |
| Discount stacking | [OQ-06](../requirements/open-questions.md#oq-06-discount-stacking-and-order) |
| Discount usage restoration on cancellation | [OQ-07](../requirements/open-questions.md#oq-07-discount-scope-codes-and-cost) |
| Timezone and boundaries | [OQ-09](../requirements/open-questions.md#oq-09-timezone-and-night-boundaries) |
| Money rounding | [OQ-10](../requirements/open-questions.md#oq-10-money-precision-and-rounding) |
| Cancellation policy versioning | [OQ-11](../requirements/open-questions.md#oq-11-cancellation-policy-configuration) |
| Commission rate precedence | [OQ-04](../requirements/open-questions.md#oq-04-commission-rate-precedence) |
