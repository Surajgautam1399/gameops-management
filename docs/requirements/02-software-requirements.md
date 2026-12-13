02_SRS.md
## Multi-Game Credit Management System

**Document ID:** SRS-001  
**Version:** 1.1 — Updated with Approved Decisions  
**Status:** Engineering Specification — Approved Decisions Incorporated  
**Architecture:** Self-Hosted Modular Monolith  
**Application Type:** Responsive Web Application  
**Primary Database:** PostgreSQL (proposed)  
**Intended Users:** Owner and Authorized Personnel

---

# 1. Introduction

## 1.1 Purpose

This document defines the functional and non-functional requirements of the Multi-Game Credit Management System.

The system will replace spreadsheet-based credit tracking with a centralized application that manages multiple gaming platforms, credit balances, vendor credit additions, shift operations, balance reconciliation, and business reporting.

The SRS will serve as the primary technical reference for development, testing, and acceptance.

## 1.2 Product Scope

Version 1 includes:

1. User registration and authentication.
2. Custom role and permission management.
3. Gaming platform management.
4. Credit balance management.
5. Vendor credit addition tracking.
6. Configurable shift management.
7. Automatic balance transfers.
8. Shift closing and reconciliation.
9. Correction requests and approvals.
10. Daily, weekly, and monthly reports.
11. In-app notifications.
12. Audit logging.
13. PDF and Excel exports.

Advanced vendor pricing, actual profitability, AI analytics, and external game API integrations are future capabilities.

## 1.3 Definitions

| Term | Definition |
|---|---|
| Game | An individual gaming platform managed by the application |
| Credit | A unit of value associated with a game |
| Opening Balance | Credit balance inherited when a shift starts |
| Closing Balance | Final remaining credits entered at shift closing |
| Vendor Addition | Credits purchased and added to a game from a vendor |
| Shift Session | An actual working period assigned to an agent |
| Reconciliation | Comparison of opening balance, additions, and closing balance |
| Net Credit Movement | Net balance reduction or increase after accounting for vendor additions |
| Business Day | A rolling 24-hour operating cycle beginning at 8:00 AM America/Chicago |
| Owner | Highest-privilege application administrator |

For operational display, one credit is valued at $1.

---

# 2. Functional Requirements

Requirements use unique identifiers for traceability and testing.

Priority definitions:

- MUST: Required for Version 1.
- SHOULD: Recommended for Version 1.
- FUTURE: Deferred to a later version.

# 3. Authentication and User Management

## FR-AUTH-001 — User Registration

**Priority: MUST**

The application shall allow new users to submit registration requests.

Required fields:
- Full name.
- Email address.
- Password.
- Password confirmation.

The email address must be unique.

## FR-AUTH-002 — Email Verification

**Priority: MUST**

The application shall send an email verification link.

Users must verify their email before their registration request can be approved.

Verification links must expire and cannot be reused indefinitely.

## FR-AUTH-003 — Owner Approval

**Priority: MUST**

The owner shall be able to:
- View pending registrations.
- Approve registrations.
- Reject registrations.
- Assign roles.
- Activate or deactivate accounts.

Unapproved users shall not access business data.

## FR-AUTH-004 — Login

**Priority: MUST**

Users shall authenticate using their registered email and password.

The application shall maintain secure sessions.

## FR-AUTH-005 — Two-Factor Authentication

**Priority: SHOULD**

Optional two-factor authentication shall be supported.

## FR-AUTH-006 — Session Timeout

**Priority: MUST**

Inactive sessions shall expire after 30 minutes.

## FR-AUTH-007 — Account Management

**Priority: MUST**

The owner shall be able to deactivate users without deleting their historical records.

---

# 4. Role and Permission Management

## FR-RBAC-001 — Custom Roles

**Priority: MUST**

The owner shall be able to create custom roles.

Examples:
- Owner.
- Manager.
- Agent.
- Custom operational roles.

These are examples, not hardcoded application roles.

## FR-RBAC-002 — Permission Assignment

**Priority: MUST**

The owner shall be able to assign permissions to each role.

Permissions may include:
- View dashboard.
- View games.
- Enter vendor additions.
- Open shifts.
- Close shifts.
- View shift history.
- View reports.
- Export reports.
- Request corrections.
- Approve corrections.
- Manage users.
- Manage games.
- Manage shifts.
- Configure application settings.

