04_API_SPECIFICATION.md

# DOCUMENT 04 — API DESIGN AND BACKEND CONTRACT

**Project:** Multi-Game Credit and Shift Management System  
**Document:** API Design and Backend Contract  
**Version:** 1.2 — Correction Concurrency, Preview Consistency, and Report Generation Lifecycle Incorporated  
**Status:** Draft for technical review — Aligned with SRS v1.1, DB Design v1.2, Architecture v1.2  
**Related documents:** PRD, System Architecture v1.2, SRS v1.1, Database Design v1.2

---

## 1. Purpose

This document defines the API contract between the frontend application and backend services.

It establishes:
- API structure and naming conventions.
- Authentication and authorization requirements.
- Request and response formats.
- Endpoint responsibilities.
- Validation and error handling.
- Business rules enforced by the backend.
- Security requirements.
- API testing requirements.

The backend is responsible for enforcing business rules. The frontend must never be trusted as the sole source of validation or authorization.

## 2. Proposed API Architecture

**API style:** REST  
**Data format:** JSON  
**Base URL:** `/api/v1`  
**Authentication:** Secure session-based authentication or an equivalent approved authentication mechanism  
**Authorization:** Role-based access control (RBAC)

Example:

`https://your-domain.com/api/v1/games`

All protected endpoints require a valid authenticated session and appropriate permissions.

## 3. Standard Request and Response Format

### 3.1 Successful response

```json
{
  "success": true,
  "data": {
    "id": "example-uuid",
    "status": "active"
  },
  "message": "Operation completed successfully"
}
```

### 3.2 Error response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The submitted information is invalid",
    "details": [
      {
        "field": "closingBalance",
        "message": "A whole-number credit balance is required"
      }
    ]
  }
}
```

### 3.3 Common HTTP status codes

| Status | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Resource created |
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Permission denied |
| 404 | Resource not found |
| 409 | Conflict with current system state |
| 422 | Business rule validation failed |
| 429 | Too many requests |
| 500 | Unexpected server error |

### 3.4 Pagination

All list endpoints support page/offset pagination via query parameters.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `page` | integer | 1 | Page number, 1-indexed |
| `limit` | integer | 25 | Results per page (maximum 100 for Version 1; backend may lower this per endpoint based on performance testing) |

Paginated responses include a `pagination` object alongside `data`:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 25,
    "total": 143,
    "totalPages": 6
  }
}
```

### 3.5 Timestamps and Time Zone

All request and response timestamps use **UTC** in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ`.

Business-day boundary calculations and display use the **America/Chicago** time zone, following daylight-saving transitions automatically. When submitting `occurredAt` or date range parameters in requests, always use UTC. The backend applies America/Chicago for all business-day boundary determinations.

Date range filter parameters (e.g., `dateFrom`, `dateTo`) are interpreted as America/Chicago local dates unless otherwise noted.

## 4. Authentication APIs

### 4.1 Register

`POST /api/v1/auth/register`

Purpose: Allow a person to request access.

Example request:

```json
{
  "fullName": "Alex Smith",
  "email": "alex@example.com",
  "password": "example-password"
}
```

Expected behavior:
- Validate registration details.
- Create an unapproved account.
- Send an email verification link.
- Do not grant business-data access.
- Require owner approval after email verification.

### 4.2 Verify email

`POST /api/v1/auth/verify-email`

Purpose: Verify the user's email address using a secure, single-use verification token.

### 4.3 Login

`POST /api/v1/auth/login`

Purpose: Authenticate a registered user.

Expected behavior:
- Verify credentials.
- Confirm email verification.
- Confirm owner approval.
- Confirm the account is active.
- Create a secure session.
- Enforce login attempt protection.

Unapproved users must not receive access to protected business resources.

### 4.4 Logout

`POST /api/v1/auth/logout`

Purpose: Terminate the current authenticated session.

### 4.5 Current user

`GET /api/v1/auth/me`

Purpose: Return the current user's identity, approval status, roles, and effective permissions.

## 5. User and Role Management APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/users` | List users (paginated) |
| GET | `/users/{userId}` | View user |
| PATCH | `/users/{userId}/approval` | Approve or reject registration |
| PATCH | `/users/{userId}/status` | Activate or suspend user |
| PUT | `/users/{userId}/roles` | Assign roles |
| GET | `/roles` | List roles |
| POST | `/roles` | Create custom role |
| PATCH | `/roles/{roleId}` | Update role |
| PUT | `/roles/{roleId}/permissions` | Configure permissions |
| GET | `/permissions` | List available permissions |

**Security:** These endpoints require the relevant user-management or role-management permission. Owner-only actions must be enforced on the backend.

**Pagination:** `GET /users` supports standard page/offset pagination. Supports filter parameters: `?approvalStatus=Pending|Approved|Rejected|Suspended&isActive=true|false`.

