# SCR-003 — Resident: my requests

> Approval = Gate 1 review of this file's PR (structure pass). Stories are added by BA after design freezes.

|                  |                                                      |
| ---------------- | ---------------------------------------------------- |
| **Serves**       | — (stories TBD after design approval)                |
| **Traces to**    | REQ-013, REQ-014, REQ-015, REQ-021                   |
| **Surface**      | `apps/ui` `features/resident-requests` — `/resident/requests` |
| **Primary user** | Resident                                             |
| **Status**       | draft — structure only (wireframe brief)             |

## Purpose

Let a signed-in Resident see the status of their own rental requests and cancel a request only while it is pending. Done = they understand each item’s status; pending ones can be cancelled.

## Layout

Same Resident shell: **Tools** | **My requests** (here). Main: a list (or simple table) of the resident’s requests — newest first by default.

```
┌──────────────────────────────────────────────┐
│ [Product]   Tools | My requests    [Sign out]│
├──────────────────────────────────────────────┤
│ My requests                                  │
│ ┌──────────────────────────────────────────┐ │
│ │ Tool · dates · qty · Status [label+icon] │ │
│ │ [ Cancel ]  ← only if pending            │ │
│ └──────────────────────────────────────────┘ │
│ …more rows…                                  │
└──────────────────────────────────────────────┘
```

Statuses to support at least (REQ-015): pending, approved, rejected, cancelled, returned — each with a text label and icon (never colour alone).

## States

### ST-01 Default (list with items)

- **When** At least one of the resident’s requests exists
- **Shows** Rows with tool name, start/end dates, quantity, status label+icon; Cancel only on pending rows
- **Can do** Cancel a pending request (with confirm); go to Tools; sign out

### ST-02 Loading

- **When** List is fetching
- **Shows** Loading indicator + “Loading your requests”
- **Can do** Tools; sign out; wait

### ST-03 Empty

- **When** Resident has no requests yet
- **Shows** Empty message (icon + text) and a clear path to Tools / browse
- **Can do** Go to Tools; sign out

### ST-04 Load error

- **When** List fails to load
- **Shows** Error icon + text + Retry
- **Can do** Retry; Tools; sign out

### ST-05 Cancel confirm

- **When** Resident chose Cancel on a pending request
- **Shows** Confirm dialog: cancel this pending request? Confirm / Keep
- **Can do** Confirm cancel; dismiss and keep pending

### ST-06 Cancel in progress

- **When** Cancel is being applied
- **Shows** Dialog or row busy; actions disabled
- **Can do** Wait

### ST-07 Cancel succeeded

- **When** Request is now cancelled
- **Shows** List refreshed; that row status = cancelled (label+icon); brief success acknowledgment
- **Can do** Continue browsing list; Tools; sign out

### ST-08 Cancel blocked / failed

- **When** Cancel fails (e.g. no longer pending) or network error
- **Shows** Message icon + text; list may refresh to true status
- **Can do** Dismiss; retry if appropriate

## Components

| Component | Preview | Notes |
| --------- | ------- | ----- |
| —         | —       | Structure pass only — component previews come with styling pass |

## Interaction and accessibility

- **Keyboard:** Nav → list → Cancel on focused pending row → confirm dialog primary/secondary
- **Focus:** After opening confirm, focus on dialog; after cancel success, focus returns to the updated row or list
- **Non-colour signalling:** Every status is label + icon
- **Announcements:** Empty, error, and status change after cancel announced

## Structural decisions

| Decision | Rationale | Alternative rejected |
| -------- | --------- | -------------------- |
| Single list of all own statuses | REQ-013/015; POC has no history/filter requirement | Tabs per status (extra chrome) |
| Cancel only exposed when pending | REQ-014 — no cancel for approved | Always-visible disabled Cancel |
| Confirm before cancel | Prevents mis-taps; no undo in POC | Instant cancel on click |
| Resident sees only own requests | BRD Q5 assumed yes | Admin-style all-requests view |

## Conflicts and open questions

| #   | Conflict / question | Between | Owner | Status |
| --- | ------------------- | ------- | ----- | ------ |
| 1   | Confirm residents see only their own requests | BRD Q5 | PO | open — assumed yes for this brief |
| 2   | Show rejection reason if admin entered one | BRD Q4 | PO | open — if reason exists, show under rejected status; if omitted in POC, status only |

## Designer handoff

Draw one wireframe frame per `ST-##` above. Structure only — no final palette yet. Numbering is the checklist.
