## C4 — Level 1: System Context for FinFlow

### System boundary
- **System of Interest**: **FinFlow** (Financial System)
- **Boundary intent**: FinFlow orchestrates financial workflows (payments, collections, account movements, approvals, reconciliation, reporting) while integrating with banks/payment rails and enterprise systems.
- **Inside boundary (high-level capabilities)**:
  - Workflow orchestration (initiate, approve, schedule, track)
  - Payment and collection initiation (outbound/inbound)
  - Reconciliation and ledger alignment (matching, exceptions)
  - Compliance controls (screening, audit trail, retention)
  - Reporting (operational, finance, regulatory-ready exports)

### External actors (people & organizations)
- **Retail/Business Customer**: Initiates payments/collections, views balances/status, downloads statements.
- **Finance Operations (Ops)**: Monitors queues, resolves exceptions, manages beneficiaries, handles investigations/returns.
- **Approver / Manager**: Performs maker-checker approvals based on policy and limits.
- **Treasury / CFO**: Oversees liquidity, cash positions, funding decisions, analytics.
- **Compliance / Risk Officer**: Reviews alerts, sanctions/KYC outcomes, audit evidence, and policy adherence.
- **Auditor (Internal/External)**: Reviews logs, controls evidence, historical transactions.
- **Regulator / Tax Authority**: Receives required reports/filings (periodic or event-driven).

### External systems (software/services)
- **Banking Systems / Core Banking**: Account services, balances, transaction posting, bank statement delivery.
- **Payment Rails / Networks** (ACH/SEPA/SWIFT/RTGS/card): Clearing and settlement routing.
- **KYC / Identity Provider**: Customer identity verification and onboarding checks.
- **Sanctions / AML Screening Service**: Name screening, transaction monitoring signals, watchlists.
- **ERP / Accounting System** (SAP/Oracle/Dynamics): GL posting, vendor/customer masters, invoices, financial close processes.
- **CRM / Customer Support Platform**: Case management, customer communication context.
- **Notifications Service** (Email/SMS/Push): Sends OTPs, approvals, status updates, alerts.
- **Fraud Detection / Risk Scoring**: Fraud signals and decisioning (optional).
- **Market Data / FX Rates Provider**: Rates used for conversions and exposure views (optional).
- **Data Platform / BI Tool**: Analytics, dashboards, enterprise reporting consumption.
- **Enterprise IAM / SSO**: Workforce authentication (SAML/OIDC) and role provisioning.

### Interactions
- **Customer → FinFlow**: Create and track payments/collections; manage beneficiaries; view activity; download statements.
- **Ops → FinFlow**: Monitor transaction lifecycle; handle returns/chargebacks; resolve reconciliation breaks; manage configs.
- **Approver → FinFlow**: Review and approve/reject transactions and changes (maker-checker with limits).
- **Treasury/CFO → FinFlow**: View cash positions and forecasts; manage liquidity actions; review risk indicators.
- **Compliance/Risk → FinFlow**: Review alerts/cases; override/approve exceptions; export evidence for audits/regulatory.
- **Auditor → FinFlow**: Access immutable audit trail, control attestations, and historical transaction evidence (read-only).
- **FinFlow ↔ Bank Systems**: Initiate postings/transfers; retrieve balances; ingest statements and status updates.
- **FinFlow ↔ Payment Rails**: Submit payment messages; receive confirmations, rejects, returns, settlement status.
- **FinFlow → KYC Provider**: Submit identity verification requests; receive verification results and artifacts.
- **FinFlow → AML/Sanctions**: Screen parties/transactions; receive risk outcomes/alerts and list updates.
- **FinFlow ↔ ERP**: Import payables/receivables/invoices; export payment status; post GL entries and reconciliation results.
- **FinFlow ↔ CRM/Support**: Create/update cases from exceptions; provide transaction context for support.
- **FinFlow → Notifications**: Send OTPs, approval requests, status notifications, operational alerts.
- **FinFlow → Regulator/Tax Authority**: Produce filings/reports (batch/periodic) and respond to inquiries.
- **FinFlow → Data/BI**: Publish curated datasets/metrics for enterprise analytics and dashboards.
- **FinFlow ↔ Enterprise IAM/SSO**: Authenticate users; enforce roles/entitlements; log sign-in events.

### Suggested diagram structure (structured text)
Use this as a clean template for diagramming (pasteable to PlantUML C4-PlantUML with minimal adaptation):

- Boundary: `FinFlow (System)`
  - People
    - `Customer` → uses → `FinFlow`
    - `Finance Ops` → operates → `FinFlow`
    - `Approver/Manager` → approves via → `FinFlow`
    - `Treasury/CFO` → oversees via → `FinFlow`
    - `Compliance/Risk Officer` → reviews via → `FinFlow`
    - `Auditor` → audits via → `FinFlow`
    - `Regulator/Tax Authority` ← receives reports from ← `FinFlow`
  - External Systems
    - `Banking Systems` ↔ integrates with ↔ `FinFlow` (balances, postings, statements)
    - `Payment Rails/Networks` ↔ exchanges payment messages ↔ `FinFlow`
    - `KYC/Identity Provider` ← verification requests/results → `FinFlow`
    - `AML/Sanctions Screening` ← screening requests/results → `FinFlow`
    - `ERP/Accounting System` ↔ imports/exports financial data ↔ `FinFlow`
    - `CRM/Support Platform` ↔ cases/exceptions context ↔ `FinFlow`
    - `Notifications (Email/SMS/Push)` ← messages from ← `FinFlow`
    - `Fraud/Risk Scoring` ← signals/decisions → `FinFlow` (optional)
    - `Market Data/FX Provider` ← rates from ← `FinFlow` (optional)
    - `Data Platform/BI` ← curated metrics/data from ← `FinFlow`
    - `Enterprise IAM/SSO` ↔ authentication/authorization ↔ `FinFlow`