## 6. Game Management APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/games` | List accessible games (paginated) |
| GET | `/games/{gameId}` | View game details |
| POST | `/games` | Create a game |
| PATCH | `/games/{gameId}` | Update game details |
| POST | `/games/{gameId}/activation` | Activate or deactivate a game |

### 6.1 Create game

`POST /api/v1/games`

```json
{
  "gameName": "Game Alpha",
  "activationMode": "NEXT_SHIFT"
}
```

Possible activation modes:

- `IMMEDIATE` — The game becomes active immediately. The backend must obtain a valid opening balance before balance tracking begins.
- `NEXT_SHIFT` — The game is included from the next shift onwards.

Historical records must remain accessible after deactivation.

### 6.2 Activate or deactivate a game

`POST /api/v1/games/{gameId}/activation`

**Activation request:**

```json
{
  "action": "ACTIVATE",
  "activationMode": "IMMEDIATE",
  "openingBalance": 500
}
```

**Deactivation request:**

```json
{
  "action": "DEACTIVATE",
  "deactivationMode": "IMMEDIATE",
  "finalBalance": 450
}
```

Possible deactivation modes:

- `IMMEDIATE` — Takes effect immediately. `finalBalance` is required. The backend must record and preserve the final closing balance before marking the game inactive. Returns 422 if `finalBalance` is absent or invalid.
- `NEXT_SHIFT` — The game remains active through the current shift and is excluded from all subsequent shifts. `finalBalance` is not required.

The backend must:
- Confirm the requesting user has game-management permission.
- Validate `finalBalance` as a non-negative integer when `deactivationMode` is `IMMEDIATE`.
- Preserve all historical records under both deactivation modes.
- Record the deactivation action in the audit log.

## 7. Shift Management APIs

### 7.1 Shift Definition Management

Shift definitions are reusable templates created by the owner. They are separate from shift sessions (actual executions). The owner configures shift frequency; multiple sessions per business day using the same definition are permitted.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/shift-definitions` | List shift definitions |
| POST | `/shift-definitions` | Create a shift definition |
| GET | `/shift-definitions/{definitionId}` | View definition |
| PATCH | `/shift-definitions/{definitionId}` | Update definition |

**Authorization:** Shift definition management requires the shift-management permission (owner-only in Version 1).

**Create shift definition example:**

`POST /api/v1/shift-definitions`

```json
{
  "shiftName": "Morning",
  "description": "Morning operational shift",
  "plannedStartTime": "08:00",
  "plannedEndTime": "16:00"
}
```

### 7.2 Shift Session Management

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/shifts` | List authorized shift sessions (paginated) |
| GET | `/shifts/current` | Retrieve current assigned shift |
| GET | `/shifts/{shiftId}` | View shift session details |
| POST | `/shifts` | Schedule a shift session |
| POST | `/shifts/{shiftId}/open` | Open assigned shift |
| POST | `/shifts/{shiftId}/submit` | Submit shift closing |
| POST | `/shifts/{shiftId}/finalize` | Finalize shift |
| POST | `/shifts/{shiftId}/cancel` | Cancel shift (owner only) |
| GET | `/shifts/{shiftId}/balances` | Retrieve game balances |

**Pagination:** `GET /shifts` supports standard page/offset pagination and filter parameters: `?status=Scheduled|Open|Draft|Submitted|Finalized|Cancelled&assignedUserId=...&businessDayId=...`.

**Schedule a shift session:**

`POST /api/v1/shifts`

```json
{
  "shiftDefinitionId": "definition-uuid",
  "assignedUserId": "agent-uuid",
  "scheduledStart": "2026-12-14T14:00:00Z",
  "scheduledEnd": "2026-12-14T22:00:00Z",
  "businessDayId": "business-day-uuid"
}
```

The backend must:
- Confirm the requesting user has shift-management permission.
- Confirm `assignedUserId` refers to an active, approved user.
- Enforce the one-agent-per-session rule: each session may have exactly one assigned agent.
- Multiple sessions per business day using the same `shiftDefinitionId` are permitted.
- Confirm the `shiftDefinitionId` exists and is active.

### 7.3 Open shift

`POST /api/v1/shifts/{shiftId}/open`

The backend must:
- Confirm the user is the assigned agent.
- Confirm the user has permission to open shifts.
- Confirm the shift can be opened.
- Confirm the previous shift is finalized.
- Retrieve the previous finalized closing balances.
- Create opening balance snapshots, recording the source shift ID (`openingBalanceSourceShiftId`) for each game.
- Record the actual opening timestamp in UTC.
- Prevent duplicate opening.

### 7.4 Submit shift closing

`POST /api/v1/shifts/{shiftId}/submit`

Example request:

```json
{
  "gameBalances": [
    {
      "gameId": "game-uuid-1",
      "closingBalance": 270
    },
    {
      "gameId": "game-uuid-2",
      "closingBalance": 450
    }
  ]
}
```

