## C4 — Level 2: Containers for FinFlow

> Placeholder scaffold. Populate as architecture decisions solidify.

### Purpose
Identify the major runtime containers (applications, APIs, UIs, databases, message brokers, external adaptors) that compose FinFlow and how they collaborate.

### Containers (initial proposal)
- **FinFlow Web/App UI**
  - Role: End-user portal for customers, ops, approvers, and stakeholders.
  - Tech: SPA/SSR web app; integrates with SSO; consumes public APIs.
  - Interacts with: API Gateway.
- **API Gateway / Edge**
  - Role: Routing, authN/Z enforcement, rate limiting, observability.
  - Tech: API gateway (managed or self-hosted), OIDC/SAML integration.
  - Interacts with: Domain APIs, Notifications, IAM/SSO.
- **Payments & Collections Service**
  - Role: Initiation, lifecycle tracking, status updates.
  - Interacts with: Bank/rails adaptors, Orchestrator, AML/KYC, ERP.
- **Orchestration / Workflow Engine**
  - Role: Orchestrates long-running processes (maker-checker, retries, timeouts).
  - Interacts with: Domain services, message bus, persistence.
- **Reconciliation Service**
  - Role: Bank statement ingestion, matching, break management.
  - Interacts with: Ledger, ERP, Data/BI.
- **Ledger / Posting Service**
  - Role: Double-entry postings, balances, journal integrity.
  - Interacts with: Reconciliation, Reporting, ERP.
- **Compliance Service (KYC/AML/Sanctions)**
  - Role: Screening and case management integration.
  - Interacts with: External KYC/AML providers, Payments.
- **Reporting & Exports Service**
  - Role: Operational and regulatory reports; data extracts to BI/Regulators.
  - Interacts with: Ledger, Reconciliation, Data Platform.
- **Bank/Rails Adapters**
  - Role: Protocol translation (ACH/SEPA/SWIFT/etc.), file/message formats, callbacks.
  - Interacts with: Payments, Orchestrator.
- **Notifications Service**
  - Role: OTPs, approvals, alerts (email/SMS/push).
  - Interacts with: API Gateway, Domain services.
- **Data Platform Feed**
  - Role: Curated data publishing to enterprise BI.
  - Interacts with: Ledger, Reconciliation, Reporting.
- **Identity and Access (SSO/IAM)**
  - Role: Authentication and authorization, roles/entitlements.
  - Interacts with: UI, API Gateway, all domain services (policy checks).
- **Datastores**
  - Operational DBs per service; Audit store (WORM/immutable); Object storage for statements/artifacts.
- **Message Bus / Event Streaming**
  - Role: Async communication, outbox, saga orchestration, auditability.

### Interactions (high-level)
- UI → API Gateway → Domain Services
- Payments ↔ Bank/Rails Adapters ↔ External Payment Networks/Banks
- Orchestrator ↔ Domain Services ↔ Message Bus
- Reconciliation ↔ Ledger ↔ ERP
- Reporting → Data Platform/BI
- Compliance → KYC/AML Providers
- Notifications ← Domain Services
- IAM/SSO ↔ UI/API Gateway

### Notes & Assumptions
- Domain services own their data; communication mainly async; maker-checker enforced centrally.
- Audit trail is immutable and queryable; PII handled under least-privilege and encryption.