## FR-RBAC-003 — Game Visibility

**Priority: MUST**

All active games shall be visible to authorized agents.

Game visibility does not automatically grant permission to modify every game.

## FR-RBAC-004 — Shift History Access

**Priority: MUST**

Agents shall be able to view:
- Their current shift.
- Their immediately preceding shift.
- The preceding shift information needed for balance handover.

## FR-RBAC-005 — Owner-Only Permissions

**Priority: MUST**

Only the owner shall approve financial corrections in Version 1.

Future vendor rates and advanced profitability information shall be owner-only.

---

# 5. Game Management

## FR-GAME-001 — Register Game

**Priority: MUST**

The owner shall be able to register new games.

Fields:
- Game name.
- Unique game identifier.
- Description (optional).
- Status.
- Creation timestamp.
- API integration status.

## FR-GAME-002 — Edit Game

**Priority: MUST**

Authorized owners shall be able to edit game configuration.

## FR-GAME-003 — Activate and Deactivate Games

**Priority: MUST**

Games may be activated or deactivated.

The owner shall choose the deactivation mode:

- **Immediate deactivation:** Takes effect immediately. Requires a final closing balance to be captured before the game is marked inactive.
- **Next-shift deactivation:** The game remains active through the current shift and is excluded from subsequent shifts.

Deactivated games shall not require new closing balances.

Historical records must remain accessible under both deactivation modes.

## FR-GAME-004 — Archive Game

**Priority: MUST**

The application shall support archiving games without permanently deleting historical data.

## FR-GAME-005 — Future Game Integration

**Priority: FUTURE**

The architecture shall allow external gaming platform APIs to be integrated later.

API credentials and integration settings must be stored securely.

---

# 6. Credit Balance Management

## FR-BAL-001 — Independent Game Balances

**Priority: MUST**

Every game shall maintain an independent credit balance.

Balances must not be mixed between games.

## FR-BAL-002 — Opening Balance

**Priority: MUST**

When a shift opens, the application shall automatically populate the opening balance using the preceding finalized shift's closing balance.

## FR-BAL-003 — Closing Balance

**Priority: MUST**

The agent shall enter the final remaining credit balance for every active game when closing a shift.

## FR-BAL-004 — Mandatory Closing Entries

**Priority: MUST**

The application shall require a closing balance for every active game before final shift submission.

## FR-BAL-005 — Balance History

**Priority: MUST**

Every finalized opening and closing balance shall be retained.

## FR-BAL-006 — Balance Validation

**Priority: MUST**

The application shall validate:
- Numeric values.
- Non-negative balances unless an explicitly approved exception exists.
- Required game entries.
- Active shift ownership.
- Duplicate submissions.
- Invalid or stale shift states.

## FR-BAL-007 — Historical Integrity

**Priority: MUST**

Finalized balance records shall not be silently overwritten.

Corrections shall create new adjustment records with an approval history.

## FR-BAL-008 — Whole-Number Credit Quantities

**Priority: MUST**

Version 1 shall support whole-number credits only.

Credit balances and vendor addition quantities shall be stored and validated as integers.

Decimal or fractional credit values shall be rejected by the backend.

---

# 7. Vendor Credit Management

## FR-VENDOR-001 — Record Vendor Addition

**Priority: MUST**

Authorized users shall be able to record additional credits purchased from vendors.

## FR-VENDOR-002 — Vendor Addition Fields

Each record shall include:

- Gaming platform.
- Credits added.
- Purchase date.
- Automatic creation timestamp.
- Responsible user.
- Vendor reference (optional).
- Notes (optional).
- Related shift where applicable.

## FR-VENDOR-003 — Independent Recording

**Priority: MUST**

Vendor additions shall be stored separately from opening and closing balance records.

They must never be automatically classified as customer redemptions.

## FR-VENDOR-004 — Automatic Reconciliation

**Priority: MUST**

Vendor additions recorded during a shift shall be automatically included in that shift's reconciliation calculation.

## FR-VENDOR-005 — Vendor Addition History

**Priority: MUST**

The owner shall be able to review vendor additions by:
- Game.
- Date.
- Shift.
- Responsible user.
- Credit quantity.

