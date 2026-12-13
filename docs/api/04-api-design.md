04_API_SPECIFICATION.md

# DOCUMENT 04 — API DESIGN AND BACKEND CONTRACT

**Project:** Multi-Game Credit and Shift Management System  
**Document:** API Design and Backend Contract  
**Version:** 1.0 — Preliminary  
**Status:** Draft for technical review  
**Related documents:** PRD, System Architecture, SRS, Database Design and ERD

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
| GET | `/users` | List users |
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

## 6. Game Management APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/games` | List accessible games |
| GET | `/games/{gameId}` | View game details |
| POST | `/games` | Create a game |
| PATCH | `/games/{gameId}` | Update game details |
| POST | `/games/{gameId}/activation` | Activate or deactivate a game |

### Create game example

`POST /api/v1/games`

```json
{
  "gameName": "Game Alpha",
  "activationMode": "NEXT_SHIFT"
}
```

Possible activation modes:

- `IMMEDIATE`
- `NEXT_SHIFT`

For immediate activation, the system must obtain a valid opening balance before the game enters active balance tracking.

Historical records must remain accessible after deactivation.

## 7. Shift Management APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/shifts` | List authorized shift sessions |
| GET | `/shifts/current` | Retrieve current assigned shift |
| GET | `/shifts/{shiftId}` | View shift details |
| POST | `/shifts` | Create or schedule shift |
| POST | `/shifts/{shiftId}/open` | Open assigned shift |
| POST | `/shifts/{shiftId}/submit` | Submit shift closing |
| POST | `/shifts/{shiftId}/finalize` | Finalize shift |
| GET | `/shifts/{shiftId}/balances` | Retrieve game balances |

### 7.1 Open shift

`POST /api/v1/shifts/{shiftId}/open`

The backend must:
- Confirm the user is the assigned agent.
- Confirm the user has permission to open shifts.
- Confirm the shift can be opened.
- Confirm the previous shift is finalized.
- Retrieve the previous finalized closing balances.
- Create opening balance snapshots.
- Record the actual opening timestamp.
- Prevent duplicate opening.

### 7.2 Submit shift closing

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
- Validate all required active games.
- Reject decimal and invalid credit values.
- Validate the shift state.
- Save submitted balances.
- Calculate net credit movement.
- Generate review alerts when applicable.
- Preserve draft editing until submission.

### 7.3 Finalize shift

`POST /api/v1/shifts/{shiftId}/finalize`

Finalization must occur in a database transaction.

The backend must:
1. Confirm the shift is eligible for finalization.
2. Verify required game balances are submitted.
3. Recalculate applicable reconciliation results.
4. Record finalization timestamps.
5. Mark the shift as finalized.
6. Make finalized closing balances available to the next shift.

The operation must be safe against duplicate requests and concurrent finalization attempts.

## 8. Vendor Addition APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/vendor-additions` | List additions |
| GET | `/vendor-additions/{additionId}` | View addition |
| POST | `/vendor-additions` | Record vendor addition |
| POST | `/vendor-additions/{additionId}/void` | Request or perform authorized voiding |
| POST | `/vendor-additions/late-entry-requests` | Request a late entry |

### Record vendor addition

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
- Validate the game.
- Validate whole-number credit quantity.
- Validate the event time.
- Confirm the user's permissions.
- Associate the addition with the correct shift.
- Record the user and timestamp.

### Late vendor addition request

`POST /api/v1/vendor-additions/late-entry-requests`

```json
{
  "gameId": "game-uuid-1",
  "shiftId": "shift-uuid",
  "creditQuantity": 500,
  "occurredAt": "2026-12-12T22:30:00Z",
  "reason": "Vendor addition was not recorded before shift closing"
}
```

Expected behavior:
- Create a pending request.
- Preserve the original finalized shift.
- Notify the owner.
- Wait for approval or rejection.
- Record the decision in audit history.
- Recalculate affected results after approval.

