05_CLAUDE_MASTER_INSTRUCTIONS.md

# DOCUMENT 05 — UI/UX DESIGN SPECIFICATION

**Project:** Multi-Game Credit and Shift Management System  
**Document:** UI/UX Design Specification  
**Version:** 1.1 — Updated with Approved Decisions  
**Status:** Draft for review — Aligned with SRS v1.1, DB Design v1.1, Architecture v1.1, API v1.1  
**Design style:** Modern SaaS  
**Themes:** Light and Dark  
**Primary starting screen:** Agent Dashboard  
**Related documents:** PRD, System Architecture v1.1, SRS v1.1, Database Design v1.1, API Design v1.1

---

## 1. Design Objectives

The application should provide a professional, modern, intuitive experience for both agents and owners.

Primary objectives:

1. Make daily shift operations simple.
2. Reduce manual data-entry mistakes.
3. Make balances and vendor additions easy to review.
4. Provide clear shift status and handover information.
5. Keep the interface responsive across desktop, tablet, and mobile browsers.
6. Support light and dark themes.
7. Enforce role-based access in every screen.
8. Make important actions and warnings easy to understand.
9. Clearly distinguish hard discrepancies from review warnings.
10. Preserve finalized records and display corrections as separate adjustments.

## 2. Design System

### 2.1 Visual style

Modern SaaS interface with:
- Clean layouts.
- Consistent spacing.
- Rounded cards and subtle borders.
- Clear typography.
- Professional data tables.
- Simple icons.
- Minimal visual clutter.
- Consistent button styles.

### 2.2 Themes

The application supports both light and dark themes.

Users can:
- Select Light.
- Select Dark.
- Optionally follow the device appearance preference.

The selected preference should be saved per user.

### 2.3 Color semantics

| Purpose | Visual treatment |
|---|---|
| Primary actions | Primary brand color |
| Successful operation | Green with check icon |
| Pending action | Amber with clock icon |
| **Hard Discrepancy** (objective data issue) | **Red with error icon** |
| **Review Warning** (unusual pattern, owner threshold) | **Amber with warning icon** |
| Error or failed operation | Red with error icon |
| Informational content | Blue |
| Disabled controls | Neutral gray |
| Owner-only content | Subtle lock badge or restricted indicator |
| Superseded or invalidated report | Muted styling with status badge |

Color must not be the only way to communicate status. All alerts, warnings, and errors must also display a text label and an icon.

**Hard Discrepancy vs Review Warning:** These are visually distinct categories. A Hard Discrepancy indicates an objective data problem the system identified independently (missing balance, mismatched opening, duplicate entry). A Review Warning indicates an unusual pattern that may require owner judgment (net movement outside configured threshold). Both allow shift submission to proceed in Version 1 — neither is a hard block. The UI must communicate this clearly so agents understand they can still submit while flagged items require attention.

### 2.4 Typography

Use a clean, readable sans-serif font.

- Page headings: prominent and clear.
- Section headings: medium emphasis.
- Body text: comfortable reading size.
- Numeric balances: tabular numerals for alignment.
- Supporting text: smaller but readable.

## 3. Application Navigation

### Agent navigation

1. Dashboard
2. My Shift
3. Vendor Additions (includes Late-Entry Request submission and tracking)
4. Shift History
5. Notifications
6. My Profile

### Owner navigation

1. Dashboard
2. Game Management
3. Shift Management (Shift Definitions and Session Scheduling)
4. Vendor Additions
5. Reconciliation and Alerts
6. Reports and Analytics
7. User Management
8. Roles and Permissions
9. Correction Approval Center (Correction Requests and Late-Entry Requests)
10. Settings
11. My Profile

Navigation items must be displayed according to the authenticated user's permissions. Owner-only sections must not appear in agent navigation.

## 4. Agent Dashboard

### 4.1 Purpose

The agent dashboard is the primary workspace for daily operations.

It must allow an agent to understand:
- Which shift they are assigned to.
- Whether the shift is scheduled, open, in draft, or finalized.
- What opening balances were inherited and from which prior shift.
- How many credits were added by vendors.
- Which games require closing balances.
- Whether there are pending alerts or actions.

### 4.2 Dashboard states

The agent dashboard adapts to the current shift state.