The backend must:
- Verify the assigned agent.
- Validate all required active games are included.
- Reject decimal and non-integer credit values (422 with field-level detail).
- Reject negative closing balances unless explicitly approved.
- Validate the shift state.
- Save submitted balances.
- Calculate net credit movement per game.
- Evaluate alert conditions per game and assign an alert category:
  - `HARD_DISCREPANCY` — objective data issue (missing balance, mismatched opening, duplicate vendor entry).
  - `REVIEW_WARNING` — unusual pattern outside owner-configured thresholds.
  - `null` — no alert.
- Preserve draft editing until submission.

Example response (excerpt):

```json
{
  "success": true,
  "data": {
    "shiftId": "shift-uuid",
    "status": "Submitted",
    "gameBalances": [
      {
        "gameId": "game-uuid-1",
        "netCreditMovement": 30,
        "alertCategory": null
      },
      {
        "gameId": "game-uuid-2",
        "netCreditMovement": -20,
        "alertCategory": "REVIEW_WARNING",
        "alertDetail": "Net movement exceeds configured review threshold"
      }
    ]
  }
}
```

### 7.5 Finalize shift

`POST /api/v1/shifts/{shiftId}/finalize`

Finalization must occur in a database transaction.

The backend must:
1. Confirm the shift is eligible for finalization.
2. Verify required game balances are submitted.
3. Recalculate applicable reconciliation results.
4. Record finalization timestamps in UTC.
5. Mark the shift as finalized.
6. Make finalized closing balances available to the next shift.

The operation must be safe against duplicate requests and concurrent finalization attempts.

### 7.6 Cancel shift

`POST /api/v1/shifts/{shiftId}/cancel`

**Authorization:** Owner only.

Example request:

```json
{
  "cancellationReason": "Assigned agent unavailable; replacement shift created."
}
```

The backend must:
- Confirm the requesting user has owner-level permission.
- Confirm the shift is in a cancellable state (Scheduled or Open).
- Record `cancellationReason` (required; return 422 if absent or empty).
- Mark the shift as Cancelled.
- Automatically create a replacement shift session linked to the cancelled session.
- The replacement session inherits its opening balance from the most recent valid finalized shift.
- Record all actions in the audit log.

Example response:

```json
{
  "success": true,
  "data": {
    "cancelledShiftId": "shift-uuid",
    "replacementShiftId": "new-shift-uuid",
    "cancellationReason": "Assigned agent unavailable; replacement shift created."
  }
}
```

## 8. Vendor Addition APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/vendor-additions` | List additions (paginated) |
| GET | `/vendor-additions/{additionId}` | View addition |
| POST | `/vendor-additions` | Record vendor addition |
| POST | `/vendor-additions/{additionId}/void` | Request or perform authorized voiding |
| POST | `/vendor-additions/late-entry-requests` | Submit a late-entry request |
| GET | `/vendor-additions/late-entry-requests` | List late-entry requests (paginated) |
| GET | `/vendor-additions/late-entry-requests/{requestId}` | View late-entry request |
| POST | `/vendor-additions/late-entry-requests/{requestId}/approve` | Approve a late-entry request |
| POST | `/vendor-additions/late-entry-requests/{requestId}/reject` | Reject a late-entry request |

**Pagination:** `GET /vendor-additions` supports standard page/offset pagination and filter parameters: `?gameId=...&shiftSessionId=...&dateFrom=...&dateTo=...&isLateEntry=true|false`.

### 8.1 Record vendor addition

`POST /api/v1/vendor-additions`

```json
{
  "gameId": "game-uuid-1",
  "creditQuantity": 500,
  "occurredAt": "2026-12-13T14:30:00Z",
  "referenceNote": "Vendor credit addition"
}
```

The backend must:
- Validate the game is active.
- Validate `creditQuantity` is a positive integer (reject decimals and zero).
- Validate `occurredAt` is a valid UTC timestamp.
- Confirm the user has permission to enter vendor additions.
- Associate the addition with the correct open shift.
- Record the user and timestamp.

### 8.2 Late-entry request submission

`POST /api/v1/vendor-additions/late-entry-requests`

Used when a vendor addition cannot be recorded before a shift is finalized.

```json
{
  "gameId": "game-uuid-1",
  "shiftId": "shift-uuid",
  "creditQuantity": 500,
  "occurredAt": "2026-12-12T22:30:00Z",
  "requestReason": "Vendor addition was not recorded before shift closing"
}
```

Note: `requestReason` is the agent's explanation. It is mandatory and must not be empty.

Expected behavior:
- Confirm the referenced shift is finalized. Return 422 if the shift is not finalized.
- Create a pending request record.
- Preserve the original finalized shift without modification.
- Notify the owner.
- Record the submission in the audit log.

**Backend implementation note:** The router must register the specific sub-paths `/late-entry-requests` and `/late-entry-requests/{requestId}` before the generic `/{additionId}` route to avoid the word `late-entry-requests` being interpreted as an addition ID. This is standard REST routing practice; most frameworks resolve it by route registration order or explicit path constraints.

