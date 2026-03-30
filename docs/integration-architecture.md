## Integration Architecture (FinFlow)

### Scope
This document defines the **integration architecture** for a financial platform with:
- **High-volume external integrations** (banks, rails, ERP, screening, notifications)
- **Strict SLAs** (low latency for critical paths, predictable processing windows for async/batch)

The focus is **resilience, scalability, governance, and observability**.

---

## 1) Integration patterns (API / Event / Batch)

### Synchronous API (request/response)
- **Use for**:
  - User-facing operations needing immediate feedback (auth, entitlement checks, limits, FX quote, beneficiary validation)
  - “Accept/acknowledge” steps for payment initiation (not final settlement)
- **SLA posture**:
  - Tight latency SLOs; strict timeouts; fail-fast when dependencies are unhealthy
- **Rules**:
  - Always use **idempotency keys** for side-effecting calls
  - Return **202 Accepted** for operations that cannot complete within a bounded time

### Asynchronous event-driven (pub/sub, commands/events)
- **Use for**:
  - High-volume flows and lifecycle updates (payment status, confirmations, returns)
  - Reconciliation pipelines, notifications, downstream propagation (ERP/BI), case creation
- **SLA posture**:
  - Throughput + durability with **processing-time SLOs** (e.g., “99% of events processed within X minutes”)
- **Rules**:
  - At-least-once delivery; consumers must be **idempotent**
  - Explicit event schemas and versioning; safe replay supported

### Batch / file-based (SFTP/managed file channels)
- **Use for**:
  - Bank statement files, legacy bank rails, ERP imports/exports, regulatory filings
- **SLA posture**:
  - Cutoff-driven processing windows with completeness controls (late file alerts)
- **Rules**:
  - Sequence numbers, checksums, signing/encryption, replay controls, and clear cutoffs

### Selection guidelines
- **If it’s interactive and must respond quickly** → API (bounded dependency chain)
- **If it’s high-volume or long-running** → Event-driven (async)
- **If a partner mandates files or volume is better handled in windows** → Batch with strong controls

---

## 2) Message bus design

### Backbone choice
- Use an **event streaming platform** as the primary backbone (Kafka/Pulsar equivalent) for:
  - High throughput
  - Replayability
  - Consumer group scalability
  - Strong ordering guarantees per key
- Optionally complement with a **work queue** for non-ordered task dispatch, but prefer a single backbone to reduce complexity.

### Topic strategy
- **Domain-oriented naming**:
  - `payments.payment_initiated`
  - `payments.payment_status_updated`
  - `recon.statement_ingested`
  - `compliance.screening_completed`
- **Partitioning keys** (ordering where needed):
  - Payments: `paymentId`
  - Accounts/statements: `accountId` / `bankAccountId`
  - Cases: `caseId`
- **Retention**:
  - Hot retention for replay (7–30 days typical)
  - Long-term archive (tiered storage/object store) for audit/reprocessing needs

### Schema governance
- Use a **schema registry** (Avro/Protobuf/JSON Schema).
- Enforce compatibility rules:
  - Additive changes preferred
  - No breaking changes without a versioned event type
- Validate schemas in CI and at runtime (producer-side at minimum).

### Delivery semantics & consistency
- Assume **at-least-once** delivery.
- Achieve “exactly-once effects” via:
  - **Transactional outbox pattern** (recommended), or
  - Bus-native transactions where applicable, still keeping business idempotency.

### Security & data handling
- mTLS (where supported), topic ACLs, encryption at rest.
- PII minimization; tokenize sensitive data; encrypt sensitive fields.
- Separate highly sensitive events (or use field-level encryption) where required.

---

## 3) Error handling & retry

### Core principles
- **Idempotency everywhere**:
  - All side-effecting APIs and all message consumers must tolerate duplicates safely.
- **Classify failures**:
  - Transient → retry
  - Permanent/business → no retry; route to exception handling
  - Unknown → limited retry then quarantine

