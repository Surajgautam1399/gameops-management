03_DATABASE_DESIGN.md

# DOCUMENT 03 — DATABASE DESIGN AND ENTITY RELATIONSHIP MODEL (ERD)

**Project:** Multi-Game Credit and Shift Management System
**Document:** Database Design and ERD
**Version:** 1.0 — Preliminary Design
**Status:** Draft for review
**Related documents:** PRD, Preliminary System Architecture, SRS

---

## 1. Purpose

This document defines the proposed database structure for Version 1 of the application.

The database must support:

- Multiple independent games and their credit balances.
- Configurable shifts and shift handovers.
- Opening and closing balance snapshots.
- Vendor credit additions recorded separately.
- Net credit movement calculations.
- Owner-approved balance corrections.
- Custom user roles and permissions.
- Reports, notifications, and audit history.

The design prioritizes data integrity, traceability, and a reliable history of every finalized shift.

## 2. Database Technology

**Proposed database:** PostgreSQL

**Proposed data access layer:** Prisma ORM

**Primary identifier:** UUID

**Time storage:** Timestamps stored consistently in UTC, with the business's configured time zone used for display and business-day calculations.

**Numeric storage:** Use PostgreSQL `NUMERIC` types for credit quantities and monetary values rather than floating-point types. The final precision and whether fractional credits are allowed remain open decisions.

## 3. Core Database Design Principles

1. A finalized shift must preserve its historical opening and closing balances.
2. A finalized closing balance becomes the next shift's opening balance.
3. Vendor additions must be recorded independently from closing balances.
4. Every vendor addition must identify the game it belongs to.
5. Agents must not be able to modify finalized records directly.
6. Corrections must follow the owner-approval workflow.
7. Important actions must create audit records.
8. Reports must use recorded operational data, not estimated or invented sales figures.
9. The database must enforce critical business rules, not rely only on frontend validation.
10. The application must preserve a clear distinction between operational credit movement and actual financial profit.

## 4. Proposed Entity Relationship Diagram

