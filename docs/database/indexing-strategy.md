# Indexing Strategy — StayBook

> **Status:** Strategy checklist for the Database team. **No indexes or SQL are created here.** Candidate access paths are conceptual and depend on the final logical schema.
> **Source:** Assignment §22 p. 22 (index and query-optimization criteria); §24 p. 24; §8–§19 for query needs.
> **Related:** [Database design approach](database-design-approach.md) · [Normalization strategy](normalization-strategy.md) · [Transaction and concurrency](transaction-and-concurrency.md) · [Database team guidelines](database-team-guidelines.md)

## 1. Principles

1. **An index must serve a requirement.** Every index should be tied to a named query/report or a constraint. No speculative "index everything".
2. **Constraints create indexes too.** Primary keys and unique constraints enforce correctness and provide access paths; foreign key columns used in joins/lookups generally need supporting indexes (the database does not create them automatically for every engine).
3. **Measure before and after.** Use representative seed data and `EXPLAIN`/`EXPLAIN ANALYZE` (or engine equivalent) to verify the planner uses the index and the plan improves. Record evidence for the defence.
4. **Indexes cost writes and storage.** Ledger and view-event tables are write-heavy; indexes there must be justified individually.
5. **Design for the actual query shapes.** Composite column order matters (equality filters first, then range, then sort); equality-only bitsets, partial indexes and covering indexes can help if the selected engine supports them.
6. **The team must be able to explain every index and every important query plan** (§22 p. 22; §24 p. 24).

## 2. Query workload inventory

This is the working list of queries the system must support. The Database team should confirm final query shapes with Backend and Frontend during Sprint 1–3 and add each planned query to the **index register** (§7).