## FR-VENDOR-006 — Late Vendor Addition Requests

**Priority: MUST**

When a vendor addition cannot be recorded before a shift is finalized, the agent shall submit a formal late-entry request.

The request shall include:
- Affected game.
- Affected finalized shift.
- Credit quantity.
- Occurrence timestamp.
- Reason for late entry.

The owner shall approve or reject the request with a mandatory decision reason.

Approved late additions shall be applied through the correction workflow. Original finalized records shall remain preserved.

## FR-VENDOR-007 — Future Vendor Pricing

**Priority: FUTURE**

The database architecture shall allow future recording of:
- Vendor rates.
- Cost per credit.
- Purchase cost.
- Payment due dates.
- Actual payment dates.
- Vendor payment status.

These fields shall not affect Version 1 operational calculations.

---

# 8. Shift Management

## FR-SHIFT-001 — Shift Configuration

**Priority: MUST**

The owner shall be able to create unlimited configurable shift definitions.

Examples:
- Morning.
- Afternoon.
- Evening.
- Night.
- Shift 1.
- Shift 2.
- Shift 3.

## FR-SHIFT-002 — Shift Assignment

**Priority: MUST**

The owner shall be able to assign authorized users to shifts.

## FR-SHIFT-003 — Shift Opening

**Priority: MUST**

The system shall create a shift session when an authorized agent opens an assigned shift.

The system shall automatically populate opening balances.

## FR-SHIFT-004 — Shift Timestamp

**Priority: MUST**

The system shall record:
- Scheduled shift start.
- Actual opening time.
- Actual closing time.
- User responsible.
- Shift status.

All system timestamps shall be stored in UTC, with localized display using the configured business time zone.

## FR-SHIFT-005 — Shift Closing Draft

**Priority: MUST**

Agents shall be able to save closing information as a draft.

Drafts may be edited before final submission.

## FR-SHIFT-006 — Shift Submission

**Priority: MUST**

The application shall validate all required game closing balances before accepting final submission.

## FR-SHIFT-007 — Automatic Handover

**Priority: MUST**

The closing balances of a finalized shift shall automatically become the opening balances of the next shift.

## FR-SHIFT-008 — Handover History

**Priority: MUST**

The application shall preserve the relationship between consecutive shifts.

## FR-SHIFT-009 — Rolling Business Day

**Priority: MUST**

The business day begins at 8:00 AM and ends immediately before 8:00 AM the following day.

The configured time zone is **America/Chicago**. All system timestamps shall be stored in UTC. Business-day boundary calculations and display shall use the America/Chicago time zone, following daylight-saving transitions automatically.

Shifts may cross the 8:00 AM boundary. The business day a shift belongs to shall be determined by its opening time.

## FR-SHIFT-010 — Shift Status

**Priority: MUST**

Supported shift statuses:

- Scheduled.
- Open.
- Draft.
- Submitted.
- Finalized.
- Cancelled.

Transitions between statuses shall be validated.

## FR-SHIFT-011 — Incomplete Shift

**Priority: MUST**

An incomplete shift shall remain visible to the owner.

The application shall not silently create a new opening balance when a previous shift has not been finalized.

## FR-SHIFT-012 — One Agent Per Session

**Priority: MUST**

Each shift session shall be assigned to exactly one agent.

The owner shall be able to configure the frequency and number of shift sessions per business day.

Multiple shift sessions per business day using the same shift definition are permitted.

The application shall enforce the one-agent-per-session rule at the application layer.

## FR-SHIFT-013 — Cancelled Shift Replacement

**Priority: MUST**

When an owner cancels a shift, a cancellation reason shall be recorded.

A replacement shift session shall be created and linked to the cancelled session.

The replacement session shall inherit its opening balance from the most recent valid finalized shift.

---

# 9. Balance Reconciliation

## FR-REC-001 — Reconciliation Calculation

**Priority: MUST**

The application shall calculate expected closing balances.

Formula:

Expected Closing Balance = Opening Balance + Vendor Additions + Approved Balance Adjustments + Other Explicitly Classified Credit Increases - Other Explicitly Classified Credit Decreases.

Customer transaction amounts are not individually recorded in the Version 1 primary workflow.

## FR-REC-002 — Net Credit Movement

**Priority: MUST**

