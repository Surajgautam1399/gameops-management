# Document 01 — System Architecture

**Project:** GameOps Management System  
**Document ID:** ARCH-001  
**Version:** 1.4 — Full Technology Stack Approved; Phase 1 Plan Prepared  
**Status:** Approved for Implementation Planning — All technology decisions resolved; awaiting PO authorization to begin Phase 1  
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

## 2. Technology Stack

| Layer | Technology | Approval status |
|---|---|---|
| Frontend | Next.js (App Router) and React | **PO-Approved** |
| Language | TypeScript | **PO-Approved** |
| Backend | Node.js (via Next.js Route Handlers / Server Actions) | **PO-Approved** |
| Database | PostgreSQL | **PO-Approved** |
| ORM | Prisma | **PO-Approved** |
| Styling | Tailwind CSS | **PO-Approved** |
| Charts | Recharts | **PO-Approved** |
| Authentication | Better Auth v1.7 (install target: v1.7.30 or latest v1.7.x patch) | **PO-Approved** |
| Email delivery | Resend (transactional only: account verification, password reset, security notifications) | **PO-Approved** |
| Testing | Vitest | **PO-Approved** |
| UI automation | Playwright | **PO-Approved** |
| Containers | Docker Compose | **PO-Approved** |
| Version control | Git and GitHub | **PO-Approved** |
| Private network | Tailscale or WireGuard | **PO-Approved** |

**Architecture direction (approved):** One unified Next.js application handles both frontend and backend. React Server Components and Client Components are used in the presentation layer. Next.js Route Handlers and Server Actions serve as the API layer. All business logic resides in backend-only service modules; frontend components must not implement business rules or access the database directly.

**Version notes:** Next.js 16 (current stable: 16.5.1) replaces `middleware.ts` with `proxy.ts` (the exported function is renamed from `middleware` to `proxy`; `middleware.ts` is deprecated and will be removed in a future version). Prisma 7 (current stable: 7.10.1) is approved; Prisma 8 is in release-candidate status and is not yet used. Better Auth v1.7.30 is the current installation target; verify the latest v1.7.x patch before installing.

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

The detailed concurrency handling, effective balance calculation, preview consistency, reconciliation record versioning, report generation lifecycle, and synchronous recalculation limit are specified in Sections 7.3 through 7.8.

### 7.3 Correction Approval Transaction Protocol

The correction approval transaction must follow this exact sequence:

1. `BEGIN` — start the transaction (READ COMMITTED isolation; game locks provide consistency within the transaction).
2. `SET LOCAL lock_timeout = '10s'` — scope the lock timeout to this transaction. If a required game lock is held by another transaction for more than 10 seconds, PostgreSQL automatically rolls back the current transaction.
3. `SELECT ... FROM GAMES WHERE id IN (...) FOR UPDATE` — acquire an exclusive row lock on every affected game record. When multiple games are involved, locks must be acquired in **ascending `game_id` UUID order** to prevent deadlocks (see Section 7.3, lock ordering rule).
4. `SELECT ... FROM CORRECTION_REQUESTS WHERE id = ? FOR UPDATE` — lock the correction request row to prevent concurrent approvals of the same request.
5. **Validate:** confirm the correction request `status` is still `Pending`; confirm `preview_approved_version` matches the current `preview_version` on the correction request row (preview staleness check — see Section 7.5).
6. **Write:** insert the `BALANCE_ADJUSTMENTS` record; update `CORRECTION_REQUESTS.status` to `Approved`; write audit records.
7. **Recalculate:** if the downstream chain is within the synchronous limit (see Section 7.8), perform controlled recalculation within this transaction. Otherwise enqueue for asynchronous processing.
8. `COMMIT`

**Lock timeout behavior:** If `lock_timeout` is reached, PostgreSQL rolls back the transaction automatically. The endpoint catches this error and returns `503 Service Unavailable` with a `Retry-After` hint.

**Lock ordering rule:** All balance chain operations that acquire game locks must do so in ascending `game_id` UUID order. This applies to correction approval, shift finalization, and any other multi-game transaction. Consistent ordering eliminates the deadlock risk when two transactions target overlapping sets of games.

