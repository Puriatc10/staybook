# Architecture Overview — StayBook

> **Status:** **Proposal for team approval.** The assignment deliberately prescribes no technical method (§1 p. 3; §2 p. 4). A **Modular Monolith** is proposed here as a starting point for discussion; it is **not an accepted architecture decision**, and no application modules or code exist yet.
> **Source drivers:** Original assignment §1–§2 (pp. 3–4), §11–§15 (pp. 12–15), §18–§22 (pp. 18–23), §24 (p. 24).
> **Related:** [Conceptual domain model](conceptual-domain-model.md) · [Technology stack proposal](../decisions/technology-stack.md) · [Database design approach](../database/database-design-approach.md) · [Team responsibilities](../development/team-responsibilities.md)

## 1. Architectural drivers

The assignment's grading priorities shape the architecture more than UI trends do:

1. **The database is the main deliverable** — schema quality, normalization, constraints, transactions, concurrency, indexes, access control and query optimization carry the largest weight (§22 pp. 22–23).
2. **Integrity belongs in the database as far as possible** — business rules and sensitive operations must not rely only on application code (§2 p. 4).
3. **Several operations are multi-step and must be atomic** — booking, cancellation, payment, refund and escrow release (§11–§15).
4. **Three roles need separated capabilities** — guest, host and administrator panels with role-scoped access (§4 p. 7; §17 pp. 16–17).
5. **Seven-person team, short sprints** — Backend 3 (project lead also leads Backend), Frontend 2, Database 2; sprint count is unresolved (OQ-01). Coordination cost must stay low.
6. **Technology-neutral** — no stack is fixed by the assignment (§2 p. 4).

## 2. Proposed architectural style

### Recommendation: Modular Monolith

A single backend deployable, internally divided into **logically separated domain modules** with explicit responsibilities and interfaces, using **one relational database**. The frontend is a separate web application that communicates with the backend through a versioned HTTP/JSON API.

### Alternatives considered

| Style | Why it is attractive | Why it is weaker for this project | Verdict |
|---|---|---|---|
| **Layered monolith** (controllers → services → repositories) | Simplest to start; one deployment | Layers hide domain boundaries; booking, wallet, escrow, pricing and cancellation logic tend to leak across services; harder to assign module ownership across a 7-person team | Not recommended |
| **Modular monolith** | One deployment and one database keeps transactions and integrity simple; clear module boundaries give teams independent ownership and testable units; fits a database-centred course project | Requires discipline to keep modules from reaching into each other; single process can become a "big ball of mud" if boundaries are ignored | **Recommended (proposed)** |
| **Microservices** | Independent deployment and scaling; strong boundaries | Distributed transactions across booking/wallet/escrow/cancellation would be complex and undermine DB-enforced atomicity; far too much operational overhead for 7 people and short sprints; no evidence the project needs independent scaling | Rejected for baseline |

**Approval required.** If the team accepts this style, record the decision (and date) in `docs/decisions/`; otherwise revise this document before implementation begins. No modules exist yet.

### Logical structure (proposal)

```mermaid
flowchart TB
    subgraph Clients["Clients (browser)"]
        G[Guest UI]
        H[Host UI]
        A[Admin UI]
    end

    subgraph FE["Frontend application (proposed: one web app, role-based views)"]
        UI[Role-based panels]
    end

    subgraph BE["Backend — one deployable, modular monolith (proposed)"]
        API[HTTP API layer / versioned REST]
        subgraph Modules["Domain modules"]
            M1[Identity, accounts & access]
            M2[Geography & catalogue]
            M3[Accommodations & calendar]
            M4[Pricing & discounts]
            M5[Search & favourites]
            M6[Booking, wallet & ledger]
            M7[Escrow, commission & cancellation]
            M8[Reviews, views & reports]
            M9[Admin policy & audit]
        end
    end

    subgraph DB[("Single relational SQL database")]
        DATA[Schema, constraints, transactions, views, routines, privileges]
    end

    G -.-> UI
    H -.-> UI
    A -.-> UI
    UI -->|HTTPS / JSON REST| API
    API --> M1 & M2 & M3 & M4 & M5 & M6 & M7 & M8 & M9
    Modules --> DATA
```

The diagram is **logical only**: it does not define source folders, processes, containers or database tables. The module list is a proposed separation of concerns, not a code structure.

## 3. Logical modules and responsibilities

