# Conceptual Domain Model — StayBook

> **Status:** Preliminary conceptual draft for team discussion — **not a database ERD and not a physical schema**.
> **Purpose:** Agree on the domain entities and the relationships they must support before the Database team produces a logical/physical design.
> **Source:** Original assignment §3–§19 and §23. **Related:** [Domain glossary](domain-glossary.md) · [Business rules](../requirements/business-rules.md) · [Database design approach](../database/database-design-approach.md)

## Important limitations

- No table names, columns, data types, primary keys, foreign keys, indexes or SQL are fixed here.
- Entity names are **conceptual labels**, not final relation names.
- Relationships marked **(uncertain)** are interpretations; the Database team must confirm or revise them after analysing the open questions.
- The diagram intentionally omits attributes. Attributes live in the [functional requirements](../requirements/functional-requirements.md) and [glossary](domain-glossary.md).

## Conceptual diagram

```mermaid
erDiagram
    %% ---- Identity, access and wallet -----------------------------------
    USER ||--|| WALLET : "owns"
    USER }o--o{ ROLE : "is assigned"
    USER ||--o{ BOOKING : "places as guest"
    USER ||--o{ ACCOMMODATION : "hosts"
    USER ||--o{ REVIEW : "writes as guest"
    USER |o--o{ REVIEW_RESPONSE : "writes as host (uncertain limit)"
    USER ||--o{ VIEW_EVENT : "generates if logged in"
    USER ||--o{ FAVORITE : "saves"
    USER ||--o{ DISCOUNT : "defines as host"
    USER ||--o{ DISCOUNT_USAGE : "uses"
    USER ||--o{ AUDIT_LOG : "performs sensitive actions"
    USER |o--o{ COMMISSION_RATE : "may be target of host-specific rate"

    %% ---- Geography and catalogue ---------------------------------------
    COUNTRY ||--o{ PROVINCE : "contains"
    PROVINCE ||--o{ CITY : "contains"
    CITY ||--o{ ACCOMMODATION : "locates"
    ACCOMMODATION }o--|| ACCOMMODATION_TYPE : "has type"
    ACCOMMODATION }o--o{ AMENITY : "offers"
    ACCOMMODATION ||--o{ ACCOMMODATION_IMAGE : "has"
    ACCOMMODATION ||--o{ PRICING_RULE : "is priced by"
    ACCOMMODATION ||--o{ CALENDAR_ENTRY : "has free/blocked dates"
    ACCOMMODATION ||--o{ FAVORITE : "is saved in"
    ACCOMMODATION ||--o{ VIEW_EVENT : "is viewed in"
    ACCOMMODATION ||--o{ REVIEW : "receives"
    ACCOMMODATION |o--o{ COMMISSION_RATE : "may be target of specific rate"
    ACCOMMODATION }o--o{ DISCOUNT : "may be covered by (scope uncertain)"

    %% ---- Booking, calendar and pricing --------------------------------
    BOOKING }o--|| USER : "belongs to guest"
    BOOKING }o--|| ACCOMMODATION : "reserves"
    BOOKING ||--o{ BOOKING_NIGHT : "occupies (conceptual, uncertain)"
    BOOKING ||--o{ TRANSACTION : "generates"
    BOOKING ||--o| ESCROW_RECORD : "is held in"
    BOOKING ||--o{ DISCOUNT_USAGE : "applies"
    BOOKING ||--o| REVIEW : "may produce one completed-stay review"
    BOOKING }o--o| CANCELLATION_POLICY : "uses policy version"
    BOOKING ||--o| INSTALLMENT_PLAN : "optional"

    CALENDAR_ENTRY }o--o| BOOKING : "reserved by (or derived, uncertain)"

    %% ---- Discounts and commission -------------------------------------
    DISCOUNT ||--o{ DISCOUNT_USAGE : "is used in"
    DISCOUNT }o--o{ USER : "may be restricted to private users"
    COMMISSION_RATE |o--o{ BOOKING : "is snapshotted on"

    %% ---- Money --------------------------------------------------------
    WALLET ||--o{ TRANSACTION : "records"
    TRANSACTION }o--o| BOOKING : "references"
    ESCROW_RECORD ||--o{ TRANSACTION : "money held/split (uncertain)"

    %% ---- Reviews, views, audit and optional installments --------------
    REVIEW ||--o| REVIEW_RESPONSE : "may receive"
    VIEW_EVENT }o--o| USER : "belongs to if logged in"
    FAVORITE }o--|| USER : "belongs to"
    FAVORITE }o--|| ACCOMMODATION : "points to"
    DISCOUNT_USAGE }o--|| DISCOUNT : "of"
    DISCOUNT_USAGE }o--|| BOOKING : "for"
    REVIEW }o--|| BOOKING : "one per completed reservation"
    REVIEW }o--|| ACCOMMODATION : "about"
    AUDIT_LOG }o--|| USER : "actor"

    INSTALLMENT_PLAN ||--o{ INSTALLMENT : "schedules"
    INSTALLMENT ||--o{ TRANSACTION : "is paid by (uncertain)"
```

## Entity intent

