# Functional Requirements — StayBook

> **Status:** Baseline draft for team review.
> **Source:** Original assignment, sections §3–§24 (pp. 4–24).
> **Conventions:** `FR-xx` = functional requirement; `BR-xx` = business rule (see [business-rules.md](business-rules.md)); `OQ-xx` = open question (see [open-questions.md](open-questions.md)); `[OPT]` = optional/bonus.
> **Related:** [Non-functional requirements](non-functional-requirements.md) · [Traceability](requirements-traceability.md) · [Domain glossary](../architecture/domain-glossary.md)

Each requirement below is a capability the system **must** provide unless marked optional. Business invariants are listed once in [business-rules.md](business-rules.md) and referenced here by ID. Page citations are to [original-assignment.pdf](../project/original-assignment.pdf).

---

## 4.1 Accounts, identity and roles

Source: Assignment §3 p. 4; §4 p. 7.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-01 | The system must allow a user to register, log in and manage their account information. | §4 p. 7 | BR-03 |
| FR-02 | One account must be able to act as both a guest and a host simultaneously without registering twice. | §3 p. 4; §4 p. 7 | BR-01 |
| FR-03 | The system must store identity information, contact information and account status for each user. | §4 p. 7 | — |
| FR-04 | An administrator must be able to activate, deactivate or block any user account. | §4 p. 7; §17 p. 17 | — |
| FR-05 | The system must record user activity history and show it to the administrator. | §4 p. 7; §17 p. 17 | — |
| FR-06 | Every role must access only the functions and information belonging to that role; a host is restricted to their own accommodations and related activity. | §4 p. 7; §17 p. 17 | BR-02 |
| FR-07 | Authentication must use securely stored credentials; plaintext password storage is forbidden. | §4 p. 7; §19 p. 19 | BR-03 |