### 8.3 List late-entry requests

`GET /api/v1/vendor-additions/late-entry-requests`

Supports standard page/offset pagination and filter parameters: `?status=Pending|Approved|Rejected&gameId=...&requestedBy=...`.

**Authorization:** Owners see all requests. Agents see only their own submitted requests.

### 8.4 View late-entry request

`GET /api/v1/vendor-additions/late-entry-requests/{requestId}`

**Authorization:** Owner, or the agent who submitted the request.

### 8.5 Approve late-entry request

`POST /api/v1/vendor-additions/late-entry-requests/{requestId}/approve`

**Authorization:** Owner only.

```json
{
  "decisionReason": "Vendor delivery confirmed by invoice reference VND-2026-442."
}
```

`decisionReason` is mandatory. Return 422 if absent or empty.

Expected behavior:
- Record the decision, `decisionReason`, reviewer identity, and timestamp.
- Apply the addition through the correction workflow.
- Mark the new VENDOR_ADDITIONS record with `isLateEntry: true` and link to this request.
- Trigger recalculation of affected reconciliation results.
- Mark affected report runs as requiring regeneration.
- Notify the requesting agent.
- Record all actions in the audit log.

### 8.6 Reject late-entry request

`POST /api/v1/vendor-additions/late-entry-requests/{requestId}/reject`

**Authorization:** Owner only.

```json
{
  "decisionReason": "No supporting documentation provided."
}
```

`decisionReason` is mandatory. Return 422 if absent or empty.

Expected behavior:
- Record the decision, `decisionReason`, reviewer identity, and timestamp.
- Do not modify the original finalized shift.
- Notify the requesting agent.
- Record the rejection in the audit log.

## 9. Correction and Approval APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/corrections` | Submit correction request |
| GET | `/corrections` | List authorized correction requests (paginated) |
| GET | `/corrections/{requestId}` | View request |
| GET | `/corrections/{requestId}/impact-preview` | Retrieve correction impact preview |
| POST | `/corrections/{requestId}/approve` | Approve request |
| POST | `/corrections/{requestId}/reject` | Reject request |

Only the owner may approve or reject correction requests in Version 1.

**Pagination:** `GET /corrections` supports standard page/offset pagination and filter parameters: `?status=Pending|Approved|Rejected&requestedBy=...&gameId=...&dateFrom=...&dateTo=...`.

### 9.1 Submit correction request

`POST /api/v1/corrections`

```json
{
  "shiftGameBalanceId": "balance-uuid",
  "requestedValue": 300,
  "requestReason": "Closing balance was misread; physical count confirms 300."
}
```

`requestReason` is mandatory at submission. Return 422 if absent or empty.

The backend must:
- Confirm the user has correction-submission permission.
- Record the original value, requested value, requesting user, and submission timestamp.
- Confirm the referenced balance record exists.
- Notify the owner.
- Record the submission in the audit log.

### 9.2 Correction impact preview

`POST /api/v1/corrections/{requestId}/impact-preview`

**Authorization:** Owner only.

**Method note:** This is a `POST`, not a `GET`, because the operation writes a preview token to the database (see Architecture Section 7.5). The request body is empty `{}` or may be omitted.

Purpose: Compute and persist a consistent impact preview showing all records that would be affected if this correction is approved. The owner must review this before confirming approval.

**Backend behavior:**

1. Within a transaction, acquire the game lock (`SELECT FROM GAMES FOR UPDATE` in ascending `game_id` UUID order) and the correction request row lock (`SELECT FROM CORRECTION_REQUESTS FOR UPDATE`), using `READ COMMITTED` isolation.
2. Read the current balance chain under those locks.
3. Compute the full preview: affected shift balances, downstream opening balances, reconciliation results, and report runs.
4. Write `preview_version` (new UUID), `preview_chain_version` (current `GAMES.balance_chain_version`), and `preview_generated_at` to the `CORRECTION_REQUESTS` row using `UPDATE … RETURNING`.
5. Return the preview data along with `previewVersion` and `previewGeneratedAt`.

The returned `previewVersion` must be passed back in the approval request body. If the balance chain changes between preview generation and approval (detected via `balance_chain_version`), the approval returns `409 PREVIEW_STALE`.

Example response:

```json
{
  "success": true,
  "data": {
    "correctionRequestId": "request-uuid",
    "previewVersion": "preview-token-uuid",
    "previewGeneratedAt": "2026-12-13T09:00:00Z",
    "originalValue": 270,
    "requestedValue": 300,
    "affectedShiftBalances": [
      { "shiftSessionId": "shift-uuid-1", "gameId": "game-uuid", "field": "closingBalance", "currentValue": 270, "projectedValue": 300 }
    ],
    "affectedOpeningBalances": [
      { "shiftSessionId": "shift-uuid-2", "gameId": "game-uuid", "field": "openingBalance", "currentValue": 270, "projectedValue": 300 }
    ],
    "affectedReconciliationResults": [
      { "resultId": "result-uuid", "currentNetMovement": 30, "projectedNetMovement": 0 }
    ],
    "affectedReportRuns": [
      { "reportRunId": "report-uuid", "reportType": "Daily", "generatedAt": "2026-12-13T09:00:00Z" }
    ]
  }
}
```

