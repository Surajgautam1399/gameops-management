# Document 06 — QA Test Strategy and Test Plan

**Project:** GameOps Management System  
**Document ID:** QA-TEST-006  
**Version:** 1.1 — Correction Concurrency and Report Generation Test Cases Added  
**Status:** Draft for Review

---

## 1. Purpose

Define the quality assurance strategy for verifying that GameOps Management meets its functional requirements, protects business data, calculates balances accurately, and handles shift operations reliably.

The QA approach combines manual testing and progressive automation.

---

## 2. QA Strategy

The project follows a manual-first approach:

1. Review requirements and acceptance criteria.
2. Design manual test scenarios and test cases.
3. Prepare test data and expected results.
4. Execute manual tests.
5. Record defects and verify fixes.
6. Identify critical regression workflows.
7. Automate selected test cases progressively.
8. Integrate automated tests into the development workflow.
9. Perform release-readiness testing.

---

## 3. Testing Scope

### 3.1 In Scope

| Module | Testing Coverage |
|---|---|
| Authentication | Registration, email verification, login, logout, sessions |
| User Management | Owner approval, rejection, account status |
| RBAC | Custom roles and permission enforcement |
| Game Management | Creation, activation, deactivation |
| Balance Management | Opening, vendor additions, closing |
| Shift Management | Assignment, opening, draft, submission, finalization |
| Reconciliation | Balance calculations and exception detection |
| Corrections | Requests, approval, rejection, recalculation |
| Dashboards | Agent and owner dashboards |
| Reporting | Daily, weekly, monthly, PDF and Excel |
| Notifications | In-app alerts and email verification |
| Audit Logs | Actor, timestamp, action, before-and-after values |
| Security | Authentication, authorization, session protection |
| Compatibility | Desktop and mobile browsers |

### 3.2 Out of Scope for Version 1

- Actual vendor acquisition costs and profit calculations.
- Customer-level transaction tracking.
- Automated external game-platform integration.
- Vendor payment scheduling.
- AI-powered business predictions.
- Advanced financial analytics.

---

## 4. Testing Levels and Types

### 4.1 Unit Testing

Validate individual functions and business rules.

Examples:
- Net credit movement calculation.
- Whole-number validation.
- Shift state transitions.
- Permission evaluation.
- Business-day date calculations.

### 4.2 API Testing

Validate backend endpoints independently of the user interface.

Examples:
- Authentication responses.
- Request validation.
- Unauthorized requests.
- Invalid game identifiers.
- Duplicate vendor entries.
- Correction approval endpoints.

### 4.3 Integration Testing

Verify communication between modules.

Examples:
- Finalized shift closing becomes the next shift opening.
- Vendor additions affect the correct shift.
- Approved corrections trigger controlled recalculation.
- Reports reflect approved historical corrections.

### 4.4 UI Testing

Validate navigation, form validation, dashboards, error messages, responsive layouts, loading states, and empty states.

### 4.5 Regression Testing

Verify that changes do not break previously working features.

Priority areas:
- Authentication.
- Shift finalization.
- Balance calculations.
- Vendor additions.
- Correction processing.
- Permission enforcement.
- Reports.

### 4.6 Security Testing

Verify:
- Unapproved users cannot access business data.
- Agents cannot access owner-only functionality.
- Backend endpoints enforce permissions.
- Sessions expire after 30 minutes of inactivity.
- Passwords are securely stored.
- Ordinary users cannot modify audit history.
- Administrative access follows configured network restrictions.

---

## 5. Manual Test Case Design

### 5.1 Test Case Format

Each test case must include:

| Field | Description |
|---|---|
| Test Case ID | Unique identifier |
| Requirement ID | Related requirement |
| Module | Feature being tested |
| Scenario | What is being validated |
| Preconditions | Required setup |
| Test Steps | Actions performed |
| Test Data | Input values |
| Expected Result | Correct behavior |
| Actual Result | Observed behavior |
| Status | Pass, Fail, Blocked, Not Run |
| Defect ID | Linked defect |

### 5.2 Initial Manual Test Scenarios

**Authentication**
- TC-AUTH-001: Valid registration.
- TC-AUTH-002: Invalid or expired email verification.
- TC-AUTH-003: Unapproved user login is denied.

**Role-Based Access**
- TC-RBAC-001: Agent attempts owner-only action.
- TC-RBAC-002: Custom role permissions are enforced.

**Game Management**
- TC-GAME-001: Create a new game.
- TC-GAME-002: Deactivate a game while preserving history.

**Balance Management**
- TC-BAL-001: Accept whole-number balance.
- TC-BAL-002: Reject decimal balance.
- TC-BAL-003: Reject negative balance.