| # | Area / query pattern | Requirements | Typical filters / ordering | Candidate access path (conceptual) |
|---|---|---|---|---|
| Q1 | Login / find account by identifier | FR-01 | Unique email/username (case handling to decide) | Unique index on account identifier |
| Q2 | Public accommodation detail by identifier | FR-12, FR-14, FR-53 | PK lookup plus public-status predicate | PK; status/visibility filters for listings |
| Q3 | Public listing of booked-allowed accommodations | FR-14, FR-28 | Approved + active, optional host | Composite index on review status + activity status (+ host) |
| Q4 | Search by city / province / country | FR-10, FR-26 | City id equality, then type/price/rating filters | Index on city FK; composite with status; join geography via PKs |
| Q5 | Filter by accommodation type | FR-26 | Type id equality + status | FK index on type + composite with status/price if useful |
| Q6 | Filter by capacity / guest count | FR-26 | Max occupancy / standard capacity threshold | Range/order support possible; evaluate with other filters |
| Q7 | Filter by price range | FR-26 | Nightly/base price range | Index on price if used in ordered range; likely combined with status/city; note dynamic pricing may rule out simple index (see §4) |
| Q8 | Filter by amenities (all selected) | FR-26 | Multiple amenity ids per accommodation | Junction index on (amenity, accommodation) and reverse; intersection/group-by query tuning |
| Q9 | Filter by rating and active discount | FR-26, FR-52 | Average rating threshold; exists active discount | Precomputed/view aggregate or indexed summary if justified; discount validity/status index |
| Q10 | Sorting by price, rating, popularity, newest | FR-27 | Order by computed columns or aggregates | Evaluate whether sort keys can be indexed or computed; popularity may need summary/counter view |
| Q11 | Availability check over a date range | FR-18, FR-28, FR-32 | Accommodation id + overlapping reserved nights/blocks + date range | Needs range-overlap access path: per-night rows keyed (accommodation, night) or range index (GiST/SP-GiST/exclusion) depending on design |
| Q12 | Calendar view for an accommodation/date range | FR-16, FR-17 | Accommodation id, date range | Same access path as Q11; host dashboard range queries |
| Q13 | Host's own accommodations/reservations | FR-11, FR-56 | Host id, status/date filters | Index on accommodation(host); booking(accommodation, date/status); join via PK |
| Q14 | Admin approval queue | FR-14, FR-57 | Review status = pending, order by submission date | Partial/composite index on review status (+ submitted date) |
| Q15 | Booking by tracking identifier | FR-33 | Unique lookup | Unique index on tracking identifier |
| Q16 | Guest's bookings (past/current/future) | FR-55 | Guest id + date range/status, order by start date | Composite index on (guest, check-in date) or (guest, status, date) |
| Q17 | Booking lookup by id for operations | FR-32, FR-48 | PK lookup; status guard | PK; status may be part of partial index for release candidate queries |
| Q18 | Nightly price rules for accommodation/date | FR-20, FR-21 | Accommodation, rule type/date range; priority | Index on pricing rule (accommodation, validity range/type) |
| Q19 | Discount lookup by code | FR-24, FR-25 | Code exact (case-insensitive? OQ), active | Unique index on code; partial on active/valid dates where supported |
| Q20 | Discount scope checks | FR-24, FR-25 | Discount ↔ accommodation/group, discount ↔ eligible user | Junction indexes both directions |
| Q21 | Usage counts per discount / per user | FR-24, FR-25 | Discount id + user id + booking status | Index on usage(discount, user); aggregate query |
| Q22 | Wallet balance by user | FR-37, FR-38 | User id → wallet | Unique index on wallet owner |
| Q23 | Wallet transaction history by date | FR-40, FR-41 | Wallet id, ordered by time descending, date range | Composite index (wallet, timestamp) — possibly covering |
| Q24 | Transactions by booking | FR-41 | Booking id | Index on transaction(booking); partial for non-null |
| Q25 | Idempotency lookup | BR-28 | Operation type + idempotency key | Unique index |
| Q26 | Escrow release due candidates | FR-43 | State/held + due time/start date threshold | Partial/composite index on escrow state + due date |
| Q27 | Reviews for an accommodation | FR-52 | Accommodation id, order by date; status if any | Composite index (accommodation, review date) |
| Q28 | One review per booking / host reply lookup | BR-42, FR-52 | Booking id unique; review id | Unique index on review(booking); index reply(review) |
| Q29 | Average rating per accommodation | FR-52, Q9 | Average over scores | Derived via view/aggregate; index on review(accommodation) and score values if needed; cache carefully |
| Q30 | View events by accommodation + time range | FR-53, FR-54 | Accommodation id, timestamp range; repeat-view counting by user/session/day | Composite (accommodation, viewed_at); index for repeat rule (user/session, accommodation, day) if counting uses it; high-volume — evaluate partitioning/aggregation |
| Q31 | Favourites list per user | FR-29 | User id, order by added date; unique user+accommodation | Composite/unique indexes |
| Q32 | Report: bookings counts by time range / status | FR-58 (1,2,13) | Date range, status | Index on booking(relevant date, status); index-only scans if covering |
| Q33 | Report: occupancy rate | FR-58 (3) | Accommodation + date range; reserved nights/available nights | Depends on calendar/booking representation; aggregate on occupancy rows |
| Q34 | Report: most viewed / most booked / popular cities & types | FR-58 (4–6) | Aggregations with grouping/ordering | Views/aggregates; indexes on foreign keys and dates to support joins |
| Q35 | Report: highest/lowest rated | FR-58 (7) | Average rating ordering | Derived aggregate; consider materialized summary if slow |
| Q36 | Report: host income, commission, refunds | FR-58 (9–11) | Transaction type + date range (and host) | Composite index on transaction(type, date) / ledger entries; coverage with amount |
| Q37 | Report: discount usage | FR-58 (12) | Discount id counts over date range | Usage table index + date via booking join |
| Q38 | Report: performance over periods | FR-58 (13) | Accommodation + time buckets | Index on booking/accommodation/date; aggregate queries/views |
| Q39 | Audit log by actor/time | FR-60 | Actor id, timestamp range | Composite index (actor, timestamp); time index |
| Q40 | User activity history | FR-05 | User id, time range | Composite index (user, timestamp) |

## 3. Constraint-backed access paths

Before adding performance indexes, the team should account for:

- **Primary keys** — surrogate or natural per design; used by every FK lookup.
- **Unique constraints** — account identifiers (if chosen as natural key), accommodation type/amenity names where uniqueness is required, discount code, booking tracking identifier, one review per booking, one wallet per user, favourite (user, accommodation), idempotency key(s).
- **Foreign keys** — index every FK column used in joins or parent deletes/updates, unless already covered by a composite index with that column first. Decide referential actions with history preservation in mind (BR-45).
- **Case-insensitive lookups** — emails/codes; use a normalized column or expression/functional/citext-style index if the engine supports it; otherwise store normalized values with a uniqueness constraint. Decide case rules as part of schema.

## 4. Special considerations

