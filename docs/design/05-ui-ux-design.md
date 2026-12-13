05_CLAUDE_MASTER_INSTRUCTIONS.md

# DOCUMENT 05 — UI/UX DESIGN SPECIFICATION

**Project:** Multi-Game Credit and Shift Management System  
**Document:** UI/UX Design Specification  
**Version:** 1.0 — Preliminary Design  
**Status:** Draft for review  
**Design style:** Modern SaaS  
**Themes:** Light and Dark  
**Primary starting screen:** Agent Dashboard  
**Related documents:** PRD, System Architecture, SRS, Database Design, API Design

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
| Successful operation | Green |
| Pending action | Amber |
| Error or failed operation | Red |
| Informational content | Blue |
| Disabled controls | Neutral gray |

Color must not be the only way to communicate status. Use text labels and icons as well.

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
3. Vendor Additions
4. Shift History
5. Notifications
6. My Profile

### Owner navigation

1. Dashboard
2. Game Management
3. Shift Management
4. Vendor Additions
5. Reconciliation and Alerts
6. Reports and Analytics
7. User Management
8. Roles and Permissions
9. Correction Approvals
10. Settings
11. My Profile

Navigation items must be displayed according to the authenticated user's permissions.

## 4. Agent Dashboard

### 4.1 Purpose

The agent dashboard is the primary workspace for daily operations.

It must allow an agent to understand:
- Which shift they are assigned to.
- Whether the shift is open, in draft, or finalized.
- What opening balances were inherited.
- How many credits were added by vendors.
- Which games require closing balances.
- Whether there are pending alerts or actions.

### 4.2 Dashboard layout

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
- Vendor additions.
- Closing balance, when entered.
- Net credit movement, when calculated.
- Closing status.

Summary cards and the detailed table must use the same underlying data and update consistently.

### 4.3 Dashboard wireframe

```text
+--------------------------------------------------------------+
| GAMEOPS                         Notifications     Profile     |
+--------------------------------------------------------------+
| Sidebar         | Agent Dashboard                            |
|                 |                                             |
| Dashboard       | Current Shift                               |
| My Shift        | Status: OPEN                                |
| Vendor Additions| Assigned Agent: [Agent Name]                |
| Shift History   | Opened: [Actual Date / Time]                |
| Notifications   |                                             |
| My Profile      | +-------------+ +-------------+              |
|                 | | Opening     | | Vendor      |              |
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
|                 | Game       Opening   Added   Closing Status |
|                 | Alpha      5,000     1,000   --      Open   |
|                 | Beta       4,500       500   --      Open   |
|                 | Gamma      3,000       500   --      Open   |
|                 |                                             |
|                 | [Record Vendor Addition]                    |
|                 | [Enter Closing Balances]                     |
|                 |                                             |
+--------------------------------------------------------------+
```

All numbers above are illustrative.

### 4.4 Dashboard quick actions

Primary actions:

- Record Vendor Addition.
- Enter Closing Balances.
- View Previous Shift.

Actions must be permission-controlled.

## 5. Vendor Addition Screen

### Purpose

Allow agents to record credits received from a vendor without entering customer transactions.

### Required fields

| Field | Requirement |
|---|---|
| Game | Select an active game |
| Credit quantity | Whole-number input |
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

The system must associate the entry with the appropriate shift.

Late entries relating to finalized shifts must use the owner-approval request workflow.

## 6. Shift Opening Screen

### Purpose

Provide a controlled opening workflow.

### Display

- Assigned agent.
- Shift name.
- Planned shift information.
- Actual opening timestamp.
- Previous shift details.
- Inherited opening balance for every applicable game.

### Behavior

1. Agent opens the assigned shift.
2. Backend checks assignment and permissions.
3. Backend verifies previous shift finalization.
4. System retrieves previous closing balances.
5. System initializes opening balance snapshots.
6. Shift status becomes Open.

An agent must not manually overwrite an inherited opening balance.

## 7. Shift Closing Screen

### Purpose

Allow the agent to enter the final balance for every applicable active game.

### Layout

| Game | Opening | Vendor additions | Final balance |
|---|---:|---:|---:|
| Game Alpha | 5,000 | 1,000 | Input |
| Game Beta | 4,500 | 500 | Input |
| Game Gamma | 3,000 | 500 | Input |

### Required workflow

1. Agent opens the closing screen.
2. System displays inherited opening balances.
3. System displays recorded vendor additions.
4. Agent enters each game's final remaining balance.
5. Agent saves a draft if needed.
6. Agent can edit the draft.
7. Agent reviews the closing summary.
8. Agent submits the closing.
9. System calculates net credit movement.
10. System displays applicable review alerts.
11. The shift is finalized after required checks.
12. Finalized balances become the next shift's opening balances.

### Closing actions

- Save Draft.
- Review Closing.
- Submit Closing.

A confirmation step must be displayed before final submission.

The interface must distinguish draft, submitted, and finalized records.

## 8. Shift History Screen

