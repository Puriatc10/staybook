# Open Questions and Unresolved Ambiguities — StayBook

> **Status:** Living document; every item is **Open** until the owner records a resolution here and, if it is a design decision, in `docs/decisions/`.
> **Purpose:** Record missing information, ambiguities and contradictions in the assignment instead of resolving them silently. Recommendations are **proposals**, not decisions.
> **Source:** Original assignment, sections cited per item.
> **Related:** [Requirements traceability](requirements-traceability.md) · [Business rules](business-rules.md) · [Team responsibilities](../development/team-responsibilities.md)

## Summary

| ID | Topic | Priority | Needed before |
|---|---|---|---|
| [OQ-01](#oq-01-sprint-count-contradiction) | Sprint count contradiction (5 vs 7) | High — blocks planning | Roadmap approval |
| [OQ-02](#oq-02-reservation-confirmation-model) | Does a host approve a booking, or is it confirmed on payment? | High | Sprint 4 |
| [OQ-03](#oq-03-no-show-and-check-inout-edge-cases) | No-show, check-in/out and lifecycle edge cases | High | Sprint 4 |
| [OQ-04](#oq-04-commission-rate-precedence) | Commission rate precedence and who sets rates | Medium | Sprint 5 |
| [OQ-05](#oq-05-pricing-rule-precedence) | Priority when pricing rules overlap | High | Sprint 3 |
| [OQ-06](#oq-06-discount-stacking-and-order) | Discount stacking, order and caps | High | Sprint 3 |
| [OQ-07](#oq-07-discount-scope-codes-and-cost) | Automatic vs code discounts; cost of admin campaigns; usage on cancellation | Medium | Sprint 3 |
| [OQ-08](#oq-08-repeat-view-counting) | How repeated views are counted | Medium | Sprint 6 |
| [OQ-09](#oq-09-timezone-and-night-boundaries) | Timezone and night boundaries | High | Sprint 3 |
| [OQ-10](#oq-10-money-precision-and-rounding) | Money precision and rounding | High | Sprint 4 |
| [OQ-11](#oq-11-cancellation-policy-configuration) | Configurable cancellation policy and versioning | Medium | Sprint 5 |
| [OQ-12](#oq-12-capacity-and-extra-guest-fee-basis) | Extra-guest fee basis and capacity threshold | High | Sprint 3 |
| [OQ-13](#oq-13-search-filter-and-sorting-semantics) | Search filter and "popularity" semantics | Medium | Sprint 3 |
| [OQ-14](#oq-14-review-scale-and-moderation) | Review scale, criteria scoring, replies, moderation | Medium | Sprint 6 |
| [OQ-15](#oq-15-wallet-test-deposit-rules) | Test-deposit rules | Medium | Sprint 4 |
| [OQ-16](#oq-16-effects-of-account-blocking) | Effects of blocking/deactivating an account | Medium | Sprint 2 |
| [OQ-17](#oq-17-ui-language-and-platform) | UI language, RTL/localization, browser support | Medium | Sprint 2 |
| [OQ-18](#oq-18-optional-features-scope) | Whether to pursue optional features | Low | Sprint 6 |
| [OQ-19](#oq-19-installment-policy-if-pursued) | Installment policies (if pursued) | Low (deferred) | If selected |
| [OQ-20](#oq-20-performance-and-scale-targets) | Performance/scale targets and data volumes | Medium | Sprint 1 |
| [OQ-21](#oq-21-role-composition) | Can an admin also be guest/host? Additional roles? | Medium | Sprint 2 |

---

### OQ-01 Sprint count contradiction

- **Source:** Assignment cover page (p. 1) says **«پنج اسپرینت یک‌هفته‌ای» — five one-week sprints**; §21 (p. 20) says the project runs in **seven one-week sprints** and details seven sprints (pp. 20–21).
- **Why it matters:** The sprint count drives the roadmap, milestone count, scope allocation and deadlines. It cannot be resolved from the document alone.
- **Recommendation (proposal):** Ask the course instructor to confirm. Meanwhile, the [roadmap](../planning/roadmap.md) uses the **seven-sprint breakdown from §21** provisionally because it is the only detailed plan; it must not be treated as a confirmed timeline.
- **Owner:** Project lead.
- **Status:** **Open — blocking timeline approval.**

### OQ-02 Reservation confirmation model

- **Source:** §11–§12 (pp. 12–13) describe clicking "Reserve" and immediately deducting from the wallet, recording the reservation and reaching status `Approved (تأیید شده)`; no host accept/reject booking step appears anywhere in §3–§19. The "important rule" on p. 12 forbids any "awaiting payment" state.
- **Why it matters:** Determines whether a reservation is auto-confirmed on successful payment or requires host action; affects statuses, escrow timing, cancellation eligibility and UI.
- **Recommendation (proposal):** Auto-confirm on successful atomic payment; no host approval of individual bookings. Treat "Approved" as "confirmed/paid". Confirm with the instructor if possible.
- **Owner:** Project lead + Backend + Database.
- **Status:** **Open — needed before Sprint 4.**

### OQ-03 No-show and check-in/out edge cases

- **Source:** §11 p. 12 (after booking, system supports recording check-in/out and completion), §14 p. 14 (cancellation only before stay starts and only in `Approved`), §13 p. 14 (escrow release at stay start or earlier). The assignment does not define a no-show status or rules for a guest who never checks in, early/late check-out, or recording check-out without a prior check-in.
- **Why it matters:** Without a rule, a guest who never arrives leaves the reservation in an undefined state while host income may already have been released. Lifecycle transitions and reports would be ambiguous.
- **Recommendation (proposal):** Keep the four allowed statuses. Host may mark check-in only while `Approved`; check-out only while `In Progress` (moves to `Completed`). If the guest does not check in, leave the reservation `Approved` or `In Progress` until the host records an outcome; do not invent a fifth status without instructor approval. Write down how no-shows are handled before Sprint 4.
- **Owner:** Project lead / Backend / Database.
- **Status:** **Open — needed before Sprint 4.**

### OQ-04 Commission rate precedence

- **Source:** §13 p. 13 says the administrator can define commission rates generally, or specifically for a host or an accommodation; the effective rate is recorded with the reservation. It does not say what wins when a global rate, a host-specific rate and an accommodation-specific rate all exist.
- **Why it matters:** Directly changes host share and platform revenue; must be deterministic and snapshotted per reservation.
- **Recommendation (proposal):** Admin-defined only; most specific scope wins: accommodation-specific > host-specific > global; record the winning rate (and rate id) on the reservation at booking time.
- **Owner:** Database + Backend; admin policy confirmed by project lead.
- **Status:** **Open — proposal awaiting approval; needed before Sprint 5.**

### OQ-05 Pricing rule precedence

- **Source:** §8 p. 10 explicitly leaves the priority mechanism to the team: "a night may have several simultaneous pricing rules (weekend + holiday + seasonal); the system must have a clear priority mechanism so exactly one valid price is determined; how priorities are set is up to you, but must be explained in documentation."
- **Why it matters:** The final price and all financial calculations depend on it; tests and documentation must match.
- **Recommendation (proposal):** Document a strict total order per night, e.g. specific-date/range > holiday/occasion > seasonal > weekend > weekday > base price; the first matching rule provides the nightly price; store enough information on the reservation to reproduce the calculation. Confirm as a team decision.
- **Owner:** Backend + Database + project lead.
- **Status:** **Open — team decision required before Sprint 3.**

### OQ-06 Discount stacking and order

- **Source:** §9 p. 11 explicitly leaves discount combination/order to the team and requires it to be documented; it also states the final amount can never be negative.
- **Why it matters:** Two discounts can apply to the same booking; order and combination affect the final price, host share and commission.
- **Recommendation (proposal):** Define a small deterministic rule set: e.g. at most one code plus automatic host discounts; apply percentage before fixed amount or vice versa; cap per discount; clamp final amount at zero (or reject discount that would make negative); record each applied discount snapshot on the booking. Confirm as a team decision.
- **Owner:** Backend + Database + project lead.
- **Status:** **Open — team decision required before Sprint 3.**

### OQ-07 Discount scope, codes and cost

- **Source:** §9 pp. 10–11; the assignment mentions public codes, private codes, occasion discounts and accommodation/group discounts, but does not state whether every discount requires a code. It says "the cost of the discount is on the host" without distinguishing who created it (host vs admin system-wide campaign). It does not say whether usage counters are restored if a booking is cancelled.
- **Why it matters:** Determines the discount UX, the data model for automatic vs code discounts, who absorbs admin campaign costs, and whether cancelled bookings consume usage limits.
- **Recommendation (proposal):** Support both automatic discounts (no code) and code-based discounts; apply the stated rule that the host bears the discount even for admin-created campaigns (confirm with instructor); count usage at confirmed booking and **do not restore** on cancellation unless the team decides otherwise; document the choice.
- **Owner:** Project lead + Backend + Database.
- **Status:** **Open — needed before Sprint 3.**

### OQ-08 Repeat view counting

- **Source:** §16 p. 16 explicitly leaves the counting method to the team: "If a person views a page several times, how many views are counted? You decide the counting method for repeated views and document it."
- **Why it matters:** Affects the view-event model, aggregation, reports and the "most viewed" ranking.
- **Recommendation (proposal):** Count at most one view per logged-in user per accommodation per calendar day; for anonymous visitors use a session-scoped or day-scoped token (cookie/session). Document the rule and timezone. Note the counting rule may need revisiting if a frontend token is not available.
- **Owner:** Database + Backend + Frontend.
- **Status:** **Open — team decision required before Sprint 6.**

### OQ-09 Timezone and night boundaries

- **Source:** §7 pp. 8–9 uses dates and nights (check-in/check-out, availability per night); §14 p. 14 uses elapsed hours since payment. The assignment does not specify timezone, check-in/check-out cut-offs or how a "night" maps to dates.
- **Why it matters:** Determines when a stay starts, whether a reservation occupies a date, and how the 24/48/72-hour refund tiers are evaluated.
- **Recommendation (proposal):** Store timestamps in UTC; evaluate/display business dates in `Asia/Tehran`; a stay covers nights from check-in date inclusive to check-out date exclusive; cancellation elapsed time is measured from the payment timestamp in exact elapsed time, not calendar days. Confirm with team.
- **Owner:** Database + Backend.
- **Status:** **Open — needed before Sprint 3.**

### OQ-10 Money precision and rounding

- **Source:** §2 p. 4 requires Toman amounts; §13 p. 14 shows a 10% commission example with whole Toman. The assignment does not define decimal precision, rounding of percentages (discounts/commission), or whether fractional Toman are allowed.
- **Why it matters:** Rounding rules affect host shares, platform revenue, refunds, wallet balances and reconciliation across reports.
- **Recommendation (proposal):** Store money as integer Toman (no fractional currency); compute percentage discounts and commission with a documented rounding rule (e.g. round half up to nearest Toman) applied at each defined step; record computed shares on the reservation so all reports read the same numbers. Confirm as team decision.
- **Owner:** Database + Backend.
- **Status:** **Open — needed before Sprint 4.**

### OQ-11 Cancellation policy configuration

- **Source:** §14 pp. 14–15 says the cancellation policy is uniform across the platform, the administrator manages cancellation policy, and the policy in force at booking time must be preserved even if the admin later changes it. It does not specify whether thresholds/percentages are editable, whether only the default 72h/4-tier table is allowed, or how policy versions are stored.
- **Why it matters:** Affects policy schema, per-booking snapshot, admin UI and tests.
- **Recommendation (proposal):** Store cancellation policy as versioned configuration (effective from timestamp, tiers with boundaries/percentages); each reservation references the policy version used at booking; admin edits create a new version rather than mutating old ones. Confirm scope of admin editing with instructor.
- **Owner:** Database + Backend.
- **Status:** **Open — needed before Sprint 5.**

### OQ-12 Capacity and extra-guest fee basis

- **Source:** §6 p. 8 defines two capacity fields: **standard capacity** and **maximum occupancy**; §8 p. 10 defines an extra-guest fee for "each person beyond standard capacity". It does not state whether the fee is per extra guest per night or per stay, how children are counted, or whether the base price always includes standard capacity.
- **Why it matters:** Changes the final price formula for groups larger than standard capacity and the search capacity filter.
- **Recommendation (proposal):** Base nightly price covers up to standard capacity; each guest above standard capacity and up to maximum occupancy adds a per-night extra-guest fee to each night of the stay; total guests may never exceed maximum occupancy. Confirm with team.
- **Owner:** Backend + Database + Frontend.
- **Status:** **Open — needed before Sprint 3.**

### OQ-13 Search filter and sorting semantics

- **Source:** §10 pp. 11–12 lists filters (price range, amenities, capacity, rating, active discount) and sorting (price, rating, popularity, newest). It does not define: whether the price range compares base price or calculated price for chosen dates; how "popularity" is measured; whether selected amenities must all match; whether capacity means standard or maximum; how "newest" is defined.
- **Why it matters:** Search queries, indexes and test expectations depend on these definitions.
- **Recommendation (proposal):** Interpret price range against the calculated total stay price when dates are supplied, otherwise the base nightly price; amenity filter = all selected amenities; capacity filter uses maximum occupancy (or standard if requested — decide); popularity = count of completed/confirmed bookings in a recent window (views as tiebreaker); newest = accommodation creation date. Pick one set and document before building search.
- **Owner:** Backend + Database + Frontend.
- **Status:** **Open — needed before Sprint 3.**

### OQ-14 Review scale and moderation

- **Source:** §15 p. 15 lists five rating criteria (cleanliness, amenities quality, host behaviour/responsiveness, listing accuracy, value for money) and says averages are calculated and hosts may reply. It does not specify rating scale (e.g. 1–5), whether each criterion is scored separately or only one overall score, reply limits, editing/deleting reviews, or what "manage reviews" in the admin panel (§17 p. 17) allows.
- **Why it matters:** Affects review tables, average calculation, API and UI.
- **Recommendation (proposal):** Use 1–5 integer scores per criterion plus computed average; one review per reservation (already in BR-42); host may post one public reply; reviews are immutable after submission except admin hiding/moderating with an audit trail; document the selected model.
- **Owner:** Frontend + Backend + Database.
- **Status:** **Open — needed before Sprint 6.**

### OQ-15 Wallet test-deposit rules

- **Source:** §12 p. 13 requires wallets, viewing balance, and "test wallet charge and recording the result" (success or failure, failure leaves balance unchanged). It does not say who may top up, whether amounts are arbitrary, whether top-ups are capped, or whether test deposits count as income in reports.
- **Why it matters:** Affects wallet endpoints, permissions, reports and demo data.
- **Recommendation (proposal):** Any authenticated user may self-credit their own test wallet with a positive integer Toman amount; every top-up is recorded as a separate transaction type and is excluded from host income, commission and refund totals; no real payment is involved. Also document an admin-only adjustment if needed. Confirm with team.
- **Owner:** Backend + Database.
- **Status:** **Open — needed before Sprint 4.**

### OQ-16 Effects of account blocking

- **Source:** §4 p. 7 says the administrator can activate, deactivate or block any user account. The assignment does not state what happens to a blocked user's existing confirmed reservations, pending refunds, wallet access or ability to log in.
- **Why it matters:** Affects auth middleware, booking/cancellation permissions and financial fairness.
- **Recommendation (proposal):** Blocked/deactivated accounts cannot log in or create new bookings/listings; existing reservations remain valid and refundable/earnable per normal rules; wallet balance and history remain accessible to admin; exceptions require project lead approval and audit logging. Confirm with instructor.
- **Owner:** Project lead + Backend.
- **Status:** **Open — needed before Sprint 2.**

### OQ-17 UI language and platform

- **Source:** The assignment is written in Persian and uses Persian domain terms, but does not prescribe UI language, right-to-left layout, localization, supported browsers, mobile responsiveness, or whether the frontend must be a web app.
- **Why it matters:** Affects frontend layout, fonts, validation messages, date/number formatting and test coverage.
- **Recommendation (proposal):** Web application; Persian RTL interface as the primary language with English-friendly code and documentation; support current desktop Chrome/Firefox and a responsive layout for mobile widths. Confirm with team/instructor; do not treat as accepted yet.
- **Owner:** Frontend + project lead.
- **Status:** **Open — needed before Sprint 2.**

### OQ-18 Optional features scope

- **Source:** §10 p. 11 marks comparison of several accommodations **optional**; §23 p. 23 marks installment payment **optional** (extra credit); §20 p. 19 allows extra features if mandatory requirements are not hurt. §22 pp. 22–23 lists bonus criteria (stored procedures, triggers, DB-side business logic, ORM/SQL mastery).
- **Why it matters:** Team capacity across 5–7 sprints is limited; optional work must not destabilise mandatory features.
- **Recommendation (proposal):** Deliver all mandatory scope and pass every §24 scenario first. Only pursue comparison or installments if Sprint 6/7 capacity allows and the team records the decision; prefer bonus work that reinforces the DB rubric (procedures/triggers/DB logic) over new UI. This is a team decision, not a requirement.
- **Owner:** Project lead + all teams.
- **Status:** **Open — decide by Sprint 6.**

### OQ-19 Installment policy if pursued

- **Source:** §23 p. 23 explicitly leaves three policies to the team if installments are implemented: (1) what happens if the guest misses a payment; (2) how commission is calculated from actual paid amounts; (3) when host income is released.
- **Why it matters:** Only relevant if OQ-18 selects installments; these policies affect booking status, ledger and escrow.
- **Recommendation (proposal):** Defer until the feature is selected. If selected, write a short decision record covering defaults for missed payment, commission on collected amounts, and release timing; the booking is confirmed only after the down payment. Do not implement by assumption.
- **Owner:** Team decision.
- **Status:** **Open — deferred unless installments are selected.**

### OQ-20 Performance and scale targets

- **Source:** The assignment requires indexing/query optimisation and concurrency correctness (§11 p. 12; §22 p. 22) but gives no numeric response-time, concurrency or data-volume targets.
- **Why it matters:** Index design, test data volume and performance acceptance need agreed targets.
- **Recommendation (proposal):** Before Sprint 4, agree lightweight team targets and document them in [testing strategy](../testing/testing-strategy.md): e.g. representative dataset and a defined concurrent-booking test plan; record baseline query plans. Use these as engineering goals, not invented course requirements.
- **Owner:** Database + Backend + project lead.
- **Status:** **Open — needed before performance testing.**

### OQ-21 Role composition

- **Source:** §4 p. 7 says the system has **at least** three roles (guest, host, system administrator); §4 p. 7 says one user can be guest and host simultaneously. It does not say whether an administrator can also act as guest/host, or whether additional admin roles exist.
- **Why it matters:** Determines account-role schema, capability checks and test accounts.
- **Recommendation (proposal):** Model administrator as a role assignable to an account; an account may hold guest and/or host capabilities and, only when explicitly assigned, administrator capability. Do not create extra roles in the baseline; any additional role is an extra feature requiring review. Confirm with team/instructor.
- **Owner:** Backend + Database.
- **Status:** **Open — needed before Sprint 2.**

---

## Resolution log

When an item is resolved, keep the record above and add a row here with the decision, date, approver and link to the decision document or issue.

| ID | Resolution | Decided by | Date | Link |
|---|---|---|---|---|
| — | — | — | — | — |
