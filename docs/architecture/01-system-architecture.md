# Document 01 — System Architecture

**Project:** GameOps Management System  
**Document ID:** ARCH-001  
**Version:** 1.1 — Updated with Approved Decisions  
**Status:** Draft for System Architect Review — Approved decisions incorporated  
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

The following stack is proposed. Final selection requires architecture review, security assessment, and Product Owner approval.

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
| Private network | Tailscale or WireGuard | Administrative VPN access |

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
- Game activation and deactivation rules.
- Vendor addition processing.
- Late vendor addition request processing.
- Correction approval and controlled recalculation.
- Business-day calculations.
- Alert category evaluation (hard discrepancies and review warnings).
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
- Set game activation and deactivation timing.
- Manage game-specific operational balances.

**Activation:** When creating a game, the owner decides whether activation is immediate or begins with the next shift. Immediate activation requires an initial opening balance before balance tracking begins.

**Deactivation:** The owner chooses one of two deactivation modes:

- **Immediate deactivation:** Takes effect immediately. Requires a final closing balance to be captured before the game is marked inactive. The final balance must be recorded and preserved before the deactivation is committed.
- **Next-shift deactivation:** The game remains active through the current shift and is excluded from all subsequent shifts. Historical records are preserved.

Deactivated games must remain available in all historical records and reports under both deactivation modes.

### 4.4 Balance Management

The system maintains balances independently for each game.

**Version 1 supports whole-number (integer) credits only. Decimal or fractional values must be rejected by the backend.**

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

Normal vendor additions must be recorded during an open shift.

**Late vendor addition workflow:** When a vendor addition cannot be recorded before a shift is finalized, the agent submits a formal late-entry request. This is handled through the LATE_VENDOR_ADDITION_REQUESTS workflow, which is separate from general correction requests:

1. Agent submits a late-entry request with: affected game, affected finalized shift, credit quantity, occurrence timestamp, and a mandatory request reason.
2. The owner approves or rejects the request with a mandatory decision reason.
3. If approved, the addition is applied through the correction workflow. The original finalized shift and its balances remain unchanged.
4. All actions are recorded in the audit log.

Vendor acquisition rates and payment schedules are outside Version 1.

### 4.6 Shift Management

Responsibilities:

- Define configurable shift schedules.
- Assign exactly one agent per shift session.
- Open assigned shifts.
- Record actual opening timestamps.
- Maintain opening balances.
- Save closing drafts.
- Submit closing balances.
- Finalize shifts.
- Automatically transfer closing balances to subsequent shifts.

**A shift definition (template) is separate from an actual shift session (execution record).**

**Shift frequency is owner-configurable.** Multiple shift sessions per business day using the same shift definition are permitted. The one-agent-per-session rule is enforced at the application layer, not as a database uniqueness constraint on shift definition per business day.

**Cancelled shift behavior:** When an owner cancels a shift, a cancellation reason must be recorded. A replacement shift session is created and linked to the cancelled session. The replacement session inherits its opening balance from the most recent valid finalized shift.

### 4.7 Reconciliation

The system calculates operational net credit movement.

Formula:

`Net Credit Movement = Opening Balance + Vendor Additions - Closing Balance`

Interpretation:

- Positive result: net credit reduction after replenishment.
- Negative result: closing balance exceeds opening balance plus additions.
- Zero result: closing balance equals opening balance plus additions.

This calculation does not establish gross sales, gross redemptions, or actual profit.

**A net movement alone must not automatically be classified as an error or discrepancy.**

**Two alert categories are supported:**

- **Hard Discrepancy:** An objective data issue the system can independently identify. Examples: missing closing balance, mismatched opening balance from the previous finalized shift, duplicate or invalid vendor entry, unauthorized balance change. These are facts, not judgments.

- **Review Warning:** An unusual pattern that may require owner judgment. Examples: net credit movement outside owner-configured thresholds. Review warnings do not automatically block shift finalization.

Discrepancy alerts should only be raised for independently identifiable conditions. The specific threshold values for review warnings are owner-configurable and stored in APP_SETTINGS.

### 4.8 Correction Approval

Only the owner approves or rejects correction requests in Version 1.

**Correction request fields (submitted by agent):**

- Request identifier.
- Requesting user.
- Affected game.
- Affected shift or record.
- Original value.
- Proposed value.
- **Request reason** — mandatory at submission; provided by the requesting agent.
- Submission timestamp.

**Decision fields (completed by owner):**