### 7.4 Effective Balance Calculation

Approving a correction does not modify the original `SHIFT_GAME_BALANCES` record. The original `closing_balance` column is permanently preserved.

The effective closing balance for a given shift balance record is derived at calculation time:

```
effective_closing = closing_balance
                  + SUM(corrected_value − previous_value)
                    FOR all approved BALANCE_ADJUSTMENTS
                    WHERE shift_game_balance_id = <target id>
```

This effective value is used as the base for:

- Recalculating `net_credit_movement` in `RECONCILIATION_RESULTS`.
- Propagating corrected opening balances to downstream shifts (traced via `opening_balance_source_shift_id`).

**Balance chain version:** `GAMES.balance_chain_version` is an integer counter that is incremented by every transaction that modifies the balance chain for that game — including shift finalization, correction approval, and cancellation/replacement operations that affect balances. This counter is the mechanism for preview staleness detection (Section 7.5).

### 7.5 Correction Impact Preview Consistency

The preview endpoint must guarantee that the owner sees a consistent picture of the correction's downstream effects, even when another correction on the same game is submitted concurrently.

**Protocol:**

1. The preview is requested via `POST` (not `GET`) because the operation writes a preview token to the database.
2. The backend acquires the game lock (`SELECT FROM GAMES FOR UPDATE`) and the correction request row lock (`SELECT FROM CORRECTION_REQUESTS FOR UPDATE`), using `READ COMMITTED` isolation. The game lock prevents any concurrent balance chain modification from proceeding while the preview is being computed; `READ COMMITTED` avoids the serialization failures that `REPEATABLE READ` would produce under concurrent row updates (PostgreSQL raises `SQLSTATE 40001` on concurrent updates under `REPEATABLE READ`).
3. The backend reads the current balance chain under those locks and computes the full preview: affected shift balances, downstream opening balances, reconciliation results, and report runs.
4. The backend writes `preview_version` (a new UUID), `preview_chain_version` (the current `GAMES.balance_chain_version`), and `preview_generated_at` to the `CORRECTION_REQUESTS` row atomically, using `RETURNING` to retrieve the written values.
5. The response returns `previewVersion` and `previewGeneratedAt`. The frontend must pass `previewVersion` back in the approval request body.

**At approval time:**

- The backend re-acquires the game lock (Step 3 of Section 7.3).
- It validates that the correction request's `preview_version` matches the `previewVersion` submitted by the owner, **and** that `GAMES.balance_chain_version` matches `preview_chain_version` stored on the correction request.
- If either does not match, the approval is rejected with `409 PREVIEW_STALE`. The owner must refresh the preview before approving.

This design guarantees that the owner approves based on a preview that reflects the current state of the balance chain.

### 7.6 Reconciliation Record Versioning

When a correction changes source data, the existing `RECONCILIATION_RESULTS` record is not overwritten. A new active record is created and the old record is marked as superseded.

**Protocol (all steps within the same transaction):**

1. Pre-generate a new UUID for the replacement row application-side (before entering the transaction).
2. `UPDATE RECONCILIATION_RESULTS SET superseded_by_id = <newUUID> WHERE id = <existingId>` — mark the existing row as superseded. This runs **before** the INSERT.
3. `INSERT INTO RECONCILIATION_RESULTS (id = <newUUID>, ...)` — create the new active row.
4. `COMMIT` — the self-referencing foreign key on `superseded_by_id` is declared `DEFERRABLE INITIALLY DEFERRED`, so PostgreSQL checks it at commit time, after the INSERT has completed successfully.

**Constraints:**

- **Partial unique index:** `UNIQUE (shift_game_balance_id) WHERE superseded_by_id IS NULL` — enforces that only one active reconciliation result exists per balance record at any time. This is a standard non-deferrable partial unique index; PostgreSQL supports this combination.
- **Deferrable FK:** The self-referencing foreign key `RECONCILIATION_RESULTS.superseded_by_id → RECONCILIATION_RESULTS.id` is declared `DEFERRABLE INITIALLY DEFERRED`. PostgreSQL supports deferrable constraints on regular foreign keys (not on partial unique indexes). Deferring the FK check allows the UPDATE to reference the not-yet-inserted replacement row within the same transaction.

