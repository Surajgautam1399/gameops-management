# Document 07 — Phase 1 Implementation Plan

**Project:** GameOps Management System  
**Document ID:** PLAN-001  
**Version:** 1.0 — Initial Plan  
**Status:** Awaiting Product Owner Authorization to Begin Implementation  
**Owner:** Product Owner  
**Prepared:** 2026-12-13  

---

## Purpose

This document defines the ordered, step-by-step Phase 1 implementation plan for the GameOps Management System. It covers environment setup through a fully operational local development environment with authentication, email verification, session management, and role-based access control in place.

**Implementation is on hold.** No step may begin until the Product Owner explicitly authorizes implementation to begin. This plan is submitted for review and approval only.

---

## Technology Stack Reference

| Layer | Approved Technology | Version |
|---|---|---|
| Frontend | Next.js (App Router) | 16.5.1 |
| Language | TypeScript | Latest stable |
| Backend | Node.js | 20.9+ (required by Next.js 16) |
| Database | PostgreSQL | Latest stable (15 or 16 recommended) |
| ORM | Prisma | 7.10.1 — **pin explicitly; `npm latest` installs 8.0.0-rc (RC)** |
| Styling | Tailwind CSS | Latest stable v3 |
| Authentication | Better Auth | 1.7.30 (or latest v1.7.x patch) |
| Email Delivery | Resend | Latest stable |
| Testing | Vitest | Latest stable |
| UI Automation | Playwright | Latest stable |
| Containers | Docker Compose | Latest stable |
| Private Network | Tailscale or WireGuard | TBD |

---

## Phase 1 Steps

---

### Step 1 — Repository and Environment Preflight

**Objective:** Confirm all required tooling is installed and at the correct versions, establish the repository with `.gitignore` and environment variable template, and verify that Node.js 20.9+ and Docker are available before any application code is written.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `.gitignore` | Create | Exclude `node_modules/`, `.env*` (except `.env.example`), `.next/`, `dist/`, build artifacts |
| `.env.example` | Create | Template of all required environment variables with placeholder values and inline documentation |
| `.nvmrc` or `.node-version` | Create | Pin Node.js version for contributors |
| `README.md` | Create | Project name, setup instructions, tech stack summary, link to docs/ |

**Dependencies:**

- Git installed and repository initialized (or cloned).
- Node.js 20.9+ installed (`node --version`).
- npm or pnpm available.
- Docker and Docker Compose installed (`docker --version`, `docker compose version`).
- No application code exists yet.

**Security Considerations:**

- `.gitignore` must exclude all `.env*` files except `.env.example`. Confirm this rule is in place before any other file is committed.
- `.env.example` must contain only placeholder values — never real secrets, API keys, passwords, or tokens.
- Verify that `.env.example` will not expose service-specific schema information that aids enumeration (e.g., use `RESEND_API_KEY=your-resend-api-key-here` not an example key pattern).

**Acceptance Criteria:**

- [ ] `node --version` returns 20.9 or higher.
- [ ] `docker --version` and `docker compose version` both succeed.
- [ ] `.gitignore` excludes `.env`, `.env.local`, `.env.development.local`, `.env.production.local`, `node_modules/`, `.next/`.
- [ ] `.env.example` contains placeholder entries for every required variable (see Step 7 and Step 8 for variable names).
- [ ] `README.md` exists with accurate setup instructions.
- [ ] No real credentials appear in any committed file.

**Tests Required:**

- Manual: Run `git status` and confirm no `.env` files appear as tracked.
- Manual: Review `.env.example` to confirm all values are placeholders.

**Dependencies on Earlier Steps:** None — this is the first step.

---

### Step 2 — Next.js Application Scaffolding

**Objective:** Initialize the Next.js 16.5.1 application with the App Router, TypeScript, and the correct project directory structure. Establish the `proxy.ts` module (replacing the deprecated `middleware.ts`) and verify the app starts cleanly.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `package.json` | Create | Project manifest; pinned Next.js, React, TypeScript versions |
| `next.config.ts` | Create | Next.js configuration |
| `proxy.ts` | Create | Next.js 16 request proxy; exports `export function proxy()` — replaces deprecated `middleware.ts` |
| `app/layout.tsx` | Create | Root layout (App Router) |
| `app/page.tsx` | Create | Placeholder root page |
| `app/globals.css` | Create | Global stylesheet entry point (Tailwind directives added in Step 4) |
| `tsconfig.json` | Create | TypeScript configuration (strict mode — see Step 3) |
| `public/` | Create | Static assets directory |

**Dependencies:**

- Step 1 complete (Node.js 20.9+ confirmed, `.gitignore` in place).
- Internet access to npm registry.

**Security Considerations:**

- **Do not use `create-next-app` without reviewing the generated output.** Scaffolding tools may include example API routes, demo pages, or telemetry opt-in settings that must be removed or reviewed before committing.
- Remove any Next.js telemetry opt-in (`telemetry: true`) from `next.config.ts` or document the PO's decision on it.
- `proxy.ts` must not perform authorization logic — it handles basic session presence and account-status gates only. All authorization is enforced in Server Actions and Route Handlers.
- Review the `Content-Security-Policy` header strategy in `next.config.ts`; plan for it even if not fully configured in Step 2.
- Confirm Next.js 16.5.1 is specified exactly: `"next": "16.5.1"` in `package.json` dependencies.

**Acceptance Criteria:**

- [ ] `npm run dev` starts without errors.
- [ ] Application responds on `localhost:3000`.
- [ ] `proxy.ts` exists at the project root and exports `export function proxy()`.
- [ ] `middleware.ts` does NOT exist (deprecated in Next.js 16).
- [ ] No demo/example files from scaffolding remain uncommitted.
- [ ] Next.js version in `package.json` is exactly `16.5.1`.