**Vendor Additions**
- TC-VEND-001: Record valid vendor addition.
- TC-VEND-002: Detect duplicate or suspicious addition.

**Shift Management**
- TC-SHIFT-001: Open assigned shift.
- TC-SHIFT-002: Save closing as draft.
- TC-SHIFT-003: Prevent incomplete closing submission.
- TC-SHIFT-004: Finalize completed shift and transfer balances.
- TC-SHIFT-005: Prevent silent opening from an unfinalized prior shift.

**Reconciliation**
- TC-REC-001: Calculate positive net credit movement.
- TC-REC-002: Calculate negative net credit movement.
- TC-REC-003: Identify missing closing balance.
- TC-REC-004: Flag unusual movement for owner review.

**Correction Approval**
- TC-CORR-001: Submit correction request.
- TC-CORR-002: Approve correction with reason.
- TC-CORR-003: Reject correction with reason.
- TC-CORR-004: Require owner decision reason.
- TC-CORR-005: Perform controlled historical recalculation.

**Correction Concurrency (TC-CONC)**
- TC-CONC-001: Approve without first generating preview — expect `422`.
- TC-CONC-002: Approve with mismatched `previewVersion` token — expect `409 PREVIEW_STALE`.
- TC-CONC-003: Generate preview, change the balance chain (approve another correction on the same game), then approve original — expect `409 PREVIEW_STALE`.
- TC-CONC-004: Two concurrent approval requests for the same correction — exactly one returns success; the other returns `200 alreadyProcessed: true` or `503` depending on timing.
- TC-CONC-005: Two concurrent correction approvals on the same game — first acquires lock and completes; second waits then proceeds after first commits (or returns `503` if lock timeout is exceeded).
- TC-CONC-006: Approve a correction on an already-approved request — expect `200` with `alreadyProcessed: true` in response body.
- TC-CONC-007: Submit approval for a request with status `Rejected` — expect `409 ALREADY_REJECTED`.
- TC-CONC-008: Simulate lock timeout (hold game lock past 10 seconds) — expect approval to return `503` with `Retry-After`.

**Preview Consistency (TC-PREV)**
- TC-PREV-001: Generate preview — confirm response contains `previewVersion` and `previewGeneratedAt`.
- TC-PREV-002: Confirm `preview_version` and `preview_chain_version` are written to `CORRECTION_REQUESTS` row.
- TC-PREV-003: Confirm `GAMES.balance_chain_version` is incremented after correction approval.
- TC-PREV-004: Generate preview, do not change chain, approve — expect success.
- TC-PREV-005: Generate preview multiple times — confirm each call overwrites `preview_version` with a new UUID.

**Effective Balance Calculation (TC-EFF)**
- TC-EFF-001: Approve correction on a closing balance of 270 → 300. Confirm effective closing = 300 (not the SHIFT_GAME_BALANCES column, which remains 270). Confirm original `closing_balance` column is unchanged.
- TC-EFF-002: Apply two corrections to the same balance record. Confirm effective closing accounts for both: `effective_closing = 270 + (300 - 270) + (305 - 300) = 305`.
- TC-EFF-003: Confirm downstream shift's opening balance is updated to reflect effective closing.
- TC-EFF-004: Confirm recalculated `net_credit_movement` in `RECONCILIATION_RESULTS` matches the effective closing.

**Reconciliation Versioning (TC-REC-VER)**
- TC-REC-VER-001: After correction approval, confirm original `RECONCILIATION_RESULTS` row has `superseded_by_id` set.
- TC-REC-VER-002: After correction approval, confirm new `RECONCILIATION_RESULTS` row is inserted with `superseded_by_id IS NULL`.
- TC-REC-VER-003: Confirm partial unique index allows only one row with `superseded_by_id IS NULL` per `shift_game_balance_id`.
- TC-REC-VER-004: Attempt to insert a second active reconciliation result for the same balance — expect database constraint violation.
- TC-REC-VER-005: Apply two successive corrections. Confirm version chain: row 1 → superseded by row 2 → superseded by row 3. Active row is row 3.

**Idempotency (TC-IDEM)**
- TC-IDEM-001: Submit approval request twice for the same pending correction — confirm first succeeds, second returns `200 alreadyProcessed: true`.
- TC-IDEM-002: Submit approval for already-rejected correction — confirm `409 ALREADY_REJECTED`.
- TC-IDEM-003: Confirm `BALANCE_ADJUSTMENTS.UNIQUE(correction_request_id)` prevents duplicate adjustment record on approval retry.

