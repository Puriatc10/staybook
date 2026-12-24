# Non-Functional Requirements — StayBook

> **Status:** Baseline draft for team review.
> **Source:** Derived from the original assignment (§1–§2 pp. 3–4; §18–§22 pp. 18–23) and the "must" statements in it. Where an attribute is a quality goal rather than an explicit numeric requirement, that is marked.
> **Related:** [Functional requirements](functional-requirements.md) · [Business rules](business-rules.md) · [Open questions](open-questions.md) · [Database design approach](../database/database-design-approach.md)

The assignment states **no numeric performance, availability or scale targets**. The requirements below are the quality constraints that *are* stated or directly implied; measurable targets must be agreed by the team before performance tuning (see [OQ-20](open-questions.md#oq-20-performance-and-scale-targets)).

## 1. Requirements

| ID | Quality area | Requirement | Source |
|---|---|---|---|
| NFR-01 | Integrity | Business rules, data correctness and sensitive operations must be enforced **inside the database as far as possible**, not only in application code. | §2 p. 4; §19 p. 19 |
| NFR-02 | Atomicity | Multi-step operations (booking, cancellation, payment, refund, escrow release) must be transactional and all-or-nothing. | §11 p. 12; §12 p. 13; §14 p. 15 |
| NFR-03 | Concurrency | Concurrent requests must never produce double bookings, overspent wallets, duplicate refunds/transfers, or inconsistent data. | §11 p. 12; §19 p. 19 |
| NFR-04 | Security — credentials | Passwords must never be stored as plaintext; authentication data must be protected. | §4 p. 7; §19 p. 19 |
| NFR-05 | Security — access control | Each role may access only its own functions and data, both in the application and at database privilege level (`GRANT`/`REVOKE` or equivalent). | §4 p. 7; §17 p. 17; §22 p. 22 |
| NFR-06 | Auditability | Sensitive administrative actions must be traceable (actor, time, details); reservation and financial history must be preserved and not tampered with. | §17 p. 17; §19 p. 19 |
| NFR-07 | Data quality | Reject duplicate or invalid data and maintain referential integrity across all features. | §19 p. 19 |
| NFR-08 | Financial correctness | Final amounts, discounts, commission, host shares and refunds must be computed consistently; wallet balances never go negative; amounts never go below zero. | §8 p. 10; §9 p. 11; §12 p. 13; §14 p. 14 |
| NFR-09 | Performance | Frequent queries must be supported by appropriate indexes and optimised; the team must be able to explain execution plans and demonstrate query performance. | §22 p. 22; §24 p. 24 |
| NFR-10 | Reporting capability | Operational, financial and statistical reports must be produced from database data with database features (queries, aggregates, joins, views). | §18 p. 18 |
| NFR-11 | Data type consistency | All monetary amounts are stored and calculated in Toman; the same unit is used everywhere. | §2 p. 4 |
| NFR-12 | Configurability | Accommodation types, amenities and business parameters that the assignment says are manageable (commission rates, cancellation policy, discount rules, category data) must be changeable as data, without schema changes. | §6 p. 8; §9 p. 10; §13 p. 13; §17 p. 17 |
| NFR-13 | Maintainability | The system must be one coherent, integrated codebase with documented architecture, schema, business rules and decisions, so the team can understand, explain and defend it. *(Quality goal derived from §1 p. 3 and §24 p. 24.)* | §1 p. 3; §24 p. 24 |
| NFR-14 | Usability | Guests, hosts and administrators must be able to complete their flows through their role panels; the frontend must be principled and usable. *(Qualitative criterion; no numeric UX target is given.)* | §17 pp. 16–17; §22 p. 22 |
| NFR-15 | Portability / neutrality | Any relational SQL database, language, framework and library permitted by §2 may be used; the design must not hard-code a choice that the team has not accepted. | §2 p. 4 |
| NFR-16 | Completeness and integrability | The final deliverable must be a complete, runnable, integrated system — not only a database or only a UI — with all mandatory capabilities working live. | §1 p. 3; §2 p. 4; §24 p. 24 |

## 2. Definition of "done" for non-functional requirements

- Every NFR that can be tested (NFR-01–NFR-12, NFR-16) must have a corresponding check in the [testing strategy](../testing/testing-strategy.md) or a documented review criterion.
- The Database team is the primary owner of NFR-01, NFR-02, NFR-03, NFR-06 (data history), NFR-07 and the database side of NFR-05/NFR-09/NFR-10. Backend and Frontend teams share the rest.
- Security and integrity claims must be backed by a live demonstration or test evidence, not only by documentation (Assignment §24 p. 24).

## 3. Targets not specified by the assignment

The following are **not** defined in the assignment. They are recorded as gaps, not invented as requirements:

- Response-time and throughput targets; expected number of concurrent users.
- Data volumes (users, accommodations, bookings, transactions, views) for performance testing.
- Availability, backup/restore, recovery point/time objectives and retention periods.
- Browser support matrix, responsiveness requirements and accessibility standards.
- UI language/localization requirements (the assignment is in Persian; see [OQ-17](open-questions.md#oq-17-ui-language-and-platform)).
- Maximum image sizes/counts, file types or storage limits.
- Logging, monitoring and alerting requirements beyond the audit log.
- Specific password-hashing algorithm, session/token lifetime, or rate-limiting thresholds.

Teams should propose lightweight targets for items that affect their design (especially NFR-09 and performance tests) and record them as decisions; see [OQ-20](open-questions.md#oq-20-performance-and-scale-targets).