The following is the preliminary logical ERD. It describes the main relationships, not every implementation detail.

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : assigned
    ROLES ||--o{ USER_ROLES : contains
    ROLES ||--o{ ROLE_PERMISSIONS : grants
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : included

    USERS ||--o{ SHIFT_SESSIONS : assigned_to
    SHIFT_DEFINITIONS ||--o{ SHIFT_SESSIONS : schedules
    BUSINESS_DAYS ||--o{ SHIFT_SESSIONS : contains
    SHIFT_SESSIONS ||--o{ SHIFT_SESSIONS : precedes

    GAMES ||--o{ SHIFT_GAME_BALANCES : tracked_in
    SHIFT_SESSIONS ||--o{ SHIFT_GAME_BALANCES : records

    GAMES ||--o{ VENDOR_ADDITIONS : receives
    SHIFT_SESSIONS ||--o{ VENDOR_ADDITIONS : records

    SHIFT_GAME_BALANCES ||--o{ RECONCILIATION_RESULTS : evaluated_by

    USERS ||--o{ CORRECTION_REQUESTS : submits
    SHIFT_GAME_BALANCES ||--o{ CORRECTION_REQUESTS : concerns
    CORRECTION_REQUESTS ||--o| BALANCE_ADJUSTMENTS : approved_as

    USERS ||--o{ AUDIT_LOGS : performs
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ REPORT_RUNS : generates
    BUSINESS_DAYS ||--o{ REPORT_RUNS : reported_for
```

## 5. Core Table Definitions

### 5.1 USERS

Stores registered users and their account status.

| Field             | Type      | Description                                    |
| ----------------- | --------- | ---------------------------------------------- |
| id                | UUID      | Primary key                                    |
| full_name         | VARCHAR   | User's full name                               |
| email             | VARCHAR   | Unique email address                           |
| password_hash     | VARCHAR   | Secure password hash, if locally authenticated |
| email_verified_at | TIMESTAMP | Email verification timestamp                   |
| approval_status   | VARCHAR   | Pending, Approved, Rejected, Suspended         |
| is_active         | BOOLEAN   | Account enabled or disabled                    |
| created_at        | TIMESTAMP | Account creation                               |
| updated_at        | TIMESTAMP | Last update                                    |

**Rules:**

- Email addresses must be unique.
- Unverified or unapproved users cannot access business data.
- Passwords must never be stored as plain text.
- Account approval and role assignment are controlled by authorized owners.

### 5.2 ROLES

Stores custom roles created by the owner.

| Field          | Type      | Description                       |
| -------------- | --------- | --------------------------------- |
| id             | UUID      | Primary key                       |
| role_name      | VARCHAR   | Unique role name                  |
| description    | TEXT      | Role description                  |
| is_system_role | BOOLEAN   | Identifies protected system roles |
| created_by     | UUID      | Owner who created the role        |
| created_at     | TIMESTAMP | Creation date                     |

### 5.3 PERMISSIONS

Defines individual application permissions.

| Field          | Type    | Description                  |
| -------------- | ------- | ---------------------------- |
| id             | UUID    | Primary key                  |
| permission_key | VARCHAR | Unique permission identifier |
| description    | TEXT    | Permission explanation       |

Example permission keys:

- `game.view`
- `game.manage`
- `shift.open`
- `shift.close`
- `vendor_addition.create`
- `correction.submit`
- `correction.approve`
- `report.view`
- `user.manage`
- `role.manage`

### 5.4 USER_ROLES

Connects users to one or more roles.

| Field       | Type      | Description                |
| ----------- | --------- | -------------------------- |
| id          | UUID      | Primary key                |
| user_id     | UUID      | Foreign key to USERS       |
| role_id     | UUID      | Foreign key to ROLES       |
| assigned_by | UUID      | User who assigned the role |
| assigned_at | TIMESTAMP | Assignment date            |

A unique constraint should prevent duplicate assignment of the same role to the same user.

### 5.5 ROLE_PERMISSIONS

Connects roles to their allowed permissions.

| Field         | Type      | Description                |
| ------------- | --------- | -------------------------- |
| id            | UUID      | Primary key                |
| role_id       | UUID      | Foreign key to ROLES       |
| permission_id | UUID      | Foreign key to PERMISSIONS |
| created_at    | TIMESTAMP | Assignment date            |

A unique constraint should prevent duplicate role-permission assignments.

### 5.6 GAMES

Stores each game or platform managed by the business.

| Field       | Type      | Description              |
| ----------- | --------- | ------------------------ |
| id          | UUID      | Primary key              |
| game_name   | VARCHAR   | Game name                |
| description | TEXT      | Optional description     |
| is_active   | BOOLEAN   | Active or inactive       |
| created_by  | UUID      | Owner or authorized user |
| created_at  | TIMESTAMP | Creation date            |
| updated_at  | TIMESTAMP | Last update              |

**Rules:**

- Each game has its own independent balance history.
- Inactive games remain available in historical reports.
- Deactivation must not delete previous shift records.

### 5.7 SHIFT_DEFINITIONS

Stores reusable shift configurations created by the owner.

| Field              | Type      | Description                                |
| ------------------ | --------- | ------------------------------------------ |
| id                 | UUID      | Primary key                                |
| shift_name         | VARCHAR   | Configured shift name                      |
| description        | TEXT      | Optional description                       |
| planned_start_time | TIME      | Planned start                              |
| planned_end_time   | TIME      | Planned end                                |
| is_active          | BOOLEAN   | Whether this shift configuration is active |
| created_at         | TIMESTAMP | Creation date                              |

This table defines shift templates. It does not represent an actual shift worked by an agent.

### 5.8 BUSINESS_DAYS

Represents the business's configured operating-day periods.

| Field        | Type      | Description                   |
| ------------ | --------- | ----------------------------- |
| id           | UUID      | Primary key                   |
| period_start | TIMESTAMP | Actual period start           |
| period_end   | TIMESTAMP | Actual period end             |
| timezone     | VARCHAR   | Configured business time zone |
| status       | VARCHAR   | Open, Closed                  |
| created_at   | TIMESTAMP | Creation date                 |

A business day may be a rolling 24-hour period beginning at an owner-configured boundary. The exact boundary and handling of shifts that cross it must be finalized before implementation.

### 5.9 SHIFT_SESSIONS

Represents an actual shift assigned to an agent.

| Field               | Type      | Description                                             |
| ------------------- | --------- | ------------------------------------------------------- |
| id                  | UUID      | Primary key                                             |
| shift_definition_id | UUID      | Foreign key to SHIFT_DEFINITIONS                        |
| business_day_id     | UUID      | Foreign key to BUSINESS_DAYS                            |
| assigned_user_id    | UUID      | Assigned agent                                          |
| previous_shift_id   | UUID      | Previous shift session, if applicable                   |
| sequence_number     | INTEGER   | Shift sequence within the operating period              |
| actual_opened_at    | TIMESTAMP | Actual opening time                                     |
| submitted_at        | TIMESTAMP | Submission time                                         |
| finalized_at        | TIMESTAMP | Finalization time                                       |
| status              | VARCHAR   | Scheduled, Open, Draft, Submitted, Finalized, Cancelled |
| created_at          | TIMESTAMP | Creation date                                           |

**Rules:**

- Each actual shift has a unique identifier.
- Shift sequence and predecessor relationships must be validated.
- A new shift cannot inherit balances from an unfinalized previous shift.
- The system must prevent conflicting shift openings and duplicate handovers.
- Finalized shift records must not be overwritten by later shifts.

### 5.10 SHIFT_GAME_BALANCES

Stores each game's opening and closing balance for an actual shift.

This is one of the most important tables in the application.

| Field            | Type      | Description                              |
| ---------------- | --------- | ---------------------------------------- |
| id               | UUID      | Primary key                              |
| shift_session_id | UUID      | Foreign key to SHIFT_SESSIONS            |
| game_id          | UUID      | Foreign key to GAMES                     |
| opening_balance  | NUMERIC   | Inherited or initialized opening balance |
| closing_balance  | NUMERIC   | Agent-entered final balance              |
| closing_status   | VARCHAR   | Missing, Draft, Submitted, Finalized     |
| entered_by       | UUID      | User who entered the closing             |
| entered_at       | TIMESTAMP | Entry timestamp                          |
| finalized_at     | TIMESTAMP | Finalization timestamp                   |

**Important constraints:**

- Only one balance record per game per shift.
- Every active game included in the shift must have a submitted closing balance before finalization.
- The next shift's opening balance must come from the previous finalized closing balance.
- Historical balances must remain preserved.

### 5.11 VENDOR_ADDITIONS

Stores credit purchased or added from vendors.

| Field            | Type      | Description                              |
| ---------------- | --------- | ---------------------------------------- |
| id               | UUID      | Primary key                              |
| game_id          | UUID      | Foreign key to GAMES                     |
| shift_session_id | UUID      | Related shift session                    |
| credit_quantity  | NUMERIC   | Credits added                            |
| occurred_at      | TIMESTAMP | When the addition occurred               |
| recorded_at      | TIMESTAMP | When it was entered into the application |
| reference_note   | TEXT      | Optional reference or explanation        |
| created_by       | UUID      | User who entered the addition            |
| status           | VARCHAR   | Active, Voided                           |

**Rules:**

- Each addition belongs to one game.
- Each addition must have a recorded quantity and event timestamp.
- Vendor additions are included in the corresponding shift's reconciliation calculation.
- Records must not be silently deleted.
- Voiding or correcting a recorded addition must be auditable.

The relationship between vendor additions and shift sessions is important. The application must define how to handle an addition that occurred during one shift but was entered after that shift was finalized. This is an open policy decision.

### 5.12 RECONCILIATION_RESULTS

Stores calculated results for each game in each shift.

| Field                    | Type      | Description                                   |
| ------------------------ | --------- | --------------------------------------------- |
| id                       | UUID      | Primary key                                   |
| shift_game_balance_id    | UUID      | Foreign key to SHIFT_GAME_BALANCES            |
| total_vendor_additions   | NUMERIC   | Total valid additions for the shift           |
| approved_adjustments     | NUMERIC   | Net approved balance adjustments              |
| expected_closing_balance | NUMERIC   | Calculated expected balance, where applicable |
| actual_closing_balance   | NUMERIC   | Submitted closing balance                     |
| net_credit_movement      | NUMERIC   | Calculated net movement                       |
| reconciliation_status    | VARCHAR   | Pending, Matched, Review Required             |
| calculated_at            | TIMESTAMP | Calculation timestamp                         |

**Core calculation:**

`Net Credit Movement = Opening Balance + Vendor Additions - Closing Balance`

Example:

- Opening balance: 300
- Vendor additions: 0
- Closing balance: 270
- Net credit movement: 30

This means the balance decreased by 30 credits during the period.

It does not prove that 30 credits were sold, redeemed, or paid out individually. Version 1 does not collect those individual customer transactions.

**Important distinction:** A net movement is not automatically a discrepancy. The application should flag independently identifiable issues, such as missing balances, invalid records, incorrect handovers, or differences against a separately established expected balance. Discrepancy thresholds and exact review rules remain to be defined.

### 5.13 CORRECTION_REQUESTS

Stores requests to correct submitted or finalized operational records.

| Field                 | Type      | Description                    |
| --------------------- | --------- | ------------------------------ |
| id                    | UUID      | Primary key                    |
| shift_game_balance_id | UUID      | Related balance record         |
| requested_by          | UUID      | Requesting user                |
| requested_value       | NUMERIC   | Proposed corrected value       |
| reason                | TEXT      | Explanation                    |
| status                | VARCHAR   | Pending, Approved, Rejected    |
| reviewed_by           | UUID      | Owner who reviewed the request |
| reviewed_at           | TIMESTAMP | Review timestamp               |
| created_at            | TIMESTAMP | Request timestamp              |

### 5.14 BALANCE_ADJUSTMENTS

Stores approved balance corrections separately from the original balance record.

| Field                 | Type      | Description                |
| --------------------- | --------- | -------------------------- |
| id                    | UUID      | Primary key                |
| correction_request_id | UUID      | Related correction request |
| shift_game_balance_id | UUID      | Related balance record     |
| previous_value        | NUMERIC   | Original value             |
| corrected_value       | NUMERIC   | Approved value             |
| approved_by           | UUID      | Approving owner            |
| approved_at           | TIMESTAMP | Approval timestamp         |
| reason                | TEXT      | Correction explanation     |

The original submitted value must remain recoverable. Corrections must not erase the historical record.

### 5.15 AUDIT_LOGS

Stores important user and system activities.

| Field         | Type      | Description                       |
| ------------- | --------- | --------------------------------- |
| id            | UUID      | Primary key                       |
| actor_user_id | UUID      | User responsible, if applicable   |
| action        | VARCHAR   | Action performed                  |
| entity_type   | VARCHAR   | Affected record type              |
| entity_id     | UUID      | Affected record ID                |
| before_data   | JSONB     | Previous values, where applicable |
| after_data    | JSONB     | New values, where applicable      |
| ip_address    | INET      | Request IP, where appropriate     |
| created_at    | TIMESTAMP | Event timestamp                   |

Audit records should be append-only for normal application users. Database access controls and backups must protect audit history.

### 5.16 NOTIFICATIONS

Stores in-app notifications.

| Field             | Type      | Description                   |
| ----------------- | --------- | ----------------------------- |
| id                | UUID      | Primary key                   |
| user_id           | UUID      | Recipient                     |
| notification_type | VARCHAR   | Notification category         |
| title             | VARCHAR   | Notification title            |
| message           | TEXT      | Notification content          |
| related_entity_id | UUID      | Related record, if applicable |
| is_read           | BOOLEAN   | Read status                   |
| created_at        | TIMESTAMP | Creation timestamp            |

Examples include shift reminders, correction decisions, registration approvals, and reconciliation review alerts.

### 5.17 REPORT_RUNS

Stores generated report history and parameters.

| Field            | Type      | Description                             |
| ---------------- | --------- | --------------------------------------- |
| id               | UUID      | Primary key                             |
| business_day_id  | UUID      | Related operating period, if applicable |
| generated_by     | UUID      | User who generated the report           |
| report_type      | VARCHAR   | Daily, Weekly, Monthly, Game Comparison |
| date_range_start | TIMESTAMP | Report start                            |
| date_range_end   | TIMESTAMP | Report end                              |
| file_format      | VARCHAR   | PDF or XLSX                             |
| generated_at     | TIMESTAMP | Generation timestamp                    |
| status           | VARCHAR   | Pending, Completed, Failed              |

Report files may be stored separately from PostgreSQL. Their storage location and retention policy will be defined in deployment design.

## 6. Main Business Data Flow

### 6.1 Opening a shift

1. An authorized agent opens an assigned shift.
2. The application identifies the previous finalized shift.
3. It retrieves the previous closing balance for each applicable game.
4. It creates the new shift's opening balance snapshots.
5. It records the actual opening timestamp.

If the previous shift is not finalized, the application must not silently use an incomplete balance.

### 6.2 Recording vendor additions

1. The agent selects the game.
2. The agent enters the credit quantity.
3. The application records the event time and entry time.
4. The addition is associated with the appropriate shift.
5. The addition is included in that game's reconciliation calculation.

### 6.3 Closing a shift

1. The agent enters the final balance for each active game.
2. The agent may save a draft and edit it.
3. The agent submits the closing.
4. The system calculates the net credit movement.
5. The system checks applicable data-integrity and review conditions.
6. The shift is finalized after required checks.
7. Finalized closing balances become the next shift's opening balances.

### 6.4 Correction workflow

1. An agent submits a correction request.
2. The owner reviews the request.
3. The owner approves or rejects it.
4. Approved changes are recorded as separate adjustment records.
5. The application recalculates affected results where appropriate.
6. The audit log records the action.

## 7. Database Integrity and Constraints

The implementation should include:

- Primary keys on all tables.
- Foreign keys for all defined relationships.
- Unique constraints on email, permission keys, role names, and game-per-shift balance combinations.
- Nonnegative quantity constraints where negative credit quantities are not permitted.
- Valid status values enforced through enums or check constraints.
- Appropriate transaction boundaries for shift finalization.
- Row-level locking or equivalent concurrency control when opening and finalizing shifts.
- Protection against duplicate shift handovers.
- Referential integrity for historical records.
- Explicit handling of inactive games and users.
- No cascading deletion of finalized operational or audit history.

## 8. Indexing Strategy

Initial indexes should support the most common application queries:

| Table               | Suggested Index                    |
| ------------------- | ---------------------------------- |
| USERS               | Unique index on email              |
| SHIFT_SESSIONS      | business_day_id, status            |
| SHIFT_SESSIONS      | assigned_user_id, actual_opened_at |
| SHIFT_GAME_BALANCES | shift_session_id, game_id          |
| VENDOR_ADDITIONS    | game_id, occurred_at               |
| VENDOR_ADDITIONS    | shift_session_id                   |
| CORRECTION_REQUESTS | status, created_at                 |
| AUDIT_LOGS          | actor_user_id, created_at          |
| AUDIT_LOGS          | entity_type, entity_id             |
| NOTIFICATIONS       | user_id, is_read, created_at       |
| REPORT_RUNS         | report_type, generated_at          |

Indexes should be reviewed against real query patterns and execution plans after implementation.

## 9. Data Migration and Versioning

Database schema changes must be managed through version-controlled migrations.

Proposed approach:

1. Define the initial schema.
2. Create the first migration.
3. Review the generated SQL.
4. Apply migrations to a development database.
5. Run automated tests.
6. Back up production data before applying production migrations.
7. Maintain a documented rollback or recovery procedure.

Prisma migrations are the proposed migration-management approach.

## 10. Future Database Extensions

The following are intentionally outside the Version 1 operational database scope.

| Future Feature                         | Possible Extension                                                |
| -------------------------------------- | ----------------------------------------------------------------- |
| Vendor acquisition rates               | Vendor rate history                                               |
| Actual profit calculations             | Financial transaction and cost records                            |
| Vendor payment schedules               | Vendor payment schedule and payment records                       |
| AI performance analysis                | Analytics and aggregated reporting tables                         |
| External game integrations             | Integration configuration and synchronization logs                |
| Advanced customer transaction tracking | Customer transaction records, if approved as a future requirement |

Vendor rates and payment schedules must support game-specific configurations and historical rate changes. They should not be introduced into Version 1 calculations until their requirements are agreed.

## 11. Open Design Decisions

These questions must be resolved before the database schema is finalized.

1. **Credit precision:** Are credits always whole numbers, or can a game balance contain decimal values?
2. **Business-day boundary:** At what configured time does the business's 24-hour operating day begin?
3. **Vendor additions after closing:** How should an addition entered late, or discovered after a shift is finalized, be handled?
4. **Game activation:** If a game is activated or deactivated between shifts, how should its opening and closing requirements change?
5. **Discrepancy definition:** Which specific conditions should trigger a review alert, and should any have configurable thresholds?
6. **Shift concurrency:** Can more than one agent operate a shift at the same time, or must each shift session have exactly one assigned agent?

## 12. Version 1 Database Acceptance Criteria

The database design will be ready for implementation review when:

- [ ] Multiple games can be stored independently.
- [ ] Users can be assigned custom roles and permissions.
- [ ] Shift definitions and actual shift sessions are separate.
- [ ] Every shift can store opening and closing balances for each applicable game.
- [ ] Vendor additions are separately recorded and associated with a game.
- [ ] Net credit movement is calculated accurately.
- [ ] Finalized closing balances can be inherited by the next shift.
- [ ] Unfinalized shifts cannot silently transfer balances.
- [ ] Correction requests and approvals preserve the original values.
- [ ] Important actions are recorded in audit history.
- [ ] Historical data remains available when users or games are deactivated.
- [ ] Database constraints and transactions protect critical operations.

---

**Document status:** Preliminary database design. The entities and relationships provide an implementation foundation, but the open decisions in Section 11 must be resolved before the schema is treated as final.