**Tests Required:**

- Manual: `npm run dev` → browser confirms placeholder page loads.
- Manual: Confirm `proxy.ts` present, `middleware.ts` absent.

**Dependencies on Earlier Steps:** Step 1.

---

### Step 3 — TypeScript and Lint Configuration

**Objective:** Configure TypeScript in strict mode, establish ESLint and Prettier rules, and confirm that the project compiles with zero TypeScript errors before any business logic is written.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `tsconfig.json` | Modify | Enable `strict: true`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`; configure path aliases |
| `.eslintrc.json` or `eslint.config.mjs` | Create | ESLint rules: `@typescript-eslint/recommended-type-checked`, `no-console` warning, import order |
| `.prettierrc` | Create | Formatting rules (consistent across team) |
| `.prettierignore` | Create | Exclude generated files |
| `package.json` | Modify | Add `lint` and `type-check` scripts |

**Dependencies:**

- Step 2 complete (Next.js scaffolding done).
- `@typescript-eslint/eslint-plugin`, `@typescript-eslint/parser`, `prettier` installed as dev dependencies.

**Security Considerations:**

- Enabling `strict: true` and `noUncheckedIndexedAccess` catches a class of null-dereference bugs at compile time that could otherwise surface as runtime errors affecting data integrity.
- `no-console` rule prevents accidental credential or session data leakage to server logs in production.
- `exactOptionalPropertyTypes` prevents accidental `undefined` being assigned to optional fields — reduces risk of incorrect database writes.

**Acceptance Criteria:**

- [ ] `npm run type-check` (`tsc --noEmit`) exits with code 0.
- [ ] `npm run lint` exits with code 0.
- [ ] `tsconfig.json` has `"strict": true`.
- [ ] A deliberate TypeScript error (e.g., `const x: number = "oops"`) causes `type-check` to fail — confirming strict mode is active.

**Tests Required:**

- Manual: Introduce a deliberate type error, confirm `tsc --noEmit` fails; remove it, confirm pass.
- Manual: `npm run lint` on the project root returns zero errors.

**Dependencies on Earlier Steps:** Step 2.

---

### Step 4 — Tailwind CSS and Design-System Foundation

**Objective:** Install and configure Tailwind CSS, establish the design token system (colors, typography, spacing), create reusable base UI components (Button, Input, Label, Card), and confirm the design foundation renders correctly.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `tailwind.config.ts` | Create | Content paths, theme extension (brand colors, font families, spacing tokens) |
| `app/globals.css` | Modify | Add Tailwind directives: `@tailwind base`, `@tailwind components`, `@tailwind utilities` |
| `components/ui/Button.tsx` | Create | Base button component (variants: primary, secondary, destructive, ghost) |
| `components/ui/Input.tsx` | Create | Base text input with error state |
| `components/ui/Label.tsx` | Create | Form label |
| `components/ui/Card.tsx` | Create | Container card |
| `components/ui/Alert.tsx` | Create | Success/error/warning message display |
| `lib/cn.ts` | Create | `clsx` + `tailwind-merge` utility for conditional class composition |
| `package.json` | Modify | Add `tailwindcss`, `clsx`, `tailwind-merge` dependencies |

**Dependencies:**

- Step 3 complete (TypeScript strict mode active; lint configured).
- `tailwindcss`, `postcss`, `autoprefixer`, `clsx`, `tailwind-merge` installed.

**Security Considerations:**

- UI components must not accept `dangerouslySetInnerHTML` or render raw HTML from user input. All text content must pass through React's default escaping.
- Form components must support `aria-*` attributes and `htmlFor`/`id` linkage to support screen-reader accessibility — accessibility is not a security concern, but accessible forms reduce user error that can produce incorrect data.
- Do not embed inline styles with dynamic values derived from user input — use predefined Tailwind classes only.

**Acceptance Criteria:**

- [ ] `npm run dev` renders without CSS errors.
- [ ] A test page (`app/design-test/page.tsx`, not for production) renders all base components with correct styling — this file is removed before the application ships.
- [ ] `npm run type-check` still passes after component creation.
- [ ] `lib/cn.ts` correctly merges conflicting Tailwind classes (verified manually).

**Tests Required:**

- Manual: Visual inspection of base components in the browser.
- Manual: Confirm `clsx` + `tailwind-merge` merges classes correctly (e.g., `cn("p-4", "p-6")` → `"p-6"`).

**Dependencies on Earlier Steps:** Step 3.

---

### Step 5 — PostgreSQL Development Environment

**Objective:** Configure Docker Compose to run a local PostgreSQL instance with a persistent volume, establish the connection string convention, and confirm the database accepts connections before Prisma is initialized.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `docker-compose.yml` | Create | PostgreSQL service with persistent named volume; exposes port 5432 |
| `docker-compose.override.yml` | Create | Optional local overrides (not committed if it contains local paths); listed in `.gitignore` |
| `.env.example` | Modify | Add `DATABASE_URL` placeholder (Prisma connection string format) |
| `.env.local` (not committed) | Create | Actual development `DATABASE_URL` |

**Dependencies:**

- Step 1 complete (Docker confirmed available).
- Step 2 complete (project root established).

**Security Considerations:**

- The Docker Compose PostgreSQL service must NOT bind to `0.0.0.0` with a weak password in any committed file. Use a non-trivial development password in `.env.local` (not committed).
- `DATABASE_URL` in `.env.example` must be a placeholder, not a real connection string.
- The PostgreSQL container must only be reachable on `localhost` (127.0.0.1:5432) in the development environment — not exposed to the network.
- Do not use the default `postgres` user for the application database in any environment. Create a named application user with least-privilege access in development.
- Document that production PostgreSQL is not managed by Docker Compose — Docker Compose is for local development only.

**Acceptance Criteria:**

- [ ] `docker compose up -d` starts the PostgreSQL container without errors.
- [ ] `docker compose ps` shows the container as healthy.
- [ ] A database connection test (`psql` or `pg_isready`) confirms the database is reachable on `localhost:5432`.
- [ ] `.env.local` is not tracked by git (`git status` does not show it).
- [ ] `DATABASE_URL` follows the Prisma connection string format: `postgresql://user:password@localhost:5432/gameops_dev`.