### 9.3 Approve correction request

`POST /api/v1/corrections/{requestId}/approve`

**Authorization:** Owner only.

```json
{
  "decisionReason": "Physical count on file confirms the corrected balance.",
  "previewVersion": "preview-token-uuid"
}
```

`decisionReason` is mandatory. Return `422` if absent or empty.

`previewVersion` is mandatory. Return `422` if absent. This must be the token returned by the most recent call to `POST /corrections/{requestId}/impact-preview`.

**Backend behavior (follows the transaction protocol in Architecture Section 7.3):**

1. `BEGIN` transaction.
2. `SET LOCAL lock_timeout = '10s'`.
3. `SELECT FROM GAMES FOR UPDATE` (ascending `game_id` UUID order) for all games affected by this correction.
4. `SELECT FROM CORRECTION_REQUESTS FOR UPDATE` for this request.
5. Validate:
   - `status` is `Pending` — if already `Approved`, return `200` with `alreadyProcessed: true` (idempotency). If already `Rejected`, return `409 ALREADY_REJECTED`.
   - `previewVersion` in the request body matches `preview_version` on the correction request row.
   - `GAMES.balance_chain_version` matches `preview_chain_version` on the correction request row.
   - If either token check fails, return `409 PREVIEW_STALE`. The owner must refresh the preview before approving.
6. Write: insert `BALANCE_ADJUSTMENTS` record (enforced `UNIQUE (correction_request_id)`); update `CORRECTION_REQUESTS.status` to `Approved`, record `decision_reason`, `reviewed_by`, `reviewed_at`, and `preview_approved_version`.
7. Recalculate: perform controlled recalculation within this transaction if the downstream chain is within the synchronous limit; otherwise enqueue for asynchronous processing.
8. Mark affected `REPORT_RUNS` with `requires_regeneration = true` and set `invalidated_at`.
9. `COMMIT`.
10. Notify the requesting user.
11. Record all actions in the audit log.

**If `lock_timeout` is reached:** Return `503 Service Unavailable` with `Retry-After: 5`.

