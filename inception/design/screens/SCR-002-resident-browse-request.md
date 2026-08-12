# SCR-002 — Resident: browse tools and request

> Approval = Gate 1 review of this file's PR (structure pass). Stories are added by BA after design freezes.

|                  |                                                      |
| ---------------- | ---------------------------------------------------- |
| **Serves**       | — (stories TBD after design approval)                |
| **Traces to**    | REQ-007, REQ-008, REQ-009, REQ-010, REQ-011, REQ-012, REQ-021 |
| **Surface**      | `apps/ui` `features/resident-catalog` — `/resident/tools` |
| **Primary user** | Resident                                             |
| **Status**       | draft — structure only (wireframe brief)             |

## Purpose

Let a signed-in Resident see Active tool types (with total stock) and submit a dated quantity request for one tool. Done = request accepted into pending, or a clear reason why submit was blocked (dates or capacity).

## Layout

App shell with Resident nav: **Tools** (here) | **My requests**. Main area: catalog list; selecting a tool opens a request panel (desktop: list left / form right; mobile: list then form on next step or stacked).

```
┌──────────────────────────────────────────────┐
│ [Product]   Tools | My requests    [Sign out]│
├───────────────────┬──────────────────────────┤
│ Tool catalog      │ Request (selected tool)  │
│ · Name            │ Tool name (read-only)    │
│ · Short desc      │ Start date [  ]          │
│ · Total qty       │ End date   [  ]          │
│                   │ Quantity   [  ]          │
│                   │ [ Submit request ]       │
│                   │ (validation / capacity   │
│                   │  message region)         │
└───────────────────┴──────────────────────────┘
```

Inactive tools are **not** listed (REQ-007, REQ-008). Remaining capacity for specific dates is **not** shown on the catalog — checked at submit only (REQ-008, out of scope).

## States

### ST-01 Default (catalog with selection ready)

- **When** Catalog loaded; at least one Active tool; a tool may or may not be selected
- **Shows** List of Active tools with name, short description, total quantity; request panel empty or showing selected tool’s form with blank dates/qty
- **Can do** Select a tool; fill dates and quantity; submit; go to My requests; sign out

### ST-02 Loading catalog

- **When** Catalog is fetching
- **Shows** Shell + loading indicator in list region (text or spinner + “Loading tools”)
- **Can do** Sign out; wait

### ST-03 Empty catalog

- **When** No Active tool types exist
- **Shows** Empty message with icon + text (e.g. no tools available to request); request panel unavailable
- **Can do** Go to My requests; sign out

### ST-04 Catalog error

- **When** Catalog fails to load
- **Shows** Error with icon + text and a Retry action
- **Can do** Retry; My requests; sign out

### ST-05 Request form invalid (client rules)

- **When** Submit attempted with missing fields, quantity &lt; 1, start in the past, or end before start (REQ-010)
- **Shows** Form with field-level messages (text + icon); values retained where sensible
- **Can do** Correct and resubmit

### ST-06 Capacity rejected

- **When** Submit rejected because quantity exceeds remaining capacity vs approved overlapping rentals (REQ-011)
- **Shows** Form retained; blocking message with icon + text that capacity is insufficient (no overbooking)
- **Can do** Change dates/quantity and resubmit; pick another tool

### ST-07 Submit in progress

- **When** Request is being sent
- **Shows** Form disabled / Submit busy
- **Can do** Wait

### ST-08 Submit succeeded

- **When** Request accepted as pending
- **Shows** Success confirmation (icon + text); option to view My requests or request another
- **Can do** Navigate to My requests; clear form / select another tool

## Components

| Component | Preview | Notes |
| --------- | ------- | ----- |
| —         | —       | Structure pass only — component previews come with styling pass |

## Interaction and accessibility

- **Keyboard:** Nav → catalog list → selected row → date fields → quantity → Submit; list operable with arrows or tab
- **Focus:** After ST-05/ST-06, focus moves to the first error or the capacity message
- **Non-colour signalling:** Status and errors always include text and/or icon
- **Announcements:** Empty, error, capacity rejection, and success announced to assistive tech

## Structural decisions

| Decision | Rationale | Alternative rejected |
| -------- | --------- | -------------------- |
| One screen: catalog + request panel | Matches resident workflow 3; fewer hops for POC | Separate “request” page only after choosing a tool |
| Do not show date-specific remaining capacity on list | REQ-008 and BRD out-of-scope | Capacity calendar on catalog |
| Hide Inactive from this screen entirely | REQ-007 | Show Inactive greyed out (would invite confusion) |
| Competing pending requests allowed in UI copy only if needed | REQ-012 is system behaviour; no extra UI control | “Queue position” widget (out of scope) |

## Conflicts and open questions

| #   | Conflict / question | Between | Owner | Status |
| --- | ------------------- | ------- | ----- | ------ |
| 1   | After success, stay here vs auto-go to My requests | Flow preference | Designer | open — default: stay with success + link to My requests |
| 2   | Timezone for “start not in the past” | BRD Q2 | PO | open — wireframe shows date pickers only |

## Designer handoff

Draw one wireframe frame per `ST-##` above. Structure only — no final palette yet. Numbering is the checklist.
