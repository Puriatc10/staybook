# Project Overview — StayBook

> **Status:** Baseline analysis for team review — derived from the original assignment only.
> **Source:** *Design and Implementation of an Accommodation Reservation System* (Database course project, 24 pages). Stored at [original-assignment.pdf](original-assignment.pdf). Page citations refer to that file.
> **Related:** [Functional requirements](../requirements/functional-requirements.md) · [Business rules](../requirements/business-rules.md) · [Open questions](../requirements/open-questions.md) · [Architecture proposal](../architecture/architecture-overview.md)

## 1. Introduction

**StayBook** is the working English name for the project described in the assignment. It is a two-sided accommodation reservation platform: **hosts** register and manage accommodation units, **guests** search, book and pay for stays, and a **system administrator** supervises users, listings, money and reports.

The assignment is for a **Database** course. Its stated priority is the **quality of the database design and implementation**, not the visual polish of the application (Assignment §1, p. 3). This repository exists to prepare the team, structure and documentation before implementation starts.

## 2. Problem statement

The platform must make accommodation reservation **trustworthy, consistent and auditable**:

- Guests must only see and book accommodations that are approved, active and actually available for every night requested.
- Prices, discounts and final amounts must be deterministic even when several pricing or discount rules apply.
- A booking that touches a wallet, an escrow account, a calendar and a reservation must either complete fully or change nothing at all.
- Concurrent guests must never create overlapping reservations, negative balances or duplicate financial transactions.
- Hosts must be paid correctly through the platform, with commission and cancellation refunds calculated on the amount actually paid.
- The platform must produce operational, financial and statistical reports from its own recorded data, and keep an audit trail of sensitive actions.

Section 2 (p. 4) requires business rules, data integrity and sensitive operations to be enforced **in the database as far as possible**, not only in application code.

## 3. Objectives and success criteria

### Objectives

1. Design and implement a complete, integrated and runnable system: **database + backend + frontend + documentation** (Assignment §1 p. 3; §2 p. 4; §24 p. 24).
2. Produce a well-designed, normalized relational database with correct keys, relationships, constraints and indexes.
3. Enforce core business rules, transactions, concurrency control and role-based access in the database as far as possible.
4. Deliver the three role-based panels (guest, host, system administrator) covering every mandatory capability in the assignment.
5. Produce the required reports from database data using SQL capabilities (queries, joins, aggregates, views).
6. Be able to explain and defend the schema, relationships, queries, transactions, indexes, permissions and architecture in a live demonstration.

### Success criteria

Grading criteria in Assignment §22 (pp. 22–23) are the primary definition of success:

| Area | What earns credit |
|---|---|
| Database design | Correct, logical schema, relationships, keys and constraints that reject invalid data |
| Normalization | Each fact stored in the appropriate place without unjustified repetition |
| Indexing | Appropriate indexes for frequent queries, with a defensible reason for each choice |
| Transactions & concurrency | Multi-step operations are atomic; concurrent users leave consistent results |
| Database-level access control | Different roles receive only the required database privileges (`GRANT`/`REVOKE` or equivalent) |
| Query optimization | Queries are justified; the team can demonstrate and explain execution plans |
| Backend | Sound architecture appropriate to the project, working correctly |
| Frontend | Sound, usable interface aligned with project flows |
| Bonus (not a substitute for mandatory work) | Stored procedures, correct trigger use, core business logic in the DB, ORM fluency, optional features |

The final defence includes live demonstration and mandatory scenarios (Assignment §24, p. 24); slides, screenshots or documentation cannot replace a working system.

## 4. Target users and stakeholders

### Target users

| User | Description | Primary needs |
|---|---|---|
| **Guest (مسافر)** | Searches for and reserves accommodations. May also be a host on the same account. | Search/filter, clear final price, wallet payment, booking history, cancellation, reviews |
| **Host (میزبان)** | Registers and manages one or more accommodation units. May also be a guest on the same account. | Listing and calendar management, dynamic pricing, own discounts, reservations, guest check-in/out, income and reports |
| **System administrator (مدیر سامانه)** | Oversees the whole platform. | Approve/reject listings, manage users and catalogue data, configure commission and cancellation policy, supervise money and reviews, view reports and audit logs |