### Retry strategy (sync)
- Retry only safe operations:
  - GETs
  - Idempotent POST/commands with idempotency keys
- Use **exponential backoff + jitter**.
- Enforce:
  - Max attempts
  - Overall deadline (time budget)
  - Circuit breaker constraints (don’t retry against an open circuit)

### Retry strategy (async)
- Consumer retries with backoff.
- After threshold → **Dead Letter Queue/Topic (DLQ)** with:
  - original payload
  - error classification
  - failure count
  - correlation/trace identifiers
- Support re-drive tooling with guardrails and audit.

### Poison message controls
- Detect repeated failures for the same message key/payload.
- Quarantine and alert; provide operational workflow to fix data or code then reprocess.

### Compensation patterns
- Model long-running flows as **sagas**:
  - forward steps + compensating actions (cancel/void/reverse) where domain permits
- Ensure compensations are idempotent and fully audited.

---

## 4) Circuit breaker strategy (SLA-oriented)

### Where to apply
- On every **outbound dependency**:
  - banks, rails, KYC/AML, ERP, notifications, fraud/risk, FX providers
- Also on internal dependencies that can cascade failures.

### Breaker policies
- Configure breakers **per dependency and per operation**:
  - e.g., `submitPayment` vs `getPaymentStatus` have different tolerance profiles
- Trip criteria (typical):
  - rolling error-rate threshold
  - consecutive timeouts threshold
  - latency threshold (p95/p99 breach)
- Half-open probing:
  - limited concurrency probes
  - progressively restore traffic on success

### Bulkheads + timeouts
- **Bulkhead isolation** per integration:
  - separate thread/connection pools
  - per-partner concurrency limits
- **Hard timeouts** and **deadline propagation** everywhere.

### Fallback and degradation
- Read fallbacks:
  - cached/stale data for safe reads (e.g., FX rates) with clear staleness bounds
- Write fallbacks:
  - where permitted: accept intent and queue for async processing
  - otherwise: fail fast with actionable error and correlation ID

### Throttling & backpressure
- Respect partner rate limits; enforce token-bucket controls.
- Apply upstream backpressure:
  - reduce acceptance rate for non-critical traffic
  - shed optional workloads first (reports/analytics exports)

---

## 5) Monitoring approach (SLA & integration-grade)

### Observability standards
- **Metrics**:
  - availability, latency (p50/p95/p99), throughput, error rate
  - saturation (CPU/memory/thread pools), queue depth/lag, DLQ rate
  - breaker state and throttling events (429s)
- **Logs**:
  - structured JSON; include `correlationId`, `tenantId`, `clientId`, domain IDs (`paymentId`, `accountId`)
  - never log secrets, full PANs, or sensitive PII
- **Tracing**:
  - distributed tracing for sync calls and async hops
  - propagate trace context in headers and message metadata

### SLA/SLO dashboards (recommended)
- Per partner/integration:
  - success rate, timeout rate, p95/p99 latency, breaker open time, throttling
- Event platform:
  - consumer lag, processing time, reprocessing volume, DLQ counts
- Batch integrations:
  - file arrival timeliness, processing duration, completeness checks, cutoff breaches

### Alerting (actionable, not noisy)
- SLO burn-rate alerts (fast + slow windows).
- Operational alerts:
  - breaker open sustained
  - consumer lag exceeding thresholds
  - DLQ spikes or poison message quarantines
  - missing/late batch files past cutoff
  - reconciliation break rate above threshold

### Runbooks & operational workflows
- Standard runbooks for:
  - partner outage modes and failover/fallback
  - replaying streams and DLQ re-drive
  - batch re-runs and late-file handling
  - incident triage using correlation IDs and traces

---

## Key implementation decisions (recommended)
- **Event backbone + outbox** for reliable high-volume processing and replay.
- **Idempotency as a platform capability** (API + consumer).
- **Per-partner isolation** (bulkheads, rate limits, circuit breakers).
- **End-to-end observability** with correlation IDs across API, events, and batch pipelines.
