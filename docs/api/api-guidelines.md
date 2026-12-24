# API Guidelines — StayBook

> **Status:** Proposed conventions for team review. **No API endpoints are defined or implemented yet.** The API contract will be developed after the domain model is reviewed and agreed by Backend and Frontend.
> **Source:** Assignment §11–§14 (booking, wallet, commission, cancellation flows), §22 p. 22 (usable frontend/backend), §24 p. 24 (integrated delivery). API style itself is not prescribed by the assignment.
> **Related:** [Architecture overview](../architecture/architecture-overview.md) · [Business rules](../requirements/business-rules.md) · [Database design approach](../database/database-design-approach.md) · [Technology stack](../decisions/technology-stack.md)

## 1. Purpose and ownership

- The API is the contract between the **Frontend** and **Backend** teams. It is co-owned: Backend implements it and owns the contract document; Frontend consumes it and reviews any change.
- The Database is never exposed directly to the frontend. Only backend API calls reach application data.
- **Do not define endpoints now.** This document fixes conventions so that endpoint design, once it starts, is consistent.
- Any breaking change to a published contract requires a version bump and team notification (see §10).

## 2. Principles

1. **REST over HTTP with JSON** bodies and responses; UTF-8.
2. **Resource-oriented** names; state changes use the appropriate HTTP method and, for multi-step business operations, an explicit use-case endpoint with idempotency protection.
3. **Stateless requests** — each request carries its own authentication; no server-side session required by the API (stack-dependent auth still open).
4. **Server is authoritative** — never accept client-supplied prices, totals, discount amounts, commission, statuses or ownership as truth. Compute and validate on the server; enforce invariants in the database.
5. **Consistent errors and validation** across all endpoints.
6. **Versioned and documented** — contract changes are reviewed and visible to Frontend before implementation.

## 3. Base path, naming and versioning

| Topic | Proposed convention |
|---|---|
| Base path | `/api/v1` (version prefix in path). Exact prefix confirmed by Backend + Frontend. |
| Resource names | Lower-case plural nouns from the [domain glossary](../architecture/domain-glossary.md); hyphen-free single-word or kebab-case multi-word names; identifiers in paths. |
| Nesting | Avoid deep nesting; nest only where the child is meaningless without the parent. Prefer query filters for relationships. |
| Verbs in paths | Avoid RPC-style verbs for CRUD. For business actions that are not simple creation (e.g. cancelling a reservation, making a test deposit), model a clearly named action resource or documented use-case endpoint — exact endpoint shapes are **not defined yet**. |
| Trailing slash | Pick one style and use consistently (trailing slash or no slash). |
| Versioning | Major version in path (`/v1`); additive, backward-compatible changes stay in the same version; breaking changes create `/v2` or are avoided. |
| Deprecation | Mark deprecated endpoints in the contract; communicate a removal timeline to Frontend; no silent removal while Frontend depends on it. |

## 4. HTTP methods

| Method | Meaning | Rules |
|---|---|---|
| `GET` | Read a resource or collection | Safe, idempotent, no side effects. Never changes state. No sensitive data in query strings (tokens, passwords). |
| `POST` | Create a resource or invoke a non-CRUD business operation | Not necessarily idempotent; use `Idempotency-Key` for booking, cancellation, test deposit, installment payments (see §7). |
| `PUT` | Replace a resource | Idempotent; client sends the full representation; restrict to cases where replacement semantics make sense. |
| `PATCH` | Partial update | Only if clearly specified; validate allowed fields; do not allow editing immutable/historical fields. |
| `DELETE` | Remove a removable resource | Avoid deleting reservations, transactions, reviews or audit history (BR-45); prefer status changes such as deactivate/cancel. |
| `HEAD`/`OPTIONS` | Metadata/CORS preflight | As needed; no business behaviour. |

## 5. Status codes

Use standard codes consistently. The table is the default contract; deviations need a recorded reason.