- Decision (Approved or Rejected).
- **Decision reason** — mandatory for both approval and rejection; provided by the owner.
- Reviewing owner identity.
- Decision timestamp.

**Correction workflow:**

1. Agent submits correction request with request reason.
2. Owner reviews the request.
3. **Application generates an impact preview** showing all affected shift balances, downstream opening balances, reconciliation results, and generated reports.
4. Owner reviews the impact preview.
5. Owner approves or rejects with a mandatory decision reason.
6. If approved, the change is applied as a separate adjustment record.
7. Controlled recalculation updates all affected downstream records.
8. Affected report runs are marked for regeneration.
9. All actions are recorded in the audit log.

Original finalized records must never be silently overwritten or deleted.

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

**Report versioning:** When an approved correction changes source data after a report has been generated, the original report is preserved and marked as superseded. A regenerated version is created and linked to the original via a `superseded_by_id` reference. Original reports are never deleted.

**Report storage and retention:**
- Report files are stored on the self-hosted server filesystem.
- Online availability: 12 months.
- Backup retention: 90 days (included in the standard backup process).
- Access follows role-based permissions. Sensitive reports are owner-only.

### 4.10 Notifications

Version 1 supports:

- In-app operational notifications.
- Email verification and security-related emails.

SMS notifications are not included.

---

## 5. Proposed Data Architecture

PostgreSQL is the proposed relational database.

The following entities form the confirmed data model.

| Entity | Purpose |
|---|---|
| USERS | User accounts and authentication information |
| ROLES | Configurable role definitions |
| PERMISSIONS | Available application permissions |
| USER_ROLES | User-to-role assignments |
| ROLE_PERMISSIONS | Role-to-permission assignments |
| GAMES | Game configuration, activation, and deactivation |
| SHIFT_DEFINITIONS | Configurable shift templates |
| BUSINESS_DAYS | Business-day periods (8:00 AM America/Chicago boundaries) |
| SHIFT_SESSIONS | Actual shift execution records (one agent per session) |
| SHIFT_GAME_BALANCES | Per-game opening and closing balances with source traceability |
| VENDOR_ADDITIONS | Normal and late-entry-approved vendor credit entries |
| LATE_VENDOR_ADDITION_REQUESTS | Formal requests for vendor additions to finalized shifts |
| RECONCILIATION_RESULTS | Calculated operational movement results with alert categories |
| CORRECTION_REQUESTS | Requests for changes to existing records |
| BALANCE_ADJUSTMENTS | Approved balance adjustments |
| AUDIT_LOGS | Historical activity and change records |
| NOTIFICATIONS | In-app notification records |
| REPORT_RUNS | Report generation history with versioning |
| APP_SETTINGS | Owner-configurable application settings (time zone, thresholds) |

### 5.1 Relationship Overview

- A user may have multiple roles.
- A role may contain multiple permissions.
- A game may have many shift balance records.
- A shift session belongs to exactly one assigned agent.
- A shift session contains balances for applicable games.
- A shift may contain multiple vendor additions.
- A late-entry request, if approved, produces a vendor addition linked back to the request.
- A correction request references an affected balance record.
- An approved correction creates one or more adjustment records.
- A SHIFT_GAME_BALANCES record records which prior finalized shift provided its opening balance (`opening_balance_source_shift_id`).
- A cancelled shift session is linked to its replacement session.
- Important operations create audit log records.
- A report run may be superseded by a newer version (`superseded_by_id`).
- APP_SETTINGS stores the confirmed business-day time zone and owner-configured alert thresholds.

### 5.2 Data Integrity

Critical operations must use database transactions.

Examples:

- Finalizing a shift.
- Transferring closing balances to the next shift.
- Approving a correction.
- Applying controlled historical recalculation.

The database must prevent invalid or unauthorized updates through appropriate constraints and backend authorization.

**All credit balance and quantity columns use INTEGER type. Decimal values must be rejected at the application layer.**

---

## 6. Shift Processing Architecture

### 6.1 Business-Day Rules

**Confirmed:** The business day begins at **8:00 AM America/Chicago** and ends immediately before 8:00 AM the following day.

All system timestamps are stored in **UTC**. Business-day boundary calculations and display use the America/Chicago IANA time-zone identifier. Daylight-saving transitions are handled automatically.

The business day a shift belongs to is determined by its opening time.

Shifts may span the 8:00 AM boundary. Edge cases for shifts that cross midnight or span the boundary require implementation specification before coding begins.