**Tests Required:**

- Manual: `docker compose up -d` → `docker compose ps` → `psql -h localhost -U gameops -d gameops_dev -c "SELECT 1"` succeeds.
- Manual: `git status` confirms `.env.local` is not shown.

**Dependencies on Earlier Steps:** Step 1, Step 2.

---

### Step 6 — Prisma 7 Initialization

**Objective:** Install Prisma 7.10.1 with the explicit version pin, initialize the schema with the core domain tables (USERS, GAMES, SHIFTS, SHIFT_GAME_BALANCES), run the first migration, and confirm Prisma Client generates without errors.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `prisma/schema.prisma` | Create | Prisma schema: datasource, generator, core models |
| `prisma/migrations/` | Create | First migration directory (auto-generated by `prisma migrate dev`) |
| `lib/prisma.ts` | Create | Singleton Prisma Client instance for server-side use |
| `package.json` | Modify | Add `prisma@^7.0.0` and `@prisma/client@^7.0.0` with explicit version pins |

**Key schema models in this step (initial subset — full schema added in later steps):**

- `User` — id, email, name, emailVerified, createdAt, updatedAt
- `Game` — id, name, isActive, balanceChainVersion, createdAt, updatedAt
- `Shift` — id, agentUserId, businessDate, openedAt, closedAt, status
- `ShiftGameBalance` — id, shiftId, gameId, openingBalance, vendorAdditions, closingBalance, netCreditMovement

**Dependencies:**

- Step 5 complete (PostgreSQL running and reachable).
- Prisma installed with explicit v7 pin.

**Security Considerations:**

- **Critical:** Install with `npm install prisma@^7.0.0 @prisma/client@^7.0.0`. Without the version pin, `npm install prisma` installs `8.0.0-rc.43` (Release Candidate) as of December 2026. Using an RC in production is not approved.
- `lib/prisma.ts` must use the global singleton pattern for development (prevents connection pool exhaustion from Next.js hot reload). This is a standard Next.js + Prisma pattern.
- `lib/prisma.ts` must only be imported in server-side modules (Server Components, Server Actions, Route Handlers). Never import it in Client Components.
- Migration files must be committed to version control — they are the authoritative database change history.
- The `prisma/schema.prisma` file must not contain the `DATABASE_URL` value inline — it must reference `env("DATABASE_URL")`.

**Acceptance Criteria:**

- [ ] `npm list prisma` confirms version 7.10.1 (or latest 7.x patch).
- [ ] `npx prisma migrate dev --name init` succeeds.
- [ ] `npx prisma generate` succeeds.
- [ ] `npx prisma studio` opens and shows the core tables.
- [ ] `lib/prisma.ts` exports a typed `PrismaClient` singleton.
- [ ] A simple query in a test script (`prisma.game.findMany()`) returns an empty array without errors.

**Tests Required:**

- Manual: `npm list prisma` → confirm v7 (not v8 RC).
- Manual: `npx prisma migrate status` → no pending migrations.
- Manual: Test script queries each core table successfully.

**Dependencies on Earlier Steps:** Step 5.

---

### Step 7 — Better Auth Integration

**Objective:** Install Better Auth 1.7.30, configure the auth instance with database-backed sessions, wire the Route Handler, configure `proxy.ts` for basic session presence and account-status gates, and confirm that the auth endpoints respond correctly.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `lib/auth.ts` | Create | Server-only Better Auth instance: `betterAuth({...})` with Prisma adapter, session config, two-factor plugin |
| `lib/auth-client.ts` | Create | Client-side Better Auth client: `createAuthClient({...})` for use in Client Components |
| `app/api/auth/[...all]/route.ts` | Create | Route Handler: `toNextJsHandler(auth.handler)` |
| `proxy.ts` | Modify | Add session-presence gate (unauthenticated → redirect to `/login`); account-status gate (pending approval → redirect to `/pending`); no authorization logic |
| `prisma/schema.prisma` | Modify | Add Better Auth required tables: `Session`, `Account`, `Verification` per Better Auth Prisma adapter schema |
| `prisma/migrations/` | Modify | Migration for Better Auth tables |
| `.env.example` | Modify | Add `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL` placeholders |
| `lib/session.ts` | Create | `getSession()` server-side helper: wraps Better Auth session fetch for use in Server Components and Actions |
| `package.json` | Modify | Add `better-auth@^1.7.0` |

**Better Auth configuration requirements:**

- Adapter: `@better-auth/prisma-adapter` (peer deps support Prisma `^5 || ^6 || ^7`)
- Session: `expiresIn: 1800` (30 minutes), `updateAge: 300` (5 minutes)
- Cookie cache: **disabled** (`cookieCache: { enabled: false }`)
- Two-factor plugin: included in core `better-auth` package; configured but enrollment is not required at this step (Step 11)
- Better Auth RBAC plugin: **must NOT be used** — GameOps custom RBAC tables are the sole authorization authority (Step 13)

**Dependencies:**

- Step 6 complete (Prisma initialized, database running).
- `better-auth` and `@better-auth/prisma-adapter` installed.

**Security Considerations:**