A single account may hold **both Guest and Host capabilities without registering twice** (Assignment §3 p. 4; §4 p. 7). The assignment says the system has **at least** these three roles and that each role may only access its own functions and information (p. 7). Whether an administrator can also be a guest or host is not specified — see [OQ-21](../requirements/open-questions.md#oq-21-role-composition).

### Stakeholders

- **Guests and hosts** — end users and the two sides of the marketplace.
- **System administrator** — platform operator.
- **Project team** — Backend (3 members), Frontend (2 members), Database (2 members); the project lead also leads Backend.
- **Course instructor / evaluator** — grades the database design, system operation, mastery and final live defence (Assignment cover and §22–§24). The assignment cover names Dr. Pourbahman as the course instructor.

## 5. High-level system capabilities

The mandatory scope is defined by Assignment §3–§19. Details are in [functional-requirements.md](../requirements/functional-requirements.md).

1. **Accounts and roles** — registration, login, account management; one account as guest and host; admin activation/deactivation/blocking; activity history; password security.
2. **Geographic structure** — countries, provinces and cities as a hierarchy; exact address and coordinates for each accommodation; search/report by location.
3. **Accommodation management** — hosts manage one or more units with description, type, capacity, physical attributes, amenities, images, rules, check-in/out times, base price, extra-guest fee and stay limits; types and amenities are data-driven; admin approval required before public display.
4. **Calendar and availability** — per-accommodation calendar; host-defined bookable dates, blocked dates, time limits and date-specific prices; per-night availability checks; no overlap.
5. **Dynamic pricing** — base, weekday, weekend, holiday/occasion, seasonal, specific-date and extra-guest pricing; one valid nightly price resolved by a documented priority rule; final amount frozen at booking.
6. **Discounts and codes** — occasion, accommodation-specific or group discounts, public/private codes, validity windows, fixed or capped percentage value, global/per-user usage limits, active status; validated before use.
7. **Search, filtering and favourites** — by location, type, dates, guest count, price range, amenities, capacity, rating and active discount; sorting by price, rating, popularity and newest; favourites; optional side-by-side comparison.
8. **Atomic booking** — all checks, wallet debit, ledger entry, discount usage and reservation record succeed together or not at all; no pending-payment state; unique tracking identifier.
9. **Wallet and financial transactions** — everyone has a Toman wallet; test deposits; payments only from the wallet; unique transaction IDs; full ledger history; no bank gateway.
10. **Escrow, commission and host income** — payment held in escrow; host share and platform commission split from the actual paid amount at the settlement deadline or stay start (whichever is earlier); no duplicate payouts.
11. **Cancellation and refunds** — allowed only pre-stay and in `Approved` status; refund percentage depends on elapsed time since payment; atomic and idempotent; policy snapshotted at booking.
12. **Reviews and ratings** — only a guest with a completed reservation may review, at most once per reservation; multi-criteria rating; averages; host responses.
13. **View tracking** — records accommodation detail views (accommodation, time, user if logged in) for reporting and comparison with bookings.
14. **Role-based panels** — dedicated guest, host and administrator panels with the functions listed in Assignment §18 (pp. 16–17).
15. **Reports** — at least 13 operational, statistical and financial reports generated from database data.
16. **Audit and integrity** — audit log for sensitive admin actions; preserved reservation and financial history; no duplicate or invalid data.
17. **Optional bonus** — installment payment (§23, p. 23); comparison feature; stored procedures, triggers and core business logic in the database.

## 6. Scope boundaries

### In scope (mandatory)

Every capability in Assignment §3–§19 except items explicitly marked optional. Assignment §20 (p. 19) states that all capabilities are mandatory unless explicitly optional, and must be implemented as one complete, integrated system.

### Optional (bonus only)

- **Compare several accommodations at once** (§10, p. 11) — optional.
- **Installment payment** (§23, p. 23) — optional; the mandatory path remains immediate full payment.
- **Extra features** — allowed only if they do not remove or break mandatory requirements (§20, p. 19). Any extra feature must be documented and demonstrated.

### Explicitly excluded or not required by the assignment

- A **real bank payment gateway** or bank card payment for reservations — not required; payments are wallet-to-wallet internal operations (§2 p. 4; §12 p. 13).
- **Host bank settlement requests / withdrawals** — not required (§13 p. 14; §12 p. 13).
- A **"waiting for payment" or temporary seat-hold state** — explicitly forbidden (§11 p. 12; §23 p. 23).
- **Real money, real customer data or production banking integration** — the project is an academic system using test wallet deposits.

Items the assignment does **not** specify, and which are therefore not baseline scope: email/SMS notifications, maps-provider integration, native mobile applications, uptime/backup targets and numeric performance targets. See [OQ-17](../requirements/open-questions.md#oq-17-ui-language-and-platform) and [OQ-20](../requirements/open-questions.md#oq-20-performance-and-scale-targets). Adding any of these would be an extra feature, not a mandatory requirement.

### Out of scope for this repository bootstrap phase

This phase is **documentation and repository preparation only**. It must not contain:

- backend or frontend source code, controllers, services, components, hooks, DTOs or business logic;
- database schemas, tables, migrations, SQL scripts, views, procedures, functions or triggers;
- application tests, runnable project manifests (`.csproj`, `.sln`, `package.json`, `pyproject.toml`, etc.);
- executable Dockerfiles or compose services;
- active GitHub Actions workflows;
- accepted technology or architecture decisions.

Empty directories, `.gitkeep` files, comment-only Docker placeholders and disabled CI templates exist solely to fix the layout and DevOps boundaries.

## 7. Project constraints and governance

- **Team:** 7 members — Backend 3 (project lead also leads Backend), Frontend 2, Database 2.
- **Process:** Agile, described as **seven one-week sprints** in §21 (pp. 20–21), but the cover page says **five one-week sprints**. This contradiction is unresolved — see [OQ-01](../requirements/open-questions.md#oq-01-sprint-count-contradiction). No calendar dates are invented in this repository.
- **Database:** must be a relational SQL database; the vendor is free (MySQL, PostgreSQL, SQL Server, Oracle, etc.). **PostgreSQL is a suggestion only** (§2 p. 4; [technology stack](../decisions/technology-stack.md)).
- **Languages, frameworks and libraries:** free for backend and frontend (§2 p. 4). No stack is selected.
- **Currency:** all amounts are stored and calculated in **Toman** (§2 p. 4).
- **Integrity:** business rules, data correctness and sensitive operations must be enforced in the database as far as possible (§2 p. 4; §19 p. 19).
- **Working language:** this documentation is in English; domain terms retain the original Persian in the [glossary](../architecture/domain-glossary.md). The assignment does not prescribe the UI language — see [OQ-17](../requirements/open-questions.md#oq-17-ui-language-and-platform).

## 8. Final deliverables (per assignment)

Assignment §24 (p. 24) requires:

1. Complete project source — frontend, backend, database creation scripts, migration scripts (if used) and sample data.
2. Documentation — ERD, table and relationship descriptions, normalization rationale, architecture, business rules, indexes, transactions, access levels, installation and run guide.
3. Documentation for any extra features implemented.
4. Test results for the main scenarios.

The mandatory defence scenarios and live-demo expectations are summarised in [testing-strategy.md](../testing/testing-strategy.md) and [definition-of-done.md](../development/definition-of-done.md).

## 9. Related documents

- [Requirements traceability](../requirements/requirements-traceability.md)
- [Conceptual domain model](../architecture/conceptual-domain-model.md)
- [Architecture overview](../architecture/architecture-overview.md)
- [Database design approach](../database/database-design-approach.md)
- [Roadmap](../planning/roadmap.md)
- [Team responsibilities](../development/team-responsibilities.md)