The application shall calculate:

Net Credit Movement = Opening Balance + Vendor Additions - Closing Balance.

A positive result represents net credit reduction after vendor replenishments.

A negative result represents net credit increase beyond vendor additions.

This is a net operational measure, not a verified gross sales or gross redemption figure.

## FR-REC-003 — Discrepancy Detection

**Priority: MUST**

The application shall flag differences between recorded balance movements and expected balance movements where sufficient transaction classifications exist.

Two categories of alerts shall be supported:

- **Hard discrepancies:** Objective data issues that the system can independently identify. Examples: missing closing balance, mismatched opening balance, duplicate vendor entry, unauthorized change.
- **Review warnings:** Unusual patterns that may require owner judgment. Examples: net credit movement outside owner-configured thresholds.

## FR-REC-004 — Discrepancy Handling

**Priority: MUST**

A discrepancy shall not automatically prevent shift closure in Version 1.

The application shall preserve:
- Original balances.
- Calculated differences.
- Alert category (hard discrepancy or review warning).
- Agent information.
- Timestamp.
- Explanation, if provided.
- Resolution status.

## FR-REC-005 — Reconciliation Status

**Priority: MUST**

Supported statuses:

- Pending.
- Matched.
- Hard Discrepancy.
- Review Warning.
- Under Review.
- Resolved.

---

# 10. Correction and Approval Management

## FR-APP-001 — Correction Request

**Priority: MUST**

Authorized agents shall be able to submit correction requests.

## FR-APP-002 — Correction Information

A correction request shall contain:

- Original record reference.
- Requested correction.
- Request reason (provided by the requesting agent).
- Requesting user.
- Submission timestamp.

When the owner makes a decision, the following additional fields are required:

- Decision (Approved or Rejected).
- Decision reason (mandatory for both approval and rejection).
- Owner reviewer identity.
- Decision timestamp.

## FR-APP-003 — Owner Approval

**Priority: MUST**

Only the owner may approve or reject correction requests in Version 1.

## FR-APP-004 — Correction History

**Priority: MUST**

Approved corrections shall create new auditable records.

Original records shall remain preserved.

## FR-APP-005 — Notification

**Priority: MUST**

The system shall notify the requesting user when a decision is made.

## FR-APP-006 — Correction Impact Preview

**Priority: MUST**

Before the owner approves a correction, the application shall display an impact preview.

The preview shall identify all affected:
- Shift balances.
- Subsequent opening balances derived from the corrected record.
- Reconciliation results.
- Generated reports.

The owner shall review the impact preview before confirming the approval decision.

## FR-APP-007 — Controlled Historical Recalculation

**Priority: MUST**

Approved corrections shall trigger a controlled recalculation process.

The process shall:
- Preserve all original finalized values.
- Apply the approved correction as a separate adjustment record.
- Recalculate reconciliation results for all affected shifts.
- Mark affected previously generated reports as requiring regeneration.
- Record all recalculation actions in the audit log.

The recalculation must not silently rewrite finalized history.

---

# 11. Dashboard Requirements

## FR-DASH-001 — Owner Dashboard

**Priority: MUST**

The owner dashboard shall display:

- Total active games.
- Current credit balances.
- Current shift status.
- Net credit movement.
- Daily operational summary.
- Weekly comparisons.
- Monthly comparisons.
- Discrepancy alerts.
- Pending approvals.

Advanced vendor-rate profitability is deferred.

## FR-DASH-002 — Agent Dashboard

**Priority: MUST**

The agent dashboard shall display:

- Current assigned shift.
- Opening balances.
- Active game list.
- Vendor addition entry.
- Closing balance entry.
- Draft status.
- Previous shift information.
- Notifications.

## FR-DASH-003 — Game Performance

**Priority: MUST**

The system shall display game comparisons using operational metrics.

Charts must clearly distinguish credit balances, vendor additions, and net credit movement.

## FR-DASH-004 — Reporting Filters

**Priority: MUST**

Reports shall support:
- Date range.
- Game.
- Shift.
- Agent.
- Report type.

Access to filters and results shall follow user permissions.

---

# 12. Reporting Requirements

## FR-REPORT-001 — Daily Report

**Priority: MUST**

The application shall automatically generate a daily report after completion of the final shift in the configured business-day cycle.