**State A — Scheduled (shift not yet opened)**

Display:
- Shift name, assigned agent, and planned times.
- A prominent **Open Shift** button.
- Opening balances inherited from the previous finalized shift (read-only preview).
- Label indicating the source: "Opening balances from [Previous Shift Name] finalized on [date]."

After the agent clicks Open Shift, display a confirmation step showing:
- Shift name and planned times.
- Opening balances for each applicable game.
- A confirm button to proceed and an option to cancel.

After confirmation, the shift moves to Open state and the standard dashboard view loads.

**State B — Open, Draft, or Submitted (shift in progress)**

Standard operational view described in Sections 4.3–4.4.

**State C — Blocked (previous shift not finalized)**

If the previous shift has not been finalized, the system must not allow opening and must display a clear blocked state:
- Message: "This shift cannot be opened until the previous shift is finalized."
- Identity of the unfinalized prior shift.
- Instructions to contact the owner.
- No Open Shift button displayed.

**State D — Finalized**

Read-only view of the completed shift. All balance fields locked.

### 4.3 Dashboard layout (open/active state)

The dashboard uses two complementary balance presentation styles:

**A. Summary cards**

Display an at-a-glance summary:
- Total opening balance across applicable games.
- Total vendor additions during the shift.
- Number of active games.
- Number of closing balances completed.

**B. Detailed game table**

Display each game with:
- Game name.
- Opening balance.
- Source label: "From [shift name] on [date]" (tooltip or subtle inline label).
- Vendor additions.
- Closing balance, when entered.
- Net credit movement, when calculated.
- Closing status.
- Alert indicator if applicable (Hard Discrepancy = Red, Review Warning = Amber).

Summary cards and the detailed table must use the same underlying data and update consistently.

### 4.4 Dashboard wireframe (open state)

```text
+--------------------------------------------------------------+
| GAMEOPS                         Notifications     Profile     |
+--------------------------------------------------------------+
| Sidebar         | Agent Dashboard                            |
|                 |                                             |
| Dashboard       | Current Shift: Morning                      |
| My Shift        | Status: OPEN  |  Agent: [Name]              |
| Vendor Additions| Opened: [Date / Time]                       |
| Shift History   |                                             |
| Notifications   | +-------------+ +-------------+              |
| My Profile      | | Opening     | | Vendor      |              |
|                 | | Balance     | | Additions   |              |
|                 | | 12,500      | | 2,000       |              |
|                 | +-------------+ +-------------+              |
|                 |                                             |
|                 | +-------------+ +-------------+              |
|                 | | Active Games| | Closing     |              |
|                 | | 3           | | Completed   |              |
|                 | |             | | 1 of 3      |              |
|                 | +-------------+ +-------------+              |
|                 |                                             |
|                 | Game Balances                               |
|                 | Game   Opening  Source  Added  Closing  Status     |
|                 | Alpha  5,000   [shift] 1,000   --       Open       |
|                 | Beta   4,500   [shift]   500   --       Open       |
|                 | Gamma  3,000   [shift]   500 4,800  ⚠ Warning      |
|                 |                                             |
|                 | [Record Vendor Addition]                    |
|                 | [Enter Closing Balances]                    |
|                 | [View Previous Shift]                       |
|                 |                                             |
+--------------------------------------------------------------+
```

All numbers above are illustrative. The ⚠ warning indicator is Amber for Review Warning and Red (!) for Hard Discrepancy.

### 4.5 Dashboard quick actions

Primary actions:
- Record Vendor Addition.
- Enter Closing Balances.
- View Previous Shift.

Actions must be permission-controlled. Closing Balance entry is only available to the assigned agent for the current shift.

## 5. Vendor Addition Screen

### Purpose

Allow agents to record credits received from a vendor without entering customer transactions.

### Required fields

| Field | Requirement |
|---|---|
| Game | Select an active game |
| Credit quantity | Whole-number input; decimals rejected |
| Occurred at | Actual vendor addition date and time |
| Reference note | Optional explanation |

### User workflow

1. Open Vendor Additions.
2. Select the game.
3. Enter the credit quantity.
4. Confirm the actual addition date and time.
5. Review the information.
6. Submit.
7. Display a success confirmation.

