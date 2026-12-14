03_DATABASE_DESIGN.md

# DOCUMENT 03 — DATABASE DESIGN AND ENTITY RELATIONSHIP MODEL (ERD)

**Project:** Multi-Game Credit and Shift Management System
**Document:** Database Design and ERD
**Version:** 1.2 — Correction Concurrency and Report Generation Columns Incorporated
**Status:** Draft for review — Approved decisions incorporated through N-8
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

**Time storage:** All timestamps stored in UTC. Business-day boundary calculations and display use the America/Chicago time zone, following daylight-saving transitions automatically.

**Numeric storage:** Credit quantities and balance values shall use PostgreSQL `INTEGER` type. Version 1 supports whole-number credits only. Decimal or fractional credit values shall be rejected at the application layer.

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
    LATE_VENDOR_ADDITION_REQUESTS ||--o| VENDOR_ADDITIONS : approved_as

    SHIFT_GAME_BALANCES ||--o{ RECONCILIATION_RESULTS : evaluated_by
    RECONCILIATION_RESULTS ||--o| RECONCILIATION_RESULTS : superseded_by

    USERS ||--o{ CORRECTION_REQUESTS : submits
    SHIFT_GAME_BALANCES ||--o{ CORRECTION_REQUESTS : concerns
    CORRECTION_REQUESTS ||--o| BALANCE_ADJUSTMENTS : approved_as

    USERS ||--o{ AUDIT_LOGS : performs
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ REPORT_RUNS : generates
    BUSINESS_DAYS ||--o{ REPORT_RUNS : reported_for

    REPORT_RUNS ||--o| REPORT_RUNS : superseded_by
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

| Field                              | Type      | Description                                              |
| ---------------------------------- | --------- | -------------------------------------------------------- |
| id                                 | UUID      | Primary key                                              |
| game_name                          | VARCHAR   | Game name                                                |
| description                        | TEXT      | Optional description                                     |
| is_active                          | BOOLEAN   | Active or inactive                                       |
| deactivation_mode                  | VARCHAR   | IMMEDIATE or NEXT_SHIFT — set when deactivation is planned |
| deactivated_at                     | TIMESTAMP | Timestamp when game became inactive (nullable)           |
| deactivated_by                     | UUID      | Owner who deactivated the game (nullable, FK to USERS)   |
| balance_chain_version              | INTEGER   | Monotonically increasing counter; incremented by every transaction that modifies this game's balance chain (shift finalization, correction approval, cancellation/replacement affecting balances). Used for preview staleness detection. Default 0, NOT NULL. |
| created_by                         | UUID      | Owner or authorized user                                 |
| created_at                         | TIMESTAMP | Creation date                                            |
| updated_at                         | TIMESTAMP | Last update                                              |

**Rules:**

- Each game has its own independent balance history.
- Inactive games remain available in historical reports.
- Deactivation must not delete previous shift records.
- Immediate deactivation requires a final closing balance to be captured before the game is marked inactive.
- Next-shift deactivation excludes the game from shifts starting after the deactivation decision.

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

| Field        | Type      | Description                                                |
| ------------ | --------- | ---------------------------------------------------------- |
| id           | UUID      | Primary key                                                |
| period_start | TIMESTAMP | Business day start (8:00 AM America/Chicago, stored in UTC) |
| period_end   | TIMESTAMP | Business day end (immediately before 8:00 AM next day, UTC) |
| timezone     | VARCHAR   | Configured business time zone (America/Chicago)            |
| status       | VARCHAR   | Open, Closed                                               |
| created_at   | TIMESTAMP | Creation date                                              |

The business day begins at 8:00 AM America/Chicago and ends immediately before 8:00 AM the following day. All timestamps are stored in UTC. Daylight-saving transitions are handled automatically by the IANA time zone identifier.

### 5.9 SHIFT_SESSIONS

Represents an actual shift session assigned to one agent.

| Field                   | Type      | Description                                              |
| ----------------------- | --------- | -------------------------------------------------------- |
| id                      | UUID      | Primary key                                              |
| shift_definition_id     | UUID      | Foreign key to SHIFT_DEFINITIONS                         |
| business_day_id         | UUID      | Foreign key to BUSINESS_DAYS                             |
| assigned_user_id        | UUID      | Assigned agent (exactly one per session)                 |
| previous_shift_id       | UUID      | Previous shift session, if applicable                    |
| sequence_number         | INTEGER   | Shift sequence within the operating period               |
| scheduled_start         | TIMESTAMP | Planned session start (UTC)                              |
| scheduled_end           | TIMESTAMP | Planned session end (UTC)                                |
| actual_opened_at        | TIMESTAMP | Actual opening time (UTC)                                |
| submitted_at            | TIMESTAMP | Submission time (UTC)                                    |
| finalized_at            | TIMESTAMP | Finalization time (UTC)                                  |
| status                  | VARCHAR   | Scheduled, Open, Draft, Submitted, Finalized, Cancelled  |
| cancelled_reason        | TEXT      | Reason for cancellation (nullable, required if Cancelled) |
| replacement_session_id  | UUID      | FK to SHIFT_SESSIONS — links cancelled session to its replacement (nullable) |
| created_at              | TIMESTAMP | Creation date                                            |

**Rules:**

- Each shift session is assigned to exactly one agent. The one-agent-per-session rule is enforced at the application layer.
- The owner configures shift frequency. Multiple sessions per business day using the same shift definition are permitted.
- A new shift cannot inherit balances from an unfinalized previous shift.
- The system must prevent conflicting shift openings and duplicate handovers.
- Finalized shift records must not be overwritten by later shifts.
- When a session is cancelled, `cancelled_reason` must be recorded and a replacement session must be created and linked via `replacement_session_id`.

### 5.10 SHIFT_GAME_BALANCES

Stores each game's opening and closing balance for an actual shift session.

This is one of the most important tables in the application.

| Field                        | Type      | Description                                               |
| ---------------------------- | --------- | --------------------------------------------------------- |
| id                           | UUID      | Primary key                                               |
| shift_session_id             | UUID      | Foreign key to SHIFT_SESSIONS                             |
| game_id                      | UUID      | Foreign key to GAMES                                      |
| opening_balance              | INTEGER   | Inherited or initialized opening balance (whole number)   |
| opening_balance_source_shift_id | UUID   | FK to SHIFT_SESSIONS — the finalized shift that provided this opening balance (nullable for first shift) |
| closing_balance              | INTEGER   | Agent-entered final balance (whole number)                |
| closing_status               | VARCHAR   | Missing, Draft, Submitted, Finalized                      |
| entered_by                   | UUID      | User who entered the closing                              |
| entered_at                   | TIMESTAMP | Entry timestamp                                           |
| finalized_at                 | TIMESTAMP | Finalization timestamp                                    |

**Important constraints:**

- `UNIQUE(shift_session_id, game_id)` — only one balance record per game per shift session.
- Every active game included in the shift must have a submitted closing balance before finalization.
- The next shift's opening balance must come from the previous finalized closing balance, traceable via `opening_balance_source_shift_id`.
- Historical balances must remain preserved.
- Both `opening_balance` and `closing_balance` must be non-negative integers.

### 5.11 VENDOR_ADDITIONS

Stores credit purchased or added from vendors.

| Field                   | Type      | Description                                       |
| ----------------------- | --------- | ------------------------------------------------- |
| id                      | UUID      | Primary key                                       |
| game_id                 | UUID      | Foreign key to GAMES                              |
| shift_session_id        | UUID      | Related shift session                             |
| credit_quantity         | INTEGER   | Credits added (whole number, positive)            |
| occurred_at             | TIMESTAMP | When the addition occurred (UTC)                  |
| recorded_at             | TIMESTAMP | When it was entered into the application (UTC)    |
| reference_note          | TEXT      | Optional reference or explanation                 |
| created_by              | UUID      | User who entered the addition                     |
| is_late_entry           | BOOLEAN   | True if this addition was applied via a late-entry request |
| late_entry_request_id   | UUID      | FK to LATE_VENDOR_ADDITION_REQUESTS (nullable)    |
| status                  | VARCHAR   | Active, Voided                                    |

**Rules:**

- Each addition belongs to one game.
- `credit_quantity` must be a positive whole number.
- Each addition must have a recorded event timestamp.
- Vendor additions are included in the corresponding shift's reconciliation calculation.
- Records must not be silently deleted. Voiding or correcting a recorded addition must be auditable.
- If a vendor addition cannot be recorded before a shift is finalized, the agent must submit a late-entry request (see LATE_VENDOR_ADDITION_REQUESTS). The original finalized shift is preserved. If the request is approved, the addition is applied via the correction workflow with `is_late_entry = true` and `late_entry_request_id` set.

### 5.12 RECONCILIATION_RESULTS

Stores calculated results for each game in each shift.

| Field                    | Type      | Description                                              |
| ------------------------ | --------- | -------------------------------------------------------- |
| id                       | UUID      | Primary key                                              |
| shift_game_balance_id    | UUID      | Foreign key to SHIFT_GAME_BALANCES                       |
| total_vendor_additions   | INTEGER   | Total valid additions for the shift (whole number)       |
| approved_adjustments     | INTEGER   | Net approved balance adjustments (whole number)          |
| expected_closing_balance | INTEGER   | Calculated expected balance, where applicable            |
| actual_closing_balance   | INTEGER   | Submitted closing balance (whole number)                 |
| net_credit_movement      | INTEGER   | Calculated net movement (whole number)                   |
| reconciliation_status    | VARCHAR   | Pending, Matched, Hard Discrepancy, Review Warning, Under Review, Resolved |
| alert_category           | VARCHAR   | NULL if no alert; HARD_DISCREPANCY or REVIEW_WARNING     |
| alert_detail             | TEXT      | Description of the specific discrepancy or warning (nullable) |
| calculated_at            | TIMESTAMP | Calculation timestamp                                    |
| superseded_by_id         | UUID      | FK to RECONCILIATION_RESULTS (self-reference, nullable). Set when this record is replaced by a correction-driven recalculation. NULL means this is the current active record. Declared DEFERRABLE INITIALLY DEFERRED. |

**Versioning constraints:**

- **Partial unique index:** `UNIQUE (shift_game_balance_id) WHERE superseded_by_id IS NULL` — enforces that exactly one active reconciliation result exists per balance record. This is a standard non-deferrable partial unique index.
- **Deferrable FK:** The self-referencing FK on `superseded_by_id` is `DEFERRABLE INITIALLY DEFERRED`. This allows the correction approval transaction to `UPDATE` the existing row (setting `superseded_by_id = newUUID`) before `INSERT`ing the new row, within the same transaction.
- The active reconciliation result for any `shift_game_balance_id` is always the row where `superseded_by_id IS NULL`.

**Core calculation:**

`Net Credit Movement = Opening Balance + Vendor Additions - Closing Balance`

Example:

- Opening balance: 300
- Vendor additions: 0
- Closing balance: 270
- Net credit movement: 30

This means the balance decreased by 30 credits during the period.

It does not prove that 30 credits were sold, redeemed, or paid out individually. Version 1 does not collect those individual customer transactions.

**Alert categories:**

- **Hard Discrepancy:** An objective data issue the system can independently identify. Examples: missing closing balance, mismatched opening balance from previous shift, duplicate vendor entry, unauthorized balance change.
- **Review Warning:** An unusual pattern that may require owner judgment. Examples: net credit movement outside owner-configured thresholds. Review warnings do not automatically block shift finalization.

A net movement alone is not automatically a discrepancy. Only independently identifiable issues should trigger alerts.

### 5.13 CORRECTION_REQUESTS

Stores requests to correct submitted or finalized operational records.

| Field                 | Type      | Description                                                   |
| --------------------- | --------- | ------------------------------------------------------------- |
| id                    | UUID      | Primary key                                                   |
| shift_game_balance_id | UUID      | Related balance record                                        |
| requested_by          | UUID      | Requesting user                                               |
| requested_value       | INTEGER   | Proposed corrected value (whole number)                       |
| request_reason        | TEXT      | Explanation provided by the requesting agent (NOT NULL)       |
| status                | VARCHAR   | Pending, Approved, Rejected                                   |
| reviewed_by           | UUID      | Owner who reviewed the request (nullable until decided)       |
| decision_reason       | TEXT      | Owner's reason for approval or rejection (NOT NULL when decided) |
| reviewed_at                | TIMESTAMP | Review timestamp (nullable until decided)                     |
| preview_version            | UUID      | Token written when the owner generates an impact preview. Nullable until first preview is generated. |
| preview_chain_version      | INTEGER   | The value of `GAMES.balance_chain_version` at the time the preview was generated. Nullable until first preview is generated. |
| preview_generated_at       | TIMESTAMP | Timestamp when the current preview token was written (UTC). Nullable until first preview is generated. |
| preview_approved_version   | UUID      | The `preview_version` token that was active when the owner submitted the approval. Copied from the request body at approval time. Used to validate preview staleness. Nullable until approval is submitted. |
| created_at                 | TIMESTAMP | Request timestamp                                             |

**Rules:**

- `request_reason` is mandatory at submission.
- `decision_reason` is mandatory for both approval and rejection. It must be recorded before the decision is finalized.
- An impact preview must be generated and presented to the owner before the approval decision is confirmed.
- `preview_version` and `preview_chain_version` are written atomically by the preview endpoint using `RETURNING`. The same transaction acquires the game lock to prevent concurrent chain modifications during preview computation.
- At approval, the backend validates that `preview_approved_version` (from the request body) matches `preview_version` on the row, and that `GAMES.balance_chain_version` matches `preview_chain_version`. If either fails, the approval is rejected with `409 PREVIEW_STALE`.
- Original finalized records must remain preserved.

### 5.14 BALANCE_ADJUSTMENTS

Stores approved balance corrections separately from the original balance record.

| Field                 | Type      | Description                                   |
| --------------------- | --------- | --------------------------------------------- |
| id                    | UUID      | Primary key                                   |
| correction_request_id | UUID      | Related correction request                    |
| shift_game_balance_id | UUID      | Related balance record                        |
| previous_value        | INTEGER   | Original value (whole number)                 |
| corrected_value       | INTEGER   | Approved value (whole number)                 |
| approved_by           | UUID      | Approving owner                               |
| approved_at           | TIMESTAMP | Approval timestamp                            |
| reason                | TEXT      | Correction explanation (NOT NULL)             |

**Important constraint:** `UNIQUE (correction_request_id)` — only one adjustment record may exist per correction request. This prevents duplicate adjustment writes if the approval transaction is retried.

The original submitted value must remain recoverable. Corrections must not erase the historical record.

After an adjustment is approved, the system shall perform a controlled recalculation of all affected downstream shift balances and reconciliation results, and mark affected report runs as requiring regeneration.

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

| Field                  | Type      | Description                                                |
| ---------------------- | --------- | ---------------------------------------------------------- |
| id                     | UUID      | Primary key                                                |
| business_day_id        | UUID      | Related operating period, if applicable                    |
| generated_by           | UUID      | User who generated the report                              |
| report_type            | VARCHAR   | Daily, Weekly, Monthly, Game Comparison                    |
| date_range_start       | TIMESTAMP | Report start                                               |
| date_range_end         | TIMESTAMP | Report end                                                 |
| file_format            | VARCHAR   | PDF or XLSX                                                |
| file_path              | VARCHAR   | Server filesystem path to the stored report file (nullable) |
| generated_at           | TIMESTAMP | Generation timestamp                                       |
| status                 | VARCHAR   | Pending, Completed, Failed                                 |
| requires_regeneration  | BOOLEAN   | True if source data has been corrected since generation    |
| invalidated_at         | TIMESTAMP | Timestamp when report was marked as requiring regeneration (nullable) |
| superseded_by_id       | UUID      | FK to REPORT_RUNS — points to the newer version that replaced this report (nullable) |
| generation_claim_token | UUID      | Token held by the active generation worker during regeneration. Written when a worker claims the row. Cleared on completion or expiry. Nullable when no regeneration is in progress. |
| claim_expires_at       | TIMESTAMP | UTC expiry time for the current generation claim. If the current time exceeds this value and generation has not completed, the row is eligible for reclaiming. Nullable when no claim is active. |
| replacement_row_id     | UUID      | FK to REPORT_RUNS — the replacement row being built by the current generation attempt. Nullable when no regeneration is in progress. Set at the same time as `generation_claim_token`. |
| created_by_claim_token | UUID      | For replacement rows only: the `generation_claim_token` of the original row that created this replacement. Used to identify orphaned replacement rows after a claim expires. Nullable for original (non-replacement) rows. |

**Report versioning policy:** When an approved correction causes source data to change, affected reports are marked with `requires_regeneration = true` and `invalidated_at` set. When a report is regenerated, the original record remains preserved and its `superseded_by_id` is set to point to the new version. Original reports are never deleted.

**Artifact path convention:** Each report's artifact file path is derived from that report run's own row UUID. No two rows share the same path. For regeneration, the replacement row's UUID provides its path — a stale or expired worker cannot write to the same location as a newer worker's replacement row.

**Storage and retention:** Report files are stored on the self-hosted server filesystem. The `file_path` column records the location. Online availability: 12 months. Backup retention: 90 days. Access to reports follows role-based permissions. Sensitive reports are owner-only.

### 5.18 APP_SETTINGS

Stores application-level configuration managed by the owner.

| Field                    | Type      | Description                                              |
| ------------------------ | --------- | -------------------------------------------------------- |
| id                       | UUID      | Primary key                                              |
| setting_key              | VARCHAR   | Unique setting identifier                                |
| setting_value            | TEXT      | Configured value                                         |
| description              | TEXT      | Setting explanation                                      |
| updated_by               | UUID      | Owner who last changed this setting                      |
| updated_at               | TIMESTAMP | Last update timestamp                                    |

**Initial required settings:**

| Setting Key                   | Default Value    | Description                                              |
| ----------------------------- | ---------------- | -------------------------------------------------------- |
| `business_day_start_time`     | `08:00`          | Business day start time (local, 24-hour HH:MM)           |
| `business_day_timezone`       | `America/Chicago`| IANA time zone identifier for business-day calculations  |
| `review_warning_threshold_pct`| (TBD by owner)   | Net movement percentage above which a Review Warning is raised |

Only the owner may modify application settings. All changes must be recorded in the audit log.

### 5.19 LATE_VENDOR_ADDITION_REQUESTS

Stores requests to record vendor additions that were missed before a shift was finalized.

| Field             | Type      | Description                                                |
| ----------------- | --------- | ---------------------------------------------------------- |
| id                | UUID      | Primary key                                                |
| game_id           | UUID      | Foreign key to GAMES                                       |
| shift_session_id  | UUID      | Affected finalized shift session                           |
| credit_quantity   | INTEGER   | Requested credit quantity (whole number, positive)         |
| occurred_at       | TIMESTAMP | When the vendor addition originally occurred (UTC)         |
| requested_by      | UUID      | Agent who submitted the request                            |
| request_reason    | TEXT      | Explanation for why the addition was not recorded in time (NOT NULL) |
| status            | VARCHAR   | Pending, Approved, Rejected                                |
| reviewed_by       | UUID      | Owner who reviewed the request (nullable until decided)    |
| decision_reason   | TEXT      | Owner's reason for approval or rejection (NOT NULL when decided) |
| reviewed_at       | TIMESTAMP | Review timestamp (nullable until decided)                  |
| created_at        | TIMESTAMP | Request timestamp                                          |

**Rules:**

- The original finalized shift and its balances must remain unchanged when a late-entry request is submitted.
- `request_reason` is mandatory at submission.
- `decision_reason` is mandatory for both approval and rejection.
- If approved, the addition is applied via the correction workflow. The resulting VENDOR_ADDITIONS record will reference this request via `late_entry_request_id`.
- Affected reconciliation results and reports are recalculated and marked for regeneration after approval.
- All actions are recorded in the audit log.

## 6. Main Business Data Flow

### 6.1 Opening a shift

1. An authorized agent opens an assigned shift.
2. The application identifies the previous finalized shift.
3. It retrieves the previous closing balance for each applicable game.
4. It creates the new shift's opening balance snapshots, recording `opening_balance_source_shift_id` for each game.
5. It records the actual opening timestamp.

If the previous shift is not finalized, the application must not silently use an incomplete balance.

### 6.2 Recording vendor additions

1. The agent selects the game.
2. The agent enters the credit quantity (whole number).
3. The application records the event time and entry time.
4. The addition is associated with the appropriate shift.
5. The addition is included in that game's reconciliation calculation.

### 6.3 Closing a shift

1. The agent enters the final balance for each active game (whole numbers only).
2. The agent may save a draft and edit it.
3. The agent submits the closing.
4. The system validates all required games have submitted balances.
5. The system calculates the net credit movement.
6. The system checks applicable data-integrity conditions and raises hard discrepancies or review warnings as appropriate.
7. The shift is finalized after required checks.
8. Finalized closing balances become the next shift's opening balances.

### 6.4 Correction workflow

1. An agent submits a correction request with a mandatory request reason.
2. The owner reviews the request.
3. The application generates an impact preview showing all affected shift balances, downstream opening balances, reconciliation results, and reports.
4. The owner reviews the impact preview.
5. The owner approves or rejects the request with a mandatory decision reason.
6. If approved, the change is recorded as a separate adjustment record.
7. The application performs a controlled recalculation of all affected downstream records.
8. Affected report runs are marked as requiring regeneration.
9. The audit log records all actions.

Original finalized values are never overwritten. The correction chain is fully traceable.

## 7. Database Integrity and Constraints

The implementation should include:

- Primary keys on all tables.
- Foreign keys for all defined relationships.
- Unique constraints on email, permission keys, role names, and game-per-shift balance combinations (`UNIQUE(shift_session_id, game_id)` on SHIFT_GAME_BALANCES).
- Non-negative integer constraints on all credit balance and quantity columns (`opening_balance >= 0`, `closing_balance >= 0`, `credit_quantity > 0`).
- Integer type enforcement for all credit columns — decimal values must be rejected.
- Valid status values enforced through enums or check constraints.
- Appropriate transaction boundaries for shift finalization, balance handover, correction approval, and recalculation.
- Row-level locking or equivalent concurrency control when opening and finalizing shifts.
- Protection against duplicate shift handovers.
- Referential integrity for historical records.
- No cascading deletion of finalized operational records, corrections, or audit history.
- Finalized record protection enforced at the application layer with mandatory audit logging. Any attempt to directly modify a finalized record without the correction workflow must be blocked and audited.
- `NOT NULL` constraints on `request_reason` and `decision_reason` in CORRECTION_REQUESTS and LATE_VENDOR_ADDITION_REQUESTS.
- `NOT NULL` constraint on `reason` in BALANCE_ADJUSTMENTS.
- `cancelled_reason NOT NULL` when `status = Cancelled` in SHIFT_SESSIONS (enforced at application layer or via check constraint).
- `UNIQUE (correction_request_id)` on BALANCE_ADJUSTMENTS — prevents duplicate adjustment records for the same correction request.
- **RECONCILIATION_RESULTS versioning constraints:**
  - Partial unique index: `UNIQUE (shift_game_balance_id) WHERE superseded_by_id IS NULL` — only one active reconciliation result per balance record.
  - Deferrable self-referencing FK: `superseded_by_id REFERENCES RECONCILIATION_RESULTS(id) DEFERRABLE INITIALLY DEFERRED` — allows UPDATE-before-INSERT within the same transaction.
- **GAMES.balance_chain_version** must be incremented (not set directly) by every transaction that modifies a game's balance chain. Applications must use `balance_chain_version = balance_chain_version + 1` and not overwrite with a fixed value.
- **REPORT_RUNS claim token constraints:** `generation_claim_token` and `claim_expires_at` are set together atomically. They must be cleared (set to NULL) on completion or expiry. `replacement_row_id` and `created_by_claim_token` together must be consistent: if either is set on a row, both must be set.

## 8. Indexing Strategy

Initial indexes should support the most common application queries:

| Table                          | Suggested Index                             |
| ------------------------------ | ------------------------------------------- |
| USERS                          | Unique index on email                       |
| SHIFT_SESSIONS                 | business_day_id, status                     |
| SHIFT_SESSIONS                 | assigned_user_id, actual_opened_at          |
| SHIFT_SESSIONS                 | replacement_session_id                      |
| SHIFT_GAME_BALANCES            | shift_session_id, game_id (unique)          |
| SHIFT_GAME_BALANCES            | opening_balance_source_shift_id             |
| VENDOR_ADDITIONS               | game_id, occurred_at                        |
| VENDOR_ADDITIONS               | shift_session_id                            |
| VENDOR_ADDITIONS               | late_entry_request_id                       |
| LATE_VENDOR_ADDITION_REQUESTS  | shift_session_id, game_id                   |
| LATE_VENDOR_ADDITION_REQUESTS  | status, created_at                          |
| RECONCILIATION_RESULTS         | shift_game_balance_id                       |
| RECONCILIATION_RESULTS         | reconciliation_status, alert_category       |
| RECONCILIATION_RESULTS         | Partial unique index: (shift_game_balance_id) WHERE superseded_by_id IS NULL |
| RECONCILIATION_RESULTS         | superseded_by_id (for version chain traversal) |
| CORRECTION_REQUESTS            | status, created_at                          |
| CORRECTION_REQUESTS            | preview_version (for token lookup at approval validation) |
| AUDIT_LOGS                     | actor_user_id, created_at                   |
| AUDIT_LOGS                     | entity_type, entity_id                      |
| NOTIFICATIONS                  | user_id, is_read, created_at                |
| REPORT_RUNS                    | report_type, generated_at                   |
| REPORT_RUNS                    | requires_regeneration                       |
| REPORT_RUNS                    | superseded_by_id                            |
| REPORT_RUNS                    | generation_claim_token (for claim validation and orphaned-row queries) |
| REPORT_RUNS                    | created_by_claim_token (for orphaned replacement row identification) |
| REPORT_RUNS                    | claim_expires_at WHERE generation_claim_token IS NOT NULL (for lease expiry queries) |
| APP_SETTINGS                   | Unique index on setting_key                 |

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
| Historical recalculation audit trail   | Dedicated recalculation event log table (deferred — requires correction architecture approval) |

Vendor rates and payment schedules must support game-specific configurations and historical rate changes. They should not be introduced into Version 1 calculations until their requirements are agreed.

## 11. Resolved Design Decisions

All decisions originally listed as open have been reviewed and approved by the Product Owner.

| Decision | Resolution | Status |
|---|---|---|
| Credit precision | Credits are whole numbers only. All balance and quantity columns use `INTEGER`. Decimal values are rejected at the application layer. | RESOLVED |
| Business-day boundary | Business day begins at 8:00 AM America/Chicago and ends immediately before 8:00 AM the following day. All timestamps stored in UTC. Daylight-saving handled automatically by IANA time zone. | RESOLVED |
| Vendor additions after closing | Agents submit a LATE_VENDOR_ADDITION_REQUESTS record. Owner approves or rejects with a mandatory decision reason. Original finalized shift is preserved. If approved, addition is applied via the correction workflow. | RESOLVED |
| Game activation and deactivation | Immediate deactivation requires a final closing balance. Next-shift deactivation excludes the game from subsequent shifts. Owner chooses the mode. Historical records preserved under both options. | RESOLVED |
| Discrepancy definition | Two alert categories: Hard Discrepancy (objective data issues) and Review Warning (unusual patterns, owner-configurable thresholds). Net movement alone is not automatically a discrepancy. | RESOLVED |
| Shift concurrency | Each shift session is assigned to exactly one agent. The one-agent rule is enforced at the application layer. The owner configures shift frequency. Multiple sessions per business day using the same shift definition are permitted. | RESOLVED |
| Correction approval transaction protocol (N-1) | `BEGIN` → `SET LOCAL lock_timeout = '10s'` → `SELECT GAMES FOR UPDATE` (ascending UUID order) → `SELECT CORRECTION_REQUESTS FOR UPDATE` → validate → write → recalculate or enqueue → `COMMIT`. | RESOLVED |
| Effective balance calculation (N-2) | `effective_closing = closing_balance + SUM(corrected_value − previous_value)` over approved `BALANCE_ADJUSTMENTS`. `SHIFT_GAME_BALANCES` never modified. `GAMES.balance_chain_version` incremented by every chain-modifying transaction. | RESOLVED |
| Preview consistency mechanism (N-3) | Preview endpoint is `POST`. Game lock + correction request lock under `READ COMMITTED`. `preview_version`, `preview_chain_version`, `preview_generated_at` written atomically. Approval validates both tokens under game lock; `409 PREVIEW_STALE` on mismatch. | RESOLVED |
| Reconciliation record versioning (N-4) | `UPDATE` old row (set `superseded_by_id = newUUID`) before `INSERT` new row. Partial unique index on `(shift_game_balance_id) WHERE superseded_by_id IS NULL`. Deferrable FK on `superseded_by_id`. Active row = `superseded_by_id IS NULL`. | RESOLVED |
| Report generation lifecycle (N-5) | Claim token + lease expiration on original row. Unique artifact path per replacement row UUID. Replacement row records `created_by_claim_token`. Atomic dual-row completion conditional on claim token. Orphaned-row maintenance. | RESOLVED |
| Lock ordering (N-6) | Game locks acquired in ascending `game_id` UUID order in all balance chain transactions. | RESOLVED |
| Approval idempotency (N-7) | Already-Approved → `200 alreadyProcessed: true`. Already-Rejected → `409 ALREADY_REJECTED`. | RESOLVED |
| Synchronous chain limit (N-8) | Pre-go-live benchmark establishes synchronous limit. Within limit: synchronous recalculation. Beyond limit: async queue. Specific limit pending benchmark. | RESOLVED |

## 12. Version 1 Database Acceptance Criteria

The database design will be ready for implementation review when:

- [ ] Multiple games can be stored independently.
- [ ] Users can be assigned custom roles and permissions.
- [ ] Shift definitions and actual shift sessions are separate.
- [ ] Every shift can store opening and closing balances (integers) for each applicable game.
- [ ] `UNIQUE(shift_session_id, game_id)` constraint is enforced on SHIFT_GAME_BALANCES.
- [ ] `opening_balance_source_shift_id` correctly traces each opening balance to its source finalized shift.
- [ ] Vendor additions are separately recorded and associated with a game as integers.
- [ ] Net credit movement is calculated accurately using integer arithmetic.
- [ ] Finalized closing balances can be inherited by the next shift.
- [ ] Unfinalized shifts cannot silently transfer balances.
- [ ] Late vendor addition requests are handled without modifying the original finalized shift.
- [ ] Correction requests and approvals preserve the original values.
- [ ] `request_reason` and `decision_reason` are enforced as NOT NULL at the appropriate stages.
- [ ] Impact preview is generated before correction approval.
- [ ] Controlled recalculation updates affected downstream records correctly.
- [ ] Affected report runs are marked for regeneration after approved corrections.
- [ ] Report versioning via `superseded_by_id` is implemented and original reports are preserved.
- [ ] APP_SETTINGS stores business_day_start_time and business_day_timezone.
- [ ] Important actions are recorded in audit history.
- [ ] Historical data remains available when users or games are deactivated.
- [ ] Database constraints and transactions protect critical operations.
- [ ] `GAMES.balance_chain_version` column exists, defaults to 0, and is incremented by every balance-chain-modifying transaction.
- [ ] `RECONCILIATION_RESULTS.superseded_by_id` column exists; partial unique index `(shift_game_balance_id) WHERE superseded_by_id IS NULL` is in place; self-referencing FK is `DEFERRABLE INITIALLY DEFERRED`.
- [ ] `CORRECTION_REQUESTS` has `preview_version`, `preview_chain_version`, `preview_generated_at`, and `preview_approved_version` columns.
- [ ] `BALANCE_ADJUSTMENTS` has `UNIQUE (correction_request_id)` constraint.
- [ ] `REPORT_RUNS` has `generation_claim_token`, `claim_expires_at`, `replacement_row_id`, and `created_by_claim_token` columns.
- [ ] Report artifact file paths are derived from each row's UUID; no two rows share a path.
- [ ] Correction approval transaction acquires game locks in ascending UUID order.
- [ ] Preview endpoint (`POST`) writes preview token atomically and returns it in the response.
- [ ] Approval endpoint validates `preview_version` and `balance_chain_version` before writing.

---

**Document status:** Version 1.2 — All approved decisions incorporated through N-8. The entities and relationships provide an implementation foundation. The schema is ready for architecture review before implementation begins.
