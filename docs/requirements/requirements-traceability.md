# Requirements Traceability — StayBook

> **Status:** Baseline matrix for team review.
> **Purpose:** Link every requirement and rule to its source in the original assignment and to the provisional sprint plan.
> **Source page numbers:** [original-assignment.pdf](../project/original-assignment.pdf). Section numbers are the assignment's own (§1–§24).
> **Related:** [Functional requirements](functional-requirements.md) · [Non-functional requirements](non-functional-requirements.md) · [Business rules](business-rules.md) · [Open questions](open-questions.md) · [Roadmap](../planning/roadmap.md)

## How to read this matrix

- **M** = mandatory; **O** = optional/bonus. All requirements are mandatory unless marked `[OPT]` in [functional-requirements.md](functional-requirements.md).
- **Sprint** is provisional and follows the seven-sprint plan in §21 (pp. 20–21). It is **not a confirmed timeline**: the cover page says five sprints (see [OQ-01](open-questions.md#oq-01-sprint-count-contradiction)). "Optional" items are deferred unless [OQ-18](open-questions.md#oq-18-optional-features-scope) selects them.
- **BR** links point to invariants in [business-rules.md](business-rules.md).
- Where the assignment leaves a rule to the team, the item appears in [open-questions.md](open-questions.md) instead of being silently decided here.

## 1. Functional requirements → source → sprint

| ID | Requirement (summary) | M/O | Source (assignment) | Sprint | Rules |
|---|---|---:|---|---|---|
| FR-01 | Register, log in, manage account | M | §4 p. 7 | 2 | BR-03 |
| FR-02 | One account as guest and host without double registration | M | §3 p. 4; §4 p. 7 | 2 | BR-01 |
| FR-03 | Store identity, contact information and account status | M | §4 p. 7 | 2 | — |
| FR-04 | Admin activate, deactivate or block accounts | M | §4 p. 7; §17 p. 17 | 2 | — |
| FR-05 | Record user activity history | M | §4 p. 7; §17 p. 17 | 6 | — |
| FR-06 | Role-scoped access; host limited to own resources | M | §4 p. 7; §17 p. 17 | 2 (hardening 7) | BR-02 |
| FR-07 | Secure credential authentication | M | §4 p. 7; §19 p. 19 | 2 | BR-03 |
| FR-08 | Manage country/province/city hierarchy | M | §5 p. 7 | 2 | BR-06 |
| FR-09 | Link accommodation to location, exact address and coordinates | M | §5 p. 7; §6 p. 8 | 2 | BR-07 |
| FR-10 | Search and report by geographic location | M | §5 p. 7 | 3 (reports 6) | — |
| FR-11 | Host registers, edits and manages accommodations | M | §6 p. 7; §17 p. 16 | 2 | BR-02 |
| FR-12 | Accommodation data fields and statuses | M | §6 pp. 7–8 | 2 | BR-07 |
| FR-13 | Manageable accommodation types and amenities | M | §6 p. 8 | 2 | BR-05 |
| FR-14 | Admin approval; only approved and active listings public | M | §3 p. 6; §6 p. 8 | 2 | BR-04 |
| FR-15 | Host manages photos, amenities, rules and check-in/out times | M | §17 p. 16 | 2 | BR-02 |
| FR-16 | Per-accommodation calendar of free/blocked/reserved dates | M | §7 p. 8 | 3 | BR-08 |
| FR-17 | Host calendar operations and date-specific prices | M | §7 pp. 8–9 | 3 | BR-09 |
| FR-18 | Per-night availability validation | M | §7 p. 9; §11 p. 12 | 3 | BR-11, BR-20 |
| FR-19 | Prevent overlapping reservations and blocking reserved dates | M | §7 p. 9; §19 p. 19 | 3 (concurrency 4) | BR-08, BR-09, BR-10 |
| FR-20 | Dynamic pricing rule types | M | §8 pp. 9–10 | 3 | — |
| FR-21 | Resolve one nightly price and compute final amount | M | §8 p. 10 | 3 | BR-13, BR-14 |
| FR-22 | Freeze booking financial information | M | §8 p. 10 | 3 | BR-15 |
| FR-23 | Host and admin discount definition | M | §9 p. 10 | 3 | BR-17 |
| FR-24 | Discount attributes, scope and limits | M | §9 p. 10 | 3 | BR-16, BR-18 |
| FR-25 | Validate discount eligibility and record usage | M | §9 p. 10 | 3 | BR-16, BR-19 |
| FR-26 | Search and filter accommodations | M | §10 p. 11 | 3 | — |
| FR-27 | Sort results by price, rating, popularity, newest | M | §10 p. 11 | 3 | — |
| FR-28 | Availability-aware search results | M | §10 p. 12 | 3 | BR-20, BR-11 |
| FR-29 | Save and manage favourites | M | §10 p. 11 | 3 | — |
| FR-30 | Optional comparison of accommodations | O | §10 p. 11 | Optional | — |
| FR-31 | Show final amount before confirmation | M | §11 p. 12 | 4 | BR-14 |
| FR-32 | Atomic booking: checks, wallet debit, ledger, reservation | M | §11 p. 12 | 4 | BR-08, BR-21, BR-23, BR-24, BR-30 |
| FR-33 | Unique reservation tracking identifier | M | §11 p. 12 | 4 | — |
| FR-34 | No pending-payment hold state | M | §11 p. 12 | 4 | BR-22 |
| FR-35 | Reservation statuses and valid transitions | M | §11 p. 12 | 4 | BR-25 |
| FR-36 | Record check-in and check-out; complete reservation | M | §11 p. 12; §17 p. 17 | 4 | BR-25 |
| FR-37 | Wallet for every user; payments only from wallet | M | §3 p. 4; §12 p. 13 | 4 | BR-26, BR-30 |
| FR-38 | View balance; test deposit with recorded result | M | §12 p. 13 | 4 | BR-29 |
| FR-39 | Deduct booking payment and assign unique transaction ID | M | §12 p. 13 | 4 | BR-27, BR-28 |
| FR-40 | Record refunds and host income; view financial history | M | §12 p. 13 | 4–5 | BR-27 |
| FR-41 | Transaction type, amount, timestamp and reference | M | §12 p. 13 | 4 | BR-27 |
| FR-42 | Commission rates and booking-time rate snapshot | M | §13 p. 13 | 5 | BR-33 |
| FR-43 | Escrow holding and release | M | §3 p. 6; §13 pp. 13–14 | 5 | BR-31, BR-34 |
| FR-44 | Host share and commission calculation | M | §13 pp. 13–14; §14 p. 14 | 5 | BR-32 |
| FR-45 | Host income view; no bank settlement request | M | §13 pp. 13–14 | 5 | BR-35 |
| FR-46 | Cancellation eligibility | M | §14 p. 14 | 5 | BR-37 |
| FR-47 | Refund tiers by elapsed time | M | §14 p. 14 | 5 | BR-38 |
| FR-48 | Atomic, one-time, idempotent cancellation | M | §14 pp. 14–15 | 5 | BR-39, BR-40, BR-08, BR-09 |
| FR-49 | Cancellation after 72 hours with zero refund | M | §14 p. 15 | 5 | BR-41 |
| FR-50 | Review eligibility: completed stay, one per reservation | M | §15 p. 15 | 6 | BR-42 |
| FR-51 | Five-criteria rating and review content | M | §15 p. 15 | 6 | — |
| FR-52 | Average ratings, review display and host reply | M | §15 p. 15 | 6 | — |
| FR-53 | Record accommodation view events | M | §16 p. 16 | 6 | — |
| FR-54 | View reports and comparison with bookings | M | §16 p. 16 | 6 | — |
| FR-55 | Guest panel capabilities | M | §17 p. 16 | 2–6 | BR-02 |
| FR-56 | Host panel capabilities | M | §17 pp. 16–17 | 2–6 | BR-02 |
| FR-57 | Administrator panel capabilities | M | §17 p. 17 | 2–6 | — |
| FR-58 | 13 required operational, statistical and financial reports | M | §18 p. 18 | 6 | BR-48 |
| FR-59 | Generate reports with database capabilities | M | §18 p. 18 | 6 | BR-48 |
| FR-60 | Admin audit log for sensitive actions | M | §17 p. 17 | 6 (capture from 2) | BR-46 |
| FR-61 | Cross-cutting data-integrity enforcement | M | §19 p. 19 | 2–7 | BR-08, BR-21, BR-24, BR-26, BR-28, BR-43, BR-44, BR-45 |
| FR-62 | Optional installment plan definition and tracking | O | §23 p. 23 | Optional | BR-49 |
| FR-63 | Optional installment payment; no duplicate payment | O | §23 p. 23 | Optional | BR-49, BR-28 |
| FR-64 | Optional installment policy decisions documented | O | §23 p. 23 | Optional | — |

## 2. Non-functional requirements → source

| ID | Quality area | M/O | Source (assignment) |
|---|---|---:|---|
| NFR-01 | Integrity enforced in the database | M | §2 p. 4; §19 p. 19 |
| NFR-02 | Atomicity of multi-step operations | M | §11 p. 12; §12 p. 13; §14 p. 15 |
| NFR-03 | Concurrency correctness | M | §11 p. 12; §19 p. 19 |
| NFR-04 | Credential security | M | §4 p. 7; §19 p. 19 |
| NFR-05 | Role isolation and DB-level least privilege | M | §4 p. 7; §17 p. 17; §22 p. 22 |
| NFR-06 | Auditability and preserved history | M | §17 p. 17; §19 p. 19 |
| NFR-07 | Data quality and referential integrity | M | §19 p. 19 |
| NFR-08 | Financial correctness | M | §8 p. 10; §9 p. 11; §12 p. 13; §14 p. 14 |
| NFR-09 | Query performance and indexing | M | §22 p. 22; §24 p. 24 |
| NFR-10 | Database-driven reporting | M | §18 p. 18 |
| NFR-11 | Toman consistency | M | §2 p. 4 |
| NFR-12 | Data-driven configurability | M | §6 p. 8; §9 p. 10; §13 p. 13; §17 p. 17 |
| NFR-13 | Maintainability and documented decisions | Derived quality goal | §1 p. 3; §24 p. 24 |
| NFR-14 | Usability of role panels | Qualitative | §17 pp. 16–17; §22 p. 22 |
| NFR-15 | Technology neutrality | M (constraint) | §2 p. 4 |
| NFR-16 | Complete, runnable, integrated delivery | M | §1 p. 3; §2 p. 4; §24 p. 24 |

## 3. Business rules → source

| ID | Rule (summary) | Source (assignment) |
|---|---|---|
| BR-01 | A single account may hold both guest and host capabilities at the same time, without a second registration | §3 p. 4; §4 p. 7 |
| BR-02 | Each role may access only the functions and information belonging to that role | §4 p. 7; §17 p. 17 |
| BR-03 | A password must never be stored in plaintext | §4 p. 7; §19 p. 19 |
| BR-04 | An accommodation is publicly visible and bookable only when it is **both approved and active** | §3 p. 6; §6 p. 8 |
| BR-05 | Accommodation types and amenities are data, not hard-coded schema; adding a new type or amenity must never require a… | §6 p. 8 |
| BR-06 | Geographic hierarchy is strictly country → province → city: every city belongs to exactly one province and every… | §5 p. 7 |
| BR-07 | Every accommodation must be linked to a city in the geographic hierarchy and must carry its exact address and… | §5 p. 7; §6 p. 8 |
| BR-08 | For a given accommodation, no two valid reservations may overlap in dates/nights | §7 p. 9; §19 p. 19 |
| BR-09 | A host must not be able to block dates that belong to a valid reservation | §7 p. 9 |
| BR-10 | A guest's check-out date may equal the next guest's check-in date; only nights must not overlap | §7 p. 9 |
| BR-11 | Availability must be evaluated for every night of the requested range, not just the first or last date | §7 p. 9 |
| BR-12 | A host must not be able to reserve their own accommodation | §7 p. 9 |
| BR-13 | For each night exactly one valid price must be selected | §8 p. 10 |
| BR-14 | Final booking amount = sum of nightly prices over the stay + extra-guest fees − valid discounts | §8 p. 10; §9 p. 11 |
| BR-15 | Financial information of a reservation is fixed when the reservation is finalised | §8 p. 10 |
| BR-16 | Before any discount is applied, every eligibility condition must be verified (active, validity window, usage limit,… | §9 p. 10 |
| BR-17 | The cost of a discount is borne by the host; the final amount after discount is the basis for calculating platform… | §9 p. 11 |
| BR-18 | Discount combination/stacking and application order must follow the team's documented rules; discounts must never… | §9 p. 11 |
| BR-19 | The platform must not apply a discount code that is invalid, expired, exhausted, inactive or not permitted for the… | §9 p. 10; §24 p. 24 |
| BR-20 | Search results must reflect real availability and status for the requested date range | §10 p. 12 |
| BR-21 | Booking is one atomic operation | §11 p. 12 |
| BR-22 | There is no "awaiting payment" hold state | §11 p. 12 |
| BR-23 | If the wallet balance is insufficient, or the accommodation is not available/eligible, no reservation is created and… | §11 p. 12 |
| BR-24 | When two or more requests compete for the same accommodation and overlapping period, at most one may succeed; no… | §11 p. 12; §19 p. 19 |
| BR-25 | Reservation status is always one of: **Approved (confirmed)**, **In Progress (staying)**, **Completed**, **Cancelled** | §11 p. 12 |
| BR-26 | Wallet balance must never become negative | §12 p. 13; §19 p. 19 |
| BR-27 | Wallet balance must never change without a valid recorded transaction | §12 p. 13 |
| BR-28 | A financial transaction must never be applied twice, including under duplicate requests (`idempotency`) | §12 p. 13; §19 p. 19 |
| BR-29 | A failed test deposit must leave the wallet balance unchanged | §12 p. 13 |
| BR-30 | All booking payments are made only from the user's wallet; no real bank gateway is required | §3 p. 4; §12 p. 13 |
| BR-31 | Reservation funds are held in the escrow account until the earlier of the refund-window deadline (default: 72 hours… | §3 p. 6; §13 pp. 13–14 |
| BR-32 | Host share and platform commission are computed from the amount actually paid after discount | §13 pp. 13–14; §14 p. 14 |
| BR-33 | The effective commission rate is recorded with the reservation at booking time | §13 p. 13 |
| BR-34 | A host-share credit or commission record must never be transferred twice | §13 p. 13 |
| BR-35 | Host income release is not dependent on the end of the stay; no bank settlement request is required for the host | §13 p. 14 |
| BR-36 | The platform must never allow payment release that contradicts the reservation state or the booking-time financial… | §13 pp. 13–14 |
| BR-37 | Cancellation is permitted only before the stay starts and only while the reservation status is `Approved` | §14 p. 14 |
| BR-38 | Refund percentage is based on time elapsed since payment: less than 24 h → 100%; 24 h to less than 48 h → 50%; 48 h… | §14 p. 14 |
| BR-39 | Cancellation is atomic: all steps complete or none do | §14 p. 15 |
| BR-40 | The cancellation policy in force at booking time is preserved for that reservation; later policy changes by the… | §14 p. 15 |
| BR-41 | After 72 hours and before the stay starts, cancellation is still possible but with zero refund | §14 p. 15 |
| BR-42 | Only the guest holding a `Completed` reservation for an accommodation may review it | §15 p. 15 |
| BR-43 | Duplicate or invalid data must be rejected everywhere — for example a check-out date/time before check-in, a… | §19 p. 19 |
| BR-44 | Referential integrity must hold: no record may reference a row that does not exist | §19 p. 19 |
| BR-45 | Reservation and financial history must not be deleted or tampered with | §19 p. 19 |
| BR-46 | Every sensitive administrative action must have an audit record: who performed it, when, and the relevant details | §17 p. 17 |
| BR-47 | All monetary amounts are stored and calculated in Toman | §2 p. 4 |
| BR-48 | Reports must be generated from recorded database data using database capabilities (SQL queries, aggregates, joins,… | §18 p. 18 |
| BR-49 | An installment booking is confirmed only after successful payment of the required down payment; no "awaiting… | §23 p. 23 |

## 4. Evaluation criteria → requirement coverage

| Evaluation criterion (§22 pp. 22–23) | Where addressed |
|---|---|
| Principled schema, relationships, keys, constraints | [Database design approach](../database/database-design-approach.md); FR-11–FR-25; BR-04–BR-19 |
| Normalization and avoiding redundancy | [Normalization strategy](../database/normalization-strategy.md); NFR-07 |
| Correct and justified indexes | [Indexing strategy](../database/indexing-strategy.md); NFR-09 |
| Transactions and concurrency | [Transaction and concurrency](../database/transaction-and-concurrency.md); FR-32, FR-43, FR-48; BR-21, BR-24, BR-31, BR-39 |
| Database-level access control | [Database team guidelines](../database/database-team-guidelines.md); NFR-05 |
| Query optimization and execution plans | [Indexing strategy](../database/indexing-strategy.md); NFR-09 |
| Backend architecture and correctness | [Architecture overview](../architecture/architecture-overview.md); backend FRs |
| Frontend principles and usability | [Architecture overview](../architecture/architecture-overview.md); FR-55–FR-57; NFR-14 |
| Bonus: stored procedures, triggers, DB logic, ORM | [Database design approach](../database/database-design-approach.md) §4; [Technology stack](../decisions/technology-stack.md) |
| Optional features (installments, comparison) | FR-30, FR-62–FR-64; OQ-18, OQ-19 |

## 5. Mandatory defence scenarios → coverage

Assignment §24 (p. 24) lists scenarios checked live. They are traced to tests in [testing-strategy.md](../testing/testing-strategy.md).

| Scenario (§24 p. 24) | Requirement / rule |
|---|---|
| Successful booking end-to-end with correct wallet deduction | FR-31–FR-33, FR-37, FR-39; BR-21, BR-30 |
| Insufficient wallet balance: booking rejected, nothing changed | FR-32; BR-23, BR-26 |
| Two concurrent reservations for the same accommodation and period: only one succeeds | FR-19, FR-32; BR-08, BR-24 |
| Invalid discount is not accepted | FR-25; BR-16, BR-19 |
| Invalid, expired or exhausted discount code | FR-25; BR-19 |
| Cancellation across all four time windows with correct refund | FR-47; BR-38, BR-39 |
| Duplicate refund request does not produce a duplicate refund | FR-48; BR-28, BR-39 |
| Attempting to cancel the same reservation twice does not cause a second refund | FR-48; BR-39 |
| Reports are built from real recorded data | FR-58–FR-59; BR-48 |
| Optional live query change or execution by the team | NFR-09; §24 p. 24 |

## 6. Unresolved traceability gaps

- **Sprint count** — two different numbers in the assignment (cover: five; §21: seven): [OQ-01](open-questions.md#oq-01-sprint-count-contradiction).
- **Rule gaps** — where a mandatory requirement depends on an undefined policy, the open question is the placeholder: OQ-02–OQ-17 and OQ-20–OQ-21.
- **Non-functional targets** — no numeric performance/scale targets exist in the assignment: [OQ-20](open-questions.md#oq-20-performance-and-scale-targets).
- **Optional scope** — FR-30 and FR-62–FR-64 remain optional until [OQ-18](open-questions.md#oq-18-optional-features-scope) is decided.
