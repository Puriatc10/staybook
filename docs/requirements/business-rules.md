# Business Rules — StayBook

> **Status:** Baseline draft for team review.
> **Definition:** A business rule (`BR-xx`) is an invariant that must always hold, regardless of how a feature is implemented. Functional capabilities are in [functional-requirements.md](functional-requirements.md); enforcement design is discussed in [transaction-and-concurrency.md](../database/transaction-and-concurrency.md).
> **Source:** Original assignment §2–§19 (pp. 4–19) and §23 p. 23. **Related:** [Traceability](requirements-traceability.md) · [Open questions](open-questions.md)

Where the assignment requires a rule to be enforced "in the database as far as possible" (§2 p. 4), that is stated in the rule. The exact mechanism (constraint, trigger, procedure, transaction, privilege) is a design decision for the Database team and must be documented.

---

## A. Identity, roles and access

| ID | Rule | Source |
|---|---|---|
| BR-01 | A single account may hold both guest and host capabilities at the same time, without a second registration. | §3 p. 4; §4 p. 7 |
| BR-02 | Each role may access only the functions and information belonging to that role. A host may manage only their own accommodations and the activity/reservations attached to them. | §4 p. 7; §17 p. 17 |
| BR-03 | A password must never be stored in plaintext. | §4 p. 7; §19 p. 19 |

## B. Catalogue and geography

| ID | Rule | Source |
|---|---|---|
| BR-04 | An accommodation is publicly visible and bookable only when it is **both approved and active**. Pending, rejected, inactive or unapproved listings must not be shown or booked. | §3 p. 6; §6 p. 8 |
| BR-05 | Accommodation types and amenities are data, not hard-coded schema; adding a new type or amenity must never require a database structure change. | §6 p. 8 |
| BR-06 | Geographic hierarchy is strictly country → province → city: every city belongs to exactly one province and every province to exactly one country. | §5 p. 7 |
| BR-07 | Every accommodation must be linked to a city in the geographic hierarchy and must carry its exact address and geographic coordinates. | §5 p. 7; §6 p. 8 |

## C. Calendar and availability

| ID | Rule | Source |
|---|---|---|
| BR-08 | For a given accommodation, no two valid reservations may overlap in dates/nights. This must be enforced even under concurrent requests. | §7 p. 9; §19 p. 19 |
| BR-09 | A host must not be able to block dates that belong to a valid reservation. | §7 p. 9 |
| BR-10 | A guest's check-out date may equal the next guest's check-in date; only nights must not overlap. | §7 p. 9 |
| BR-11 | Availability must be evaluated for every night of the requested range, not just the first or last date. | §7 p. 9 |
| BR-12 | A host must not be able to reserve their own accommodation. | §7 p. 9 |

## D. Pricing

| ID | Rule | Source |
|---|---|---|
| BR-13 | For each night exactly one valid price must be selected. When several pricing rules apply simultaneously, the team's documented priority rule determines the winner. | §8 p. 10 |
| BR-14 | Final booking amount = sum of nightly prices over the stay + extra-guest fees − valid discounts. The final amount must never be negative. | §8 p. 10; §9 p. 11 |
| BR-15 | Financial information of a reservation is fixed when the reservation is finalised. Later price changes by the host must not change existing reservations. | §8 p. 10 |

## E. Discounts

| ID | Rule | Source |
|---|---|---|
| BR-16 | Before any discount is applied, every eligibility condition must be verified (active, validity window, usage limit, user/accommodation scope). Usage must be recorded after successful use. | §9 p. 10 |
| BR-17 | The cost of a discount is borne by the host; the final amount after discount is the basis for calculating platform commission. | §9 p. 11 |
| BR-18 | Discount combination/stacking and application order must follow the team's documented rules; discounts must never exceed their value cap or validity conditions. | §9 p. 11 |
| BR-19 | The platform must not apply a discount code that is invalid, expired, exhausted, inactive or not permitted for the user/accommodation. | §9 p. 10; §24 p. 24 |

## F. Search

| ID | Rule | Source |
|---|---|---|
| BR-20 | Search results must reflect real availability and status for the requested date range. An accommodation that is full or blocked in that range must not be presented as bookable. | §10 p. 12 |

## G. Booking