| Module (proposed) | Core responsibilities | Main requirements |
|---|---|---|
| **Identity, accounts & access** | Registration, login, account data, roles/capabilities, account status, activity history, authentication and authorization rules | FR-01–FR-07, FR-55–FR-57 (access); BR-01–BR-03 |
| **Geography & catalogue** | Countries, provinces, cities; accommodation types and amenities as manageable data; admin catalog management | FR-08–FR-10, FR-13, FR-57 |
| **Accommodations & calendar** | Host listing lifecycle, listing fields, photos/rules/hours, approval workflow, per-accommodation calendar, date blocking, date-specific prices, check-in/out recording | FR-11–FR-19, FR-36, FR-56 |
| **Pricing & discounts** | Pricing rules and precedence, final amount calculation, discount definitions/validation/usage, booking-time financial snapshot | FR-20–FR-25, FR-42; BR-13–BR-19 |
| **Search & favourites** | Filters, sorting, availability-aware results, favourites, optional comparison | FR-26–FR-30 |
| **Booking, wallet & ledger** | Atomic reservation creation, wallet balance, test deposits, payments, transaction history, idempotency | FR-31–FR-41; BR-21–BR-30 |
| **Escrow, commission & cancellation** | Escrow holding, release scheduling, commission rates and snapshot, host income, cancellation and refund tiers | FR-42–FR-49; BR-31–BR-41 |
| **Reviews, views & reports** | Review eligibility, ratings, host replies, view events, aggregate/average calculations, 13 required reports | FR-50–FR-54, FR-58–FR-59 |
| **Admin policy & audit** | Commission rate configuration, cancellation policy configuration, public discounts, review management, sensitive-action audit log, user administration | FR-04, FR-05, FR-57, FR-60; BR-46 |

Cross-cutting: authentication/authorization, validation, error handling, audit, time and money conventions, logging. These are shared concerns, not a licence for modules to modify each other's data directly.

## 4. Separation of concerns and data ownership

### Frontend

- Owns presentation, navigation, form input validation and display state for the three role panels.
- Calls the backend API only; **never connects directly to the database**.
- Must not be the sole enforcer of business rules: price display must come from backend calculations, and final validity is enforced by backend + database.
- Consumes API errors and validation messages consistently (see [API guidelines](../api/api-guidelines.md)).

### Backend

- Owns HTTP endpoints, request validation, orchestration of use cases, authentication/authorization checks, error mapping and transaction boundaries for operations that span several statements.
- Calls the database through the approved data-access mechanism (ORM, query layer or views/routines — technology decision still open).
- **Must not bypass database constraints** or re-implement integrity rules in a way that hides them. Where a rule can be enforced in the database, it must be.
- Owns API contract documentation and coordinates contract changes with Frontend and Database.

### Database

- Owns the relational schema, keys, relationships, `NOT NULL`/`UNIQUE`/`CHECK` constraints, overlap prevention, indexes, views, stored functions/procedures, triggers, migration scripts, seed data, DB-level roles/privileges and query performance.
- Owns the **authoritative definitions** of integrity rules that live in the database: overlapping reservations, non-negative wallet, no duplicate transaction application, status constraints, referential integrity, history preservation.
- Produces report queries/views used by the Backend Reporting module so reports are generated from DB data (§18 p. 18).
- Does not own HTTP endpoints or UI behaviour.

### Data ownership across modules (proposal)

- Every database object has one **owning module** (conceptually, even though there is one physical database).
- A module reads another module's data through an explicit internal interface or a documented read-only view; it does not silently update another module's tables.
- Cross-module operations that must be atomic (e.g. booking + wallet debit + ledger + discount usage + calendar occupancy + escrow record) run in **one database transaction** coordinated by the backend use case, with constraints/triggers as the final safety net.
- Shared reference data (geography, types, amenities, commission rates, policies) is owned by the module that manages it; consumers read snapshots or live values as appropriate (historical records use snapshots, not live values — BR-15, BR-33, BR-40).

## 5. Communication between components (proposal)

| Path | Mechanism | Notes |
|---|---|---|
| Frontend ↔ Backend | HTTP/JSON REST API under a version prefix (see [API guidelines](../api/api-guidelines.md)) | No endpoints are defined yet. API contract to be agreed by Backend + Frontend after domain analysis. |
| Backend modules ↔ Backend modules | In-process interfaces / method calls | No message broker, no network hops between modules in the monolith. |
| Backend ↔ Database | Single relational database connection mechanism (stack-specific) | Transactional; credentials supplied via environment config, never committed. |
| Scheduled work | Not yet decided | Escrow release at the earlier of the 72-hour deadline or stay start might be performed by a scheduled job or a lazily triggered idempotent operation. Backend + Database must decide and document. No background worker is mandated now. |
| External services | **None in baseline** | No real bank gateway, no email/SMS, no maps provider, no third-party auth required by the assignment. Any addition is an optional extra. |