- `lib/auth.ts` is a **server-only module**. It must never be imported in a Client Component. Add `"server-only"` import guard or rely on Next.js server-only convention.
- `BETTER_AUTH_SECRET` must be a cryptographically random string (minimum 32 bytes). Generate with `openssl rand -base64 32`. Never commit a real value.
- Cookie cache is disabled to prevent session state from being served from a stale cookie after account suspension or privilege change. With cookieCache disabled, every request validates the session against the database.
- `proxy.ts` must only perform coarse gates (authenticated? account approved?). It must NOT make authorization decisions (which routes a user can access). Authorization is enforced in Server Actions and Route Handlers.
- Verify that the Better Auth session cookie is set with `Secure`, `HttpOnly`, and `SameSite=Lax` (or `Strict`) attributes in production.

**Acceptance Criteria:**

- [ ] `GET /api/auth/session` returns `{"session": null}` for unauthenticated requests.
- [ ] Better Auth tables (`session`, `account`, `verification`) exist in the database.
- [ ] `lib/auth.ts` does not import anything from `better-auth/client`.
- [ ] `lib/auth-client.ts` does not import anything from `better-auth/server` or `better-auth`.
- [ ] `proxy.ts` redirects unauthenticated requests to `/login`.
- [ ] `npm run type-check` passes with Better Auth installed.
- [ ] Session `expiresIn` and `updateAge` values are confirmed in `lib/auth.ts`.

**Tests Required:**

- Manual: `curl -s http://localhost:3000/api/auth/session` → `{"session": null}`.
- Manual: Access a protected route without a session → redirect to `/login`.
- Manual: Confirm `session` table exists in `psql`.

**Dependencies on Earlier Steps:** Step 6.

---

### Step 8 — Resend Integration

**Objective:** Install the Resend SDK, implement the `EmailService` interface, and verify that the application can send a test email in development. Establish the sender domain configuration requirements for production.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `lib/email.ts` | Create | `EmailService` interface + `ResendEmailService` implementation; `sendVerificationEmail()`, `sendPasswordResetEmail()`, `sendSecurityNotificationEmail()` methods |
| `lib/email-templates/verification.tsx` | Create | Verification email template (React Email or plain HTML) |
| `lib/email-templates/password-reset.tsx` | Create | Password reset email template |
| `lib/email-templates/security-notification.tsx` | Create | Security notification template (new login, password changed) |
| `.env.example` | Modify | Add `RESEND_API_KEY`, `RESEND_FROM_ADDRESS`, `RESEND_FROM_NAME` placeholders |
| `package.json` | Modify | Add `resend` dependency |

**`EmailService` interface contract:**

```typescript
interface EmailService {
  sendVerificationEmail(to: string, token: string, expiresAt: Date): Promise<void>;
  sendPasswordResetEmail(to: string, token: string, expiresAt: Date): Promise<void>;
  sendSecurityNotificationEmail(to: string, event: SecurityEvent): Promise<void>;
}
```

**Dependencies:**

- Step 7 complete (Better Auth configured; token issuance available).
- Resend account created; API key available in development `.env.local`.
- Sender email domain available (may use Resend sandbox domain in development).

**Security Considerations:**

- `RESEND_API_KEY` must only be accessed server-side. It must never appear in any Client Component, `app/` page, or anywhere that could be bundled into client-side JavaScript.
- Verification and password reset links must use **short-lived, single-use, cryptographically random tokens** stored in the database (not predictable or reversible). Tokens expire according to the schedule defined in Step 9.
- The `EmailService` interface must be the only point of contact with the Resend SDK. No other module should import the Resend SDK directly — this enforces provider portability and prevents scattered API key access.
- In production: sender domain must have SPF, DKIM, and DMARC records configured. Document this as a production deployment prerequisite.
- Separate API keys for development and production. The development key must have restricted permissions (send-only, sandbox if available).
- Email templates must not include sensitive user data beyond name and the action link. Do not include passwords, session tokens, or balance data in emails.

**Acceptance Criteria:**

- [ ] `lib/email.ts` exports `EmailService` interface and `ResendEmailService` class.
- [ ] A development test call to `emailService.sendVerificationEmail(...)` delivers an email to the test inbox (Resend dashboard confirms delivery).
- [ ] `RESEND_API_KEY` does not appear in any file tracked by git.
- [ ] `npm run type-check` passes.
- [ ] Email templates render correctly (reviewed in Resend dashboard preview or local preview tool).

**Tests Required:**

- Manual: Send a test verification email via `lib/email.ts` in a one-off script; confirm delivery in Resend dashboard.
- Manual: Confirm `RESEND_API_KEY` is not in `git log`, `git diff`, or any committed file.

**Dependencies on Earlier Steps:** Step 7 (for token issuance integration in Step 9), Step 5 (database for token storage).

---

### Step 9 — Registration and Email Verification

**Objective:** Implement user registration (email + password), secure token-based email verification, and the post-registration waiting state. Unverified users cannot access business data. Verified-but-unapproved users are held at a pending screen.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `app/(auth)/register/page.tsx` | Create | Registration form (email, password, confirm password, full name) |
| `app/(auth)/register/actions.ts` | Create | Server Action: validate input, create user (unverified), issue verification token, send email |
| `app/(auth)/verify-email/page.tsx` | Create | Verification landing page (token from URL query param) |
| `app/(auth)/verify-email/actions.ts` | Create | Server Action: validate token, mark email verified, redirect to pending |
| `app/(auth)/pending/page.tsx` | Create | "Awaiting owner approval" screen shown to verified-but-unapproved users |
| `app/(auth)/login/page.tsx` | Create | Login form (email, password) |
| `app/(auth)/login/actions.ts` | Create | Server Action: authenticate via Better Auth, redirect |
| `prisma/schema.prisma` | Modify | Ensure `emailVerified` and `approvalStatus` fields on `User`; add `EmailVerificationToken` model |
| `prisma/migrations/` | Modify | Migration for new fields |
| `lib/auth-utils.ts` | Create | `requirePermission(session, permissionKey)` stub (full RBAC in Step 13); `requireVerifiedApprovedUser(session)` guard |