## 9. Correction and Approval APIs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/corrections` | Submit correction request |
| GET | `/corrections` | List authorized correction requests |
| GET | `/corrections/{requestId}` | View request |
| POST | `/corrections/{requestId}/approve` | Approve request |
| POST | `/corrections/{requestId}/reject` | Reject request |

Only the owner or an explicitly authorized owner-level administrator can approve or reject correction requests.

Every decision must preserve:
- Original value.
- Requested value.
- Reason.
- Requesting user.
- Reviewing owner.
- Decision timestamp.
- Audit history.

## 10. Reconciliation APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/reconciliation/shift/{shiftId}` | Retrieve shift reconciliation |
| GET | `/reconciliation/game/{gameId}` | Retrieve game reconciliation history |
| GET | `/reconciliation/alerts` | Retrieve review alerts |
| POST | `/reconciliation/{resultId}/review` | Record an authorized review outcome |

The backend must calculate:

`Net Credit Movement = Opening Balance + Vendor Additions - Closing Balance`

The API must not label this figure as gross sales, gross redemptions, or actual profit.

A review outcome should be recorded with its reviewer, timestamp, and explanation.

## 11. Dashboard and Reporting APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/dashboard/agent` | Agent dashboard |
| GET | `/dashboard/owner` | Owner dashboard |
| GET | `/reports/daily` | Daily report |
| GET | `/reports/weekly` | Weekly report |
| GET | `/reports/monthly` | Monthly report |
| GET | `/reports/game-comparison` | Compare games |
| POST | `/reports/export` | Generate PDF or Excel report |
| GET | `/reports/{reportId}` | Retrieve report details |

All report calculations must use the configured 8:00 AM business-day boundary.

Reports must distinguish:
- Opening balances.
- Vendor additions.
- Closing balances.
- Net credit movement.
- Review alerts.
- Approved adjustments.

The system must not invent customer sales or redemption totals.

## 12. Notification APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/notifications` | List notifications |
| PATCH | `/notifications/{notificationId}/read` | Mark notification read |
| POST | `/notifications/read-all` | Mark all as read |

Operational notifications are in-app in Version 1. Email remains necessary for account verification and security-related communication.

## 13. Audit APIs

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/audit-logs` | Retrieve authorized audit history |
| GET | `/audit-logs/{logId}` | View individual audit record |

Audit access must be permission-controlled. Normal application users must not be able to modify or delete audit records.

## 14. API Security Requirements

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

## 15. QA and API Testing Requirements

Each endpoint must have tests covering:

### Positive testing
- Valid requests.
- Correct responses.
- Correct database updates.
- Correct permissions.

### Negative testing
- Missing required fields.
- Invalid UUIDs.
- Decimal credit values.
- Negative quantities where prohibited.
- Invalid shift states.
- Invalid or inactive games.
- Duplicate vendor additions.
- Unauthorized access.
- Unapproved users attempting protected operations.

### Boundary testing
- Zero balance.
- Very large valid whole-number balances.
- Shift closing near the 8:00 AM business-day boundary.
- Vendor additions entered near shift finalization.
- Session expiration at the inactivity limit.

### Security testing
- Accessing another agent's shift.
- Attempting owner-only operations as an agent.
- Replaying approval or finalization requests.
- Modifying submitted data without permission.
- Attempting to access audit records without authorization.

## 16. Initial API Acceptance Criteria

- [ ] API routes follow consistent REST conventions.
- [ ] All protected endpoints enforce authentication.
- [ ] All protected endpoints enforce backend permissions.
- [ ] Unapproved users cannot access business data.
- [ ] Shift opening uses the previous finalized balances.
- [ ] Shift finalization is transaction-safe.
- [ ] Vendor additions are associated with the correct game and shift.
- [ ] Late additions require owner approval.
- [ ] Corrections preserve original values.
- [ ] Daily reports use the 8:00 AM boundary.
- [ ] API responses use consistent success and error formats.
- [ ] Automated API tests cover positive, negative, boundary, and security scenarios.

---

**Document status:** Preliminary API contract. Endpoint names and request fields may be refined during implementation, but the business rules and authorization requirements must remain consistent with the approved requirements.