The active reconciliation result for any balance record is always the row where `superseded_by_id IS NULL`.

### 7.7 Report Generation Lifecycle

When a report regeneration is triggered by an approved correction:

1. **Claim:** The backend claims the original `REPORT_RUNS` row by writing `generation_claim_token` (a new UUID) and `claim_expires_at` (current time + configured lease duration) in an atomic update. This write is conditional: it proceeds only if the row is not already in a `Generating` state with a valid (non-expired) claim token.

2. **Create replacement row:** The backend inserts a new `REPORT_RUNS` row for the replacement report. This row has its own unique UUID. The artifact file path is derived from the **replacement row's UUID** — not a shared or predictable path. No two generation workers can write to the same artifact path.

3. **Record provenance:** The replacement row's `created_by_claim_token` column records the claim token from Step 1. This links the replacement row to the specific generation attempt that created it.

4. **Generate:** The worker generates the report to its uniquely-pathed temp file.

5. **Atomic completion:** When generation finishes, the backend atomically updates both rows in a single transaction:
   - Marks the original row as superseded (sets `superseded_by_id = <replacementId>`, clears the claim token).
   - Marks the replacement row as `Completed` and sets its `file_path`.
   - This write is conditional on the original row's `generation_claim_token` still matching the worker's token. If the token does not match, the worker's claim has been superseded; the worker discards its temp file and exits without writing.

6. **Lease expiration and recovery:** If a worker's claim expires before it completes, the original row (with an expired `claim_expires_at`) becomes eligible for reclaiming by a new worker. A maintenance process identifies orphaned replacement rows — those whose `created_by_claim_token` matches a claim token that has expired and been replaced — and deletes the orphaned row and its associated temp file.

**Key safety properties:**
- Stale workers cannot overwrite a completed report (token mismatch check at step 5).
- Stale workers cannot write to the path of a new worker's artifact (unique UUID-based paths).
- Abandoned generation attempts are cleaned up without manual intervention.

### 7.8 Synchronous Recalculation Limit

Controlled recalculation is performed synchronously within the correction approval transaction when the downstream chain is short. For longer chains, synchronous recalculation would hold game locks for an unacceptable duration and must be deferred to an asynchronous queue.

**Benchmark requirement:** A pre-go-live performance benchmark must establish the maximum number of downstream shift records that can be recalculated within an acceptable synchronous response time. The target is approximately 3 seconds of total recalculation time. The benchmark-derived count becomes the **synchronous chain limit**.

**Runtime behavior:**

- If the correction's downstream chain is within the synchronous limit: recalculation completes within the approval transaction, and the response confirms full completion.
- If the chain exceeds the synchronous limit: the approval transaction completes immediately (correction is recorded as approved, game lock released), and recalculation is enqueued for asynchronous processing. The response indicates that recalculation is in progress. The owner receives a notification when asynchronous recalculation finishes.

The specific synchronous limit value and the 3-second target are both pending confirmation from the pre-go-live benchmark. This benchmark must be conducted on representative production-scale data before go-live.

---

## 8. Security Architecture

### 8.1 Authentication

**Selected library:** Better Auth v1.7 (verify latest v1.7.x patch before installing).

**Configuration requirements:**

- Better Auth is initialized in a single server-only module (`lib/auth.ts`). Authentication secrets and server-only auth logic must never be imported into Client Components.
- Route Handlers at `app/api/auth/[...all]/route.ts` expose Better Auth's HTTP endpoints to the application via `toNextJsHandler(auth.handler)`.
- In Next.js 16, session checking and unapproved-user redirection is implemented in `proxy.ts` (not `middleware.ts`, which is deprecated in Next.js 16). The exported function is named `proxy`. `proxy.ts` runs on the Node.js runtime.
- `proxy.ts` enforces basic session presence and account status checks only. It is **not** the authorization boundary for protected operations.
- Every protected Server Action and Route Handler must independently verify the authenticated session, the user's approval and active-account status, and the required GameOps permission. `proxy.ts` and client-side route checks are not sufficient as standalone authorization.

