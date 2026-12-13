# Document 06 — QA Test Strategy and Test Plan

**Project:** GameOps Management System  
**Document ID:** QA-TEST-006  
**Version:** 1.0 — Preliminary  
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
- Correction recalculation and recovery scenarios.
- CI execution frequency.
- Security testing depth and release requirements.

---

**Document status:** Preliminary QA strategy. Detailed test cases and automation scripts will evolve with the implemented application.