**Token requirements:**

- Verification tokens: cryptographically random (32 bytes, hex or base64url), stored hashed in the database, single-use, expire in 24 hours.
- Clicking an expired or already-used link renders a clear error with a "resend verification email" option.

**Dependencies:**

- Step 8 complete (email sending works).
- Step 7 complete (Better Auth configured).
- Step 6 complete (Prisma and database ready).

**Security Considerations:**

- **Never store verification tokens in plaintext.** Store a SHA-256 hash of the token; compare the hash of the submitted token against the stored hash. The raw token is in the email URL only.
- Password hashing: Better Auth handles this internally (bcrypt or argon2 depending on configuration). Confirm the algorithm in the Better Auth docs for v1.7.x.
- Registration must enforce: minimum password length (12 characters recommended), maximum length (128 characters to prevent DoS via large bcrypt input), basic complexity.
- Rate-limit the registration and verification endpoints to prevent abuse (5 attempts per IP per hour is a reasonable starting point for development; exact limits are a production deployment decision).
- Server Actions must validate all inputs server-side. Client-side validation is for UX only — never trusted.
- Do not reveal whether an email address is registered (avoid "that email is already taken" on registration — use "if this email is not registered, a verification email has been sent").
- After successful verification, the token must be deleted or marked used immediately in the same transaction that marks the email as verified.

**Acceptance Criteria:**

- [ ] A new user can register, receive a verification email, click the link, and reach the pending screen.
- [ ] An unverified user cannot access any business page — `proxy.ts` or the Server Action guard redirects them.
- [ ] A verified-but-unapproved user reaches the pending screen and cannot access business data.
- [ ] Reusing an expired or already-used verification token renders an appropriate error.
- [ ] `npm run type-check` passes.

**Tests Required:**

- Manual: Full registration → email → verification → pending screen flow.
- Manual: Attempt to access `/dashboard` as unverified user → redirect confirmed.
- Manual: Reuse a verification link → error page shown.

**Dependencies on Earlier Steps:** Steps 6, 7, 8.

---

### Step 10 — Owner Approval Workflow

**Objective:** Implement the owner-only screen for reviewing and approving or rejecting new user registrations. Approved users gain access to business data according to their assigned role. Rejected users receive a notification email.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `app/(owner)/users/pending/page.tsx` | Create | Owner view: list of verified-but-pending users |
| `app/(owner)/users/pending/actions.ts` | Create | Server Actions: `approveUser(userId)`, `rejectUser(userId, reason)` |
| `app/(owner)/users/[userId]/page.tsx` | Create | User detail view for the owner |
| `lib/email-templates/account-approved.tsx` | Create | Email sent to user upon approval |
| `lib/email-templates/account-rejected.tsx` | Create | Email sent to user upon rejection (includes reason) |
| `prisma/schema.prisma` | Modify | Ensure `User.approvalStatus` enum (`PENDING`, `APPROVED`, `REJECTED`); `approvedAt`, `approvedByUserId`, `rejectionReason` fields |
| `prisma/migrations/` | Modify | Migration for approval fields |
| `lib/auth-utils.ts` | Modify | Add `requireOwner(session)` guard used in owner-only Server Actions |

**Dependencies:**

- Step 9 complete (users can register and verify email).
- Step 7 complete (session management active).
- An owner user must exist in the database to test this step (seeded or manually inserted).

**Security Considerations:**

