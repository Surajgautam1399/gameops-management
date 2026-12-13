# Document 01 — Preliminary System Architecture

**Project:** GameOps Management System  
**Document ID:** ARCH-001  
**Version:** 1.0 — Preliminary Reconstruction  
**Status:** Draft for System Architect Review  
**Architecture Style:** Modular Monolith  
**Owner:** Product Owner

---

## 1. Architecture Overview

### 1.1 Purpose

This document describes the preliminary technical architecture for the GameOps Management System.

The application will manage multiple independent online games and their credit balances, vendor credit additions, shift operations, reconciliation, correction approvals, audit history, and operational reporting.

The architecture is intended to support an initial deployment of approximately 1–10 users while allowing future expansion.

### 1.2 Architectural Objectives

The system should:

- Maintain accurate game-level credit balances.
- Support multiple games independently.
- Manage configurable shifts and automatic balance handovers.
- Record vendor credit additions separately.
- Calculate net credit movement consistently.
- Provide owner-controlled approvals and administration.
- Preserve historical records and audit trails.
- Provide daily, weekly, and monthly operational reports.
- Support desktop and mobile browsers.
- Allow secure remote access.
- Remain maintainable and testable.

### 1.3 Architecture Principles

1. Use a modular monolith for Version 1.
2. Separate presentation, application, business, and data-access responsibilities.
3. Keep business rules on the backend.
4. Enforce permissions on the server.
5. Preserve historical and audit records.
6. Use transactions for critical balance and shift operations.
7. Avoid unnecessary infrastructure complexity.
8. Design future integrations without implementing them prematurely.

---

## 2. Proposed Technology Stack

The following stack is proposed, not yet finally approved.

| Layer | Proposed technology | Purpose |
|---|---|---|
| Frontend | Next.js and React | Web application |
| Language | TypeScript | Type safety |
| Backend | Node.js | Application services and APIs |
| Database | PostgreSQL | Persistent relational data |
| ORM | Prisma | Database access and migrations |
| Styling | Tailwind CSS | Responsive interface |
| Charts | Recharts | Operational dashboards |
| Authentication | Auth.js or equivalent | Authentication and sessions |
| Testing | Vitest | Unit and selected integration tests |
| UI automation | Playwright | Browser automation |
| Containers | Docker Compose | Local and server deployment |
| Version control | Git and GitHub | Source control |
| Private network | Tailscale or WireGuard | Administrative network access |

Final selection requires architecture review, security assessment, and Product Owner approval.

---

## 3. High-Level System Architecture

The application will use a modular monolith with clearly separated responsibilities.

### 3.1 Logical Architecture

```text
Users
  |
  v
Web Browser
  |
  v
Frontend Application
  |
  v
Backend API
  |
  +--------------------------+
  | Application Services     |
  |                          |
  | Authentication           |
  | User and Role Management |
  | Game Management          |
  | Balance Management       |
  | Vendor Additions         |
  | Shift Management         |
  | Reconciliation           |
  | Correction Approval      |
  | Reporting                |
  | Notifications            |
  | Audit Logging            |
  +--------------------------+
  |
  v
Data Access Layer
  |
  v
PostgreSQL Database
  |
  +--------------------------+
  | Backup and Recovery      |
  | Audit History            |
  | Report Data              |
  +--------------------------+
```

### 3.2 Architecture Layers

**Presentation Layer**

Responsible for:

- Agent dashboard.
- Owner dashboard.
- Game balance views.
- Vendor addition forms.
- Shift opening and closing.
- Correction approval screens.
- Reports and exports.
- User and role administration.

The presentation layer must not independently calculate or authorize critical business operations.

**Application Layer**

Responsible for:

- Processing application requests.
- Coordinating business services.
- Validating workflow transitions.
- Managing database transactions.
- Enforcing application-level authorization.
- Triggering notifications.

**Business Logic Layer**

Responsible for:

- Credit movement calculations.
- Shift lifecycle rules.
- Game activation rules.
- Vendor addition processing.
- Correction approval and recalculation.
- Business-day calculations.
- Reporting rules.

**Data Access Layer**

Responsible for:

- Database queries.
- Data persistence.
- Transactions.
- Relationship management.
- Data integrity.
- Migration management.

---

## 4. Core Application Modules

### 4.1 Authentication and User Management