Agents can view:
- Their current shift.
- The immediately preceding shift.
- Previous shift opening balances.
- Previous shift closing balances.
- Vendor additions.
- Finalization timestamp.
- Relevant handover information.

Agents must not receive unrestricted access to all historical business data unless granted the necessary permissions.

## 9. Notifications Screen

The application supports in-app notifications for:

- Shift opening reminders.
- Missing closing balances.
- Owner review alerts.
- Correction request decisions.
- Late vendor addition decisions.
- Account approval and rejection.
- Important administrative messages.

Notifications can be marked as read.

## 10. Owner Dashboard

The owner dashboard provides business-level visibility.

### Main summary cards

- Active games.
- Current operating period.
- Current shift status.
- Total opening balances.
- Total vendor additions.
- Net credit movement.
- Pending approvals.
- Review alerts.

### Analytics

- Daily operational activity.
- Weekly comparisons.
- Monthly comparisons.
- Game-by-game performance.
- Shift performance.
- Historical trends.

All analytics must distinguish net credit movement from actual financial profit or gross customer sales.

## 11. Game Management Screen

Owner capabilities:

- Create a game.
- Edit game details.
- Activate or deactivate a game.
- Select immediate or next-shift activation.
- Review historical game balances.
- View game-specific reports.

Immediate activation requires an initial opening balance.

Deactivation must preserve historical records.

## 12. Correction and Approval Screen

Owner capabilities:

- View pending correction requests.
- View late vendor addition requests.
- Review original values.
- Review requested values.
- Read explanations.
- Approve or reject requests.
- View the requester's identity and timestamps.
- Review the audit history.

The interface must make the difference between original and corrected data clear.

## 13. Reports and Analytics Screen

Report types:

- Daily.
- Weekly.
- Monthly.
- Game comparison.
- Shift comparison.

Export formats:

- PDF.
- Excel.

The business day begins at 8:00 AM local time.

Reports must clearly display the reporting period and time zone.

## 14. Responsive Design

The application supports:

### Desktop
- Full sidebar navigation.
- Multi-column dashboard cards.
- Detailed tables.
- Full analytics charts.

### Tablet
- Collapsible navigation.
- Adaptable dashboard cards.
- Responsive tables.

### Mobile
- Compact navigation.
- Stacked summary cards.
- Simplified balance tables.
- Large touch-friendly actions.
- Clear closing and confirmation workflows.

Mobile users must be able to complete all permitted shift operations without requiring a desktop computer.

## 15. Accessibility and Usability

The application should target WCAG 2.2 AA accessibility principles.

Requirements:
- Keyboard navigation.
- Visible focus indicators.
- Readable contrast.
- Accessible form labels.
- Clear validation messages.
- Appropriate screen-reader labels.
- Touch-friendly controls.
- Status communicated through text as well as color.
- Confirmation before important irreversible actions.

## 16. UI State and Error Handling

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

The application must not show a success state before the backend confirms that an operation succeeded.

## 17. Agent Dashboard Functional Requirements

| ID | Requirement |
|---|---|
| UI-AG-001 | Display authenticated agent identity and assigned shift. |
| UI-AG-002 | Display current shift status and actual opening time. |
| UI-AG-003 | Display opening balance summary cards. |
| UI-AG-004 | Display vendor addition summary cards. |
| UI-AG-005 | Display active game count. |
| UI-AG-006 | Display closing completion count. |
| UI-AG-007 | Display a detailed game balance table. |
| UI-AG-008 | Provide a vendor addition action. |
| UI-AG-009 | Provide a closing balance action. |
| UI-AG-010 | Allow draft saving and editing. |
| UI-AG-011 | Require confirmation before final submission. |
| UI-AG-012 | Display applicable validation and review alerts. |
| UI-AG-013 | Display the immediately preceding shift. |
| UI-AG-014 | Display in-app notifications. |
| UI-AG-015 | Support desktop, tablet, and mobile. |
| UI-AG-016 | Support light and dark themes. |
| UI-AG-017 | Enforce user permissions. |
| UI-AG-018 | Prevent unauthorized edits to finalized records. |

## 18. Design Acceptance Criteria

- [ ] Modern SaaS design system established.
- [ ] Light and dark themes supported.
- [ ] Theme preference saved per user.
- [ ] Agent navigation established.
- [ ] Summary cards designed.
- [ ] Detailed game table designed.
- [ ] Vendor addition workflow designed.
- [ ] Shift opening workflow designed.
- [ ] Shift closing workflow designed.
- [ ] Draft and final submission states defined.
- [ ] Notifications designed.
- [ ] Owner dashboard defined.
- [ ] Correction approval workflow designed.
- [ ] Reports and analytics screens defined.
- [ ] Responsive behavior defined.
- [ ] Accessibility requirements documented.

---

**Document status:** Preliminary UI/UX specification. The agent dashboard's visual direction and balance presentation have been selected. Detailed screen prototypes and interaction validation will follow.