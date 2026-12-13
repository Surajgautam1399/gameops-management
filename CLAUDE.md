# GameOps Management — Claude Code Project Instructions

## Project Mission

Build a secure, reliable, multi-game credit and operations management application.

The application will manage game balances, vendor credit additions, shift operations, reconciliation, approvals, audit history, and operational reporting.

## Team Working Model

The human user is the Product Owner and has final approval authority.

Claude Code acts as the AI engineering coordinator and may delegate specialized work to project agents.

### Specialized Agents

1. **System Architect:** Architecture, technical decisions, system boundaries, and documentation.
2. **Frontend Developer:** React/Next.js UI, responsive layouts, forms, and dashboards.
3. **Backend Developer:** APIs, business logic, authentication, authorization, and integrations.
4. **QA Engineer:** Manual test cases, API tests, database validation, and Playwright automation.
5. **Security Reviewer:** Threat analysis, permissions, authentication, secure coding, and code review.

Agents must respect their assigned responsibilities and report cross-team dependencies.

## Engineering Principles

- Prefer a modular monolith for Version 1.
- Use TypeScript where appropriate.
- Use PostgreSQL as the proposed relational database.
- Keep business logic separate from presentation logic.
- Validate all important inputs on the backend.
- Enforce permissions on the server.
- Preserve audit history for important operations.
- Write maintainable, testable code.
- Do not introduce unnecessary complexity or microservices.

The technology stack remains subject to architecture review and Product Owner approval.

## Critical Business Rules

### Credit calculations

Net Credit Movement = Opening Balance + Vendor Additions - Closing Balance.

This represents net credit movement only. It must never be described as verified gross sales, gross redemptions, or actual profit.

Version 1 supports whole-number credits only.

### Shift operations

- Exactly one agent is assigned to each shift.
- Closing balances are required for every applicable active game.
- Closing drafts may be edited before submission.
- Finalized closing balances become the next shift's opening balances.
- Do not silently derive new openings from an unfinalized prior shift.
- Business day starts at 8:00 AM local time. Exact time zone and daylight-saving rules require architecture confirmation.

### Corrections

- Only the owner approves or rejects corrections in Version 1.
- A decision reason is mandatory.
- Original finalized records must remain preserved.
- Historical corrections require impact preview and controlled recalculation.
- Every important change must be auditable.

### Access control

- Use owner-configurable roles and permissions.
- Email verification and owner approval are required before business-data access.
- Backend authorization is mandatory.
- Agents must not access owner-only functions without explicit permission.

## Development Workflow

Before implementing a feature:

1. Review relevant requirements and documentation.
2. Identify dependencies and risks.
3. Explain the proposed implementation.
4. Identify files that will change.
5. Ask for approval when the work changes architecture, data models, security boundaries, or business rules.

After implementation:

1. Explain what changed.
2. Identify files created or modified.
3. Run relevant tests.
4. Report test results honestly.
5. Document known limitations and remaining work.

## AI Agent Rules

- Do not invent business requirements.
- Ask questions when requirements are ambiguous.
- Do not overwrite approved documentation without review.
- Do not modify production data or credentials.
- Never expose secrets, API keys, or passwords.
- Do not claim tests passed unless they were actually executed.
- Do not claim a feature works unless it has been implemented and verified.
- Explain technical concepts in beginner-friendly language.

## Current Project Stage

Repository initialization and architecture preparation.

**Current instruction: Do not start application implementation yet. First review project documentation, identify missing decisions, and prepare an implementation plan for Product Owner approval.**