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

## Project Documentation

The `docs/` directory is the authoritative source for all project decisions. No agent may override, contradict, or silently change what is recorded there.

| Document | Path | Contents |
|---|---|---|
| Product Requirements | `docs/requirements/00-product-requirements.md` | PRD v1.0 |
| Software Requirements | `docs/requirements/02-software-requirements.md` | SRS v1.1 |
| System Architecture | `docs/architecture/01-system-architecture.md` | Architecture v1.1 |
| Database Design | `docs/database/03-database-design.md` | DB Design v1.1 |
| API Design | `docs/api/04-api-design.md` | API v1.1 |
| UI/UX Design | `docs/design/05-ui-ux-design.md` | UI/UX v1.1 |
| QA Strategy | `docs/qa/06-qa-test-strategy.md` | QA Strategy v1.0 (Preliminary) |

**Note:** A file named `01_SYSTEM_ARCHITECTURE.md` exists at the repository root. It contains the original PRD content (v1.0) and is superseded by the documents above. Its disposition is a pending Product Owner decision. Do not treat it as authoritative.

## Engineering Principles

- Prefer a modular monolith for Version 1.
- Use a relational database with strong transactional integrity.
- Prefer a strongly typed application language.
- Follow the technology choices documented in the proposed stack, subject to formal Product Owner approval.
- Keep business logic separate from presentation logic.
- Validate all important inputs on the backend.
- Enforce permissions on the server.
- Preserve audit history for important operations.
- Write maintainable, testable code.
- Do not introduce unnecessary complexity or microservices.

### Proposed technology stack

| Layer | Technology | Status |
|---|---|---|
| Frontend | Next.js 16 (App Router) and React | **PO-Approved** |
| Language | TypeScript | **PO-Approved** |
| Backend | Node.js (Next.js Route Handlers / Server Actions) | **PO-Approved** |
| Database | PostgreSQL | **PO-Approved** |
| ORM | Prisma 7 (current stable: 7.10.1) | **PO-Approved** |
| Styling | Tailwind CSS | **PO-Approved** |
| Charts | Recharts | **PO-Approved** |
| Authentication | Better Auth v1.7 (install target: v1.7.30 or latest v1.7.x patch) | **PO-Approved** |
| Email delivery | Resend | **PO-Approved** |
| Testing | Vitest | **PO-Approved** |
| UI automation | Playwright | **PO-Approved** |
| Containers | Docker Compose | **PO-Approved** |
| Private network | Tailscale or WireGuard | **PO-Approved** |

**Architecture direction (approved):** One unified Next.js application. Route Handlers and Server Actions as the API layer. All business logic in backend-only service modules. Frontend components must not implement business rules or access the database directly.

**Next.js 16 notes:** `middleware.ts` is deprecated — use `proxy.ts` with exported function named `proxy`. Prisma 8 is in RC and is not used; upgrade requires a future PO decision.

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
- Business day starts at **8:00 AM America/Chicago**. Daylight-saving transitions are handled automatically via the IANA time-zone identifier. All system timestamps are stored in UTC. Business-day boundary calculations use America/Chicago.

### Corrections

- Only the owner approves or rejects corrections in Version 1.
- A **request reason** is mandatory at submission (provided by the agent).
- A **decision reason** is mandatory for both approval and rejection (provided by the owner).
- An impact preview must be presented to the owner before approval is confirmed.
- Original finalized records must remain preserved. Corrections are recorded as separate adjustments.
- Approved corrections trigger controlled recalculation of all affected downstream records.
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

Architecture and planning complete. Technology stack fully approved. Phase 1 implementation plan prepared and awaiting explicit Product Owner authorization to begin.

**Current instruction: Do not begin implementation. All technology decisions are resolved. Phase 1 plan is in `docs/planning/07-phase1-implementation-plan.md`. Wait for explicit PO authorization before running any scaffold commands, installing packages, or creating application source files.**

## Implementation Hold

The following are explicitly prohibited until Product Owner authorization is given:

- Running `create-next-app` or any scaffold command.
- Installing or updating npm packages.
- Creating application source files.
- Creating database migrations.
- Configuring Better Auth, Prisma, or Resend.
- Creating or modifying a database.
- Creating external accounts or API keys.
- Committing or pushing changes without explicit PO instruction.