Every correction must preserve:
- Original value.
- Requested value.
- `requestReason` (agent's submission reason).
- `decisionReason` (owner's decision reason).
- Requesting user identity.
- Reviewing owner identity.
- Decision timestamp.
- Full audit history.

### 9.4 Reject correction request

`POST /api/v1/corrections/{requestId}/reject`

**Authorization:** Owner only.

```json
{
  "decisionReason": "Submitted balance matches the signed shift report on file."
}
```

`decisionReason` is mandatory. Return 422 if absent or empty.

Expected behavior:
- Record the decision, `decisionReason`, reviewing owner, and decision timestamp.
- Do not modify any finalized records.
- Notify the requesting user.
- Record the rejection in the audit log.

## 10. Reconciliation APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/reconciliation/shift/{shiftId}` | Retrieve shift reconciliation results |
| GET | `/reconciliation/game/{gameId}` | Retrieve game reconciliation history (paginated) |
| GET | `/reconciliation/alerts` | Retrieve reconciliation alerts (paginated) |
| POST | `/reconciliation/{resultId}/review` | Record an authorized review outcome |

The backend must calculate:

`Net Credit Movement = Opening Balance + Vendor Additions - Closing Balance`

The API must not label this figure as gross sales, gross redemptions, or actual profit.

**Pagination:** `GET /reconciliation/game/{gameId}` and `GET /reconciliation/alerts` support standard page/offset pagination.

### 10.1 Reconciliation alerts

`GET /api/v1/reconciliation/alerts`

Filter parameters: `?alertCategory=HARD_DISCREPANCY|REVIEW_WARNING&status=Pending|Under+Review|Resolved&gameId=...&dateFrom=...&dateTo=...`.

Example response (excerpt per result):

```json
{
  "resultId": "result-uuid",
  "shiftSessionId": "shift-uuid",
  "gameId": "game-uuid",
  "alertCategory": "HARD_DISCREPANCY",
  "alertDetail": "Opening balance does not match previous finalized closing balance.",
  "reconciliationStatus": "Hard Discrepancy",
  "netCreditMovement": 30,
  "calculatedAt": "2026-12-13T08:30:00Z"
}
```

**Alert categories:**
- `HARD_DISCREPANCY` — objective data issue the system can independently identify (missing balance, mismatched opening balance, duplicate vendor entry, unauthorized change).
- `REVIEW_WARNING` — unusual pattern requiring owner judgment (net movement outside owner-configured thresholds in APP_SETTINGS). Does not automatically block shift finalization.

### 10.2 Record review outcome

`POST /api/v1/reconciliation/{resultId}/review`

```json
{
  "outcome": "Resolved",
  "explanation": "Owner reviewed physical count. Balance confirmed."
}
```

The backend must record the reviewer identity, outcome, timestamp, and explanation. Record the action in the audit log.

## 11. Dashboard and Reporting APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/dashboard/agent` | Agent dashboard |
| GET | `/dashboard/owner` | Owner dashboard |
| GET | `/reports/daily` | Daily report |
| GET | `/reports/weekly` | Weekly report |
| GET | `/reports/monthly` | Monthly report |
| GET | `/reports/game-comparison` | Compare games |
| POST | `/reports/export` | Generate PDF or Excel export |
| GET | `/reports/{reportId}` | Retrieve report details |
| GET | `/reports/{reportId}/versions` | Retrieve version history for a report |
| POST | `/reports/{reportId}/regenerate` | Regenerate a superseded or invalidated report |

All report calculations must use the **8:00 AM America/Chicago** business-day boundary. Date range filter parameters are interpreted as America/Chicago local dates.

Reports must distinguish:
- Opening balances.
- Vendor additions.
- Closing balances.
- Net credit movement.
- Alert category (Hard Discrepancy or Review Warning).
- Approved adjustments.

The system must not invent customer sales or redemption totals.

**Report access:** Sensitive reports are accessible to the owner only. All report access follows role-based permissions.

### 11.1 Report response fields

All report and report-run responses include the following versioning fields:

| Field | Type | Description |
|---|---|---|
| `supersededById` | UUID or null | ID of the newer version that replaced this report, if any |
| `requiresRegeneration` | boolean | True if source data has been corrected since this report was generated |
| `invalidatedAt` | timestamp or null | When this report was marked as requiring regeneration |
| `filePath` | string or null | Server filesystem path to the stored report file |

### 11.2 Report filter parameters

| Endpoint | Supported filters |
|---|---|
| `GET /reports/daily` | `?date=YYYY-MM-DD&gameId=...` |
| `GET /reports/weekly` | `?weekStartDate=YYYY-MM-DD&gameId=...` |
| `GET /reports/monthly` | `?year=YYYY&month=MM&gameId=...` |
| `GET /reports/game-comparison` | `?dateFrom=...&dateTo=...&gameIds=...` |

### 11.3 Retrieve report version history

`GET /api/v1/reports/{reportId}/versions`

Returns the full version chain for a report, ordered from oldest to newest. Each entry includes the same versioning fields as the report response (Section 11.1).

### 11.4 Regenerate a report

`POST /api/v1/reports/{reportId}/regenerate`

**Authorization:** Owner only, or a role with the `report.regenerate` permission. The owner retains full access regardless of role configuration. The `report.regenerate` permission key must be added to the PERMISSIONS catalog when application permissions are finalized during implementation.

Purpose: Regenerate a report that has been marked `requiresRegeneration: true` after approved corrections changed its source data.

**Backend behavior (follows the report generation lifecycle in Architecture Section 7.7):**

1. Confirm the report exists and `requiresRegeneration` is `true`. Return `422` if neither condition is met.
2. Atomically claim the original row: write `generation_claim_token` (new UUID), `claim_expires_at` (current time + configured lease duration), and `replacement_row_id` (pre-generated UUID for the replacement row). This write is conditional on `generation_claim_token` being NULL or `claim_expires_at` being in the past. If a valid claim already exists, return `409 Conflict` with error code `GENERATION_IN_PROGRESS`.
3. Insert the replacement `REPORT_RUNS` row using the pre-generated UUID. Set `created_by_claim_token` to the token from step 2. The replacement row's `file_path` is derived from its own UUID.
4. Generate the report to the UUID-based temp file path.
5. On completion: atomically update both rows in a single transaction, conditional on the original row's `generation_claim_token` still matching. If it matches:
   - Original row: set `superseded_by_id = <replacementId>`, clear `generation_claim_token`, `claim_expires_at`, `replacement_row_id`.
   - Replacement row: set `status = Completed`, set `file_path`.
6. If the token no longer matches: discard temp file and return without writing.
7. Record the regeneration in the audit log.

**Response on successful initiation:**
```json
{
  "success": true,
  "data": {
    "reportId": "original-uuid",
    "replacementReportId": "replacement-uuid",
    "status": "Generating"
  }
}
```

**Orphaned row cleanup:** A maintenance process identifies replacement rows whose `created_by_claim_token` matches a claim that has expired and not completed, and removes the orphaned row and its temp file.

## 12. Application Settings APIs

Application settings store owner-configurable configuration including the business-day time zone and review-warning thresholds.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/settings` | List all application settings |
| GET | `/settings/{key}` | Retrieve a specific setting |
| PATCH | `/settings/{key}` | Update a setting value |

**Authorization:** All settings endpoints require owner-level permission.

**Initial settings:**

| Key | Description | Example value |
|---|---|---|
| `business_day_start_time` | Business day start time in 24-hour HH:MM (local) | `08:00` |
| `business_day_timezone` | IANA time zone identifier | `America/Chicago` |
| `review_warning_threshold_pct` | Net movement percentage above which a Review Warning is raised | `20` |

### 12.1 List settings

`GET /api/v1/settings`

Returns all current setting key-value pairs with descriptions.

### 12.2 Update a setting

`PATCH /api/v1/settings/{key}`

```json
{
  "value": "25"
}
```

The backend must:
- Confirm the requesting user is the owner.
- Validate the value for the specific key (e.g., `business_day_start_time` must be a valid HH:MM; `business_day_timezone` must be a valid IANA identifier).
- Record the previous and new values in the audit log.
- Record the updating owner's identity and timestamp.

## 13. Notification APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/notifications` | List notifications (paginated) |
| PATCH | `/notifications/{notificationId}/read` | Mark notification read |
| POST | `/notifications/read-all` | Mark all as read |

Operational notifications are in-app in Version 1. Email remains necessary for account verification and security-related communication.

**Pagination:** `GET /notifications` supports standard page/offset pagination and filter parameters: `?isRead=true|false`.

## 14. Audit APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/audit-logs` | Retrieve authorized audit history (paginated) |
| GET | `/audit-logs/{logId}` | View individual audit record |

Audit access must be permission-controlled. Normal application users must not be able to modify or delete audit records.

**Pagination:** `GET /audit-logs` supports standard page/offset pagination and filter parameters: `?actorUserId=...&entityType=...&entityId=...&action=...&dateFrom=...&dateTo=...`.

## 15. API Security Requirements

- HTTPS for all external traffic.
- Secure session management.
- HTTP-only, Secure, and appropriate SameSite cookie settings when cookie-based authentication is used.
- Server-side permission checks on every protected endpoint.
- Input validation and output encoding.
- Rate limiting for authentication and sensitive operations.
- CSRF protection where required by the authentication architecture.
- Protection against SQL injection and unauthorized object access.
- No public exposure of PostgreSQL.
- Sensitive information excluded from application logs.
- Audit logging for sensitive operations.
- Automatic session expiration after 30 minutes of inactivity.
- **Idempotency:** Approval and rejection endpoints (correction approve/reject, late-entry approve/reject) must be safe against duplicate submissions:
  - Correction **approve** on an already-approved request: return `200` with `alreadyProcessed: true` in the response body. No re-processing occurs.
  - Correction **approve** on an already-rejected request: return `409` with error code `ALREADY_REJECTED`.
  - Late-entry approve/reject endpoints follow the same pattern.
  - These rules apply after the game lock is acquired, ensuring the idempotency check reflects committed state.

## 16. QA and API Testing Requirements

Each endpoint must have tests covering:

### Positive testing
- Valid requests.
- Correct responses.
- Correct database updates.
- Correct permissions.

### Negative testing
- Missing required fields (including `requestReason` and `decisionReason`).
- Invalid UUIDs.
- Decimal credit values.
- Negative quantities where prohibited.
- Invalid shift states.
- Invalid or inactive games.
- Duplicate vendor additions.
- Unauthorized access.
- Unapproved users attempting protected operations.
- Approving/rejecting a correction without viewing the impact preview.
- Deactivating a game immediately without providing `finalBalance`.
- Cancelling a shift without providing `cancellationReason`.
- Attempting to open a shift when the previous shift is not finalized.

### Boundary testing
- Zero balance.
- Very large valid whole-number balances.
- Shift closing near the 8:00 AM America/Chicago business-day boundary.
- Vendor additions entered near shift finalization.
- Session expiration at the inactivity limit.
- Pagination at first and last page.
- Report versioning after multiple approved corrections.

### Security testing
- Accessing another agent's shift.
- Attempting owner-only operations (correction approval, late-entry approval, shift cancellation, settings update) as an agent.
- Replaying approval or finalization requests.
- Modifying submitted data without permission.
- Attempting to access audit records without authorization.
- Attempting to approve a late-entry request without owner permission.
- Attempting to retrieve correction impact preview without owner permission.

### Business rule testing
- Net credit movement calculation correctness.
- Hard Discrepancy raised for mismatched opening balance.
- Review Warning raised when movement exceeds configured threshold.
- No alert raised when movement is within threshold.
- Late-entry approval triggers recalculation and marks affected report runs.
- Correction approval triggers recalculation; original finalized values preserved.
- Cancelled shift creates linked replacement; replacement inherits from last finalized shift.
- Immediate game deactivation requires and records final balance.
- Multiple shift sessions per business day using the same definition permitted.

### Correction concurrency and preview consistency testing
- Approving a correction without first calling the preview endpoint returns `422`.
- Approving with a stale `previewVersion` token (token mismatch) returns `409 PREVIEW_STALE`.
- Approving after the balance chain has changed (chain version mismatch) returns `409 PREVIEW_STALE`.
- Two concurrent approval requests for the same correction: exactly one succeeds; the second returns either `200 alreadyProcessed: true` (if approval completed) or a lock timeout `503`.
- Two concurrent correction approvals for different corrections on the same game: one proceeds under the game lock; the other waits up to 10 seconds then returns `503` if the lock is not released in time.
- Approving a correction on an already-approved request returns `200` with `alreadyProcessed: true`.
- Approving a correction on an already-rejected request returns `409 ALREADY_REJECTED`.
- `GAMES.balance_chain_version` is incremented after correction approval.
- `RECONCILIATION_RESULTS`: original row is marked with `superseded_by_id` after correction; new active row is inserted; partial unique index allows only one row with `superseded_by_id IS NULL` per balance record.
- `BALANCE_ADJUSTMENTS.UNIQUE (correction_request_id)` prevents duplicate write on retry.

### Report generation lifecycle testing
- Calling `POST /reports/{reportId}/regenerate` on a report not marked `requiresRegeneration` returns `422`.
- Calling `POST /reports/{reportId}/regenerate` while another generation claim is active (non-expired) returns `409 GENERATION_IN_PROGRESS`.
- Calling `POST /reports/{reportId}/regenerate` after a previous claim has expired: new claim is accepted; orphaned replacement row from expired claim is eligible for cleanup.
- Completed report: original row's `superseded_by_id` points to replacement row; original row's claim token is cleared.
- Stale worker (token mismatch at completion): temp file is discarded; completed row written by newer worker is not overwritten.
- Replacement row artifact path is different from original row artifact path (UUID-derived).
- Orphaned replacement rows (created by expired claims) are detected via `created_by_claim_token` matching an expired claim.

## 17. Initial API Acceptance Criteria

- [ ] API routes follow consistent REST conventions.
- [ ] All protected endpoints enforce authentication.
- [ ] All protected endpoints enforce backend permissions.
- [ ] Unapproved users cannot access business data.
- [ ] Shift opening uses the previous finalized balances and records `openingBalanceSourceShiftId`.
- [ ] Shift finalization is transaction-safe.
- [ ] Vendor additions are associated with the correct game and shift as positive integers.
- [ ] Late-entry requests follow the full submission and approval workflow.
- [ ] Late-entry approval triggers recalculation and marks affected reports.
- [ ] Correction impact preview endpoint returns all affected records.
- [ ] Corrections preserve original values; `requestReason` and `decisionReason` are both required.
- [ ] Correction approval triggers controlled recalculation.
- [ ] Hard Discrepancy and Review Warning are reported with correct categorization.
- [ ] Shift cancellation creates a linked replacement session.
- [ ] Game deactivation handles both IMMEDIATE and NEXT_SHIFT modes correctly.
- [ ] Shift definitions are managed separately from shift sessions.
- [ ] Multiple sessions per business day using the same definition are permitted.
- [ ] APP_SETTINGS endpoints enforce owner-only access and audit log on update.
- [ ] Report responses include versioning fields.
- [ ] Report regeneration preserves the original and links the new version.
- [ ] Daily reports use the 8:00 AM America/Chicago boundary.
- [ ] All list endpoints support page/offset pagination.
- [ ] All timestamps in responses are UTC ISO 8601.
- [ ] API responses use consistent success and error formats.
- [ ] Automated API tests cover positive, negative, boundary, security, and business-rule scenarios.
- [ ] Correction impact preview endpoint is `POST`; response includes `previewVersion` and `previewGeneratedAt`.
- [ ] Correction approval request body requires `previewVersion`; `422` returned if absent.
- [ ] Correction approval validates `previewVersion` and `balance_chain_version`; `409 PREVIEW_STALE` returned on mismatch.
- [ ] Correction approval acquires game locks in ascending UUID order.
- [ ] Correction approval on already-approved request returns `200` with `alreadyProcessed: true`.
- [ ] Correction approval on already-rejected request returns `409 ALREADY_REJECTED`.
- [ ] Lock timeout during correction approval returns `503` with `Retry-After`.
- [ ] `RECONCILIATION_RESULTS` versioning: original row marked with `superseded_by_id`; new active row inserted; partial unique index enforced.
- [ ] Report regeneration claim prevents concurrent generation (`409 GENERATION_IN_PROGRESS` for valid existing claim).
- [ ] Report regeneration uses UUID-derived artifact paths; no two rows share a path.
- [ ] Atomic dual-row completion conditional on claim token; stale workers cannot overwrite a completed report.
- [ ] Orphaned replacement rows are identifiable via `created_by_claim_token`.

---

**Document status:** Version 1.2 — Aligned with approved decisions through N-8. Correction concurrency, preview consistency, reconciliation versioning, and report generation lifecycle fully specified. Endpoint names and request fields may be refined during implementation, but the business rules and authorization requirements must remain consistent with the approved requirements.
