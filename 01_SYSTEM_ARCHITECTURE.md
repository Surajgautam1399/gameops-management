# Multi-Game Credit Management System
## Product Requirements Document (PRD)

**Document Version:** 1.0  
**Status:** Initial Draft  
**Project Type:** Full-Stack Web Application  
**Architecture:** Self-Hosted Modular Monolith  
**Primary Users:** Owner and Authorized Agents

---

## 1. Product Overview

The Multi-Game Credit Management System is a centralized web application designed to manage credit balances, game platforms, vendor credit additions, agent shifts, financial calculations, and business reporting.

The application will replace spreadsheet-based tracking with a structured, auditable, multi-user system.

The application will support multiple independent gaming platforms, each with its own credit balance and transaction history.

## 2. Product Objectives

1. Centralize credit management across multiple gaming platforms.
2. Track opening and closing credit balances.
3. Maintain separate records for vendor credit additions.
4. Automate shift handovers and balance transfers.
5. Calculate operational net credit movement.
6. Generate daily, weekly, and monthly reports.
7. Provide owner-controlled user permissions.
8. Maintain historical records and audit trails.
9. Support future vendor pricing and profitability modules.
10. Provide a foundation for future AI analytics and API integrations.

## 3. User Management

The application will implement configurable Role-Based Access Control (RBAC).

### Owner
- Full application administration.
- Approve or reject registration requests.
- Create and configure roles.
- Manage games and shifts.
- Approve correction requests.
- Access all operational reports.
- Access future owner-only financial modules.

### Other authorized users
- Receive permissions through owner-configured roles.
- View all active games.
- Enter permitted operational data.
- Open and close assigned shifts.
- Submit correction requests.

All permissions must be enforced by the backend.

## 4. Game Management

The owner must be able to:

- Register new gaming platforms.
- Edit game information.
- Activate or deactivate games.
- Archive games while preserving historical data.
- Configure future API integration settings.
- Configure future vendor pricing settings.

Each game must maintain independent credit balances and historical records.

## 5. Credit Management

Each game must maintain:

- Opening credit balance.
- Closing credit balance.
- Current remaining balance.
- Historical balance records.
- Vendor credit additions.
- Balance adjustments.
- Shift references and timestamps.

The application will support a configurable game registry.

The operational display will use a face-value conversion of one credit = $1.

## 6. Vendor Credit Management

Vendor credit additions must be recorded independently from customer-related balance movements.

Each vendor addition must contain:

- Gaming platform.
- Credit quantity.
- Purchase date.
- Automatic timestamp.
- Responsible user.
- Vendor reference or notes.
- Historical record.

Vendor credit additions must automatically be included in the applicable shift reconciliation.

Vendor rates and acquisition costs are deferred to a future version.

## 7. Shift Management

The application must support unlimited configurable shifts.

Each shift must contain:

- Shift name.
- Assigned agent.
- Scheduled start and end times.
- Actual opening timestamp.
- Actual closing timestamp.
- Opening balances.
- Closing balances.
- Status.
- Handover history.

### Shift workflow

1. Agent opens an assigned shift.
2. Previous closing balances automatically populate opening balances.
3. Vendor credit additions are recorded separately.
4. Agent enters final remaining balances for every active game.
5. Agent saves a closing draft.
6. Agent reviews and submits the closing.
7. Application performs reconciliation.
8. Discrepancies are flagged.
9. Closing balances are transferred to the next shift.

The business day will use a configurable rolling 24-hour cycle.

## 8. Balance Reconciliation

The application must compare opening balances, recorded vendor additions, and final closing balances.

It must identify unexplained differences and preserve them as reconciliation discrepancies.

Discrepancies must not prevent shift closure in Version 1.

Original financial records must never be silently overwritten.

Corrections require owner approval and must generate an audit record.

## 9. Reporting

### Daily reports
- Individual game balances.
- Shift performance.
- Net credit movement.
- Vendor additions.
- Reconciliation discrepancies.
- Overall operational summary.

### Weekly reports
- Daily performance comparisons.
- Game rankings by net movement.
- Historical credit trends.
- Shift comparisons.

### Monthly reports
- Monthly operational summaries.
- Game performance comparisons.
- Historical trends.
- Credit balance comparisons.

Reports must be automatically generated after the final shift of the applicable business day.

### Export formats
- PDF
- Excel

## 10. Dashboard Requirements

### Agent dashboard
- Current shift.
- Opening balances.
- Game list.
- Vendor addition entry.
- Closing balance entry.
- Closing status.
- Previous shift reference.

### Owner dashboard
- Overall business performance.
- Individual game performance.
- Daily, weekly, and monthly reports.
- User and role management.
- Shift monitoring.
- Discrepancy monitoring.
- Correction approvals.

Advanced vendor-rate and actual profitability reporting will be added in a future version.

## 11. Authentication and Security

- Email verification.
- Owner-controlled account approval.
- Secure password storage.
- Optional two-factor authentication.
- Thirty-minute inactivity timeout.
- Backend-enforced authorization.
- Secure session management.
- Audit logs.
- Encrypted network connections.

## 12. Notifications

Version 1 will use in-app notifications only for operational events.

Events include:
- Registration requests.
- Account approvals.
- Shift openings and closings.
- Closing reminders.
- Balance discrepancies.
- Correction requests.
- Correction decisions.

Email will still be used for account verification and security-related authentication messages.

## 13. Infrastructure

- Self-hosted application.
- Remote access through secure HTTPS.
- Private network restrictions for administrative access.
- PostgreSQL database.
- Docker-based deployment.
- Daily automatic backups.
- Ninety-day backup retention.
- Desktop and mobile browser support.
- Initial capacity of 1–10 users.
- Target availability of 24/7.

Server hardware selection remains pending.

## 14. Future Scope

The following are explicitly excluded from initial implementation:

- Game-specific vendor rates.
- Acquisition cost calculations.
- Actual profit margin calculations.
- Owner-only advanced profitability engine.
- Vendor payment scheduling.
- Gaming platform API integrations.
- AI-powered recommendations.
- Predictive analytics.

The architecture must allow these capabilities to be added without redesigning the core application.

## 15. Non-Functional Requirements

- Reliable transaction processing.
- Consistent database records.
- Secure authorization.
- Maintainable modular code.
- Responsive user interface.
- Historical auditability.
- Recoverable database backups.
- Concurrent multi-user access.
- Clear error handling.
- Automated testing.

## 16. Product Success Criteria

Version 1 will be considered successful when:

1. Multiple games can be managed independently.
2. Agents can operate assigned shifts.
3. Opening balances transfer correctly.
4. Vendor additions are distinguished from other balance movements.
5. Closing balances are mandatory.
6. Reconciliation discrepancies are detected.
7. Corrections require owner approval.
8. Daily reports are automatically generated.
9. Weekly and monthly reports are available.
10. Users cannot access unauthorized functionality.
11. The application operates remotely and securely.
12. Backup and restoration procedures are tested.

---

**End of PRD — Version 1.0**