| ID | Rule | Source |
|---|---|---|
| BR-21 | Booking is one atomic operation. If any check, debit, ledger record, discount usage or reservation record fails, every change must be rolled back; no partial reservation, no money deducted and no inconsistent data may remain. | §11 p. 12 |
| BR-22 | There is no "awaiting payment" hold state. A reservation is either fully completed or not created. | §11 p. 12 |
| BR-23 | If the wallet balance is insufficient, or the accommodation is not available/eligible, no reservation is created and nothing changes. | §11 p. 12 |
| BR-24 | When two or more requests compete for the same accommodation and overlapping period, at most one may succeed; no double booking, negative balance or inconsistent data may result. | §11 p. 12; §19 p. 19 |
| BR-25 | Reservation status is always one of: **Approved (confirmed)**, **In Progress (staying)**, **Completed**, **Cancelled**. Invalid transitions are forbidden (e.g. a cancelled reservation cannot become In Progress or Completed). | §11 p. 12 |

## H. Wallet and transactions

| ID | Rule | Source |
|---|---|---|
| BR-26 | Wallet balance must never become negative. | §12 p. 13; §19 p. 19 |
| BR-27 | Wallet balance must never change without a valid recorded transaction. | §12 p. 13 |
| BR-28 | A financial transaction must never be applied twice, including under duplicate requests (`idempotency`). | §12 p. 13; §19 p. 19 |
| BR-29 | A failed test deposit must leave the wallet balance unchanged. | §12 p. 13 |
| BR-30 | All booking payments are made only from the user's wallet; no real bank gateway is required. | §3 p. 4; §12 p. 13 |

## I. Escrow, commission and host income

| ID | Rule | Source |
|---|---|---|
| BR-31 | Reservation funds are held in the escrow account until the earlier of the refund-window deadline (default: 72 hours from payment) or the start of the stay. | §3 p. 6; §13 pp. 13–14 |
| BR-32 | Host share and platform commission are computed from the amount actually paid after discount. If a reservation is cancelled, they are computed from the amount remaining after the refund; if the whole amount is refunded, both host income and commission are zero. | §13 pp. 13–14; §14 p. 14 |
| BR-33 | The effective commission rate is recorded with the reservation at booking time. | §13 p. 13 |
| BR-34 | A host-share credit or commission record must never be transferred twice. | §13 p. 13 |
| BR-35 | Host income release is not dependent on the end of the stay; no bank settlement request is required for the host. | §13 p. 14 |
| BR-36 | The platform must never allow payment release that contradicts the reservation state or the booking-time financial snapshot. | §13 pp. 13–14 |

## J. Cancellation and refund

| ID | Rule | Source |
|---|---|---|
| BR-37 | Cancellation is permitted only before the stay starts and only while the reservation status is `Approved`. | §14 p. 14 |
| BR-38 | Refund percentage is based on time elapsed since payment: less than 24 h → 100%; 24 h to less than 48 h → 50%; 48 h to less than 72 h → 30%; 72 h or more → 0%. The penalty is the non-refunded remainder (0%, 50%, 70%, 100% respectively). | §14 p. 14 |
| BR-39 | Cancellation is atomic: all steps complete or none do. Each reservation may be cancelled only once; a repeated cancellation request must not cause a second refund. | §14 p. 15 |
| BR-40 | The cancellation policy in force at booking time is preserved for that reservation; later policy changes by the administrator must not affect existing reservations. | §14 p. 15 |
| BR-41 | After 72 hours and before the stay starts, cancellation is still possible but with zero refund. | §14 p. 15 |

## K. Reviews

| ID | Rule | Source |
|---|---|---|
| BR-42 | Only the guest holding a `Completed` reservation for an accommodation may review it. Each reservation has at most one review, written by the guest who made that reservation. | §15 p. 15 |

## L. Data integrity and audit

| ID | Rule | Source |
|---|---|---|
| BR-43 | Duplicate or invalid data must be rejected everywhere — for example a check-out date/time before check-in, a malformed date range, or an invalid quantity. | §19 p. 19 |
| BR-44 | Referential integrity must hold: no record may reference a row that does not exist. | §19 p. 19 |
| BR-45 | Reservation and financial history must not be deleted or tampered with. | §19 p. 19 |
| BR-46 | Every sensitive administrative action must have an audit record: who performed it, when, and the relevant details. | §17 p. 17 |
| BR-47 | All monetary amounts are stored and calculated in Toman. | §2 p. 4 |

## M. Reporting

| ID | Rule | Source |
|---|---|---|
| BR-48 | Reports must be generated from recorded database data using database capabilities (SQL queries, aggregates, joins, views) as far as possible, not by reading raw data and building the report in application code. | §18 p. 18 |

## N. Installments (only if optional feature is implemented)

| ID | Rule | Source |
|---|---|---|
| BR-49 | An installment booking is confirmed only after successful payment of the required down payment; no "awaiting payment" state exists for installment bookings either. Duplicate payment of an installment must be prevented. | §23 p. 23 |