## FR-REPORT-002 — Weekly Report

**Priority: MUST**

The application shall generate weekly operational comparisons.

## FR-REPORT-003 — Monthly Report

**Priority: MUST**

The application shall generate monthly operational comparisons.

## FR-REPORT-004 — Individual Game Report

**Priority: MUST**

The application shall provide historical performance reports for individual games.

## FR-REPORT-005 — PDF Export

**Priority: MUST**

Authorized users shall be able to export reports as PDF.

## FR-REPORT-006 — Excel Export

**Priority: MUST**

Authorized users shall be able to export detailed reports as Excel workbooks.

## FR-REPORT-007 — Report History and Versioning

**Priority: MUST**

Generated reports shall retain their business-day reference and generation timestamp.

If source data is corrected after a report is generated, the original report shall be preserved and marked as superseded. A regenerated version shall be linked to the original via a versioning reference.

Sensitive reports shall be accessible to the owner only. All reports shall follow role-based access control.

## FR-REPORT-008 — Report Storage and Retention

**Priority: MUST**

Report files shall be stored on the self-hosted server.

Retention policy:
- Online availability: 12 months.
- Backup retention: 90 days.

Storage location and file management shall be defined in the deployment design.

---

# 13. Notification Requirements

## FR-NOTIFY-001 — In-App Notifications

**Priority: MUST**

The application shall provide an in-app notification center.

## FR-NOTIFY-002 — Notification Events

Notifications shall be generated for:

- New registration requests.
- Account approval or rejection.
- Shift opening and closing.
- Shift closing reminders.
- Balance discrepancies.
- Correction requests.
- Correction approval or rejection.

## FR-NOTIFY-003 — Notification History

**Priority: MUST**

Users shall be able to view their notification history and read/unread status.

Operational email and SMS notifications are excluded from Version 1.

Email remains necessary for account verification.

---

# 14. Audit Logging

## FR-AUDIT-001 — Activity Logging

**Priority: MUST**

The application shall record important system actions.

## FR-AUDIT-002 — Audit Information

Each audit event shall include:

- User ID.
- Action.
- Affected record.
- Timestamp.
- Relevant before-and-after values.
- Request or correlation reference where applicable.

## FR-AUDIT-003 — Audit Integrity

**Priority: MUST**

Regular application users shall not be able to modify or delete audit history.

## FR-AUDIT-004 — Owner Review

**Priority: MUST**

The owner shall be able to review audit records.

---

# 15. Non-Functional Requirements

## NFR-PERF-001 — Performance

The application should provide responsive navigation and ordinary transaction operations.

Initial target:

- Standard application actions: under 2 seconds under normal operating conditions.
- Standard report generation: under 5 seconds for typical initial datasets.

These are engineering targets, not guaranteed service-level commitments.

## NFR-SEC-001 — Security

- Passwords must be securely hashed.
- Sensitive data must be encrypted in transit.
- Sensitive stored data must be protected.
- Sessions must expire after 30 minutes of inactivity.
- Server-side authorization is mandatory.
- Database ports must not be publicly exposed.
- Administrative access must use additional private-network restrictions.

## NFR-AVAIL-001 — Availability

The system shall be designed for continuous 24/7 operation.

Hardware failure, internet outages, and power interruptions must be considered in recovery planning.

## NFR-DATA-001 — Data Integrity

- Financial records must be auditable.
- Duplicate submissions must be prevented.
- Database transactions must preserve consistency.
- Shift handovers must be atomic.
- Historical records must remain traceable.

## NFR-BACKUP-001 — Backup

- Daily automated backups.
- Ninety-day retention.
- Encrypted backup storage.
- Independent off-site copy.
- Periodic recovery testing.

## NFR-SCALE-001 — Scalability

The initial deployment shall support 1–10 users.

The architecture should allow additional users and games without fundamental redesign.

## NFR-UI-001 — Compatibility

The application must support modern desktop and mobile browsers.

## NFR-MAINT-001 — Maintainability

The codebase shall use modular architecture, consistent naming, type checking, automated tests, and version-controlled database migrations.

---

# 16. Future Requirements

The following features are excluded from initial implementation.