No message queue, event bus, API gateway, service mesh or distributed cache is proposed: they add operational and conceptual cost without a requirement.

## 6. How the architecture supports the hard requirements

| Hard requirement | Architectural response |
|---|---|
| Atomic booking (FR-32; BR-21) | One backend use-case transaction covering validation, wallet debit, ledger entry, discount usage, booking record and (as applicable) calendar occupancy; database constraints prevent partial/invalid states. |
| Concurrent booking (BR-08, BR-24) | Database-enforced overlap prevention plus transaction/locking strategy designed by Database team in [transaction-and-concurrency.md](../database/transaction-and-concurrency.md). Backend returns a conflict error; never retries a booking blindly. |
| Wallet non-negative and no double-spend (BR-26–BR-28) | Ledger + constraints + row-level concurrency strategy; backend calls the database operation once per idempotency key; tests cover concurrent debits and duplicate requests. |
| Price/discount correctness (BR-13–BR-19) | Single Pricing/Booking calculation path; precedence and stacking rules documented; financial snapshot stored on the reservation; database checks where possible. |
| Escrow release & cancellation idempotency (BR-31–BR-41) | Dedicated service operation guarded by reservation status and unique constraints/transaction records; release and cancellation race cases tested. |
| Role separation (BR-02; NFR-05) | Backend authentication + authorization on every request; database-level roles/privileges per §22; UI hides functions but is not the security boundary. |
| Database-enforced integrity (NFR-01) | Constraints, triggers, transactions, procedures/views and DB privileges are first-class deliverables, not an afterthought. |
| Reports from DB (NFR-10) | Reporting module delegates to SQL views/queries/aggregates created by the Database team. |
| Three role panels (FR-55–FR-57) | One frontend app proposed with role-based areas, or three separate frontends; frontend team decides after stack decision. Shared API client conventions. |

## 7. Team responsibilities in this architecture

| Team | Owns | Must coordinate |
|---|---|---|
| **Backend (3, incl. project lead)** | Domain modules' use-case logic, HTTP API, authn/authz, data-access integration, backend tests, API documentation, transaction orchestration | API contract with Frontend; schema/constraints/transactions with Database; policy decisions with project lead |
| **Frontend (2)** | Role-based UIs for guest, host and admin; API client; client-side validation/UX; frontend tests | API contract with Backend; field display/enum values; error and validation message formats |
| **Database (2)** | Schema, constraints, indexes, transactions, views, procedures/functions/triggers, migrations, seeds, DB roles, DB tests, query plans, data dictionary | Schema changes with Backend; report definitions with Backend/Frontend; approval of migration ownership approach |
| **Project lead (also Backend lead)** | Roadmap, milestone/issue facilitation, cross-team decisions, repository settings and CI activation gates, final integration | All teams; escalation of open questions |

A detailed responsibility matrix is in [team-responsibilities.md](../development/team-responsibilities.md).

## 8. Key risks of the proposed style

| Risk | Mitigation (proposal) |
|---|---|
| Modular monolith slowly becomes tangled | Explicit module ownership; cross-module access through interfaces/views only; PR reviewers reject direct cross-module table writes; keep module list small. |
| Business logic drifts between backend and database | Maintain [business-rules.md](../requirements/business-rules.md) as the single list; database owns invariants; backend orchestrates; tests run against real database. |
| Database team becomes a bottleneck for every feature | Schema design in Sprint 1; agreed migration/change process; backend uses views/contracts; DB team shares ERD early; parallel UI work on mock data until endpoints exist (to be planned). |
| Project lead is also Backend lead | Keep coordination lightweight; distribute module ownership within Backend; other teams nominate a point of contact; track dependencies weekly. |
| Architecture / stack remains undecided too long | Approve architecture in Sprint 1 (or before); each team records stack choices as decisions; no code before ownership boundaries are agreed. |

## 9. Decisions required before implementation

1. Accept, revise or reject **Modular Monolith** (this document) — project lead/team.
2. Each team selects and records its **technology stack**; see [technology-stack.md](../decisions/technology-stack.md).
3. Agree **API contract ownership and auth approach** (session vs token etc.) — Backend + Frontend.
4. Agree **migration ownership** between Database and Backend (ORM-generated vs DB-authored migrations) — Database + Backend.
5. Resolve OQ-01 (sprint count) and OQ-02/OQ-03 (booking lifecycle) before Sprint 4.
6. Decide how escrow release is triggered (scheduled/lazy) — Backend + Database, in Sprint 5.

Status of all items: **proposed, not accepted**, until recorded in `docs/decisions/`.
