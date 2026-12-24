# Normalization Strategy — StayBook

> **Status:** Strategy proposal for the Database team. No final relations or normal forms are asserted here; the Database team must document the actual decomposition after the logical model is produced.
> **Source:** Assignment §1 p. 3; §2 p. 4; §7–§9 pp. 8–11; §19 p. 19; §22 p. 22.
> **Related:** [Database design approach](database-design-approach.md) · [Conceptual domain model](../architecture/conceptual-domain-model.md) · [Transaction and concurrency](transaction-and-concurrency.md)

## 1. Objective

The assignment grades normalization and avoidance of redundancy explicitly (§22 p. 22): every fact should be stored once, in the appropriate relation, with no update/insert/delete anomalies. Target **third normal form (3NF)** and preferably **Boyce–Codd normal form (BCNF)**; any deviation must be intentional, documented and justified as a performance or historical-snapshot design.

Normalization is not a one-time step. The Database team reviews it at Sprint 1 (logical model) and again in Sprint 7 (§21 p. 21).

## 2. Procedure to follow

For each candidate relation (group of attributes identified from the requirements):

1. **List attributes and candidate keys**; document each functional dependency (FD) and any multi-valued dependency.
2. **1NF** — atomic attributes, no repeating groups:
   - Images, amenities, phones, blocked dates, pricing rules per weekday, discount eligible-user lists, reviews' five criteria — decide whether each is multi-valued and move to separate relations where needed.
   - Avoid comma-separated lists or repeated columns such as `amenity_1`, `amenity_2`.
3. **2NF** — remove partial dependencies on part of a composite key.
4. **3NF** — remove transitive dependencies (non-key attributes depending on other non-key attributes):
   - Geography: do not store `city_name`, `province_name`, `country_name` together with `city_id` in the accommodation record; store the hierarchy once.
   - Lookups: accommodation type, amenity names, role names and status labels stored in their own relations or constrained domains.
5. **BCNF** — check every determinant is a candidate key; document any remaining exception and why.
6. **4NF/5NF** — check independent multi-valued facts (e.g. an accommodation having multiple amenities and multiple images is not a reason to create a Cartesian-product relation; keep separate junctions). Rarely needed but check.
7. **Deliberate denormalization** — evaluate only after 3NF/BCNF, with a written reason, consistency mechanism and test.

Keep this analysis in the logical design document: relation, FDs, key(s), normal form achieved, decomposition decisions.

## 3. Domain-specific normalization issues to investigate

### 3.1 Geography

- Country/province/city hierarchy must be stored once and referenced, not repeated on each accommodation (§5 p. 7). Renaming a city must not require updating accommodations.
- Candidate keys: uniqueness of province name within a country, city name within a province (or another stable code) — confirm against OQ/team decision; names are not always globally unique.
- Coordinates/address belong to the accommodation's location (may be one location per accommodation; multi-unit complexes are not specified).

### 3.2 Accommodation catalogue

- **Types and amenities** are data-driven (§6 p. 8); they must not be hard-coded as a fixed list of columns or as a database enum. Model as lookup/junction relations so adding one is a data change.
- **Accommodation–amenity** is many-to-many; avoid repeating amenity names in the accommodation row.
- **Images** are multi-valued (one accommodation → many images); separate relation with order/alt text if needed.
- **Two statuses** (review status and activity status) must not be collapsed: only approved AND active is public (BR-04). The allowed values are fixed now (pending/approved/rejected; active/inactive) — a constrained attribute or lookup table, team's choice.
- **Capacity** is two facts: standard capacity and maximum occupancy; keep both distinguishable from guest counts on bookings.

### 3.3 Calendar and availability

- Dates are **facts about a period**, not free-text attributes. Avoid storing a single "available" boolean on the accommodation; availability varies by date.
- Evaluate alternatives for representation:
  - **Blocked ranges** owned by the host (start/end dates), with reservation occupancy derived from bookings; or
  - **Per-night calendar entries** for every date; or
  - a hybrid.
