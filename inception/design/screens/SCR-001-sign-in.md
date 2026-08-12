# SCR-001 — Sign in

> Approval = Gate 1 review of this file's PR (structure pass). Stories are added by BA after design freezes.

|                  |                                                      |
| ---------------- | ---------------------------------------------------- |
| **Serves**       | — (stories TBD after design approval)                |
| **Traces to**    | REQ-001, REQ-002, REQ-003, REQ-021                   |
| **Surface**      | `apps/ui` `features/auth` — `/sign-in` (unauthenticated entry) |
| **Primary user** | Administrator or Resident (before role is known)     |
| **Status**       | draft — structure only (wireframe brief)             |

## Purpose

Let a demo user sign in with a static username and password so they land in the area their role allows. Done = authenticated and routed to the correct home for that role; invalid credentials stay on this screen with a clear rejection.

## Layout

Single centred column. No app chrome (no role nav) until sign-in succeeds.

```
┌─────────────────────────────────────┐
│ Product name (Community Tool Rental)│
│ Short POC note (demo accounts)      │
│                                     │
│ Username  [________________]        │
│ Password  [________________]        │
│ [ Sign in ]                         │
│                                     │
│ (error region — only when rejected) │
└─────────────────────────────────────┘
```

## States

### ST-01 Default (ready)

- **When** User opens the app unauthenticated, or returns after sign-out
- **Shows** Product name, username field, password field, Sign in action; error region empty/hidden
- **Can do** Enter credentials; submit Sign in; focus fields

### ST-02 Submitting

- **When** User has submitted and the check is in progress
- **Shows** Same form; Sign in disabled or shows busy; fields read-only while waiting
- **Can do** Wait (no second submit)

### ST-03 Invalid credentials

- **When** Credentials do not match a configured demo account (REQ-002)
- **Shows** Form retained (password cleared); error message with text + icon (not colour alone) stating sign-in was rejected
- **Can do** Correct credentials and submit again

### ST-04 Success redirect

- **When** Credentials match; role known (REQ-001, REQ-003)
- **Shows** Brief success or immediate navigation — no protected content on this screen
- **Can do** None on this screen; system routes Resident → catalog home, Administrator → tools home

## Components

| Component | Preview | Notes |
| --------- | ------- | ----- |
| —         | —       | Structure pass only — component previews come with styling pass |

## Interaction and accessibility

- **Keyboard:** Username → Password → Sign in; Enter in either field submits
- **Focus:** Visible focus on fields and Sign in; after ST-03, focus moves to the error message then back to Username
- **Non-colour signalling:** Rejection uses icon + text label (NFR usability intent; colour never sole signal)
- **Announcements:** Screen reader hears the rejection message when ST-03 appears; busy state announced on ST-02

## Structural decisions

| Decision | Rationale | Alternative rejected |
| -------- | --------- | -------------------- |
| Standalone screen, no role chrome | Role is unknown until success; avoids leaking admin/resident UI | Shared shell with empty nav |
| Username + password only | POC static auth (REQ-001); no registration/reset in scope | “Pick a demo persona” dropdown (simpler but less like real sign-in) |
| Clear password on failure | Reduces shoulder-surfing leftover; username kept for correction | Keep both fields filled |
| Role-based redirect, not a role picker | REQ-003 / BR-001.2 — role comes from the account, not user choice | “Continue as Admin/Resident” after shared login |

## Conflicts and open questions

| #   | Conflict / question | Between | Owner | Status |
| --- | ------------------- | ------- | ----- | ------ |
| 1   | Exact demo usernames/passwords for copy or hint text | BRD Q1 | PO | open — do not invent credentials; omit from wireframes or use placeholders |
| 2   | Exact wording of POC disclaimer under product name | Brand/tone | Designer | open — default: one short “Demo sign-in” line |

## Designer handoff

Draw one wireframe frame per `ST-##` above. Structure only — no final palette yet. Numbering is the checklist.