- **Backend authorization is mandatory.** The `approveUser` and `rejectUser` Server Actions must call `requireOwner(session)` before performing any database write. The UI restriction alone is not sufficient.
- The first owner user must be bootstrapped securely — either via a seed script that runs only in development, or via a one-time CLI command. The bootstrap mechanism must not be accessible via any HTTP endpoint.
- Approval and rejection events must be written to the audit log (even if the full audit system is built later — log to a simple `AuditEvent` table or the `User` record's history fields at minimum).
- Rejection reason must not be logged in a way that could expose sensitive information (e.g., avoid logging the full reason to stdout in production).

**Acceptance Criteria:**

- [ ] Owner can view the list of pending users.
- [ ] Owner can approve a user; user receives approval email and gains access.
- [ ] Owner can reject a user with a reason; user receives rejection email.
- [ ] A non-owner user attempting to access `/owner/users/pending` is rejected with a 403 (not a redirect that exposes the page exists).
- [ ] Approval and rejection are recorded in the database with timestamps and actor.
- [ ] `npm run type-check` passes.

**Tests Required:**

- Manual: Approve a pending user → confirm access granted → email received.
- Manual: Reject a user → confirm email with reason received.
- Manual: Attempt approval action as a non-owner → confirm 403.

**Dependencies on Earlier Steps:** Steps 7, 9.

---

### Step 11 — Optional TOTP Enrollment and Recovery

**Objective:** Enable the Better Auth two-factor plugin for TOTP (Time-based One-Time Password), implement the enrollment flow for users who opt in, implement the TOTP verification step at login, and implement the recovery code workflow. TOTP is optional for agents; the owner may configure it as required for specific roles.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `lib/auth.ts` | Modify | Enable `twoFactor()` plugin in the Better Auth instance |
| `app/(auth)/totp/enroll/page.tsx` | Create | TOTP enrollment: display QR code, verify first code, save |
| `app/(auth)/totp/enroll/actions.ts` | Create | Server Action: generate TOTP secret, return QR URI, verify enrollment code |
| `app/(auth)/totp/verify/page.tsx` | Create | TOTP challenge page (shown after password at login if TOTP is enrolled) |
| `app/(auth)/totp/verify/actions.ts` | Create | Server Action: verify TOTP code, complete session establishment |
| `app/(auth)/totp/recovery/page.tsx` | Create | Recovery code entry page (alternative to TOTP code) |
| `app/(settings)/security/page.tsx` | Create | User security settings: TOTP enrollment status, regenerate recovery codes |
| `prisma/schema.prisma` | Modify | Better Auth two-factor tables (added automatically by plugin migration) |
| `prisma/migrations/` | Modify | Migration for two-factor tables |

**Dependencies:**

- Step 7 complete (Better Auth instance configured; two-factor plugin included).
- Step 9 complete (login flow complete — TOTP challenge is inserted into the login sequence).

**Security Considerations:**

- TOTP secrets must be stored encrypted at rest if the database does not provide column-level encryption. If stored as plaintext, document this as a known limitation and a production hardening item.
- Recovery codes must be single-use, cryptographically random, and stored hashed. Display them once at enrollment; they cannot be retrieved again.
- After recovery code use, immediately invalidate all other recovery codes and prompt the user to re-enroll TOTP or generate new recovery codes.
- TOTP verification must enforce a reasonable time window (±1 step, i.e., 30-second window). Do not widen the window without explicit justification.
- Brute-force protection: TOTP verification must rate-limit attempts (5 failures → temporary lockout).
- TOTP enrollment must require the user to successfully verify one code before the secret is persisted — prevents enrollment of a misconfigured authenticator.

**Acceptance Criteria:**

- [ ] A user can enroll TOTP via the security settings page.
- [ ] After enrollment, login presents a TOTP challenge after correct password.
- [ ] A valid TOTP code completes login; an invalid code is rejected.
- [ ] Recovery codes are displayed once at enrollment and work as a login alternative.
- [ ] A used recovery code cannot be reused.
- [ ] A user without TOTP enrolled bypasses the TOTP challenge step.
- [ ] `npm run type-check` passes.

**Tests Required:**

- Manual: Enroll TOTP → log out → log in → verify TOTP code accepted.
- Manual: Use a recovery code → confirm it is invalidated after use.
- Manual: Confirm TOTP-less users log in without challenge.

**Dependencies on Earlier Steps:** Steps 7, 9.

---

### Step 12 — Session Inactivity and Revocation

**Objective:** Implement session inactivity timeout (30-minute expiry, 5-minute sliding renewal), implement server-side session revocation (owner can terminate any session; users can terminate their own sessions), and confirm that revoked sessions are immediately rejected.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `lib/auth.ts` | Verify | Confirm `expiresIn: 1800`, `updateAge: 300`, `cookieCache: { enabled: false }` |
| `app/(settings)/security/sessions/page.tsx` | Create | Active sessions list for the current user; "Sign out all other sessions" action |
| `app/(settings)/security/sessions/actions.ts` | Create | Server Action: `revokeSession(sessionId)`; `revokeAllOtherSessions()` |
| `app/(owner)/users/[userId]/sessions/page.tsx` | Create | Owner view: active sessions for a specific user; revoke individual or all sessions |
| `app/(owner)/users/[userId]/sessions/actions.ts` | Create | Server Action: owner `revokeUserSession(userId, sessionId)`; `revokeAllUserSessions(userId)` — requires `requireOwner(session)` |
| `lib/session.ts` | Modify | Add `revokeSession()` and `revokeAllSessionsForUser()` helpers |

**Session configuration confirmation:**

| Setting | Value | Reason |
|---|---|---|
| `expiresIn` | 1800 s (30 min) | Idle timeout |
| `updateAge` | 300 s (5 min) | Sliding window renewal on activity |
| `cookieCache` | disabled | Ensures revoked sessions fail on next request |

**Dependencies:**

- Step 7 complete (Better Auth session management active).
- Step 10 complete (owner role guard available).

**Security Considerations:**

- Because `cookieCache` is disabled, every request hits the database to validate the session. This is intentional — it means session revocation takes effect on the very next request, with no cache grace period.
- Session revocation (owner terminating a user's session) must be authorized server-side with `requireOwner(session)`. A user may only revoke their own sessions.
- Revocation must delete or invalidate the session record in the database, not just clear the client cookie. If only the cookie is cleared, an attacker with the cookie value could still use the session.
- Log session revocation events (who revoked which session, timestamp, actor) to the audit log.
- "Sign out all other sessions" is a standard security measure after a password change or security event — ensure it is accessible from the security settings page.

**Acceptance Criteria:**

- [ ] A session that has been idle for more than 30 minutes is rejected on the next request.
- [ ] Active use renews the session (sliding window confirmed by inspecting session `updatedAt`).
- [ ] A user can view and revoke their own active sessions.
- [ ] An owner can revoke any user's sessions.
- [ ] A revoked session is rejected on the very next request (not after a cache window).
- [ ] Session revocation events appear in the audit log.
- [ ] `npm run type-check` passes.

**Tests Required:**

- Manual: Obtain a session cookie → revoke via UI → attempt request with the same cookie → `401` or redirect to login confirmed.
- Manual: Confirm `updateAge` behavior by making a request within 5 minutes and observing the session `updatedAt` timestamp update.

**Dependencies on Earlier Steps:** Steps 7, 10.

---

### Step 13 — GameOps RBAC Integration

**Objective:** Implement the GameOps custom role-based access control system using the ROLES, PERMISSIONS, USER_ROLES, and ROLE_PERMISSIONS tables. Implement the `requirePermission(session, permissionKey)` utility used by all protected Server Actions and Route Handlers. Assign the owner role to the bootstrapped owner user.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `prisma/schema.prisma` | Modify | Add `Role`, `Permission`, `UserRole`, `RolePermission` models |
| `prisma/migrations/` | Modify | Migration for RBAC tables |
| `prisma/seed.ts` | Create | Seed: insert base roles (`owner`, `agent`) and all permission keys; assign owner role to bootstrapped owner user |
| `lib/rbac.ts` | Create | `requirePermission(session, permissionKey)`: fetches user's effective permissions, throws 403 if not held; `hasPermission(session, permissionKey)`: boolean variant for conditional UI |
| `lib/auth-utils.ts` | Modify | Replace `requirePermission` stub with import from `lib/rbac.ts` |
| `app/(owner)/roles/page.tsx` | Create | Owner view: role and permission management |
| `app/(owner)/roles/actions.ts` | Create | Server Actions: `createRole()`, `assignPermissionToRole()`, `assignRoleToUser()` — all guarded by `requireOwner(session)` |

**Permission key taxonomy (initial set — expandable):**

| Permission Key | Scope |
|---|---|
| `shift:open` | Open a new shift |
| `shift:close` | Submit a shift closing |
| `shift:view` | View shift records |
| `vendor:add` | Submit a vendor addition |
| `vendor:add:late` | Submit a late vendor addition (requires owner approval) |
| `correction:request` | Submit a correction request |
| `correction:approve` | Approve or reject correction requests (owner only) |
| `report:view` | View reports |
| `report:generate` | Trigger report generation |
| `admin:users` | Manage user accounts |
| `admin:roles` | Manage roles and permissions |
| `admin:games` | Manage game configuration |

**Dependencies:**

- Step 10 complete (owner bootstrap and approval workflow established).
- Step 7 complete (session available in Server Actions).
- Step 6 complete (Prisma ready for new models).

**Security Considerations:**

- **The Better Auth RBAC plugin must NOT be used.** The GameOps RBAC tables (`Role`, `Permission`, `UserRole`, `RolePermission`) are the sole authorization authority. Any use of Better Auth's built-in role system would create a split authority problem.
- `requirePermission` must query the database on every call — no in-memory caching — to ensure revoked permissions take effect immediately.
- Permission checks must occur in Server Actions and Route Handlers, not in Client Components or `proxy.ts`. UI-level hiding is a usability convenience only.
- The seed script must be idempotent (safe to run multiple times without duplicating roles or permissions).
- Permission key strings must be validated against an enum or const object — prevent typos from silently granting no access rather than failing loudly.
- The owner role assignment must not be configurable via any HTTP endpoint — it is set only via the seed script or a one-time owner bootstrap CLI command.

**Acceptance Criteria:**

- [ ] `npx prisma db seed` runs without errors and inserts base roles and permissions.
- [ ] A user with the `shift:open` permission can call the `openShift` Server Action.
- [ ] A user without the `shift:open` permission receives a 403 from the same action.
- [ ] The owner can assign roles to users via the roles management UI.
- [ ] `npm run type-check` passes.
- [ ] `requirePermission` with an unknown permission key fails loudly (TypeScript compile error or runtime throw) rather than silently allowing access.

**Tests Required:**

- Manual: Assign a role with one permission; confirm the guarded action allows access.
- Manual: Remove the permission; confirm the action returns 403.
- Manual: Attempt to access the roles management page as a non-owner → 403.

**Dependencies on Earlier Steps:** Steps 6, 7, 10.

---

### Step 14 — Initial Automated Tests

**Objective:** Establish the Vitest and Playwright test infrastructure, write the first unit tests for critical business logic (token generation/hashing, `requirePermission`, Net Credit Movement formula), and write the first Playwright end-to-end test for the registration and login flow. Establish the CI test script.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `vitest.config.ts` | Create | Vitest configuration: test file patterns, coverage settings, alias resolution |
| `tests/unit/lib/auth-utils.test.ts` | Create | Unit tests: `requirePermission` allows/denies correctly; `requireOwner` guards correctly |
| `tests/unit/lib/rbac.test.ts` | Create | Unit tests: permission lookup returns correct boolean; unknown key behavior |
| `tests/unit/lib/email.test.ts` | Create | Unit tests: `EmailService` interface; mock Resend client; verify token hashing |
| `tests/unit/business/net-credit-movement.test.ts` | Create | Unit tests: `netCreditMovement = opening + vendorAdditions - closing`; edge cases (zero values, large integers) |
| `tests/e2e/auth/registration.spec.ts` | Create | Playwright test: register → verify email (via test token intercept) → pending screen |
| `tests/e2e/auth/login.spec.ts` | Create | Playwright test: login with valid credentials → dashboard; invalid credentials → error |
| `playwright.config.ts` | Create | Playwright configuration: baseURL, test directory, browser config |
| `package.json` | Modify | Add `test`, `test:unit`, `test:e2e`, `test:coverage` scripts |

**Dependencies:**

- Step 13 complete (RBAC and all core business logic in place).
- Vitest and Playwright installed.
- A test database (separate from development) or database transaction rollback strategy for integration tests.

**Security Considerations:**

- Tests must not use production API keys, real email addresses, or real database connections unless explicitly scoped to a sandboxed test environment.
- Test environment variables (`RESEND_API_KEY`, `DATABASE_URL`, `BETTER_AUTH_SECRET`) must be separate from development and production values and must not be committed.
- Do not mock the database for integration tests — this was a past source of production divergence (see project memory). Unit tests that test pure functions are exempt; integration tests must use a real (test) database.
- Playwright tests must not store session cookies or tokens in test artifacts that could be committed to the repository.
- Coverage reports must be excluded from git (add `coverage/` to `.gitignore`).

**Acceptance Criteria:**

- [ ] `npm run test:unit` passes all unit tests with zero failures.
- [ ] `npm run test:e2e` completes the registration and login flows without errors.
- [ ] Code coverage report generates without errors (target is not yet mandated; baseline established here).
- [ ] No test uses a production API key or real email address.
- [ ] `npm run type-check` passes.

**Tests Required:**

This step IS the test implementation step. Post-implementation verification:

- Run `npm run test:unit` → all pass.
- Run `npm run test:e2e` → registration and login flows pass.
- Confirm `coverage/` is in `.gitignore`.

**Dependencies on Earlier Steps:** Steps 6, 7, 8, 9, 10, 13.

---

### Step 15 — Local Development Verification

**Objective:** Perform a full end-to-end local development verification: start all services from a clean state, run the complete user lifecycle (registration through RBAC-protected access), confirm all automated tests pass, and produce a readiness checklist confirming Phase 1 is complete and the codebase is ready for Product Owner review before Phase 2 begins.

**Files Expected to Be Created or Modified:**

| File | Action | Purpose |
|---|---|---|
| `docs/planning/07-phase1-implementation-plan.md` | Modify | Mark each step as complete; add verification results |
| `CLAUDE.md` | Modify | Update "Current Project Stage" to reflect Phase 1 complete; remove "Implementation Hold" section if authorized |

**Verification checklist:**

| Check | Command | Expected Result |
|---|---|---|
| Node.js version | `node --version` | 20.9+ |
| Database up | `docker compose ps` | Healthy |
| Migrations current | `npx prisma migrate status` | No pending migrations |
| TypeScript clean | `npm run type-check` | Exit 0 |
| Lint clean | `npm run lint` | Exit 0 |
| Unit tests pass | `npm run test:unit` | All pass |
| E2E tests pass | `npm run test:e2e` | All pass |
| Dev server starts | `npm run dev` | No errors |
| Registration flow | Manual | User can register |
| Email verification | Manual | Verification email delivered (Resend dashboard) |
| Owner approval | Manual | Owner can approve user |
| Login and session | Manual | Session established, idle timeout works |
| TOTP (optional) | Manual | Enrollment and challenge work if enabled |
| RBAC permission | Manual | Permission grant/deny confirmed |
| Session revocation | Manual | Revoked session rejected immediately |
| No secrets in git | `git log --all -S "sk_"` | No matches |

**Dependencies:**

- Steps 1–14 complete.

**Security Considerations:**

- Before marking Phase 1 complete, run `git log --all --full-history -- "**/.env*"` to confirm no `.env` files were accidentally committed at any point in history.
- Run `grep -r "RESEND_API_KEY" --include="*.ts" --include="*.tsx" src/ app/ lib/` to confirm the API key is never referenced in a way that could reach client-side bundles.
- Review all Server Actions to confirm `requirePermission` or `requireOwner` is called before any database write.
- Confirm that `proxy.ts` contains only the two gates (session presence, account status) and no business logic.

**Acceptance Criteria:**

- [ ] All items in the verification checklist pass.
- [ ] Zero TypeScript errors.
- [ ] Zero lint errors.
- [ ] All unit and E2E tests pass.
- [ ] No secrets in git history.
- [ ] Product Owner has been notified that Phase 1 is ready for review.

**Tests Required:**

- Run the full verification checklist above.
- Present results to the Product Owner before Phase 2 begins.

**Dependencies on Earlier Steps:** Steps 1–14 (all).

---

## Step Dependency Summary

```
Step 1  ──────────────────────────── Environment Preflight
Step 2  ── depends on: 1 ─────────── Next.js Scaffolding
Step 3  ── depends on: 2 ─────────── TypeScript/Lint
Step 4  ── depends on: 3 ─────────── Tailwind/Design System
Step 5  ── depends on: 1, 2 ──────── PostgreSQL Dev Environment
Step 6  ── depends on: 5 ─────────── Prisma 7 Init
Step 7  ── depends on: 6 ─────────── Better Auth Integration
Step 8  ── depends on: 7, 5 ──────── Resend Integration
Step 9  ── depends on: 6, 7, 8 ───── Registration & Email Verification
Step 10 ── depends on: 7, 9 ──────── Owner Approval Workflow
Step 11 ── depends on: 7, 9 ──────── TOTP Enrollment & Recovery
Step 12 ── depends on: 7, 10 ─────── Session Inactivity & Revocation
Step 13 ── depends on: 6, 7, 10 ──── GameOps RBAC Integration
Step 14 ── depends on: 6, 7, 8,
                        9, 10, 13 ─── Initial Automated Tests
Step 15 ── depends on: 1–14 ──────── Local Dev Verification
```

Steps 4, 5 can run in parallel with each other after Step 3 is complete (they have no dependency on each other). Steps 11 and 12 can run in parallel with each other after Step 10 is complete.

---

## Open Items and Notes

| Item | Detail | Blocking? |
|---|---|---|
| Synchronous chain limit (N-8) | Pre-go-live benchmark needed to establish threshold for async queue | No — not in Phase 1 |
| SPF/DKIM/DMARC for Resend | Sender domain DNS records must be configured before production launch | No — not in Phase 1 |
| Rate limiting | TOTP and registration endpoints note rate limiting as a requirement; exact limits and mechanism (middleware, library) are deferred to Phase 2 | No |
| Test database isolation | Step 14 notes that integration tests must use a real (test) database. The isolation strategy (separate DB, transaction rollback, testcontainers) must be decided before Step 14 begins | No — decided at Step 14 |
| Prisma 8 RC warning | `npm install prisma` without a version pin installs `8.0.0-rc.43` as of December 2026. This is a critical install-time hazard. Pin must be `prisma@^7.0.0` | Applies at Step 6 |

---

## Revision History

| Version | Date | Author | Summary |
|---|---|---|---|
| 1.0 | 2026-12-13 | System Architect (AI) | Initial plan submitted for PO review. Implementation on hold. |