- Whichever is chosen, avoid duplicate/conflicting sources of truth for "reserved": the calendar's reserved state should be derived from valid reservations, or updated transactionally with them. Document how no-overlap and no-blocking-reserved rules are enforced.
- Same-day check-out/check-in turnover (BR-10) means the range model must distinguish nights from days (e.g. half-open ranges `[check-in, check-out)`), not inclusive date ranges that falsely overlap. Confirm with date/time semantics (OQ-09).
- Price overrides for specific dates belong to pricing rules, not as nullable price columns per date.

### 3.4 Pricing

- Wide columns per weekday (`mon_price`, `tue_price`, …) violate flexibility and duplicate the base concept; prefer a pricing-rule relation keyed by scope/type/date range and priority values, or a documented design that supports all nine rule kinds (FR-20).
- Each rule needs a clear scope: accommodation-specific or base/default; validity range; priority/order or specificity; amount/value. Overlap resolution (OQ-05) is a business rule that must be documented and testable, not left implicit in insertion order.
- Extra-guest fee is not a nightly price rule for a date; it depends on guest count above standard capacity (OQ-12). Keep the concept separate, whether stored as an attribute or a fee rule.
- Do not store the computed nightly price for every future night as the source of truth; compute for a stay, then **snapshot on the booking** for historical immutability.

### 3.5 Discounts and scopes

- A discount may be system-wide, host-specific, accommodation-specific, or for a group of accommodations; may have a public code or be limited to a set of users. Model these scopes without nullable "does not apply" contradictions if possible; document how exclusivity is constrained.
- **Private-code eligibility** is many-to-many (discount ↔ eligible users) — a separate relation if modelled at all.
- **Usage** is an event (discount ↔ user ↔ booking), supporting total and per-user limits. If usage counters are stored as summary columns, they are derived data and must be kept consistent transactionally; a ledger/count query is an alternative. Discuss in the concurrency doc.
- Discount code uniqueness (public codes) should be enforced where codes are stored.
- **Applied discount snapshot** on the booking (which discount, value, amount) is a deliberate historical record, not redundant current data: the discount definition may later change or expire.

### 3.6 Bookings and guests

- Guest information displayed on a booking must remain as at booking time (the assignment says "record guest information" — §11 p. 12). Decide which fields are snapshots (name, contact, guest count) vs references to the current user account; do not rely solely on the mutable user profile for historical records.
- Booking must snapshot: date range, nightly prices, extra-guest fees, applied discounts, final amount, commission rate, cancellation policy version, status history (at least current status plus timestamps), and any guest details required by the spec.
- **Reservation statuses** are a constrained set of four values (BR-25). Represent as a constrained attribute/lookup; do not allow arbitrary strings. History of transitions may need an audit/status-history record for disputes and reports — investigate.
- Booking tracking identifier: unique, non-null; decide generated surrogate key vs separate public identifier (not specified beyond uniqueness).
- Avoid storing both a total and its components unless components are snapshotted too and totals are verified consistent (financial history must be explainable).

### 3.7 Wallet, transactions and escrow

- **Preferred integrity model:** an immutable ledger of financial transactions, with wallet balance either derived (sum of entries) or stored as a cached/controlled balance that reconciles to the ledger. Whichever is chosen, every balance change must correspond to a recorded transaction (BR-27) and no negative balance (BR-26).
- A single transaction row should record type, amount, time, reference and idempotency key; do not encode multiple unrelated events as a comma-separated text field.
- **Escrow** state can be modelled as a per-booking escrow record (held, released, refunded, amounts) and/or ledger accounts; avoid two independent sources of truth for "how much is held". Investigate with the transaction doc before choosing.
- **Transaction types** need a controlled list (e.g. test deposit, booking payment, refund, host income, commission, optional installment payment); adding a type should not require schema changes if that is cheap, but the set is part of the domain — team decision.
- Amounts are Toman (BR-47); precision/rounding policy (OQ-10) must be consistent across stored values and derived calculations.
- Refund and commission records belong to cancellation/settlement events; avoid updating historical ledger rows to "reverse" them — add compensating entries and link them (auditability).

### 3.8 Reviews, views and favourites