| Code | When to use |
|---|---|
| `200 OK` | Successful read/update/action returning a body |
| `201 Created` | Resource successfully created (return `Location`/identifier) |
| `204 No Content` | Successful action with no response body |
| `400 Bad Request` | Malformed syntax, invalid parameter format/type, unknown filter/sort field, invalid query construction |
| `401 Unauthorized` | Missing or invalid authentication credentials |
| `403 Forbidden` | Authenticated but role/ownership does not permit the action (e.g. host accessing another host's listing) |
| `404 Not Found` | Resource does not exist or is not visible to the caller (do not leak existence if it would violate role separation) |
| `409 Conflict` | Concurrency/state conflict: dates unavailable, overlapping booking, duplicate idempotency key with different payload, invalid reservation status transition, conflicting update |
| `422 Unprocessable Entity` | Semantically invalid input that is well-formed: business validation failures (e.g. check-out not after check-in, guest count over maximum, invalid discount for this user) |
| `429 Too Many Requests` | Rate limit exceeded (only if rate limiting is introduced; not required by assignment) |
| `500 Internal Server Error` | Unexpected server failure; no stack traces/internal details in the response |
| `503 Service Unavailable` | Temporary unavailability (maintenance/dependency down) |

**Important:** Booking failures must be precise enough for the UI to explain the outcome, but must never reveal another user's private data. Insufficient funds, unavailable dates, invalid discount and invalid state should be distinguishable by stable error codes.

## 6. Request and response conventions

### Representations

| Concern | Proposed convention |
|---|---|
| JSON field naming | `camelCase` in JSON (API), mapped to/from `snake_case` database columns by Backend. Confirm and apply consistently. |
| Resource identifiers | Opaque string (e.g. UUID/ULID) or number — decide per entity when designing the contract; never expose internal-only sensitive IDs. Booking tracking identifier is unique (FR-33). |
| Dates/times | ISO 8601. Timestamps with offset/`Z` (UTC storage per OQ-09 proposal); date-only values as `YYYY-MM-DD` for stay dates. |
| Money | Integer Toman values (no floats); field names make currency explicit where ambiguous (e.g. `amountToman` is acceptable if the team adopts it). Rounding rules follow OQ-10. |
| Booleans | JSON `true`/`false`; avoid `0/1` or `"yes"/"no"`. |
| Enumerations | Stable lower-case string codes; the allowed values are part of the contract and documented. Do not send user-facing Persian labels as enum values. |
| Null/absent fields | Define clearly: `null` means explicitly absent; omitted fields mean "not changed" only for PATCH — for POST, required fields must be present. |
| Collection responses | Return a list of items plus pagination metadata; avoid wrapping every single resource in an envelope unless agreed. |
| No raw database rows | API responses expose contract fields only; never leak password hashes, internal audit data or other users' private data. |

### List query conventions (for future endpoints)

- **Pagination:** proposed `page` + `limit` (or `pageSize`) with a maximum limit; if deep pagination/high volume becomes an issue (e.g. view events), switch to cursor-based pagination for that collection. Response includes `meta` with total/next cursor as applicable. Exact parameter names fixed when the contract is written.
- **Filtering:** query parameters named after fields; whitelist allowed filters per endpoint; reject unknown filters with `400` rather than silently ignoring them.
- **Sorting:** proposed `sort=field` with optional `-field` for descending, or `sort=field&order=asc|desc`; whitelist sortable fields; deterministic tie-breaker; never interpolate raw sort strings into queries.
- **Date-range filters:** explicit `from`/`to` semantics (inclusive/exclusive) documented per endpoint.
- **Search/filter semantics** for accommodation search (price basis, amenities any/all, capacity standard/max, popularity definition) are open — OQ-13; backend/frontend must agree before endpoints are built.

## 7. Error response structure and validation

### Error envelope (proposed)

All non-2xx responses return the same JSON shape:

```json
{
  "error": {
    "code": "insufficient_funds",
    "message": "Wallet balance is not sufficient for this booking.",
    "details": [
      { "field": "amount", "code": "exceeds_balance", "message": "Available balance is lower than the final amount." }
    ],
    "requestId": "server-generated-trace-id"
  }
}
```

- **`code`** — stable, machine-readable string (lower_snake_case); the frontend maps codes to localized messages.
- **`message`** — concise, safe human-readable fallback (English in the API; UI localization is OQ-17).
- **`details`** — optional array for field-level validation errors (use for 422/400); each has at least `field`, `code`, `message`.
- **`requestId`** — correlation id for logs/support; never include stack traces, SQL, or internal table/column names.
- **Validation failures** must not create partial state; booking failures roll back fully (BR-21).

### Validation conventions

1. Validate request syntax, types, required fields and formats at the API boundary (400 for malformed, 422 for semantic).
2. Validate business rules inside the operation/transaction that enforces them; database constraints are the final guard.
3. **Never trust client-calculated values:** price, discount, commission, wallet amount, status and ownership are derived/verified server-side.
4. Validate all identifiers and ownership (host owns listing; guest owns reservation; admin role for admin operations) — do not rely on hidden UI elements.
5. Limits: body size, string lengths, image uploads (if any) and pagination limit must be bounded; specific limits are decided by Backend/Frontend with the stack.
6. Reject unknown or disallowed fields where practical; never mass-assign request bodies directly to database models.
7. Input used in queries must be parameterised/bound through the data layer.
8. Error messages must not leak credentials, tokens, internal SQL, or another user's data.

## 8. Authentication and authorization considerations

- **Authentication mechanism is not selected yet** (session cookie vs signed token vs other). Decide with the stack; record in `docs/decisions/`.
- Passwords are never returned by any endpoint, never logged, and never stored in plaintext (BR-03).
- If token-based auth is chosen: send tokens in the `Authorization` header, never in URLs/query strings; set appropriate expiry/refresh rules; never store sensitive tokens in logs. If cookie sessions are chosen: set `HttpOnly`, `Secure`, `SameSite` attributes and implement CSRF protection for state-changing requests.
- Authorization is enforced on **every** endpoint: role check (guest/host/admin) and ownership check (host may manage only own accommodations; guest only own reservations/wallet; admin actions restricted and audited).
- Login, registration, test deposit and booking endpoints should be rate-limited/login-throttled if feasible; exact policy is TBD.
- CORS: allow only configured frontend origins; do not use wildcard origins with credentials.
- No real bank card data is ever collected; the system must not ask for card numbers/CVV.
- Account status checks (blocked/deactivated) apply on authenticated requests; effects on active reservations are OQ-16.

## 9. Idempotency and concurrency in the API

- Sensitive user actions — **create booking**, **cancel reservation**, **test deposit**, **optional installment payment** — must accept an `Idempotency-Key` header (client-generated UUID or equivalent), scoped per user and operation.
- The server stores the key with the operation result so a retry returns the original outcome instead of applying a second effect (BR-28). Reusing a key with a different request body returns `409`.
- The key must be applied in the same transaction as the effect (or via a documented atomic reservation pattern) so a crash cannot lose the idempotency record.
- Availability/state conflicts return `409` with a stable code (e.g. `dates_unavailable`, `insufficient_funds`, `invalid_state`) — never silently retry a booking or payment server-side.
- Optional optimistic concurrency for editable resources (e.g. `If-Match`/version field) can be added for admin/host edits; if used, stale writes return `409`/`412` consistently.
- No "pending payment" or temporary hold endpoint/state (BR-22).

## 10. Contract management and versioning

- API contract (OpenAPI/Swagger or equivalent) is created when endpoints are designed; the chosen tool follows the backend stack.
- Contract changes are proposed by issue/PR and reviewed by Backend + Frontend; Database is consulted when data shapes/constraints change.
- Additive changes (new optional fields, new endpoints) are backward-compatible; removing/renaming fields or changing semantics requires a new version or a documented migration plan for the frontend.
- Frontend error handling and mocks should be based on the published contract and error-code catalogue, not on ad-hoc backend responses.
- The CI foundation will later validate the contract/builds; no active CI or contract file exists at bootstrap.

## 11. Endpoint design checklist (for later)

Before adding any endpoint, agree in the issue/PR:

- [ ] Resource/action name and path follow naming conventions.
- [ ] Actor roles allowed; ownership rule; admin audit requirement (FR-60).
- [ ] Request schema, validation rules, and error codes (success and failure) defined.
- [ ] Transactional operation boundaries and idempotency requirement identified.
- [ ] No client-trusted price/amount/status/ownership; server verifies all.
- [ ] Pagination/filter/sort semantics for list endpoints agreed.
- [ ] Response schema excludes secrets/other users' data.
- [ ] Contract updated; Frontend reviewed.
- [ ] Tests planned: success, validation, authorization, conflict, idempotent replay (see [testing strategy](../testing/testing-strategy.md)).

## 12. Open API-related questions

- Auth approach, token/session lifetime, CSRF/CORS configuration — stack-dependent.
- UI language/localization of messages (OQ-17) — API codes stay stable; messages may be localized later.
- Time zone and date boundary display (OQ-09).
- Money representation/rounding (OQ-10).
- Search filter semantics (OQ-13).
- Whether rate limiting is required (not specified; optional hardening).
- Response format decisions (field naming, IDs, pagination parameter names) — confirm with Frontend before writing the contract.

No endpoints, controllers, DTOs or API implementations exist in this phase.