### 6.2 Shift Lifecycle

Confirmed statuses:

- Scheduled
- Open
- Draft
- Submitted
- Finalized
- Cancelled

**Cancelled shift replacement:** When a shift is cancelled, a cancellation reason must be recorded and a replacement session created and linked to the cancelled session. The replacement inherits its opening balance from the most recent valid finalized shift.

The exact permitted state transitions must be validated and documented before implementation begins.

### 6.3 Opening Balance

The opening balance of a new shift is inherited from the previous finalized shift's closing balance.

The relationship is explicitly recorded in `SHIFT_GAME_BALANCES.opening_balance_source_shift_id`, making every opening balance traceable to the specific finalized shift that provided it.

If the previous shift has not been finalized, the system must not silently create an opening balance from incomplete information.

The incomplete shift must remain visible for owner review.

### 6.4 Closing Process

1. Agent opens assigned shift.
2. System displays applicable game opening balances.
3. Agent records vendor additions during the shift.
4. Agent enters final closing balances (whole numbers only).
5. Agent saves draft if additional review is needed.
6. Agent submits completed closing balances.
7. System validates required values.
8. System calculates net credit movement.
9. System evaluates alert conditions; raises Hard Discrepancy or Review Warning as applicable.
10. System records reconciliation results.
11. System finalizes the shift.
12. Finalized closing balances become the next shift's opening balances.

There is exactly one agent assigned to each shift.

Receiving-agent confirmation is not required for automatic handover.

---

## 7. Historical Correction Architecture

Historical corrections require special handling because finalized records may already have been used as opening balances for subsequent shifts.

### 7.1 Correction Principles

- Preserve the original finalized record.
- Store the proposed correction separately.
- Require owner approval.
- Require an owner decision reason (mandatory for both approval and rejection).
- **Generate a correction impact preview before the owner confirms the decision.**
- Identify all affected subsequent records.
- Apply controlled recalculation.
- Preserve original and corrected results.
- Mark affected report runs for regeneration.
- Record all actions in the audit log.

### 7.2 Controlled Recalculation

The system must identify and update affected:

- Shift balances.
- Subsequent opening balances (traced via `opening_balance_source_shift_id`).
- Reconciliation results.
- Historical report runs (marked with `requires_regeneration = true`).

The correction process must not silently rewrite finalized history.

It must produce traceable original and corrected results, with the original always preserved.

**Remaining architecture work:** The detailed concurrency handling, failure recovery, and rollback strategy for the recalculation process still require architecture design before implementation begins. These are technical design questions, not Product Owner decisions.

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
- Owner-only late vendor addition request approval.

### 8.3 Session Security

Automatic logout after 30 minutes of inactivity.

The exact session expiration and renewal behavior must be defined during authentication implementation.

### 8.4 Network Security

**Confirmed access model:**

- **Public HTTPS portal:** Registration and login are accessible over the public internet via HTTPS.
- **Private VPN:** Administrative access uses Tailscale or WireGuard for private-network restrictions. This is the confirmed direction; the final network topology details require a security review before implementation.
- PostgreSQL is not exposed directly to the public internet.
- Secure communication between application services.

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
- Container runtime (Docker Compose).
- Backup process.
- Monitoring and logging.
- Private VPN access for administrative functions (Tailscale or WireGuard).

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

### 10.1 Database Backup Requirements

- Daily automated backups.
- **90-day retention.**
- Encrypted off-site backup.
- Local backup capability.
- Restricted backup access.
- Documented restoration process.
- Periodic recovery testing.

Recovery point objective and recovery time objective remain to be formally defined.

PostgreSQL point-in-time recovery should be evaluated.

### 10.2 Report File Retention

Report files are stored on the self-hosted server filesystem.

- **Online availability:** 12 months.
- **Backup retention:** 90 days (included in the standard backup process).