The system must associate the entry with the appropriate open shift.

**Late-entry trigger:** If no open shift is available for the entered `occurredAt` time (because the relevant shift is finalized), the system must inform the agent and offer a **Submit Late-Entry Request** action instead. This transitions to the Late-Entry Request Screen (Section 6).

### Vendor addition list

The agent can view their recorded vendor additions for the current shift, filtered by game or time.

## 6. Late-Entry Request Screen

### Purpose

Allow an agent to formally request that a vendor addition be applied to a finalized shift that has already closed.

This screen is used when a vendor addition was not recorded before the relevant shift was finalized.

### Agent submission workflow

1. Agent is redirected here from the Vendor Addition Screen (late-entry trigger) or navigates via Vendor Additions > Late-Entry Requests.
2. Screen displays: affected game, affected finalized shift (auto-populated or selectable), credit quantity, occurred-at timestamp.
3. Agent enters a mandatory **Request Reason** explaining why the addition was not recorded in time.
4. Agent reviews the submission summary.
5. Agent submits the request.
6. System creates a pending request and notifies the owner.
7. Confirmation displayed to the agent.

### Required fields

| Field | Requirement |
|---|---|
| Game | Pre-filled or selectable active game |
| Affected finalized shift | Pre-filled or selectable finalized shift |
| Credit quantity | Whole-number input |
| Occurred at | Actual addition date and time (UTC submitted, displayed in America/Chicago) |
| Request reason | Mandatory text; submit disabled until non-empty |

### Agent: My Late-Entry Requests view

Accessible via Vendor Additions > Late-Entry Requests.

Displays:
- All submitted late-entry requests for this agent.
- Status badge: Pending (Amber), Approved (Green), Rejected (Red).
- Request reason submitted by agent.
- Owner decision reason when a decision has been made.
- Submission timestamp and decision timestamp.

A rejected request is read-only. An approved request shows the applied addition and links to the affected shift.

## 7. Shift Opening Screen

### Purpose

Provide a controlled opening workflow.

### Display

- Assigned agent.
- Shift name and shift definition reference.
- Planned shift information.
- Actual opening timestamp.
- Previous shift details.
- Inherited opening balance for every applicable game.
- **Opening balance source:** Each game's opening balance row includes a subtle label: "Inherited from [Shift Name] finalized on [date]." This may be presented as a tooltip or an inline supporting label.

### Behavior

1. Agent opens the assigned shift.
2. Backend checks assignment and permissions.
3. Backend verifies previous shift finalization.
4. If previous shift is not finalized: blocked state displayed (see Section 4.2 State C).
5. System retrieves previous closing balances.
6. System initializes opening balance snapshots.
7. Shift status becomes Open.

An agent must not manually overwrite an inherited opening balance.

## 8. Shift Closing Screen

### Purpose

Allow the agent to enter the final balance for every applicable active game.

### Layout

| Game | Opening | Vendor additions | Final balance | Alert |
|---|---:|---:|---:|---|
| Game Alpha | 5,000 | 1,000 | Input | — |
| Game Beta | 4,500 | 500 | Input | — |
| Game Gamma | 3,000 | 500 | Input | — |

### Required workflow

1. Agent opens the closing screen.
2. System displays inherited opening balances with source labels.
3. System displays recorded vendor additions.
4. Agent enters each game's final remaining balance (whole numbers only; decimals rejected immediately).
5. Agent saves a draft if needed.
6. Agent can edit the draft.
7. Agent reviews the closing summary.
8. Agent submits the closing.
9. System calculates net credit movement per game.
10. System evaluates alert conditions per game and displays results:
    - **Hard Discrepancy** — Red indicator with error icon and specific description (e.g., "Opening balance does not match previous finalized closing balance"). Text label must accompany the color.
    - **Review Warning** — Amber indicator with warning icon and description (e.g., "Net movement exceeds configured review threshold").
    - Both types allow submission to proceed. The UI clearly states that the agent may submit while flagged items are noted for owner review.
    - If no alerts: Green confirmation per game.
11. The shift is finalized after required checks.
12. Finalized balances become the next shift's opening balances.

### Closing actions

- Save Draft.
- Review Closing.
- Submit Closing.

