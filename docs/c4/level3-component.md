## C4 — Level 3: Components (example decomposition)

> Placeholder scaffold. Replace with the actual components once containers are confirmed.

### Example: Payments & Collections Service — Components
- **API Layer**
  - Exposes REST/GraphQL endpoints for initiation, status, and management.
  - Validates requests; enforces authZ via policy service.
- **Command Handlers**
  - InitiatePayment, ApprovePayment, CancelPayment, AmendBeneficiary, etc.
  - Publishes domain events to message bus.
- **Workflow Coordinator**
  - Coordinates maker-checker, SLAs, retries, compensations (saga).
- **Integration Ports**
  - BankAdapterPort, PaymentRailsPort, AMLPort, KYCPort, ERPPort.
- **Adapters**
  - Concrete connectors for specific banks/rails/vendors (ACH/SEPA/SWIFT…).
- **Domain Model**
  - Aggregates: Payment, Mandate, Beneficiary, ApprovalPolicy.
  - Invariants: idempotency, state transitions, amount/beneficiary rules.
- **Outbox & Event Publisher**
  - Transactional outbox; publishes PaymentInitiated, PaymentApproved, PaymentSettled, etc.
- **Persistence**
  - Operational store for commands/queries; encryption for sensitive fields.
- **Read Model / Projections**
  - Optimized views for dashboards, queues, and audits.
- **Observability**
  - Metrics, tracing, structured logs with correlation IDs.

### Cross-cutting components
- **Policy/Authorization Service Client**
- **Audit Logger (immutable sink)**
- **Secrets & Key Management (KMS)**
- **PII Tokenization/Detokenization**
- **Feature Flags / Configuration**

### Interfaces (illustrative)
- API → Command Handlers → Domain Model → Persistence/Outbox
- Domain Events → Message Bus → Adapters/Other Services
- Coordinator → Integration Ports → External Systems

### Notes
- Favor hexagonal architecture (ports/adapters).
- Strong idempotency and exactly-once effects at integration boundaries.
- Comprehensive audit trail and maker-checker enforced at component edges.