**Report Generation Lifecycle (TC-RPT)**
- TC-RPT-001: Trigger report regeneration — confirm original row receives `generation_claim_token` and `claim_expires_at`.
- TC-RPT-002: Trigger regeneration while a valid claim already exists — expect `409 GENERATION_IN_PROGRESS`.
- TC-RPT-003: Trigger regeneration after a previous claim has expired — confirm new claim is accepted.
- TC-RPT-004: Complete regeneration — confirm original row's `superseded_by_id` points to replacement; claim token is cleared; replacement row status is `Completed`.
- TC-RPT-005: Confirm replacement row `file_path` is UUID-derived and differs from original row `file_path`.
- TC-RPT-006: Simulate stale worker completing after token is replaced — confirm stale worker's temp file is discarded; completed row is not overwritten.
- TC-RPT-007: Confirm orphaned replacement rows (created by expired claims) are identifiable via `created_by_claim_token`.
- TC-RPT-008: Original report is preserved and never deleted after regeneration.

**Performance Benchmarking (TC-PERF)**
- TC-PERF-001: Measure correction recalculation time for chains of 10, 50, 100, and 500 downstream shift records on representative production-scale data. Record results to establish the synchronous chain limit.
- TC-PERF-002: Confirm corrections within the synchronous chain limit complete within approximately 3 seconds.
- TC-PERF-003: Confirm corrections exceeding the synchronous chain limit are queued for async processing and the approval response returns promptly.

**Reporting**
- TC-REPORT-001: Generate daily report.
- TC-REPORT-002: Generate weekly comparison.
- TC-REPORT-003: Export PDF and Excel reports.

**Audit Logs**
- TC-AUDIT-001: Record important changes.
- TC-AUDIT-002: Prevent ordinary user audit manipulation.

Detailed execution steps and expected results will be maintained in the manual test case repository.

---

## 6. Test Data Strategy

Use a dedicated non-production environment with synthetic data.

Suggested test accounts:
- Owner account.
- Agent account.
- Agent with restricted permissions.
- Unapproved account.
- Disabled account.

Suggested test games:
- Game Alpha.
- Game Beta.
- Game Gamma.

Suggested test values:
- Zero balance.
- Small balance.
- Large balance.
- Vendor addition.
- Missing closing balance.
- Duplicate vendor addition.
- Negative movement.
- Unusual movement.

Never use actual customer credentials or real business information in test environments.

---

## 7. Automation Strategy

Automation begins after manual test cases are reviewed and stabilized.

### 7.1 Proposed Tools

| Tool | Purpose |
|---|---|
| Playwright | Browser UI and end-to-end testing |
| Vitest | Unit and selected integration tests |
| API test framework | Backend endpoint validation |
| PostgreSQL test database | Persistence and integrity testing |
| GitHub Actions | Continuous integration |
| GitHub | Source control |

Final tool selection will be confirmed during implementation.

### 7.2 Automation Phases

**Phase 1 — Critical Business Logic**

Automate:
- Credit movement calculation.
- Whole-number validation.
- Shift state transitions.
- Permission evaluation.

**Phase 2 — API Automation**

Automate:
- Login and authorization.
- Game creation.
- Vendor additions.
- Shift closing.
- Correction submission and approval.

**Phase 3 — UI Automation**

Automate:
- Registration and login.
- Agent dashboard.
- Vendor addition workflow.
- Shift closing workflow.
- Owner approval workflow.
- Report generation.

**Phase 4 — Regression and CI**

- Run unit tests on relevant code changes.
- Run API tests in the CI pipeline.
- Run critical Playwright tests before release.
- Publish test results and failure evidence.

---

## 8. Defect Management

Every defect should include:
- Defect ID.
- Summary.
- Environment.
- Steps to reproduce.
- Expected result.
- Actual result.
- Evidence where useful.
- Severity.
- Priority.
- Assigned developer.
- Retest status.

### Severity Classification

| Severity | Meaning |
|---|---|
| Critical | Data corruption, unauthorized access, or major workflow failure |
| High | Important feature unusable or incorrect balance processing |
| Medium | Partial functionality failure with a workaround |
| Low | Cosmetic or minor usability issue |

---

## 9. Entry and Exit Criteria

### Entry Criteria

Testing can begin when:
- Requirements and acceptance criteria are sufficiently defined.
- Test environment is available.
- Test accounts and data are prepared.
- Feature is deployed to the test environment.
- Required test cases are documented.

### Exit Criteria

A release candidate is ready for review when:
- All critical test cases pass.
- No unresolved critical or high-severity defects remain without an explicit release decision.
- Core balance and shift workflows pass.
- Role permissions are verified.
- Correction and audit workflows pass.
- Regression testing is completed.
- Test execution results are documented.

---

## 10. Requirement Traceability

Each test case must be linked to its requirement.