**Identity and credentials:**

- Email and password registration and login via Better Auth's `emailAndPassword` plugin.
- Password hashing with scrypt (Node.js built-in, configured by Better Auth). Passwords must never be stored in plaintext.
- Email verification is required before an account can proceed to the owner-approval step. Better Auth's built-in verification flow is used; the application supplies the email transport callback.
- Password reset and account recovery via Better Auth's built-in flow; application supplies the email transport callback.
- Login rate limiting via Better Auth's built-in rate limiter (default: 3 attempts per 10 seconds per IP on the sign-in endpoint). Configuration should be reviewed and adjusted during implementation if stricter limits are warranted.
- Brute-force protection via the same rate-limiting mechanism.

**Two-factor authentication:**

- Optional TOTP-based 2FA is included in the authentication implementation phase. It is not mandatory for all users unless the Product Owner changes that requirement.
- The Better Auth two-factor plugin (part of the core package — no separate install) provides TOTP, backup/recovery codes, and account recovery flows.
- Test scenarios must cover: enrollment, verification, recovery via backup code, 2FA disabling, and lost-device recovery.

**Post-registration approval workflow:**

- Registration requires email verification. A verified account does not automatically gain access to business data.
- After email verification, the account enters a pending-approval state. The owner must explicitly approve the account before business data access is granted.
- Better Auth's before-hook on sign-in is used to block accounts not in `APPROVED` status. Users in `PENDING`, `REJECTED`, or `SUSPENDED` states are denied a session.
- Owner approval and all account-status changes are recorded in the audit log.

**Authentication event auditability:**

- All significant authentication events must be recorded: registration, email verification, login, logout, failed login attempts, password reset, 2FA enrollment/disabling, owner approval and rejection, account suspension.
- These are recorded via Better Auth's after-hooks or directly in the application's audit logging layer.

### 8.2 Authorization

The GameOps ROLES, PERMISSIONS, USER_ROLES, and ROLE_PERMISSIONS tables are the authoritative RBAC store. Better Auth's RBAC plugin must **not** be used; it would create a competing RBAC system separate from the application's data model.

Authorization is enforced as follows:

- Every protected Server Action and Route Handler calls a shared `requirePermission(session, permissionKey)` utility that: (1) verifies session validity, (2) verifies `approvalStatus === APPROVED` and `isActive === true`, (3) queries the user's effective permissions from the GameOps RBAC tables, and (4) returns an authorization error if the required permission is not held.
- Client-side route protection (hidden buttons, conditional rendering) is a UX feature only and must never be treated as a security control.
- Owner-only operations (correction approval, late-entry approval, shift cancellation, settings updates) are enforced at the server layer regardless of what the client presents.

### 8.3 Session Security

**Session strategy:** Database-backed sessions (not JWT). Database sessions support server-side revocation.

**Session lifetime:** 30-minute inactivity timeout. Configured via Better Auth's `expiresIn: 1800` and `updateAge: 300` (session refreshed on activity within the renewal window). A session with no activity for 30 minutes expires and requires re-authentication.

**Session revocation:** Supported via Better Auth's `revokeSessions()` (all devices), `revokeOtherSessions()`, and `revokeSession(token)`. Revocation is effective immediately because sessions are database-backed.

**Cookie caching:** `cookieCache` must remain disabled. Enabling it would allow revoked sessions to persist on other devices until the cache cookie expires, undermining session revocation guarantees.

**Cookie flags:** HTTP-only, Secure, and appropriate SameSite settings are enforced by Better Auth in production by default.

**CSRF protection:** Better Auth uses SameSite cookies as the primary CSRF mitigation. CSRF protection behavior for Next.js Route Handlers and Server Actions must be verified during implementation to confirm it covers both surfaces completely.

**Session test coverage must include:** inactivity expiration, active-session renewal, logout (single device), revocation (all devices), and concurrent session behavior.

### 8.4 Email Delivery