- **Reviews** are one per reservation (BR-42): enforce uniqueness on the reservation reference, not just (user, accommodation) — otherwise two completed bookings could produce two reviews, and one booking might produce multiple. If reviews are keyed by booking, the guest is derivable; still document.
- **Rating criteria**: decide between five typed score columns in the review relation (fixed criteria from §16) or a review-score child relation (extensible). The five criteria are fixed by the assignment; a child relation allows future criteria and cleaner aggregation. Decide and document; avoid EAV-style generic attribute tables unless justified.
- **Average ratings** should be computed from stored scores (view/query or controlled aggregate), not manually entered — avoid stale duplicate averages as source of truth.
- **Host reply** is a separate optional fact (one or many per review; OQ-14); do not store it as an unbounded list in the review row.
- **View events** are a high-volume fact table (accommodation, timestamp, optional user, maybe session/anonymous key). Do not store counters without the event detail if reports must be recomputable; if pre-aggregated counters are introduced for performance, document refresh/latency. Repeat-view counting (OQ-08) may require session/IP; privacy and availability to be decided.
- **Favourites** are a user↔accommodation many-to-many with a uniqueness constraint; no duplicated flags on accommodation.
- **Audit log** is append-only with actor/time/action/details; do not store it inside user rows as text arrays.

### 3.9 Reporting and derived data

- The 13 reports (§18 p. 18) are derived from base data; prefer **views/aggregate queries** over persisted summary tables initially. If materialized views or summary tables are introduced for performance, document them as derived data with refresh rules and never as the authoritative record.
- Occupancy rate, popularity and average ratings need agreed formulas before schemas/views are finalised; do not hard-code ambiguous metrics without a definition.
- Financial history must remain immutable (BR-45): avoid designs where deleting a user/accommodation cascades into bookings/transactions. Use restrictive foreign keys, status-based deactivation, or archived references.

## 4. Intentional denormalization and snapshots

A denormalized field or copied fact is acceptable only if all of the following are documented:

1. **Why** normalization was not sufficient (performance, historical accuracy, immutability).
2. **Which normal form is relaxed** and the affected relation.
3. **How consistency is maintained** (single write path, trigger, transaction, periodic rebuild, or "it is a deliberate historical snapshot that must not be updated").
4. **How it is tested**.

Expected deliberate copies: prices/discounts/commission/policy on bookings; amounts actually paid/refunded on cancellation records; cached averages or counters if introduced; materialised report views. These are **historical facts**, not redundancy that can be removed.

## 5. Required documentation

The Database team must maintain a normalization document (or a section in the data dictionary) containing:

- Every relation with its attributes, candidate key(s) and primary key rationale.
- Functional dependencies in brief (e.g. `city_id → province_id`, not a full proof of every trivial FD).
- The normal form achieved per relation and any exception with justification.
- Multi-valued attributes and how they were decomposed.
- List of deliberate denormalised/snapshot fields with the four-point justification above.
- Review status (Sprint 1 and Sprint 7 review notes).

## 6. Quick checklist for the logical model review

- [ ] No repeating columns for images, amenities, weekday prices, discount users or blocked dates.
- [ ] Geography hierarchy stored once; no duplicated city/province/country names on accommodations.
- [ ] Types and amenities are data; no fixed enum/columns preventing additions.
- [ ] Accommodation has two distinct capacity facts; extra-guest fee separated from nightly pricing.
- [ ] Calendar representation has one source of truth for "reserved"; overlap/turnover rules are representable (see [transaction-and-concurrency.md](transaction-and-concurrency.md)).
- [ ] Pricing rules can represent all nine pricing types and resolve overlap via documented priority.
- [ ] Discount scopes/audience/usage model has no ambiguous nullable scope combinations; caps/rounding defined.
- [ ] Booking snapshots cover price, discounts, commission, cancellation policy and guest details.
- [ ] Wallet/ledger model: every balance change traceable to a transaction; escrow state has one source of truth; no mutable/delete path for history.
- [ ] Review uniqueness is per completed reservation; criteria scoring model selected; host reply modelled.
- [ ] View events retain enough detail to recompute the agreed counting rule; favourites unique per user+accommodation.
- [ ] Audit log append-only; reporting derived from base data (or documented materialised views).
- [ ] Every RD/BR rule that needs a table/column/constraint is identified; unresolved OQs listed.

No tables or SQL are created in this phase.