A confirmation step must be displayed before final submission. If any Hard Discrepancies or Review Warnings are present, the confirmation step must display them prominently before the agent confirms.

The interface must distinguish draft, submitted, and finalized records.

## 9. Shift History Screen

Agents can view:
- Their current shift.
- The immediately preceding shift.
- Previous shift opening balances.
- Previous shift closing balances.
- Vendor additions.
- Finalization timestamp.
- Relevant handover information.
- **Cancelled shifts:** A cancelled shift appears in the history list with a Cancelled status badge (neutral styling). The cancellation reason is displayed. The linked replacement session is shown with a "Replacement for [cancelled shift]" label.

Agents must not receive unrestricted access to all historical business data unless granted the necessary permissions.

## 10. Notifications Screen

The application supports in-app notifications for:

- Shift opening reminders.
- Missing closing balances.
- Owner review alerts (Hard Discrepancy or Review Warning generated).
- Correction request decisions (approved or rejected, with decision reason).
- Late vendor addition decisions (approved or rejected, with decision reason).
- Account approval and rejection.
- Important administrative messages.
- **Shift cancelled:** Agent is notified when their assigned shift is cancelled, with the cancellation reason and the reference to the replacement session.
- **Report regenerated:** Owner is notified when a report previously marked as requiring regeneration has been successfully regenerated.

Notifications can be marked as read.

## 11. Owner Dashboard

The owner dashboard provides business-level visibility.

### Main summary cards

- Active games.
- Current operating period (displayed in America/Chicago local time, e.g., "Business Day: Dec 14 2026").
- Current shift status.
- Total opening balances.
- Total vendor additions.
- Net credit movement.
- Pending approvals (correction requests + late-entry requests combined count).
- **Hard Discrepancy alerts** — count with Red badge.
- **Review Warnings** — count with Amber badge.

Hard Discrepancies and Review Warnings are displayed as separate summary cards with distinct colors to make their category immediately recognizable.

### Analytics

- Daily operational activity.
- Weekly comparisons.
- Monthly comparisons.
- Game-by-game performance.
- Shift performance.
- Historical trends.

All analytics must distinguish net credit movement from actual financial profit or gross customer sales.

## 12. Game Management Screen

Owner capabilities:

- Create a game.
- Edit game details.
- Activate or deactivate a game.
- Review historical game balances.
- View game-specific reports.

**All game management actions are owner-only.** This screen is not accessible to agents unless explicitly granted by role configuration.

### Activation modes

When activating a game, the owner selects:
- **Immediate:** Game becomes active immediately. An initial opening balance input field is required.
- **Next Shift:** Game is included from the next shift onwards.

### Deactivation modes

When deactivating a game, the owner selects:
- **Immediate:** Game becomes inactive immediately. A **Final Balance** input field is required. A confirmation modal summarizes the final balance value and states: "This balance will be preserved as the last closing record for this game." Submission is disabled until a valid whole-number final balance is entered.
- **Next Shift:** Game remains active through the current shift and is excluded from all subsequent shifts. No final balance required at the time of deactivation.

Both deactivation modes preserve all historical records. Deactivated games remain visible in historical reports and shift history.

## 13. Shift Management Screen

### Purpose

Allow the owner to create and manage shift definitions (templates) and schedule shift sessions.

**This screen is owner-only.** Agents do not have access to shift management configuration.

### 13.1 Shift Definitions

The owner manages reusable shift templates.

| Field | Description |
|---|---|
| Shift name | e.g., Morning, Afternoon, Evening |
| Planned start time | HH:MM (displayed in America/Chicago) |
| Planned end time | HH:MM (displayed in America/Chicago) |
| Status | Active / Inactive |

Owner capabilities:
- Create a new shift definition.
- Edit a shift definition.
- Deactivate a shift definition (prevents new sessions from using it; existing sessions unaffected).

### 13.2 Session Scheduling

The owner schedules shift sessions referencing a definition.

| Field | Description |
|---|---|
| Shift definition | Select from active definitions |
| Assigned agent | Select one approved, active agent |
| Scheduled start | Date and time (displayed in America/Chicago) |
| Scheduled end | Date and time (displayed in America/Chicago) |
| Business day | Auto-derived from scheduled start time |

