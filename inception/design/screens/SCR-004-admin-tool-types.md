# SCR-004 — Admin: manage tool types

> Approval = Gate 1 review of this file's PR (structure pass). Stories are added by BA after design freezes.

|                  |                                                      |
| ---------------- | ---------------------------------------------------- |
| **Serves**       | — (stories TBD after design approval)                |
| **Traces to**    | REQ-004, REQ-005, REQ-006, REQ-007, REQ-021          |
| **Surface**      | `apps/ui` `features/admin-tools` — `/admin/tools`    |
| **Primary user** | Administrator                                        |
| **Status**       | draft — structure only (wireframe brief)             |

## Purpose

Let the Administrator create, edit, and delete tool types (name, short description, total quantity, Active/Inactive), with quantity floor and delete blocking rules enforced. Done = inventory list reflects changes without breaking reserved stock rules.

## Layout

Admin shell: **Tools** (here) | **Requests**. Main: tool type list + create/edit panel or modal.

```
┌──────────────────────────────────────────────┐
│ [Product]   Tools | Requests       [Sign out]│
├──────────────────────────────────────────────┤
│ Tool types                    [ Add tool ]   │
│ ┌──────────────────────────────────────────┐ │
│ │ Name · qty · Active/Inactive · actions   │ │
│ │ [ Edit ] [ Delete ]                      │ │
│ └──────────────────────────────────────────┘ │
│                                              │
│ (Create / Edit panel or modal)               │
│ Name, description, total qty, status         │
│ [ Save ] [ Cancel ]                          │
└──────────────────────────────────────────────┘
```

Admin still sees Inactive types (REQ-007). Residents do not use this screen.

## States

### ST-01 Default (list)

- **When** At least one tool type exists
- **Shows** Rows with name, description snippet, total quantity, Active/Inactive label+icon; Edit; Delete
- **Can do** Add; Edit; Delete (may be blocked — see ST-08); go to Requests; sign out

### ST-02 Loading

- **When** List is fetching
- **Shows** Loading indicator + text
- **Can do** Requests; sign out; wait

### ST-03 Empty inventory

- **When** No tool types yet
- **Shows** Empty message + strong Add tool call to action
- **Can do** Add tool; Requests; sign out

### ST-04 Load error

- **When** List fails
- **Shows** Error icon + text + Retry
- **Can do** Retry; Requests; sign out

### ST-05 Create / edit form

- **When** Admin opened Add or Edit
- **Shows** Fields: name, short description, total quantity, Active/Inactive; Save; Cancel
- **Can do** Edit fields; Save; Cancel/dismiss

### ST-06 Form validation error

- **When** Save with missing name, non-integer qty, or qty &lt; 1 on create (V-002)
- **Shows** Field errors with text + icon
- **Can do** Correct and save; cancel

### ST-07 Quantity below reserved floor

- **When** Edit lowers total quantity below reserved floor from approved not-yet-returned rentals (REQ-005)
- **Shows** Blocking message stating the minimum allowed quantity (icon + text); Save blocked for that value
- **Can do** Raise quantity to ≥ floor; cancel

### ST-08 Delete blocked

- **When** Admin chose Delete while pending or approved-not-returned rentals exist for that type (REQ-006)
- **Shows** Blocking message (icon + text); delete does not proceed
- **Can do** Dismiss; edit instead; manage requests elsewhere

### ST-09 Delete confirm

- **When** Delete is allowed and Admin chose Delete
- **Shows** Confirm remove tool type?
- **Can do** Confirm; cancel

### ST-10 Save / delete in progress

- **When** Mutation in flight
- **Shows** Busy state; actions disabled
- **Can do** Wait

### ST-11 Success

- **When** Create, edit, or delete succeeded
- **Shows** List refreshed; brief success acknowledgment
- **Can do** Continue managing tools

## Components

| Component | Preview | Notes |
| --------- | ------- | ----- |
| —         | —       | Structure pass only — component previews come with styling pass |

## Interaction and accessibility

- **Keyboard:** Nav → Add → list actions → form fields → Save/Cancel; dialogs trap focus
- **Focus:** After ST-06/ST-07, focus first error or floor message; after success, focus returns to list or new row
- **Non-colour signalling:** Active/Inactive and errors use label + icon
- **Announcements:** Empty, blocked delete, floor violation, success announced

## Structural decisions

| Decision | Rationale | Alternative rejected |
| -------- | --------- | -------------------- |
| List + form/modal on same Tools area | POC inventory CRUD in one place (REQ-004) | Separate routes per tool |
| Show Active and Inactive to admin | REQ-007 | Hide Inactive (admin couldn’t reactivate easily) |
| Surface floor and delete blocks in UI | REQ-005/006 must be visible, not silent fail | Toast-only without explanation |
| Whole-row Edit vs inline | Clearer for description + status fields | Inline-only qty edit |

## Conflicts and open questions

| #   | Conflict / question | Between | Owner | Status |
| --- | ------------------- | ------- | ----- | ------ |
| 1   | Seed list of tools for empty vs demo-filled first paint | BRD Q3 | PO | open — empty state still required even if demo is seeded |
| 2   | Modal vs side panel for create/edit | Layout preference | Designer | open — default: modal for POC simplicity |

## Designer handoff

Draw one wireframe frame per `ST-##` above. Structure only — no final palette yet. Numbering is the checklist.