| Requirement Area | Test Coverage |
|---|---|
| FR-AUTH | TC-AUTH |
| FR-RBAC | TC-RBAC |
| FR-GAME | TC-GAME |
| FR-BAL | TC-BAL |
| FR-VENDOR | TC-VEND |
| FR-SHIFT | TC-SHIFT |
| FR-REC | TC-REC |
| FR-APP | TC-CORR |
| FR-REPORT | TC-REPORT |
| FR-AUDIT | TC-AUDIT |

The traceability matrix will expand as requirements and test cases become more detailed.

---

## 11. QA Deliverables

1. QA Test Strategy and Test Plan.
2. Manual test case repository.
3. Test execution reports.
4. Defect and bug reports.
5. Requirements traceability matrix.
6. API test collection.
7. Automated unit test suite.
8. Playwright end-to-end test suite.
9. Regression test report.
10. Release-readiness report.

---

## 12. Portfolio and Resume Evidence

The project will provide opportunities to demonstrate:
- Manual functional testing.
- Test case design and execution.
- API testing.
- SQL and database validation.
- Role-based access testing.
- Data integrity and reconciliation testing.
- Defect reporting and lifecycle management.
- Playwright automation.
- Regression testing.
- CI pipeline integration.
- Requirements traceability.

Resume claims must reflect tests actually designed, executed, and automated.

---

## 13. Open QA Decisions

- Exact browser support matrix.
- Performance benchmarks.
- Business-day time-zone and daylight-saving test cases.
- Reconciliation review thresholds.
- Cross-business-day shift scenarios.
- CI execution frequency.
- Security testing depth and release requirements.

---

## 14. Correction Concurrency and Recalculation Acceptance Criteria

The correction approval workflow will be considered ready for release when all of the following are verified:

**Preview consistency**
- [ ] The preview endpoint (`POST`) writes `preview_version` and `preview_chain_version` atomically and returns them in the response.
- [ ] The approval endpoint requires `previewVersion` in the request body; `422` is returned if absent.
- [ ] `409 PREVIEW_STALE` is returned when `previewVersion` does not match the stored `preview_version`.
- [ ] `409 PREVIEW_STALE` is returned when `GAMES.balance_chain_version` does not match `preview_chain_version` stored on the correction request.

**Transaction and locking**
- [ ] Correction approval acquires game locks in ascending `game_id` UUID order.
- [ ] `SET LOCAL lock_timeout = '10s'` is in effect for the approval transaction.
- [ ] Lock timeout returns `503 Service Unavailable` with `Retry-After`.
- [ ] `GAMES.balance_chain_version` is incremented after every correction approval.

**Idempotency**
- [ ] Re-approving an already-approved correction returns `200` with `alreadyProcessed: true`.
- [ ] Approving an already-rejected correction returns `409 ALREADY_REJECTED`.
- [ ] `BALANCE_ADJUSTMENTS.UNIQUE(correction_request_id)` prevents duplicate adjustment records.

**Effective balance and downstream recalculation**
- [ ] `SHIFT_GAME_BALANCES.closing_balance` is never modified by an approved correction.
- [ ] Effective closing balance is calculated from `closing_balance + SUM(corrected_value − previous_value)`.
- [ ] Downstream shift opening balances are updated to reflect the corrected effective closing.
- [ ] `RECONCILIATION_RESULTS` reflects the corrected net credit movement.

**Reconciliation versioning**
- [ ] Original `RECONCILIATION_RESULTS` row is marked with `superseded_by_id` after a correction.
- [ ] New active row is inserted with `superseded_by_id IS NULL`.
- [ ] Partial unique index prevents more than one active row per `shift_game_balance_id`.
- [ ] Self-referencing FK is `DEFERRABLE INITIALLY DEFERRED`; UPDATE-before-INSERT protocol succeeds within a single transaction.

**Report generation lifecycle**
- [ ] `POST /reports/{reportId}/regenerate` on an in-progress report (valid claim) returns `409 GENERATION_IN_PROGRESS`.
- [ ] Replacement row artifact path is UUID-derived and unique.
- [ ] Atomic dual-row completion is conditional on claim token match.
- [ ] Stale worker's temp file is discarded when token no longer matches.
- [ ] Orphaned replacement rows are identifiable and removable by maintenance.
- [ ] Original report run is preserved after regeneration; `superseded_by_id` is correctly set.

**Performance benchmark (pre-go-live)**
- [ ] Benchmark has been run and synchronous chain limit has been established.
- [ ] Corrections within the limit complete within the target synchronous response time.
- [ ] Corrections beyond the limit are queued and do not block the approval response.

---

**Document status:** Version 1.1 — Correction concurrency, preview consistency, reconciliation versioning, and report generation lifecycle test cases added. Acceptance criteria for N-1 through N-8 incorporated.