**One-agent-per-session rule:** Only one agent may be assigned per session. The agent selector enforces single selection. Multiple sessions per business day using the same shift definition are permitted; the schedule view shows all sessions in sequence.

### 13.3 Shift Cancellation

The owner may cancel a shift session that is in Scheduled or Open state.

Cancel workflow:
1. Owner selects the shift session.
2. Owner clicks **Cancel Shift**.
3. A confirmation modal appears with a mandatory **Cancellation Reason** text input.
4. The Cancel button in the modal is disabled until the reason field is non-empty.
5. Owner confirms.
6. The shift is marked Cancelled and a linked replacement session is automatically created.
7. The replacement session inherits its opening balance from the most recent valid finalized shift.
8. The replacement session is displayed with a "Replacement for [cancelled shift]" label.
9. The assigned agent receives an in-app notification with the cancellation reason and the replacement session reference.

The cancelled session and its replacement are linked and both visible in the shift session list.

## 14. Correction Approval Center

**This screen is owner-only.** Only the owner may approve or reject correction requests and late-entry requests.

### Purpose

Provide the owner with a single center to review and decide on:
- Correction requests (balance corrections to finalized records).
- Late vendor addition requests (vendor additions missed before finalization).

### Layout

Two tabs:
- **Correction Requests** — balance correction submissions from agents.
- **Late-Entry Requests** — late vendor addition submissions from agents.

Each tab displays a filtered, paginated list with status badges: Pending (Amber), Approved (Green), Rejected (Red).

### Correction request review workflow

1. Owner opens a pending correction request.
2. Screen displays:
   - Requesting agent identity and submission timestamp.
   - Affected game and shift.
   - **Original value** (prominently labeled as the preserved finalized record).
   - **Requested value.**
   - **Request reason** provided by the agent.
3. Owner clicks **Review Impact** (or Impact Preview is shown automatically before the Approve button is enabled).
4. **Impact Preview panel** displays:
   - All affected shift balances (original and projected values).
   - All downstream opening balances that would change.
   - All affected reconciliation results (original and projected net credit movement).
   - All generated report runs that would be marked for regeneration (report type, generation date).
   - Owner reviews the full impact before proceeding.
5. After reviewing the impact preview, the **Approve** and **Reject** buttons become active.
6. Owner selects Approve or Reject.
7. A **Decision Reason** text input is displayed. This field is mandatory for both approval and rejection. The confirm button is disabled until the field is non-empty.
8. Owner enters the decision reason and confirms.
9. System records the decision, triggers recalculation if approved, and notifies the agent.

**Approve behavior:** Original finalized values are preserved. A BALANCE_ADJUSTMENTS record is created. Controlled recalculation updates all downstream records. Affected reports are marked as requiring regeneration.

**Reject behavior:** No records are modified. The rejection and decision reason are recorded and the agent is notified.

The interface must make the distinction between original and corrected data unmistakably clear. Original values must never be visually replaced — they appear alongside the adjustment.

### Late-entry request review workflow

1. Owner opens a pending late-entry request.
2. Screen displays:
   - Requesting agent and submission timestamp.
   - Affected game and affected finalized shift.
   - Credit quantity and occurred-at timestamp.
   - **Request reason** provided by the agent.
3. Owner selects Approve or Reject.
4. A mandatory **Decision Reason** text input is shown. The confirm button is disabled until non-empty.
5. Owner confirms.
6. If approved: addition is applied, affected reconciliation results recalculated, affected reports marked for regeneration, agent notified.
7. If rejected: no records modified, agent notified with decision reason.

No impact preview is required for late-entry requests (the addition is new data, not a correction to existing data). A simple confirmation modal is sufficient.

### Audit history

Each request (both types) retains a full audit trail showing: original value, requested value, request reason, decision, decision reason, timestamps, and actor identities. This information is viewable in the request detail even after a decision is made.

## 15. Reports and Analytics Screen

Report types:

- Daily.
- Weekly.
- Monthly.
- Game comparison.
- Shift comparison.

Export formats:

- PDF.
- Excel.

**Business-day boundary:** The business day begins at **8:00 AM America/Chicago**, following daylight-saving transitions automatically. All report filter date ranges are interpreted in America/Chicago local time. Report period labels display the America/Chicago local date and explicitly note the time zone (e.g., "Business Day: Dec 14 2026 — America/Chicago").