Responsibilities:

- User registration.
- Email verification.
- Login and logout.
- Secure session management.
- Account approval and rejection.
- Account activation and deactivation.
- Optional two-factor authentication.

Registration and email verification do not automatically grant business-data access.

Owner approval is required before access is granted.

### 4.2 Role-Based Access Control

Use owner-configurable roles and permissions.

The system should not rely exclusively on hardcoded roles.

Proposed entities:

- Users
- Roles
- Permissions
- User Roles
- Role Permissions

Permissions must be enforced by backend services and API endpoints.

### 4.3 Game Management

Responsibilities:

- Create games.
- Activate games.
- Deactivate games.
- Maintain historical game records.
- Set game activation timing.
- Manage game-specific operational balances.

When creating a game, the owner decides whether activation is immediate or begins with the next shift.

Immediate activation requires an initial opening balance.

Deactivated games must remain available in historical records.

### 4.4 Balance Management

The system maintains balances independently for each game.

Version 1 supports whole-number credits only.

Each applicable game requires:

- Opening balance.
- Vendor additions.
- Closing balance.
- Calculated net credit movement.

One credit is treated as one unit of face value for operational tracking.

This does not establish actual profitability.

### 4.5 Vendor Addition Management

Responsibilities:

- Record vendor credit additions.
- Associate additions with the correct game.
- Record quantity and occurrence timestamp.
- Record the user who entered the addition.
- Associate additions with the relevant shift.
- Flag invalid or suspicious entries.

Normal vendor additions should be recorded during an open shift.

Late vendor additions affecting finalized shifts require an owner-approved correction workflow.

Vendor acquisition rates and payment schedules are outside Version 1.

### 4.6 Shift Management

Responsibilities:

- Define configurable shift schedules.
- Assign one agent per shift.
- Open assigned shifts.
- Record actual opening timestamps.
- Maintain opening balances.
- Save closing drafts.
- Submit closing balances.
- Finalize shifts.
- Automatically transfer closing balances to subsequent shifts.

A shift definition is separate from an actual shift session.

### 4.7 Reconciliation

The system calculates operational net credit movement.

Formula:

`Net Credit Movement = Opening Balance + Vendor Additions - Closing Balance`

Interpretation:

- Positive result: net credit reduction after replenishment.
- Negative result: closing balance exceeds opening balance plus additions.
- Zero result: closing balance equals opening balance plus additions.

This calculation does not establish gross sales, gross redemptions, or actual profit.

A net movement alone must not automatically be classified as an error.

Discrepancy alerts should be based on identifiable conditions such as:

- Missing closing balances.
- Opening balance mismatches.
- Duplicate or invalid vendor additions.
- Unauthorized changes.
- Unusual movement requiring owner review.

### 4.8 Correction Approval

Only the owner approves or rejects correction requests in Version 1.

Each request should include:

- Request identifier.
- Requesting user.
- Affected game.
- Affected shift or record.
- Original value.
- Proposed value.
- Reason.
- Submission timestamp.
- Decision.
- Owner decision reason.
- Decision timestamp.

A decision reason is mandatory for approval and rejection.

Original finalized records must never be silently overwritten or deleted.

Approved historical corrections require a controlled correction process.

### 4.9 Reporting

Responsibilities:

- Daily operational reports.
- Weekly comparisons.
- Monthly comparisons.
- Game-level performance comparisons.
- PDF exports.
- Excel exports.

Daily reports are generated after the final shift of the configured business day is finalized.

Reports must distinguish operational net credit movement from actual financial profit.

### 4.10 Notifications

Version 1 supports:

- In-app operational notifications.
- Email verification and security-related emails.

SMS notifications are not included.

---

## 5. Proposed Data Architecture

PostgreSQL is the proposed relational database.

The following entities form the preliminary data model.

