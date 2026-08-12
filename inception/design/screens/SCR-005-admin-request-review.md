# SCR-005 — Admin: review rental requests

> Approval = Gate 1 review of this file's PR (structure pass). Stories are added by BA after design freezes.

|                  |                                                      |
| ---------------- | ---------------------------------------------------- |
| **Serves**       | — (stories TBD after design approval)                |
| **Traces to**    | REQ-016, REQ-017, REQ-018, REQ-019, REQ-020, REQ-021 |
| **Surface**      | `apps/ui` `features/admin-requests` — `/admin/requests` |
| **Primary user** | Administrator                                        |
| **Status**       | draft — structure only (wireframe brief)             |

## Purpose

Let the Administrator list rental requests, approve or reject pending ones (without overbooking), and mark approved rentals returned to free stock. Done = each pending item can be decided; approved stock is released only via return.

## Layout

Admin shell: **Tools** | **Requests** (here). Main: filterable or sectioned list — default emphasize **Pending**, with ability to see other statuses for return actions.

```
┌──────────────────────────────────────────────┐
│ [Product]   Tools | Requests       [Sign out]│
├──────────────────────────────────────────────┤
│ Requests   [ filter: Pending | All | … ]     │
│ ┌──────────────────────────────────────────┐ │
│ │ Resident · tool · dates · qty · Status   │ │
│ │ [ Approve ] [ Reject ]  ← if pending     │ │
│ │ [ Mark returned ]       ← if approved    │ │
│ └──────────────────────────────────────────┘ │
│ (Reject optional reason field — see Qs)      │
└──────────────────────────────────────────────┘
```

Approving one request does **not** auto-reject overlapping pendings (REQ-018) — UI must not imply that it does. No “cancel approved” — only Mark returned (REQ-019).

## States

### ST-01 Default (list with items)

- **When** At least one request exists (any status)
- **Shows** Rows: resident identity (demo username), tool, dates, qty, status label+icon; actions by status
- **Can do** Approve/Reject pending; Mark returned on approved; filter; Tools; sign out

### ST-02 Loading

- **When** List fetching
- **Shows** Loading indicator + text
- **Can do** Tools; sign out; wait

### ST-03 Empty

- **When** No requests (or none in current filter)
- **Shows** Empty message for filter/context; clear filter if filtered
- **Can do** Change filter; Tools; sign out

### ST-04 Load error

- **When** List fails
- **Shows** Error icon + text + Retry
- **Can do** Retry; Tools; sign out

### ST-05 Approve in progress

- **When** Admin confirmed Approve on a pending request
- **Shows** Row/dialog busy
- **Can do** Wait

### ST-06 Approve blocked (capacity)

- **When** Capacity insufficient at approve time (REQ-017)
- **Shows** Blocking message (icon + text); request stays pending; Approve does not succeed
- **Can do** Dismiss; Reject instead; fix inventory/returns elsewhere; retry later

### ST-07 Approve succeeded

- **When** Approval accepted
- **Shows** Row status = approved; note that overlapping pendings remain pending (no auto-reject)
- **Can do** Continue reviewing list

### ST-08 Reject flow

- **When** Admin chose Reject on pending
- **Shows** Confirm reject; optional free-text reason if PO keeps Q4 default
- **Can do** Confirm reject; cancel

### ST-09 Reject succeeded

- **When** Request rejected
- **Shows** Status = rejected (label+icon); reason visible if captured
- **Can do** Continue

### ST-10 Mark returned confirm / in progress

- **When** Admin marks an approved rental returned (REQ-020) — whole quantity in one step
- **Shows** Confirm then busy
- **Can do** Confirm; cancel; wait

### ST-11 Returned succeeded

- **When** Return recorded
- **Shows** Status = returned; reserved quantity freed (reflected when tools/capacity checked elsewhere)
- **Can do** Continue

### ST-12 Action failed

- **When** Approve/reject/return fails for network or stale status
- **Shows** Error icon + text; list refresh to truth
- **Can do** Dismiss; retry if still valid

## Components

| Component | Preview | Notes |
| --------- | ------- | ----- |
| —         | —       | Structure pass only — component previews come with styling pass |

## Interaction and accessibility

- **Keyboard:** Nav → filter → rows → action buttons → confirm dialogs
- **Focus:** After capacity block (ST-06), focus the message; after success, focus updated row
- **Non-colour signalling:** Status and blocks use label + icon; Approve/Reject are distinct labels (not colour-only)
- **Announcements:** Capacity block, success, and empty filter announced

## Structural decisions

| Decision | Rationale | Alternative rejected |
| -------- | --------- | -------------------- |
| One Requests screen for approve/reject/return | Matches admin workflows 4–5; POC simplicity | Separate “returns” page |
| Default filter Pending | Primary admin job is the queue | Land on All (noisier) |
| No auto-reject UI affordance | REQ-018 — admin rejects leftovers manually | “Approve and reject others” control |
| Mark returned only action to free approved stock | REQ-019 — no cancel-approved | Cancel approved button |
| Optional rejection reason | BRD Q4 default proposal | Required reason (blocks if PO says omit) |

## Conflicts and open questions

| #   | Conflict / question | Between | Owner | Status |
| --- | ------------------- | ------- | ----- | ------ |
| 1   | Rejection reason: required, optional, or omitted | BRD Q4 | PO | open — default optional free text |
| 2   | How resident is identified in the row (username only vs display name) | Demo accounts Q1 | PO | open — default: demo username |
| 3   | After approve, should UI highlight remaining overlapping pendings? | RISK-001 mitigation vs clutter | Designer | open — default: no auto-highlight; capacity error on conflict is enough for POC |

## Designer handoff

Draw one wireframe frame per `ST-##` above. Structure only — no final palette yet. Numbering is the checklist.