- **Availability / range overlap (Q11, Q12, Q33):** the index strategy depends heavily on the schema choice (per-night occupancy rows vs date ranges). If per-night rows are chosen, a unique key on (accommodation, night) or equivalent provides both overlap prevention and fast availability; range queries scan only the requested range. If date ranges are used, a range/exclusion-capable index (e.g. GiST) may be needed. **Do not decide by index alone**; coordinate with [transaction-and-concurrency.md](transaction-and-concurrency.md).
- **Dynamic pricing (Q7, Q10):** "price" in search results may be base price or a calculated amount for dates (OQ-13). Indexing a computed dynamic price is not straightforward; decide which price is filterable/sortable and whether an indexed base price or a summary is acceptable. Do not store a future computed price per night as truth.
- **Text search:** title/description search is not explicitly required by the assignment (filters are structured). If added as an extra feature, evaluate full-text/trigram indexes; do not index large text columns for equality.
- **Geospatial:** coordinates are stored for accommodation location; proximity search is not required by the requirement list. Only introduce spatial indexes if a location-radius feature is added (optional).
- **Derived metrics:** average rating, occupancy rate and popularity may be computed by views/queries or materialized summary structures. Prefer views initially; if materializing, document refresh/update rules (never let a stale summary contradict source data in a way that affects money or booking availability).
- **High-volume tables** — view events, transactions/ledger, audit log: indexes should reflect actual read patterns; consider time-based partitioning only if data volumes justify it (no volume target exists — OQ-20).
- **Partial/conditional indexes** — for "approved + active listings", "pending approvals", "active discounts", "held escrow due" where supported by the chosen engine. Confirm vendor support (PostgreSQL suggested, but not selected).
- **Sorting/pagination:** queries should use deterministic ordering (e.g. date + id tie-breaker). Deep offset pagination may degrade; evaluate cursor/keyset pagination with Backend if listings require it. Indexes must support chosen sort orders.

## 5. Composite index design rules of thumb

- Equality predicates first, then the range predicate, then sort columns — for B-tree index access.
- An index on (A) is redundant if (A, B) exists with A as the leftmost prefix (unless the narrower index is unique/partial with different purpose).
- For junction tables, both directions may be needed: (parent, child) and (child, parent) for FK enforcement and reverse lookups.
- Covering indexes (including frequently returned columns) can help hot read paths if the engine supports INCLUDE/covering; weigh size and write cost.
- Function-wrapped columns in predicates prevent ordinary index use; store normalized columns or create expression indexes if justified.

## 6. Reporting and materialized views

- Start with plain views/queries for the 13 reports; measure on representative data.
- If a report is slow, consider a materialized/summary view or summary table with documented refresh (on-demand/periodic/triggered) and indexes supporting the report's filters.
- Reports must remain explainable and derived from database data (BR-48). Every summary structure must be documented with its source and refresh rule.

## 7. Index register (deliverable)

The Database team must maintain a table (in the data dictionary or a dedicated file) for every index, filled **after** the schema is designed:

| Column | Meaning |
|---|---|
| Index name | Planned naming convention, e.g. `ix_<table>_<purpose>` |
| Table / columns | Exact final columns and order |
| Type | Unique / composite / partial / expression / covering / other |
| Purpose | Constraint-backed or query number (Q#) / report |
| Supporting query | The actual query shape it serves |
| Evidence | `EXPLAIN` before/after, plan type, rows scanned/estimated cost on seed data |
| Write cost note | Why it is worth the write/storage cost |
| Status | Proposed / accepted / rejected (with reason) |

Also record **rejected candidates** briefly with reasons (e.g. "never filtered alone", "duplicated by composite", "write cost too high") — this is useful evidence at defence.

## 8. Verification and measurement

1. Build representative seed data (varied cities/types/amenities, many accommodations, bookings across statuses and dates, transactions, reviews, views). No numeric scale target exists — agree a useful volume (OQ-20).
2. For each key query, capture the plan (`EXPLAIN ... ANALYZE` or equivalent) before adding performance indexes, after adding, and after data growth if feasible.
3. Check that the planner actually uses the intended index; investigate sequential scans where expected index use is absent (small tables may legitimately prefer scans).
4. Look for missing-index signs: nested loops over large tables without an index, repeated scans for FK lookups, sorts spilling, high rows removed by filter.
5. Re-check after data changes and at Sprint 7 review (§21 p. 21).
6. Be ready to **demonstrate and explain** query plans live at defence (§22 p. 22; §24 p. 24).

## 9. Anti-patterns to avoid

- Indexing every column "just in case" (especially write-heavy ledger/view tables).
- Forgetting indexes on foreign key columns.
- Duplicate/redundant indexes with overlapping leading columns.
- Creating an index before the query that needs it exists.
- Function-wrapped columns or leading-wildcard text search without appropriate index support.
- Trusting indexes without checking plans on realistic data volumes.
- Storing derived counters (balances, averages, occupancy) as the only source of truth.
- Optimising before resolving schema and query semantics (OQ-13, OQ-08, etc.).

No SQL/index DDL is produced in this phase.