| Entity | Purpose |
|---|---|
| USERS | User accounts and authentication information |
| ROLES | Configurable role definitions |
| PERMISSIONS | Available application permissions |
| USER_ROLES | User-to-role assignments |
| ROLE_PERMISSIONS | Role-to-permission assignments |
| GAMES | Game configuration and activation |
| SHIFT_DEFINITIONS | Configurable shift templates |
| BUSINESS_DAYS | Business-day periods |
| SHIFT_SESSIONS | Actual shift execution records |
| SHIFT_GAME_BALANCES | Per-game opening and closing balances |
| VENDOR_ADDITIONS | Normal approved vendor credit entries |
| RECONCILIATION_RESULTS | Calculated operational movement results |
| CORRECTION_REQUESTS | Requests for changes to existing records |
| BALANCE_ADJUSTMENTS | Approved balance adjustments |
| AUDIT_LOGS | Historical activity and change records |
| NOTIFICATIONS | In-app notification records |
| REPORT_RUNS | Report generation and version history |

### 5.1 Relationship Overview

- A user may have multiple roles.
- A role may contain multiple permissions.
- A game may have many shift balance records.
- A shift session belongs to one assigned agent.
- A shift session contains balances for applicable games.
- A shift may contain multiple vendor additions.
- A correction request references an affected record.
- An approved correction may create one or more adjustment records.
- Important operations create audit log records.
- Reports may reference finalized shift results and approved corrections.

### 5.2 Data Integrity

Critical operations must use database transactions.

Examples:

- Finalizing a shift.
- Transferring closing balances to the next shift.
- Approving a correction.
- Applying controlled historical recalculation.

The database must prevent invalid or unauthorized updates through appropriate constraints and backend authorization.

---

## 6. Shift Processing Architecture

### 6.1 Business-Day Rules

The configured business day starts at 8:00 AM local time and ends immediately before 8:00 AM the following day.

The exact IANA time-zone identifier and daylight-saving behavior remain open technical decisions.

### 6.2 Shift Lifecycle

Proposed statuses:

- Scheduled
- Open
- Draft
- Submitted
- Finalized
- Cancelled

The exact permitted state transitions must be validated during implementation.

### 6.3 Opening Balance

The opening balance of a new shift is inherited from the previous finalized shift's closing balance.

If the previous shift has not been finalized, the system must not silently create an opening balance from incomplete information.

The incomplete shift must remain visible for owner review.

### 6.4 Closing Process

1. Agent opens assigned shift.
2. System displays applicable game opening balances.
3. Agent records vendor additions during the shift.
4. Agent enters final closing balances.
5. Agent saves draft if additional review is needed.
6. Agent submits completed closing balances.
7. System validates required values.
8. System calculates net credit movement.
9. System records reconciliation results.
10. System finalizes the shift.
11. Finalized closing balances become the next shift's opening balances.

There is exactly one agent assigned to each shift.

Receiving-agent confirmation is not required for automatic handover.

---

## 7. Historical Correction Architecture

Historical corrections require special handling because finalized records may already have been used as opening balances for subsequent shifts.

### 7.1 Correction Principles

- Preserve the original finalized record.
- Store the proposed correction separately.
- Require owner approval.
- Require an owner decision reason.
- Generate a correction impact preview.
- Identify all affected subsequent records.
- Apply controlled recalculation.
- Preserve original and corrected results.
- Record all actions in the audit log.

### 7.2 Controlled Recalculation

The system must identify affected:

- Shift balances.
- Subsequent opening balances.
- Reconciliation results.
- Historical reports.
- Report versions.

The correction process must not silently rewrite finalized history.

It must produce traceable original and corrected results.

The detailed correction schema, concurrency handling, failure recovery, and rollback strategy require further architecture design.

---

## 8. Security Architecture

### 8.1 Authentication

- Secure password hashing.
- Email verification.
- Owner approval.
- Secure session management.
- Login attempt protection.
- Optional two-factor authentication.

### 8.2 Authorization

- Custom role-based permissions.
- Backend permission enforcement.
- Owner-only administrative functionality.
- Restricted agent history access.
- Owner-only correction approval.

### 8.3 Session Security

Automatic logout after 30 minutes of inactivity.

The exact session expiration and renewal behavior must be defined during authentication implementation.

### 8.4 Network Security

The intended access model includes:

- Public HTTPS registration and login portal.
- Private VPN or private-network restrictions for administrative access.
- PostgreSQL not exposed directly to the public internet.
- Secure communication between application services.

The final public/private routing architecture requires a security and deployment review.

### 8.5 Audit Logging

Important operations must capture:

- Actor identifier.
- Action.
- Entity affected.
- Timestamp.
- Before-and-after values where applicable.
- Related request or transaction identifier.