| Conceptual entity | What it represents | Key questions for the Database team |
|---|---|---|
| `USER` | A platform account | How are guest/host/admin capabilities represented? (roles vs flags vs separate tables). See OQ-21. |
| `ROLE` | Named capability set | Fixed roles vs data-driven roles; one account can hold guest + host. |
| `WALLET` | Per-user Toman balance container | Is balance stored or derived from the ledger? How is concurrency enforced? |
| `TRANSACTION` | Immutable financial event | Transaction types, references to booking/escrow, idempotency key, host-share and commission entries. |
| `COUNTRY`, `PROVINCE`, `CITY` | Geographic hierarchy | Uniqueness of names within parent; handling renames; city coordinates if needed. |
| `ACCOMMODATION` | Independent bookable unit | Ownership by host, type, location, capacity pair, review/activity statuses, price fields. |
| `ACCOMMODATION_TYPE`, `AMENITY` | Manageable catalogues | Data-driven structure; amenity values/quantities? (not specified). |
| `ACCOMMODATION_IMAGE` | Listing photos | Ordering, storage reference, limits (not specified). |
| `PRICING_RULE` | Nightly price definition | Rule kinds (weekday, weekend, holiday, seasonal, date range, base); overlap and priority (OQ-05); extra-guest fee placement. |
| `CALENDAR_ENTRY` | Date availability state | Store host blocks separately from reservation occupancy? One row per date or ranges? How to guarantee availability at booking? |
| `BOOKING_NIGHT` | One occupied night of a booking *(conceptual)* | Could be per-night rows, or a date-range plus database exclusion/constraint logic; either way, overlap must be impossible (BR-08). |
| `DISCOUNT` | Price reduction definition | Scope (accommodation / group / platform), audience (public/private users), fixed vs percentage + cap, limits, active flag; code uniqueness. |
| `DISCOUNT_USAGE` | One consumption of a discount | Counted per booking/user; restore on cancellation? (OQ-07); race on usage limits. |
| `BOOKING` | Confirmed reservation | Status enum/transitions, tracking identifier, snapshots of price, discount, commission rate, policy, guest details. |
| `ESCROW_RECORD` | Holding and split state of a booking payment | One per booking vs ledger account; states (held, released, partially refunded); how release is triggered idempotently. |
| `COMMISSION_RATE` | Platform commission definition | Scope precedence (global/host/accommodation — OQ-04), validity over time, snapshot on booking. |
| `CANCELLATION_POLICY` | Refund-tier policy | Uniform policy versions; admin editing; snapshot referenced by booking (OQ-11). |
| `REVIEW` | Completed-stay guest review | One per booking; criteria scoring model; immutability (OQ-14). |
| `REVIEW_RESPONSE` | Host reply to a review | At most one reply? Editable? (OQ-14). |
| `VIEW_EVENT` | Detail-page view | Anonymous vs logged-in representation; repeat-view counting rule (OQ-08); volume/partitioning. |
| `FAVORITE` | Saved accommodation per guest | Uniqueness per user+accommodation; optional notes? (not specified). |
| `AUDIT_LOG` | Sensitive action record | Who, when, details; covers admin actions; not necessarily every user action. |
| `INSTALLMENT_PLAN`, `INSTALLMENT` | Optional installment schedule and payments | Only if OQ-18 selects installments; policies in OQ-19. |

## Relationship uncertainties to resolve

1. **Booking vs calendar** — Is a reserved night a `CALENDAR_ENTRY` created from a booking, or is calendar state derived from bookings plus host blocks? Both can work; the database design must make double-booking impossible and keep blocking rules enforceable. *(Uncertain.)*
2. **Booking nights** — Per-night allocation rows vs date-range columns plus an overlap constraint. The conceptual `BOOKING_NIGHT` entity is a placeholder, not a mandated table. *(Uncertain.)*
3. **Escrow representation** — A single logical escrow account per platform or per booking; ledger entries for hold/release/refund. The diagram shows `ESCROW_RECORD` per booking as a conceptual holding record. *(Uncertain.)*
4. **Commission rate scope** — Global/host/accommodation-specific rates and their precedence are not defined in the assignment (OQ-04). The diagram's optional links to `USER`/`ACCOMMODATION` reflect possible scope targets, not final design.
5. **Discount scope** — A discount can target one accommodation or "a group of accommodations"; whether groups are first-class entities, ad-hoc sets, or represented by tags is not specified. Admin-created system-wide discounts may need a scope flag instead of links. *(Uncertain.)*
6. **Review response cardinality** — Diagram allows zero or one response per review; the assignment only says the host can reply. Confirm in OQ-14. *(Uncertain.)*
7. **Roles** — Whether roles are a `ROLE` catalogue with a user-role junction, a fixed set of flags, or capability checks. The requirement only fixes the three base roles and dual guest/host capability. *(Uncertain.)*
8. **Audit target** — The audit log records the actor and details; it does not model every possible affected entity. The Database team will design how details are stored. *(Uncertain.)*
9. **Installments** — Optional entities; not part of the baseline until OQ-18 selects them.

## What the Database team must do next

1. Walk through each entity/relationship with Backend and Frontend; correct this diagram first.
2. Confirm cardinals and resolve the uncertainties above (record decisions in `docs/decisions/` and update the open questions).
3. Produce a **logical ERD** with keys and constraints; only then move to physical design (types, indexes, migrations).
4. Verify the model covers every `FR`/`BR` reference in [requirements traceability](../requirements/requirements-traceability.md).

No tables, columns, SQL or migrations are created at this stage.