**Selected provider:** Resend (transactional email only).

**Approved email use cases:**
1. Account email verification links.
2. Password-reset links.
3. Important account-security notifications (password changed, 2FA enrolled/disabled, account suspended).
4. Future operational notifications (shift alerts, correction decisions) only if separately approved by the Product Owner.

**Implementation requirements:**
- Resend is integrated server-side only via its Node.js SDK. Email sending must never be triggered from Client Components.
- The Resend API key is stored exclusively in environment variables. It must never be committed to version control, logged, or exposed in client-facing code.
- Separate API keys are used for development and production environments.
- The sending domain must be verified with Resend and DNS records configured: SPF, DKIM, and DMARC.
- Verification and password-reset links must use secure, single-use, expiring tokens. Tokens must not be reusable after the first use or after expiry.
- Delivery failures must be handled gracefully with appropriate retry behavior. Permanent failures (invalid address, bounce) must be surfaced for operator awareness.
- Email sending operations must be logged (recipient, type, timestamp, status) without logging token values or sensitive message contents.
- The Resend integration must be encapsulated behind a reusable `EmailService` interface (`lib/email.ts` or equivalent), so the sending provider can be replaced without changes to calling code.

### 8.6 Network Security

**Confirmed access model:**

- **Public HTTPS portal:** Registration and login are accessible over the public internet via HTTPS.
- **Private VPN:** Administrative access uses Tailscale or WireGuard for private-network restrictions. This is the confirmed direction; the final network topology details require a security review before implementation.
- PostgreSQL is not exposed directly to the public internet.
- Secure communication between application services.

### 8.7 Audit Logging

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
| Recalculation failure mid-process | Inconsistent downstream records | Transaction boundaries; game lock with 10s timeout; automatic rollback on lock timeout; async queue for chains exceeding the synchronous limit |
| Concurrent report generation | Duplicate or corrupted report artifacts | Claim token + lease expiration on original row; unique artifact paths derived from replacement row UUID; atomic dual-row completion conditional on claim token; orphaned-row maintenance process |
| Preview approved after balance chain changes | Owner approves based on stale impact data | preview_chain_version validated against GAMES.balance_chain_version at approval; 409 PREVIEW_STALE forces preview refresh |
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
| Framework and runtime | **Next.js (App Router) + React + Node.js + TypeScript.** One unified application. Route Handlers and Server Actions as the API layer. Business logic in backend-only service modules. Frontend components must not implement business rules or access the database directly. Current stable: Next.js 16.5.1. |
| ORM and database | **Prisma 7** (current stable: 7.10.1) with **PostgreSQL**. Prisma 8 is in release-candidate status and is not used. Version will be pinned; upgrade to Prisma 8 requires PO decision after stable release. |
| Authentication library | **Better Auth v1.7** (install target: v1.7.30 or latest v1.7.x patch — verify before install). Database-backed sessions. No JWT. No `cookieCache`. Better Auth RBAC plugin not used; GameOps RBAC tables remain authoritative. |
| Optional TOTP 2FA | **Included in the authentication implementation phase** using Better Auth's two-factor plugin (core package, no separate install). TOTP + backup codes. Not mandatory for all users. |
| Email delivery provider | **Resend.** Transactional email only: account verification, password reset, account-security notifications. Future operational notifications require separate PO approval. API key in environment variables only. EmailService interface encapsulates provider. |
| Correction approval transaction protocol (N-1) | `BEGIN` → `SET LOCAL lock_timeout = '10s'` → `SELECT GAMES FOR UPDATE` (ascending `game_id` UUID order) → `SELECT CORRECTION_REQUESTS FOR UPDATE` → validate → write → recalculate or enqueue → `COMMIT`. Lock timeout triggers automatic rollback; endpoint returns 503 with `Retry-After`. |
| Effective balance calculation (N-2) | `effective_closing = closing_balance + SUM(corrected_value − previous_value)` over approved `BALANCE_ADJUSTMENTS`. `SHIFT_GAME_BALANCES` records are never modified. `GAMES.balance_chain_version` is incremented by every chain-modifying transaction. |
| Preview consistency via game lock (N-3) | Preview endpoint is `POST`. Backend acquires game lock + correction request row lock under `READ COMMITTED`. Writes `preview_version` (UUID), `preview_chain_version`, and `preview_generated_at` to `CORRECTION_REQUESTS` atomically. At approval, validates both `preview_version` and `preview_chain_version` under the game lock before proceeding; `409 PREVIEW_STALE` if either does not match. |
| Reconciliation record versioning (N-4) | `UPDATE` old row (set `superseded_by_id = newUUID`) **before** `INSERT` new row within the same transaction. Partial unique index on `(shift_game_balance_id) WHERE superseded_by_id IS NULL`. Self-referencing FK on `superseded_by_id` declared `DEFERRABLE INITIALLY DEFERRED`. Active row is the one with `superseded_by_id IS NULL`. |
| Report generation lifecycle (N-5) | Claim token (UUID) + lease expiration on original `REPORT_RUNS` row during regeneration. Unique artifact path per replacement row UUID. Replacement row records `created_by_claim_token`. Atomic dual-row completion conditional on claim token still matching. Orphaned replacement rows and temp files cleaned up by maintenance process. |
| Lock ordering for balance chain operations (N-6) | All balance chain transactions acquire game locks in ascending `game_id` UUID order. Applies to correction approval, shift finalization, and any other multi-game transaction. Prevents deadlocks when two transactions affect overlapping game sets. |
| Approval idempotency (N-7) | Submitting an approval request for an already-approved correction returns `200` with `alreadyProcessed: true`. Submitting an approval request for an already-rejected correction returns `409 ALREADY_REJECTED`. |
| Synchronous chain limit (N-8) | Pre-go-live benchmark establishes the maximum downstream chain length processable within approximately 3 seconds. Chains within the limit are recalculated synchronously within the approval transaction. Chains beyond the limit are queued for asynchronous processing. Specific limit and 3-second target are pending benchmark confirmation. |

