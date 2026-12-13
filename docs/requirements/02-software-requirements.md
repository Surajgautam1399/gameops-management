02_SRS.md
## Multi-Game Credit Management System

**Document ID:** SRS-001  
**Version:** 1.0  
**Status:** Initial Engineering Specification  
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
| Business Day | A configurable rolling 24-hour operating cycle |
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

Deactivated games shall not require new closing balances.

Historical records must remain accessible.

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

## FR-VENDOR-006 — Future Vendor Pricing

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

All system timestamps shall use a consistent time standard, with localized display.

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

The application shall support a configurable rolling 24-hour business cycle.

Exact boundary and shift-scheduling rules shall be finalized during detailed design.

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

## FR-REC-004 — Discrepancy Handling

**Priority: MUST**

A discrepancy shall not automatically prevent shift closure in Version 1.

The application shall preserve:
- Original balances.
- Calculated differences.
- Agent information.
- Timestamp.
- Explanation, if provided.
- Resolution status.

## FR-REC-005 — Reconciliation Status

**Priority: MUST**

Supported statuses:

- Pending.
- Matched.
- Discrepancy.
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
- Reason.
- Requesting user.
- Timestamp.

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

## FR-REPORT-007 — Report History

**Priority: MUST**

Generated reports shall retain their business-day reference and generation timestamp.

If source data is corrected, the report shall be marked as requiring regeneration or updated according to a controlled reporting policy.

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
6. Opening balances inherit correctly.
7. Vendor additions are recorded independently.
8. Agents can enter closing balances for all active games.
9. Closing drafts can be saved and edited.
10. Finalized shifts transfer balances correctly.
11. Reconciliation calculations are correct.
12. Discrepancies are flagged.
13. Correction requests require owner approval.
14. Daily reports are generated automatically.
15. Weekly and monthly comparisons work.
16. PDF and Excel exports are correct.
17. Unauthorized users cannot access restricted features.
18. Audit history preserves original records.
19. Database backup and recovery are tested.
20. Remote access operates through the approved secure architecture.

---

# 18. Open Technical Decisions

The following require resolution during detailed design:

1. Exact rolling 24-hour business-day boundary.
2. Handling missed or delayed shifts.
3. Rules for deactivating games with active shifts.
4. Treatment of vendor additions entered after shift closure.
5. Time zone configuration and timestamp display.
6. Authentication provider selection.
7. Public registration and private administrative network implementation.
8. Server hardware selection.
9. Exact discrepancy thresholds and resolution workflow.
10. Detailed database schema and transaction isolation strategy.

---

**Document Status:** Initial SRS Draft 1.0  
**Next Document:** Database Design and Entity Relationship Diagram (ERD)
## Multi-Game Credit Management System

**Document ID:** SRS-001  
**Version:** 1.0  
**Status:** Initial Engineering Specification  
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
| Business Day | A configurable rolling 24-hour operating cycle |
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

Deactivated games shall not require new closing balances.

Historical records must remain accessible.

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

## FR-VENDOR-006 — Future Vendor Pricing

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

All system timestamps shall use a consistent time standard, with localized display.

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

The application shall support a configurable rolling 24-hour business cycle.

Exact boundary and shift-scheduling rules shall be finalized during detailed design.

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

## FR-REC-004 — Discrepancy Handling

**Priority: MUST**

A discrepancy shall not automatically prevent shift closure in Version 1.

The application shall preserve:
- Original balances.
- Calculated differences.
- Agent information.
- Timestamp.
- Explanation, if provided.
- Resolution status.

## FR-REC-005 — Reconciliation Status

**Priority: MUST**

Supported statuses:

- Pending.
- Matched.
- Discrepancy.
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
- Reason.
- Requesting user.
- Timestamp.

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

## FR-REPORT-007 — Report History

**Priority: MUST**

Generated reports shall retain their business-day reference and generation timestamp.

If source data is corrected, the report shall be marked as requiring regeneration or updated according to a controlled reporting policy.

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
6. Opening balances inherit correctly.
7. Vendor additions are recorded independently.
8. Agents can enter closing balances for all active games.
9. Closing drafts can be saved and edited.
10. Finalized shifts transfer balances correctly.
11. Reconciliation calculations are correct.
12. Discrepancies are flagged.
13. Correction requests require owner approval.
14. Daily reports are generated automatically.
15. Weekly and monthly comparisons work.
16. PDF and Excel exports are correct.
17. Unauthorized users cannot access restricted features.
18. Audit history preserves original records.
19. Database backup and recovery are tested.
20. Remote access operates through the approved secure architecture.

---

# 18. Open Technical Decisions

The following require resolution during detailed design:

1. Exact rolling 24-hour business-day boundary.
2. Handling missed or delayed shifts.
3. Rules for deactivating games with active shifts.
4. Treatment of vendor additions entered after shift closure.
5. Time zone configuration and timestamp display.
6. Authentication provider selection.
7. Public registration and private administrative network implementation.
8. Server hardware selection.
9. Exact discrepancy thresholds and resolution workflow.
10. Detailed database schema and transaction isolation strategy.

---

**Document Status:** Initial SRS Draft 1.0  
**Next Document:** Database Design and Entity Relationship Diagram (ERD)