### C4 System Context diagram (PlantUML / C4-PlantUML)
Paste into a PlantUML renderer with C4-PlantUML available.

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

title FinFlow — System Context (C4 Level 1)

LAYOUT_WITH_LEGEND()

' People (actors)
Person(customer, "Retail/Business Customer", "Initiates payments/collections and views status.")
Person(ops, "Finance Operations (Ops)", "Monitors operations and resolves exceptions.")
Person(approver, "Approver / Manager", "Approves actions under maker-checker policy.")
Person(treasury, "Treasury / CFO", "Oversees liquidity, cash positions and analytics.")
Person(compliance, "Compliance / Risk Officer", "Reviews screening outcomes, cases, and audit evidence.")
Person(auditor, "Auditor", "Reviews audit trails and historical evidence.")
Person(regulator, "Regulator / Tax Authority", "Receives statutory reports/filings.")

' External software systems
System_Ext(banks, "Banking Systems / Core Banking", "Balances, postings, statements, confirmations.")
System_Ext(rails, "Payment Rails / Networks", "ACH/SEPA/SWIFT/RTGS/card networks.")
System_Ext(kyc, "KYC / Identity Provider", "Identity verification and onboarding checks.")
System_Ext(aml, "Sanctions / AML Screening Service", "Party/transaction screening and monitoring signals.")
System_Ext(erp, "ERP / Accounting System", "GL posting, invoices, masters, financial close.")
System_Ext(crm, "CRM / Customer Support Platform", "Case management and customer context.")
System_Ext(notify, "Notifications Service", "Email/SMS/Push messaging.")
System_Ext(fraud, "Fraud Detection / Risk Scoring", "Fraud signals and decisioning (optional).")
System_Ext(fx, "Market Data / FX Rates Provider", "FX rates for conversion/exposure (optional).")
System_Ext(bi, "Data Platform / BI Tool", "Dashboards, analytics, enterprise reporting.")
System_Ext(iam, "Enterprise IAM / SSO", "Authentication, MFA, roles/entitlements (SAML/OIDC).")

' FinFlow system boundary
System_Boundary(finflowBoundary, "FinFlow") {
  System(finflow, "FinFlow", "Orchestrates financial workflows, controls, reconciliation, and reporting.")
}

' Relationships: people -> FinFlow
Rel(customer, finflow, "Creates payments/collections, manages beneficiaries, views activity")
Rel(ops, finflow, "Operates queues, resolves exceptions, manages operational configs")
Rel(approver, finflow, "Reviews and approves/rejects actions (maker-checker)")
Rel(treasury, finflow, "Monitors liquidity, cash positions, KPIs and risk indicators")
Rel(compliance, finflow, "Reviews alerts/cases and exports compliance/audit evidence")
Rel(auditor, finflow, "Reads audit trail and historical records (read-only)")
Rel(finflow, regulator, "Submits regulatory/tax reports and responses", "Batch/API")

' Relationships: FinFlow <-> external systems
Rel(finflow, iam, "Authenticates users and enforces roles/entitlements", "OIDC/SAML")
Rel(finflow, banks, "Initiates transfers/postings; retrieves balances; ingests statements/status", "APIs/files")
Rel(finflow, rails, "Submits payment messages; receives confirmations/rejects/returns", "Network protocols")
Rel(finflow, kyc, "Requests identity verification; receives results/artifacts", "API")
Rel(finflow, aml, "Screens parties/transactions; receives risk outcomes/alerts", "API")
Rel(finflow, erp, "Imports payables/receivables; exports status; posts journals/recon results", "API/files")
Rel(finflow, crm, "Creates/updates cases and shares transaction context", "API")
Rel(finflow, notify, "Sends OTPs, approval requests, status and operational alerts", "Email/SMS/Push")
Rel(finflow, bi, "Publishes curated datasets/metrics for analytics and dashboards", "ETL/stream")

Rel(finflow, fraud, "Requests/consumes fraud risk signals (optional)", "API")
Rel(finflow, fx, "Retrieves FX rates (optional)", "API")

SHOW_LEGEND()
@enduml
```

### Legend
- **Person**: Human role interacting with FinFlow.
- **System (inside boundary)**: FinFlow, the system of interest.
- **System_Ext**: External system/service integrated with FinFlow.
- **Rel**: Directional relationship; labels indicate business intent and common interface style (API/files/protocols).

### Key decisions (Level 1)
- **FinFlow is the system of record for workflow state**: External banks/rails remain systems of record for settlement and postings; FinFlow owns orchestration, approvals, audit trail, and operational truth for process state.
- **Integrations are first-class**: Banks, rails, ERP, and screening providers are modeled explicitly as external dependencies with clear contract boundaries.
- **Identity is delegated to enterprise IAM/SSO**: Centralized authN/authZ and entitlement management outside FinFlow; FinFlow enforces domain authorization policies.
- **Auditability is non-negotiable**: Every user/system action affecting financial movement is traceable end-to-end (supports audit/regulatory evidence).