**Report access:** Sensitive reports are accessible to the owner only. All report access follows role-based permissions. Reports available to agents (if granted) show operational data only; owner-only financial details are hidden.

### Report status indicators

Each report entry in the list displays a status badge:

| Status | Visual treatment | Meaning |
|---|---|---|
| Current | Green badge | Report reflects current approved data |
| Superseded | Muted styling + "Superseded" badge | A newer version exists; this report reflects pre-correction data |
| Requires Regeneration | Amber badge + "Regenerate" action | Source data was corrected after this report was generated |

### Version history

Each report has a **Version History** view accessible from the report detail screen. It displays the full chain of versions with:
- Generation timestamp.
- Status at the time of generation.
- Link to view each version.
- Indication of which version superseded which.

### Regeneration workflow

When a report is marked "Requires Regeneration":
1. Owner sees the report with an Amber badge and a **Regenerate** action button.
2. Owner clicks Regenerate.
3. Confirmation modal explains: "A new version of this report will be generated using the latest approved data. The original report will be preserved."
4. Owner confirms.
5. New report run is generated; original is linked and preserved with "Superseded" status.
6. Owner receives an in-app notification when regeneration is complete.

## 16. Application Settings Screen

**This screen is owner-only.** All settings changes are logged in the audit trail.

### Purpose

Allow the owner to configure application-level settings including business-day boundaries and review-warning thresholds.

### Settings displayed

| Setting | Display label | Current value | Editable |
|---|---|---|---|
| Business day start time | Business Day Start | 8:00 AM | No (confirmed as 8:00 AM) |
| Business day time zone | Time Zone | America/Chicago | No (confirmed per architecture) |
| Review warning threshold | Review Warning Threshold | e.g., 20% | Yes |

The business day start time and time zone are confirmed architectural decisions and are displayed as read-only reference values. The review-warning threshold is owner-configurable.

### Review warning threshold

The review-warning threshold defines the net credit movement percentage above which a Review Warning alert is raised for a game in a shift.

The owner enters a percentage value. The input accepts whole numbers only. A preview shows an example: "A game with an opening balance of 5,000 and vendor additions of 0 would trigger a Review Warning if net credit movement exceeds [calculated value] credits."

Changes to the threshold take effect on the next shift submission. Previously recorded alerts are not retroactively re-evaluated.

### Audit trail

Every settings change records: the previous value, the new value, the owner who made the change, and the timestamp. The audit log entry is accessible from the standard Audit Logs section.

## 17. Responsive Design

The application supports:

### Desktop
- Full sidebar navigation.
- Multi-column dashboard cards.
- Detailed tables.
- Full analytics charts.
- Impact preview shown as a full panel alongside the correction request.

### Tablet
- Collapsible navigation.
- Adaptable dashboard cards.
- Responsive tables.
- Impact preview shown as an expandable section.

### Mobile
- Compact navigation.
- Stacked summary cards.
- Simplified balance tables.
- Large touch-friendly actions.
- Clear closing and confirmation workflows.
- Impact preview shown as a scrollable modal.
- Alert category badges visible on game rows.

Mobile users must be able to complete all permitted shift operations without requiring a desktop computer.

## 18. Accessibility and Usability

The application should target WCAG 2.2 AA accessibility principles.

Requirements:
- Keyboard navigation.
- Visible focus indicators.
- Readable contrast (maintained for both Hard Discrepancy red and Review Warning amber on light and dark themes).
- Accessible form labels.
- Clear validation messages.
- Appropriate screen-reader labels.
- Touch-friendly controls.
- Status communicated through text as well as color (all alert categories carry text labels and icons in addition to color coding).
- Confirmation before important irreversible actions.
- Mandatory fields clearly marked; submit disabled until required fields are filled.

## 19. UI State and Error Handling

The interface must support:

- Loading state.
- Empty state.
- Successful submission.
- Validation failure.
- Network failure.
- Permission denied.
- Session expiration.
- Conflict with another operation.
- Pending owner approval.
- **Shift opening blocked** (previous shift not finalized — see Section 4.2 State C).
- **Late-entry trigger** (no open shift for vendor addition — see Section 5).
- **Recalculation in progress** (brief status indicator after correction approval while downstream records are updated).

