## API Strategy & Standards (FinFlow)

### Scope
This document defines **production API standards** for a financial platform, covering:
- **REST** for external and most internal APIs
- **GraphQL** evaluation (recommended BFF use)
- **gRPC** for internal service-to-service communication
- **Versioning** strategy and lifecycle controls

### Guiding principles
- **Security first**: least privilege, defense-in-depth, no sensitive data leakage.
- **Explicit money-movement semantics**: idempotent commands, auditability, deterministic state transitions.
- **Compatibility over churn**: additive changes by default; predictable deprecation.
- **Operational excellence**: observability, backpressure, rate limits, timeouts, and clear error semantics.

---

## REST standards

### Resource modeling
- **Use nouns**: `/payments`, `/collections`, `/accounts`, `/beneficiaries`, `/reconciliations`, `/audit-events`.
- **Limit nesting**: max 2–3 segments where it adds meaning (e.g., `/accounts/{accountId}/balances`).
- **Opaque identifiers**: UUID/ULID (no sequential IDs).
- **State transitions are explicit**:
  - Prefer `POST /payments/{id}:cancel` (command-style) over ambiguous `PATCH` for critical lifecycle actions.
  - Use domain commands only for actions; use resources for CRUD.

### HTTP methods & semantics
- **GET**: safe, cacheable where appropriate.
- **POST**: create resources or initiate commands (often async).
- **PUT**: full replacement (rare; avoid for regulated objects).
- **PATCH**: partial updates for permitted mutable fields.
- **DELETE**: logical disable/retire; hard delete only for non-financial artifacts with retention approval.

### Status codes
- **200 / 201**: success (201 on creation).
- **202**: accepted (async). Return `operationId` and/or a resource link to poll.
- **400**: validation error.
- **401 / 403**: unauthenticated / unauthorized.
- **404**: not found (avoid existence leaks in sensitive contexts).
- **409**: conflict (duplicate idempotency key; invalid state transition).
- **412**: precondition failed (ETag / `If-Match` concurrency control).
- **422**: business rule violation (optional; use consistently if adopted).
- **429**: rate limit exceeded.
- **5xx**: server error; 502/503 for upstream dependency issues when appropriate.

### Pagination, filtering, sorting
- **Cursor pagination (default)**: `?pageSize=50&cursor=...`
- **Filtering**: `?status=SETTLED&createdFrom=...&createdTo=...`
- **Sorting**: `?sort=-createdAt` (document stable ordering).

### Idempotency & concurrency
- **Idempotency-Key** (required) for POST/commands that create side effects or move money.
  - Scope idempotency keys to **(clientId, endpoint, key)**.
  - Persist outcome and return the same result for replays.
- **Optimistic concurrency** for mutable resources:
  - Return `ETag` on reads; require `If-Match` on updates.

### Error response contract (standard)
All APIs return a consistent error payload:
- `code`: stable machine-readable error code (e.g., `PAYMENT_STATE_INVALID`)
- `message`: safe, user-facing message (no secrets)
- `details`: optional field-level issues
- `correlationId`: required for support and tracing
- `timestamp`: ISO-8601 UTC
- `retryable`: boolean

### Data standards
- **Time**: ISO-8601 in UTC.
- **Money**: decimal string + `currency` (ISO 4217). Never float.
- **PII**: minimize; mask by role; tokenize where practical; encrypt sensitive fields.
- **Request/response size**: enforce limits; support compression if needed.

### Authentication & authorization
- **External**: OAuth 2.1 / OIDC (authorization code for user flows; client credentials for partners).
- **Internal**: mTLS + workload identity; JWT propagation only when required.
- **Authorization model**:
  - Scopes for coarse access (e.g., `payments:write`)
  - RBAC/ABAC for resource-level checks (tenant, account, role, limits).
- **Audit**:
  - Mandatory audit events for any action affecting funds, entitlements, beneficiaries, limits, or approvals.

### Rate limiting, timeouts, backpressure
- **Rate limits** at gateway and service edge:
  - Per tenant/client, per user, per endpoint class (read vs write).
- **Timeout budgets**:
  - Enforce server-side deadlines; avoid unbounded waits.
  - Prefer 202 + async processing for long-running operations.
- **Retry guidance**:
  - Publish client retry rules; never recommend blind retries for non-idempotent calls.

---

## GraphQL evaluation (recommended approach)

### Where GraphQL fits
- Internal web UIs that need flexible read aggregation:
  - dashboards, operations queues, cash position views, case workbenches.
- Reduces chatty REST calls for complex screens.

### Where GraphQL should not be primary
- **Money movement commands** and high-risk write workflows:
  - Prefer REST/command endpoints for explicitness, auditability, and policy enforcement.
- Public/partner APIs (prefer REST for interoperability and governance).

### Production controls (mandatory if adopted)
- **Persisted queries only** in production (block ad-hoc queries).
- **Depth/complexity limits** and query cost accounting.
- **Field-level authorization** and data masking.
- **Performance**: enforce resolver batching (avoid N+1).
- **Governance**: schema review, deprecation policy, and client usage telemetry.

### Recommendation
- Use GraphQL as a **BFF** for internal UIs.
- Keep external/public APIs and all critical writes **REST**.

---

## gRPC for internal service-to-service communication

### When to use gRPC
- High-throughput, low-latency internal calls:
  - authorization/policy checks, risk scoring, pricing/FX, orchestration.
- Strong contracts and efficient serialization (Protobuf).

### Standards
- **Proto-first** development; contract reviews required.
- **Deadlines required** for every call; services must respect them.
- **Retries**:
  - Only for idempotent methods; apply retry budgets and jittered backoff.
- **Error model**:
  - Use `google.rpc.Status` + structured error details.
  - Map to REST error contract at the edge (gateway/BFF) consistently.
- **Security**:
  - mTLS between services; workload identity preferred (e.g., SPIFFE/SPIRE where applicable).
- **Streaming**:
  - Use for bounded internal streaming use cases; asynchronous integration remains event-driven via message bus.

---

## API versioning strategy

### Principles
- **Additive-by-default**: adding fields/endpoints is preferred; breaking changes require major version.
- **Predictable lifecycle**:
  - Publish deprecation timelines; enforce via telemetry and communications.

### REST versioning (external/public)
- **Major version in path**: `/v1/payments`
  - Use **only** for breaking changes (contract or semantics).
  - Minor/patch changes remain backward-compatible and do not change URL.
- **Deprecation signaling**:
  - Use `Deprecation` and `Sunset` headers where supported.
  - Provide migration guides and endpoint replacement references.

### GraphQL versioning
- **Single evolving schema**:
  - Add new fields/types; deprecate with `@deprecated`.
  - Remove only after the documented deprecation window and usage verification.

### gRPC versioning
- Version the API in the **proto package/service namespace**, e.g. `finflow.payments.v1`.
- Compatibility rules:
  - Never reuse field numbers.
  - Only add optional fields or new messages/RPCs.
  - Avoid changing semantics of existing fields.

---

## Required headers & identifiers (cross-cutting)
- **Correlation ID**: `X-Correlation-Id` (required; generated if absent, returned in response).
- **Idempotency**: `Idempotency-Key` (required for side-effecting POST/commands).
- **Client identity**: `X-Client-Id` (or derived from token), used for rate limiting and audit.

## Minimum production checklist
- Gateway enforces **authN/Z**, **WAF**, **rate limits**, **request size limits**, **schema validation**.
- All write operations are **idempotent** and **audited**.
- Consistent **error contract** and **status code mapping**.
- Mandatory **observability**: metrics, logs, and traces with correlation IDs.