Ordinary users must not be able to alter or delete audit history.

---

## 9. Deployment Architecture

### 9.1 Hosting Model

The initial hosting preference is self-hosted infrastructure with secure remote access.

Proposed deployment components:

- Application server.
- PostgreSQL database.
- HTTPS reverse proxy.
- Container runtime.
- Backup process.
- Monitoring and logging.
- Private VPN access for administrative functions.

### 9.2 Hardware Considerations

Initial suggested server configuration:

- 16 GB RAM.
- SSD storage of 512 GB or greater.
- Wired network connection.
- UPS backup power.
- Reliable internet connection.

Final hardware selection is pending.

### 9.3 Availability

Target availability is 24/7.

Self-hosted availability depends on server uptime, power, internet connectivity, hardware reliability, and recovery procedures.

A UPS, monitoring, documented recovery process, and tested backups are required to support the availability target.

---

## 10. Backup and Disaster Recovery

Requirements:

- Daily backups.
- 90-day retention.
- Encrypted off-site backup.
- Local backup capability.
- Restricted backup access.
- Documented restoration process.
- Periodic recovery testing.

Recovery point objective and recovery time objective remain to be formally defined.

PostgreSQL point-in-time recovery should be evaluated.

---

## 11. Scalability and Maintainability

The initial modular monolith should be sufficient for the expected 1–10 users.

The application should use clear module boundaries so that future growth does not require a complete redesign.

Potential future additions include:

- Vendor acquisition rates.
- Actual financial profitability calculations.
- Vendor payment scheduling.
- External game API integrations.
- Advanced analytics.
- AI-assisted operational reporting.

These are future extensions, not Version 1 implementation requirements.

---

## 12. Testing and Quality Architecture

Testing must cover:

- Unit tests.
- API tests.
- Integration tests.
- UI tests.
- Database integrity.
- Permission enforcement.
- Shift handover.
- Reconciliation calculations.
- Historical correction processing.
- Security testing.
- Regression testing.

Manual test cases will be created first, followed by progressive automation.

Proposed tools:

- Vitest.
- Playwright.
- PostgreSQL test database.
- GitHub Actions.

The QA Test Strategy and Test Plan is maintained as a separate project document.

---

## 13. Architectural Risks

| Risk | Potential impact | Proposed mitigation |
|---|---|---|
| Incorrect shift handover | Incorrect opening balances | Transactional finalization and integration tests |
| Historical correction errors | Incorrect later balances and reports | Impact preview and controlled recalculation |
| Unauthorized access | Exposure or modification of business data | Backend RBAC and security testing |
| Time-zone errors | Incorrect business-day reporting | Explicit IANA time-zone handling and boundary tests |
| Duplicate vendor entries | Incorrect reconciliation | Validation and review alerts |
| Server or power failure | Application downtime or data loss | UPS, backups, monitoring, recovery testing |
| Incomplete audit history | Reduced traceability | Centralized audit recording and access restrictions |

---

## 14. Open Architecture Decisions

The following decisions require review and Product Owner approval.

1. Final frontend and backend framework selection.
2. Authentication library and session implementation.
3. Exact business-day IANA time zone.
4. Daylight-saving handling.
5. Cross-business-day shift behavior.
6. Effective-dated game activation rules.
7. Detailed correction request and adjustment schema.
8. Historical recalculation and recovery strategy.
9. Report versioning after approved corrections.
10. Public portal and private administrative access topology.
11. Backup recovery objectives.
12. Reconciliation review thresholds.
13. Deployment hardware and network architecture.

These decisions must not be treated as finalized simply because they appear in this preliminary proposal.

---

## 15. Architecture Approval Criteria

Before implementation begins, the System Architect should:

- Review the PRD and SRS.
- Review the database design.
- Review the API specification.
- Review the UI/UX specification.
- Identify contradictions and missing requirements.
- Evaluate the proposed technology stack.
- Review security boundaries.
- Resolve or document critical architectural risks.
- Produce architecture decision records.
- Present recommendations to the Product Owner.

The Product Owner must approve significant architectural and business-rule changes before implementation.

---

## 16. Document Status

> **Note:** This section was truncated in the source provided. The opening sentence reads: "Current status: Preliminary architecture reconstructed from previously —" and does not continue. The remainder of this section should be completed when the original document is located.