The application must not show a success state before the backend confirms that an operation succeeded.

## 20. Agent Dashboard Functional Requirements

| ID | Requirement |
|---|---|
| UI-AG-001 | Display authenticated agent identity and assigned shift. |
| UI-AG-002 | Display current shift status and actual opening time. |
| UI-AG-003 | Display opening balance summary cards. |
| UI-AG-004 | Display vendor addition summary cards. |
| UI-AG-005 | Display active game count. |
| UI-AG-006 | Display closing completion count. |
| UI-AG-007 | Display a detailed game balance table with opening balance source labels. |
| UI-AG-008 | Provide a vendor addition action. |
| UI-AG-009 | Provide a closing balance action (available only to the assigned agent). |
| UI-AG-010 | Allow draft saving and editing. |
| UI-AG-011 | Require confirmation before final submission. |
| UI-AG-012a | Display Hard Discrepancy alerts with Red styling, error icon, and descriptive text. |
| UI-AG-012b | Display Review Warning alerts with Amber styling, warning icon, and descriptive text. |
| UI-AG-012c | Clearly communicate that both alert types allow submission to proceed. |
| UI-AG-013 | Display the immediately preceding shift. |
| UI-AG-014 | Display in-app notifications. |
| UI-AG-015 | Support desktop, tablet, and mobile. |
| UI-AG-016 | Support light and dark themes. |
| UI-AG-017 | Enforce user permissions. |
| UI-AG-018 | Prevent unauthorized edits to finalized records. |
| UI-AG-019 | Display "Open Shift" state with confirmation when shift is in Scheduled status. |
| UI-AG-020 | Display blocked state with explanation when previous shift is not finalized. |
| UI-AG-021 | Trigger Late-Entry Request form when vendor addition cannot be associated with an open shift. |
| UI-AG-022 | Display cancelled shift in shift history with reason and link to replacement session. |

## 21. Design Acceptance Criteria

- [ ] Modern SaaS design system established.
- [ ] Light and dark themes supported.
- [ ] Theme preference saved per user.
- [ ] Agent navigation established.
- [ ] Owner navigation established.
- [ ] Summary cards designed.
- [ ] Detailed game table with opening balance source labels designed.
- [ ] Hard Discrepancy (Red) and Review Warning (Amber) visually distinct indicators defined.
- [ ] Agent dashboard Open Shift state (Scheduled → Open) designed.
- [ ] Agent dashboard Blocked state (previous shift unfinalized) designed.
- [ ] Vendor addition workflow designed.
- [ ] Late-entry request submission and status tracking designed (agent).
- [ ] Late-entry request review and approval workflow designed (owner).
- [ ] Shift opening workflow with source traceability designed.
- [ ] Shift closing workflow with alert category display designed.
- [ ] Draft and final submission states defined.
- [ ] Game deactivation with Immediate and Next-Shift mode selection designed.
- [ ] Immediate deactivation requires final balance entry.
- [ ] Shift Definition Management screen designed.
- [ ] Shift session scheduling with one-agent-per-session rule designed.
- [ ] Shift cancellation with mandatory reason and linked replacement display designed.
- [ ] Correction Approval Center with mandatory decision reason designed.
- [ ] Correction impact preview gate before approval designed.
- [ ] Late-entry request approval with mandatory decision reason designed.
- [ ] Reports screen with America/Chicago boundary labeling.
- [ ] Report status indicators (Current, Superseded, Requires Regeneration) designed.
- [ ] Report version history view designed.
- [ ] Report regeneration workflow designed.
- [ ] Application Settings screen designed (owner-only).
- [ ] Review warning threshold configuration designed.
- [ ] Notifications designed with all required event types including cancelled shift and report regeneration.
- [ ] Owner dashboard with separate Hard Discrepancy and Review Warning counts.
- [ ] Responsive behavior defined for all new screens.
- [ ] Accessibility requirements documented.

---

**Document status:** Version 1.1 — Aligned with approved decisions. The design direction, design system, and balance presentation approaches established in Version 1.0 are preserved. Detailed screen prototypes and interaction validation will follow implementation planning.