Role-based access controls apply to all stored report files. Sensitive reports are accessible to the owner only.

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
- Hard discrepancy and review warning detection.
- Late vendor addition request workflow.
- Historical correction processing.
- Report versioning.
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
| Incorrect shift handover | Incorrect opening balances | Transactional finalization; `opening_balance_source_shift_id` traceability; integration tests |
| Historical correction errors | Incorrect later balances and reports | Impact preview; controlled recalculation; report versioning; audit trail |
| Unauthorized access | Exposure or modification of business data | Backend RBAC; VPN for administrative access; security testing |
| Time-zone errors | Incorrect business-day boundary calculations | America/Chicago confirmed; UTC storage; IANA-aware date library; boundary tests |
| Duplicate vendor entries | Incorrect reconciliation | Validation; Hard Discrepancy alert; audit log |
| Late vendor entry mishandling | Incorrect shift balances | Formal late-entry request workflow; original shift preserved; owner approval required |
| Recalculation failure mid-process | Inconsistent downstream records | Transaction boundaries; failure recovery design (still required) |
| Server or power failure | Application downtime or data loss | UPS, backups, monitoring, recovery testing |
| Incomplete audit history | Reduced traceability | Centralized audit recording; append-only access restrictions |

---

## 14. Architecture Decisions

### 14.1 Resolved Decisions

The following decisions have been reviewed and approved by the Product Owner.

| Decision | Resolution |
|---|---|
| Business-day IANA time zone | **America/Chicago.** Business day: 8:00 AM to immediately before 8:00 AM next day. |
| Timestamp storage | **UTC** for all system timestamps. America/Chicago used for display and boundary calculations. |
| Daylight-saving handling | Automatic, via IANA time-zone identifier. |
| Shift concurrency | **Exactly one agent per session.** Owner configures shift frequency. Multiple sessions per business day permitted. Enforced at application layer. |
| Game deactivation modes | **Immediate** (requires final balance capture) or **next-shift** (owner chooses). Historical records preserved under both modes. |
| Late vendor additions | Formal **LATE_VENDOR_ADDITION_REQUESTS** workflow. Original finalized shift preserved. Owner approval with mandatory decision reason required. |
| Discrepancy alert categories | **Hard Discrepancy** (objective data issues) and **Review Warning** (unusual patterns, owner-configurable thresholds in APP_SETTINGS). |
| Correction request fields | **`request_reason`** mandatory at submission (agent). **`decision_reason`** mandatory for both approval and rejection (owner). |
| Correction impact preview | Required before owner confirms approval. Must show all affected shift balances, opening balances, reconciliation results, and reports. |
| Controlled recalculation scope | Updates all affected shift balances, downstream opening balances, and reconciliation results. Marks affected report runs with `requires_regeneration`. Original values always preserved. |
| Report versioning | Originals preserved. Regenerated versions linked via **`superseded_by_id`**. Originals marked as superseded, never deleted. |
| Report storage | Self-hosted server filesystem. 12-month online availability. 90-day backup retention. Role-based access. Sensitive reports owner-only. |
| Public and private access topology | **Public HTTPS** for registration and login. **Tailscale or WireGuard VPN** for administrative access. PostgreSQL not publicly exposed. Final topology requires security review. |
| Credit precision | **INTEGER only.** Decimal values rejected at application layer. |

### 14.2 Open Technical Decisions

The following items require resolution before or during implementation. They are technical design questions, not new Product Owner decisions.

| Item | Why It Remains Open |
|---|---|
| Final frontend and backend framework approval | Proposed (Next.js, Node.js); requires PO approval before implementation begins |
| Authentication library (Auth.js or equivalent) | Proposed; requires security review and PO approval |
| Cross-business-day shift edge cases | Opening time determines business day (confirmed); specific implementation edge cases need specification |
| Correction concurrency, failure recovery, rollback strategy | Requires detailed architecture design |
| RPO and RTO definitions | Not yet formally defined |
| Final network topology details | Direction confirmed (VPN); specific routing and firewall rules require security review |
| Server hardware selection | Pending |

---

## 15. Architecture Approval Criteria

Before implementation begins, the System Architect should:

- Review the PRD and SRS v1.1.
- Review the database design v1.1.
- Review the API specification.
- Review the UI/UX specification.
- Identify contradictions and missing requirements.
- Evaluate the proposed technology stack.
- Review security boundaries.
- Design correction concurrency and rollback strategy.
- Resolve or document all open technical decisions in Section 14.2.
- Produce architecture decision records.
- Present recommendations to the Product Owner.

The Product Owner must approve significant architectural and business-rule changes before implementation.

---

## 16. Document Status

**Version 1.1** — This document has been updated to incorporate all Product Owner decisions approved during the pre-development planning phase. The resolved decisions in Section 14.1 are confirmed and must not be reopened without Product Owner review.

The open items in Section 14.2 are technical implementation questions. They must be resolved by the System Architect before development begins on their respective modules.

The original Version 1.0 was reconstructed from planning notes. Section 16 of that version was truncated and has been replaced by this status note.