### 14.2 Open Technical Decisions

The following items require resolution before or during implementation. They are technical design questions, not new Product Owner decisions.

| Item | Why It Remains Open |
|---|---|
| Implementation authorization | Phase 1 plan prepared and awaiting explicit Product Owner authorization. No scaffold commands, package installations, or application source files may be created until PO authorizes Phase 1. |
| Cross-business-day shift edge cases | Opening time determines business day (confirmed); specific implementation edge cases need specification |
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
- Resolve or document all open technical decisions in Section 14.2.
- Produce architecture decision records.
- Present recommendations to the Product Owner.

The Product Owner must approve significant architectural and business-rule changes before implementation.

---

## 16. Document Status

**Version 1.4** — All technology decisions are now resolved. The complete approved stack is recorded in Section 2. Resend is approved as the transactional email delivery provider (Section 8.4). The full authentication architecture — including Better Auth v1.7, Next.js 16 `proxy.ts` convention, database sessions, GameOps RBAC as the sole permission authority, optional TOTP, and the owner approval workflow — is specified in Sections 8.1–8.3. The Phase 1 implementation plan is in `docs/planning/07-phase1-implementation-plan.md`. Implementation remains on hold pending explicit Product Owner authorization to begin Phase 1.

**Pending pre-go-live (not blocking Phase 1):** Synchronous chain limit benchmark (N-8), lease duration threshold, and 3-second recalculation target require confirmation from the pre-go-live performance benchmark. The resolved decisions in Section 14.1 are confirmed and must not be reopened without Product Owner review.

Sections 7.3 through 7.8 specify the correction approval transaction protocol, effective balance calculation, preview consistency, reconciliation record versioning, report generation lifecycle, and synchronous recalculation limit. These sections represent approved architecture and are ready for implementation planning.

The open items in Section 14.2 are technical implementation questions. They must be resolved by the System Architect before development begins on their respective modules.

**Pending pre-go-live:** The synchronous chain limit (N-8) and lease duration threshold (N-7 — abandoned generation threshold) require confirmation from the pre-go-live performance benchmark before those specific constants are finalized.