| Feature | Version |
|---|---|
| Game-specific vendor rates | V2 |
| Acquisition cost calculations | V2 |
| Actual profitability engine | V2 |
| Vendor payment scheduling | V2 |
| External gaming platform APIs | V2 |
| AI recommendations | V3 |
| Predictive analytics | V3 |
| Automated data imports | V3 |

The database and module structure should allow these capabilities to be introduced independently.

---

# 17. Acceptance Criteria

Version 1 shall not be considered complete until the following scenarios pass testing:

1. Owner can register and configure multiple games.
2. New users can request access.
3. Email verification works.
4. Owner can approve users and assign permissions.
5. Agents can open assigned shifts.
6. Opening balances inherit correctly from the previous finalized shift.
7. Vendor additions are recorded independently.
8. Agents can enter closing balances for all active games as whole-number integers.
9. Closing drafts can be saved and edited.
10. Finalized shifts transfer balances correctly.
11. Reconciliation calculations are correct.
12. Hard discrepancies and review warnings are flagged separately.
13. Late vendor addition requests follow the approval workflow.
14. Correction requests require owner approval with a mandatory decision reason.
15. Impact preview is shown before correction approval.
16. Controlled recalculation updates downstream records correctly.
17. Daily reports are generated automatically at the 8:00 AM America/Chicago boundary.
18. Weekly and monthly comparisons work.
19. PDF and Excel exports are correct.
20. Reports are versioned when source data is corrected after generation.
21. Unauthorized users cannot access restricted features.
22. Audit history preserves original records.
23. Database backup and recovery are tested.
24. Remote access operates through the approved secure architecture.

---

# 18. Resolved and Open Technical Decisions

## 18.1 Resolved Decisions

The following decisions have been reviewed and approved by the Product Owner.

| Decision | Resolution |
|---|---|
| Business-day boundary | Business day begins at 8:00 AM and ends immediately before 8:00 AM the following day. Time zone: **America/Chicago**. All timestamps stored in UTC. Daylight-saving transitions followed automatically. |
| Shift concurrency | Each shift session is assigned to exactly one agent. Shift frequency is owner-configurable. Multiple sessions per business day using the same shift definition are permitted. The one-agent rule is enforced at the application layer. |
| Late vendor additions | Late additions affecting finalized shifts require a formal late-entry request submitted by the agent and approved by the owner with a mandatory decision reason. Original finalized records are preserved. |
| Game deactivation | The owner chooses immediate deactivation (requires a final balance capture) or next-shift deactivation. Historical records remain preserved under both options. |
| Discrepancy and alert types | Two alert categories: **hard discrepancies** (objective data issues: missing balances, mismatched opening balances, duplicate entries, unauthorized changes) and **review warnings** (unusual patterns with owner-configurable thresholds). |
| Report storage and retention | Reports stored on the self-hosted server filesystem. Online availability: 12 months. Backup retention: 90 days. Access is role-based. Sensitive reports are owner-only. |
| Report versioning | When corrected data causes a report to be regenerated, the original report is preserved. A `superseded_by_id` reference links the original to the new version. Originals are marked as superseded, not deleted. |
| Correction recalculation | An impact preview is required before the owner approves a correction. After approval, a controlled recalculation process updates all affected downstream records and marks affected reports for regeneration. Original values are always preserved. |
| Authentication provider | Auth.js (or equivalent approved library) is proposed. Final selection requires security review and Product Owner approval before implementation begins. |
| Public and private access | Public HTTPS portal for registration and login. Private VPN (Tailscale or WireGuard) for administrative access. PostgreSQL not publicly exposed. Final network architecture requires a security review. |

## 18.2 Remaining Open Decisions

The following items require resolution before or during implementation:

1. Handling of missed or delayed shifts (shifts not opened before the next business day begins).
2. Edge cases for shifts that span the 8:00 AM boundary (opening time determines business day assignment; specific edge-case rules need implementation specification).
3. Session expiration renewal behavior (exact flow for keep-alive and re-authentication).
4. Final authentication provider approval (Auth.js proposed, pending security review).
5. Server hardware selection.
6. Detailed database transaction isolation strategy.

---

**Document Status:** SRS Version 1.1 — Approved decisions incorporated.  
**Previous Version:** 1.0 Initial Engineering Specification  
**Next Document:** Database Design and Entity Relationship Diagram (ERD)