**Notes.** The assignment says the system has **at least three roles** (guest, host, system administrator). It does not define whether an administrator may also be a guest/host or whether additional admin sub-roles exist — [OQ-21](open-questions.md#oq-21-role-composition). See also [OQ-16](open-questions.md#oq-16-effects-of-account-blocking) for account blocking effects and [OQ-02](open-questions.md#oq-02-reservation-confirmation-model) for the meaning of "confirmed" reservation status.

## 4.2 Geographic structure

Source: Assignment §5 p. 7.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-08 | The administrator must be able to define and manage countries, provinces and cities as a hierarchy: each city belongs to one province, each province to one country. | §5 p. 7 | BR-06 |
| FR-09 | Each accommodation must be linked to a specific geographic location in that hierarchy, with an exact address and geographic coordinates. | §5 p. 7; §6 p. 8 | BR-07 |
| FR-10 | Guests must be able to filter/search and the administrator must be able to report by geographic location. | §5 p. 7 | — |

**Notes.** Renaming a city must automatically affect all accommodations in that city because the hierarchy is stored once (Assignment §5 p. 7). Exact coordinate format, geocoding source and province/city uniqueness rules are design decisions for the database team.

## 4.3 Accommodations and catalogue

Source: Assignment §6 pp. 7–8; §17 pp. 16–17.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-11 | A host must be able to register, edit and manage one or more accommodations. | §6 p. 7; §17 p. 16 | BR-02 |
| FR-12 | Each accommodation must record: title and description; type; location/address; standard capacity and maximum occupancy; physical attributes (rooms, beds, bathrooms, area); amenities and equipment; images; house rules; check-in/out times; base nightly price and extra-guest fee; minimum and maximum stay duration; review status (pending, approved, rejected); activity status (active, inactive). | §6 pp. 7–8 | BR-07 |
| FR-13 | Accommodation types and amenities must be manageable data, so adding a new type or amenity never requires changing the database structure. | §6 p. 8 | BR-05 |
| FR-14 | An administrator must be able to review, approve or reject submitted accommodations. Only an accommodation that is **both approved and active** may be shown publicly and booked. | §3 p. 6; §6 p. 8 | BR-04 |
| FR-15 | A host must be able to manage listing content: photos, amenities/equipment, house rules and check-in/out times. | §17 p. 16 | BR-02 |

**Notes.** The assignment lists examples of types (villa, apartment, suite, cottage, eco-tourism accommodation) and says any other definable type is allowed. It does not specify how many images, image formats, or whether rich text is allowed. `ظرفیت` means *standard capacity* plus *maximum occupancy* (confirmed from p. 8). Extra-guest fee basis (per guest per night vs otherwise) is ambiguous — [OQ-12](open-questions.md#oq-12-capacity-and-extra-guest-fee-basis).

## 4.4 Calendar, availability and stay limits

Source: Assignment §7 pp. 8–9.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-16 | Each accommodation must have its own calendar showing whether any date is free, blocked or reserved. | §7 p. 8 | BR-08 |
| FR-17 | A host must be able to specify bookable dates, block or release dates, define booking time limits, view past/current/future reservation status and change the accommodation price for specific dates. | §7 pp. 8–9 | BR-09 |
| FR-18 | The system must verify availability for every day/night of the requested date range during search and booking. | §7 p. 9; §11 p. 12 | BR-11, BR-20 |
| FR-19 | The system must prevent two valid reservations for the same accommodation from overlapping and prevent blocking dates that carry a valid reservation. | §7 p. 9; §19 p. 19 | BR-08, BR-09, BR-10 |

**Notes.** Same-day turnover is allowed: a guest's check-out date may equal the next guest's check-in date because nights do not overlap (Assignment §7 p. 9 example). A host may not book their own accommodation (BR-12). Date/time semantics are unresolved — [OQ-09](open-questions.md#oq-09-timezone-and-night-boundaries).

## 4.5 Dynamic pricing

Source: Assignment §8 pp. 9–10.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-20 | The system must support nightly pricing rules of these types: base price; weekday price; weekend price; holiday/occasion price; seasonal price; specific date or date-range price; extra-guest fee. | §8 pp. 9–10 | — |
| FR-21 | For each night the system must resolve exactly one valid price using a documented priority rule, then compute the final booking amount as the sum of nightly prices plus extra-guest fees minus valid discounts. | §8 p. 10 | BR-13, BR-14 |
| FR-22 | Financial information for a reservation must be frozen when the reservation is finalised; later price changes by the host must not alter existing reservations. | §8 p. 10 | BR-15 |

**Notes.** Multiple pricing rules may legitimately apply to the same night (for example weekend + official holiday + season). The **priority order is explicitly left to the team** and must be documented (§8 p. 10; [OQ-05](open-questions.md#oq-05-pricing-rule-precedence)). Extra-guest fee basis and capacity threshold — [OQ-12](open-questions.md#oq-12-capacity-and-extra-guest-fee-basis).

## 4.6 Discounts and discount codes

Source: Assignment §9 pp. 10–11.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-23 | A host must be able to define discounts for their own accommodations; an administrator must be able to define discounts for the whole system. | §9 p. 10 | BR-17 |
| FR-24 | Discounts must support: occasion discount; special discount for one accommodation or a group of accommodations; public or private code (restricted to specific users); validity start and end; fixed-amount or percentage value with an optional maximum amount cap; total and per-user usage limits; active/inactive status. | §9 p. 10 | BR-16, BR-18 |
| FR-25 | Before applying a discount the system must check every eligibility condition (active status, validity dates, usage caps, user eligibility, accommodation scope). After use it must record the usage. | §9 p. 10 | BR-16, BR-19 |

**Notes.** Visually equivalent rules may be needed for automatic discounts versus code-based discounts; the assignment does not state whether every discount requires a code. Discount costs are borne by the host and the post-discount amount is the commission basis (§9 p. 11). Stacking/order, code semantics, usage restoration on cancellation and rounding are open — [OQ-06](open-questions.md#oq-06-discount-stacking-and-order), [OQ-07](open-questions.md#oq-07-discount-scope-codes-and-cost), [OQ-10](open-questions.md#oq-10-money-precision-and-rounding).

## 4.7 Search, filtering, sorting and favourites

Source: Assignment §10 pp. 11–12.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-26 | Guests must be able to search/filter accommodations by: country/province/city; accommodation type; check-in and check-out dates; number of guests; price range; amenities and equipment; capacity; guest rating; existence of an active discount. | §10 p. 11 | — |
| FR-27 | Results must be sortable by price, rating, popularity and newest. | §10 p. 11 | — |
| FR-28 | Search results must reflect real availability and access status for the requested date range; an accommodation that is full or blocked in that range must never be shown as bookable. | §10 p. 12 | BR-20, BR-11 |
| FR-29 | Guests must be able to save and manage a favourites list of accommodations. | §10 p. 11 | — |
| FR-30 | **[OPT]** Guests may compare several accommodations side by side. | §10 p. 11 | — |

**Notes.** Search semantics are partly unspecified: whether the price filter uses base price or computed dates, what "popularity" means, and whether multiple selected amenities must all match — [OQ-13](open-questions.md#oq-13-search-filter-and-sorting-semantics).

## 4.8 Booking

Source: Assignment §11 p. 12; §19 p. 19.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-31 | After selecting accommodation, dates and guest count, the guest must see the final amount before confirming. | §11 p. 12 | BR-14 |
| FR-32 | On clicking "Reserve", the system must perform one atomic operation: check capacity, availability, stay-duration limits, pricing and discount validity; record guest details; verify sufficient wallet balance; deduct the amount; record the financial transaction; record the reservation with a unique tracking identifier. | §11 p. 12 | BR-08, BR-21, BR-23, BR-24, BR-30 |
| FR-33 | Each reservation must have a unique tracking identifier. | §11 p. 12 | — |
| FR-34 | There must be no "awaiting payment" or temporary hold state; a reservation is either fully completed or not created. | §11 p. 12 | BR-22 |
| FR-35 | Reservations must use only these statuses: **Approved (confirmed)**, **In Progress (staying)**, **Completed**, **Cancelled**; invalid transitions must be rejected. | §11 p. 12 | BR-25 |
| FR-36 | The system must support recording guest check-in and check-out and completing the reservation afterwards. | §11 p. 12; §17 p. 17 | BR-25 |

**Notes.** The assignment does not describe a host approval step for bookings; the booking journey (p. 6) suggests confirmation happens automatically when payment succeeds. This needs team confirmation — [OQ-02](open-questions.md#oq-02-reservation-confirmation-model). No-show/lifecycle edge cases — [OQ-03](open-questions.md#oq-03-no-show-and-check-inout-edge-cases).

## 4.9 Wallet and financial transactions

Source: Assignment §12 p. 13; §3 p. 4.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-37 | Every user must have a wallet; all booking payments must be made only from that wallet; no real bank gateway is required. | §3 p. 4; §12 p. 13 | BR-26, BR-30 |
| FR-38 | Users must be able to view their wallet balance and perform a test deposit; the result (success or failure) must be recorded, and a failed deposit must not change the balance. | §12 p. 13 | BR-29 |
| FR-39 | Booking payment must be deducted from the wallet and recorded as a payment with a unique transaction identifier. | §12 p. 13 | BR-27, BR-28 |
| FR-40 | The wallet must support recording refunds to the guest and host income, and users must be able to view their financial history and transaction dates. | §12 p. 13 | BR-27 |
| FR-41 | Each financial transaction must record its type, amount, timestamp and reference (for example the related reservation). | §12 p. 13 | BR-27 |

**Notes.** Test deposit rules are unspecified — [OQ-15](open-questions.md#oq-15-wallet-test-deposit-rules). "No bank settlement request is needed" appears for hosts (§13 p. 14). The assignment does not require withdrawal/transfer to a bank account. Currency and rounding — [OQ-10](open-questions.md#oq-10-money-precision-and-rounding).

## 4.10 Escrow, commission and host income

Source: Assignment §3 pp. 4–6; §13 pp. 13–14.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-42 | The administrator must be able to define commission rates globally or specifically for a host or an accommodation; the effective rate must be recorded with the reservation at booking time. | §13 p. 13 | BR-33 |
| FR-43 | Reservation payments must be held in an escrow account and split into the host share and platform commission when the settlement condition is met, without duplicate transfer. | §3 p. 6; §13 pp. 13–14 | BR-31, BR-34 |
| FR-44 | Host share and commission must be calculated from the amount actually paid after discount; after a cancellation they must be calculated from the remaining amount after refund; if everything is refunded both are zero. | §13 pp. 13–14; §14 p. 14 | BR-32 |
| FR-45 | Hosts must be able to view final income, amounts awaiting release and transaction dates; no bank settlement request is required. | §13 pp. 13–14 | BR-35 |

**Notes.** Settlement condition = the earlier of the refund-window expiry and the start of the stay (Assignment §3 p. 6; §13 p. 14). Default refund window is **72 hours from payment**. Commission-rate precedence is unspecified — [OQ-04](open-questions.md#oq-04-commission-rate-precedence). Whether the release is triggered by a scheduled job, lazily or otherwise is an implementation decision for Backend + Database.

## 4.11 Cancellation and refund

Source: Assignment §14 pp. 14–15.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-46 | A guest must be able to request cancellation only before the stay starts and only while the reservation is in `Approved` status. | §14 p. 14 | BR-37 |
| FR-47 | Refund amount must be calculated from the amount actually paid using elapsed time since payment: less than 24 h → 100%; 24 h to less than 48 h → 50%; 48 h to less than 72 h → 30%; 72 h or more → 0%. | §14 p. 14 | BR-38 |
| FR-48 | On cancellation the system must, atomically: check status and compute the refund; return the refund to the guest's wallet; compute host share and commission from the remaining amount; change reservation status; free the calendar; record the cancellation and financial history. | §14 pp. 14–15 | BR-39, BR-40, BR-08, BR-09 |
| FR-49 | Cancellation after 72 hours and before the stay starts must be possible, with zero refund. | §14 p. 15 | BR-41 |

**Notes.** Cancellation policy is uniform across the platform, but the administrator manages cancellation policy settings; whether arbitrary tiers/percentages are configurable and how versions are snapshotted is open — [OQ-11](open-questions.md#oq-11-cancellation-policy-configuration). Example on p. 14: paid 1,000,000 Toman, commission 10% for illustration; cancelled after 30 h → 500,000 refunded, remaining 500,000 split into 50,000 commission and 450,000 host share.

## 4.12 Reviews and ratings

Source: Assignment §15 p. 15.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-50 | Only a guest with a **Completed** reservation may submit a review for that accommodation; each reservation may have at most one review, submitted only by the guest who made the reservation. | §15 p. 15 | BR-42 |
| FR-51 | A review and rating must cover: cleanliness; quality of amenities; host behaviour and responsiveness; accuracy of the listing compared with reality; value for the price paid. | §15 p. 15 | — |
| FR-52 | The system must calculate average ratings, display reviews and allow the host to reply to a review. | §15 p. 15 | — |

**Notes.** Rating scale, whether each criterion is scored separately, reply count, editing and admin moderation are unspecified — [OQ-14](open-questions.md#oq-14-review-scale-and-moderation).

## 4.13 View registration and analytics

Source: Assignment §16 p. 16.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-53 | Every time an accommodation detail page is viewed, the system must record the accommodation identifier, timestamp and the user identifier when the user is logged in. | §16 p. 16 | — |
| FR-54 | Reports must be able to show view counts over different time ranges and compare views with reservation counts. | §16 p. 16 | — |

**Notes.** How repeated views are counted is explicitly left to the team — [OQ-08](open-questions.md#oq-08-repeat-view-counting).

## 4.14 Role panels

Source: Assignment §17 pp. 16–17.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-55 | **Guest panel:** manage account; search/filter accommodations; manage favourites; create and track reservations; view past, current and future reservations; view financial details of reservations; request cancellation; manage wallet and view transactions; submit and view reviews. | §17 p. 16 | BR-02 |
| FR-56 | **Host panel:** create, edit and manage accommodations; manage photos, amenities and rules; manage calendar and bookable dates; manage pricing definitions and rules; define discounts for own accommodations; view and manage reservations for own accommodations; record guest check-in/out; view and reply to reviews; view income, commissions and amounts awaiting release; view performance and view statistics for own accommodations. | §17 pp. 16–17 | BR-02 |
| FR-57 | **Administrator panel:** manage users; manage geographic data; manage accommodation types and amenities; review, approve or reject accommodations; view and supervise reservations; manage discounts and public codes; manage commission rates and cancellation policy; supervise payments and transactions; manage reviews; view user activity history; view statistical, financial and operational reports. | §17 p. 17 | — |

**Notes.** Every panel was specified as role-scoped; the host restriction is explicit: a host may manage only their own accommodations and related activity (p. 17). The assignment does not define which panel screens are mandatory versus nice-to-have beyond the listed functions.

## 4.15 Reports

Source: Assignment §18 p. 18.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-58 | The system must produce at least these 13 reports from recorded database data: (1) reservation counts by time range; (2) counts by status; (3) accommodation occupancy rate; (4) most-viewed and most-booked accommodations; (5) most popular cities; (6) most popular accommodation types; (7) highest and lowest rated accommodations; (8) average guest stay duration; (9) total host income; (10) total platform commission income; (11) total refunds paid; (12) discount and discount-code usage; (13) comparison of accommodation performance across time ranges. | §18 p. 18 | BR-48 |
| FR-59 | Reports must be produced with database capabilities as far as possible — SQL queries, aggregate functions, joins, views and similar — not by reading raw data and computing the report in application code. | §18 p. 18 | BR-48 |

**Notes.** "Occupancy rate" definition is not specified (which date range, whether blocked dates count as occupied). Backend/Database must agree on a definition and document it.

## 4.16 Audit, integrity and sensitive operations

Source: Assignment §17 p. 17; §19 p. 19; §20 pp. 19–20.

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-60 | Every sensitive administrative action must produce an audit record containing who performed it, when, and details of the action. | §17 p. 17 | BR-46 |
| FR-61 | The system must enforce the general data-integrity rules across all features: no duplicate/invalid data, referential integrity, no overlapping reservations, no duplicate financial transactions, no negative wallet balance, preserved historical records, concurrent safety and transactional sensitive operations. | §19 p. 19 | BR-08, BR-21, BR-24, BR-26, BR-28, BR-43, BR-44, BR-45 |

**Notes.** Integrity must be enforced in the database as far as possible (§2 p. 4). This requirement is the umbrella over the detailed rules; it does not replace them. Password hashing is FR-07 / BR-03.

## 4.17 Optional: installment payment

Source: Assignment §23 p. 23. Status: **optional bonus — not selected**. Policy choices are deferred to [OQ-18](open-questions.md#oq-18-optional-features-scope) and [OQ-19](open-questions.md#oq-19-installment-policy-if-pursued).

| ID | Requirement | Source | Rules |
|---|---|---|---|
| FR-62 | **[OPT]** If installments are implemented, the system must support defining an installment plan (number of installments, amount and due date per installment), paying installments from the wallet, and recording remaining debt and the status of each installment. | §23 p. 23 | BR-49 |
| FR-63 | **[OPT]** If installments are implemented, an installment booking must be confirmed only after a successful down payment; there must be no "awaiting payment" state; duplicate payment of an installment must be prevented. | §23 p. 23 | BR-49, BR-28 |
| FR-64 | **[OPT]** If installments are implemented, the team must define and document: what happens when a guest misses an installment; how commission is calculated from actual paid amounts; when host income is released. | §23 p. 23 | — |

---

## Requirement count and coverage

| Area | Requirements | Optional |
|---|---|---:|
| Accounts & roles | FR-01 – FR-07 | 0 |
| Geography | FR-08 – FR-10 | 0 |
| Accommodations | FR-11 – FR-15 | 0 |
| Calendar & availability | FR-16 – FR-19 | 0 |
| Pricing | FR-20 – FR-22 | 0 |
| Discounts | FR-23 – FR-25 | 0 |
| Search & favourites | FR-26 – FR-30 | 1 (FR-30) |
| Booking | FR-31 – FR-36 | 0 |
| Wallet & transactions | FR-37 – FR-41 | 0 |
| Escrow & commission | FR-42 – FR-45 | 0 |
| Cancellation & refund | FR-46 – FR-49 | 0 |
| Reviews | FR-50 – FR-52 | 0 |
| Views & analytics | FR-53 – FR-54 | 0 |
| Panels | FR-55 – FR-57 | 0 |
| Reports | FR-58 – FR-59 | 0 |
| Audit & integrity | FR-60 – FR-61 | 0 |
| Installments | FR-62 – FR-64 | 3 |
| **Total** | **64** | **4** |
