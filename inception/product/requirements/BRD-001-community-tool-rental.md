# BRD-001 — Community Tool Rental System (POC)

> Approval = the PO/BA human reviewing + merging this document's PR (Gate 1). No approval headers — GitHub records who approved what.

|                  |                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------ |
| **Author**       | BA persona (AI draft) with Community Association PO                                              |
| **Source input** | `inception/product/inputs/2026-08-12-community-tool-rental-brd.md` (verbatim raw material)       |
| **Related**      | EPIC TBD after design + stories                                                                  |
| **Nature**       | Proof of concept (POC) web app — mock static authentication; no real user registration           |

## 1. Business goal

Replace the association’s notebook-based tool lending with a simple web POC so residents can request tools for specific dates and quantities, and one administrator can maintain inventory, approve or reject requests, and mark returns — reducing double booking and lost rental records.

## 2. Actors

| Actor         | Description                                                                 | Needs                                                                 |
| ------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Administrator | Single admin role; uses one static demo login                               | Manage tool types, review requests, approve/reject, mark returned     |
| Resident      | Community member; uses one of three static demo logins                      | Browse tools, submit dated quantity requests, cancel pending, see status |
| System        | Enforces capacity, roles, and status consistency                            | Prevent overbooking against approved rentals; keep inventory coherent |

## 3. Workflows

1. **Sign in** — User opens the app, enters a static username/password, and reaches either the admin or resident area based on role. Invalid credentials are rejected.
2. **Admin maintains inventory** — Admin adds or edits a tool type (name, short description, total quantity, Active/Inactive). Lowering quantity is capped at the reserved floor. Delete is blocked while pending or approved-not-returned rentals exist for that type.
3. **Resident browses and requests** — Resident sees the catalog of Active tool types with total stock. They choose a tool, start date, end date, and quantity, then submit. The system allows the request only if enough units remain against *approved* rentals for those dates.
4. **Admin reviews** — Admin sees pending requests and approves or rejects. Approval is blocked if capacity is insufficient at approval time. Overlapping pending requests for the same type/dates may coexist; approving one does *not* auto-reject the others — admin rejects leftovers manually.
5. **Use and return** — After approval, reserved quantity stays taken until the admin marks the rental returned (allowed any time after approval, including early). Marking returned frees that quantity. There is no separate “cancel approved” action.
6. **Resident cancels pending** — While status is pending, the resident may cancel their own request.

## 4. Functional requirements

> Each REQ is testable (pass/fail decidable), prioritized MoSCoW, and sourced (input file or named person).

| ID      | Requirement                                                                                                                                                                                                 | Priority | Source |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------ |
| REQ-001 | The system provides static demo authentication: exactly one Administrator account and exactly three Resident accounts (credentials TBD by PO; see open questions).                                          | Must     | Interview 2026-08-12 (POC mock login) |
| REQ-002 | When a user submits invalid credentials, the system rejects the sign-in and does not grant access to protected areas.                                                                                       | Must     | Input §6 |
| REQ-003 | After successful sign-in, the user can only use functions allowed for their role (Administrator vs Resident).                                                                                               | Must     | Input §6, §8 |
| REQ-004 | An Administrator can create, edit, and delete tool types. Editable fields: name, short description, total quantity, and status Active/Inactive.                                                             | Must     | Interview 2026-08-12 |
| REQ-005 | When an Administrator lowers a tool type’s total quantity, the system must not allow a value below the maximum quantity already reserved by approved (not-yet-returned) rentals on any future date span; the system enforces that floor. | Must     | Interview 2026-08-12 |
| REQ-006 | When a tool type has any pending or approved-not-returned rental, the system blocks delete of that tool type.                                                                                               | Must     | Input §8; Interview 2026-08-12 |
| REQ-007 | Inactive tool types are hidden from new Resident request flows but remain visible to the Administrator and remain usable for rentals already in flight.                                                     | Must     | Interview 2026-08-12 |
| REQ-008 | A Resident can view the catalog of Active tool types including each type’s total quantity (availability for specific dates is not shown on the catalog; it is checked at submit).                           | Must     | Input §5.2; Interview 2026-08-12 |
| REQ-009 | A Resident can submit a rental request for one tool type specifying start date, end date, and quantity (≥ 1).                                                                                               | Must     | Interview 2026-08-12 |
| REQ-010 | Start date must not be in the past; end date must be on or after start date. No maximum rental length or booking horizon in this POC.                                                                       | Must     | Interview 2026-08-12 |
| REQ-011 | At submit time, the system accepts the request only if requested quantity ≤ remaining capacity for that tool type over the requested dates, where capacity consumed = sum of quantities on *approved* (not-yet-returned) rentals that overlap those dates. Pending requests do not reduce capacity. | Must     | Interview 2026-08-12 |
| REQ-012 | Multiple Residents (and the same Resident) may hold overlapping pending requests for the same tool type and dates.                                                                                          | Must     | Interview 2026-08-12 |
| REQ-013 | A Resident may have multiple open items at once (pending and/or approved-not-returned), with no POC limit.                                                                                                  | Must     | Interview 2026-08-12 |
| REQ-014 | A Resident can cancel their own request only while it is pending.                                                                                                                                           | Must     | Interview 2026-08-12 |
| REQ-015 | A Resident can view the status of their own rental requests (at least: pending, approved, rejected, cancelled, returned).                                                                                   | Must     | Input §5.2, §8 |
| REQ-016 | An Administrator can list rental requests and approve or reject a pending request.                                                                                                                          | Must     | Input §5.1 |
| REQ-017 | At approve time, if remaining capacity (same calculation as REQ-011) is insufficient for the request quantity, the system blocks approval and does not overbook.                                            | Must     | Interview 2026-08-12 |
| REQ-018 | Approving a request does not automatically reject other overlapping pending requests; the Administrator rejects those manually if desired.                                                                  | Must     | Interview 2026-08-12 |
| REQ-019 | Once a rental is approved, the only way in this POC to free its reserved quantity is for the Administrator to mark it returned (there is no “cancel approved” action).                                       | Must     | Interview 2026-08-12 |
| REQ-020 | An Administrator can mark an approved rental as returned at any time after approval (including before the end date). Return applies to the whole request quantity in one step.                              | Must     | Interview 2026-08-12 |
| REQ-021 | Only Residents submit rental requests; Administrators manage tools and requests as above. Unauthenticated users cannot access protected functions.                                                          | Must     | Input §8 |

## 5. Non-functional requirements

| ID      | Category      | Requirement (quantified or `TBD (owner)`)                                                                 | Priority |
| ------- | ------------- | --------------------------------------------------------------------------------------------------------- | -------- |
| NFR-001 | Performance   | Normal user interactions complete within 2 seconds under expected POC load.                               | Should   |
| NFR-002 | Capacity      | Design intent ~200 concurrent users (POC may not load-test this; treat as target, not proven).            | Could    |
| NFR-003 | Security      | Passwords for demo accounts are stored hashed/encrypted at rest if persisted; static demo secrets are acceptable for POC but must not be committed as production secrets. | Must     |
| NFR-004 | Security      | Role-based access is enforced server-side (or equivalent trusted boundary), not only by hiding UI.        | Must     |
| NFR-005 | Usability     | Simple, responsive UI usable on common desktop and mobile browser widths.                                 | Should   |
| NFR-006 | Compatibility | Supported browsers: Chrome, Edge, Firefox, Safari (current evergreen versions).                           | Should   |
| NFR-007 | Reliability   | Rental and tool data persist across sessions; basic application logging is maintained.                    | Must     |
| NFR-008 | Availability  | Target 99% during agreed operational period — `TBD (owner: PO)` for what “operational period” means for this POC. | Could    |

## 6. Business rules

### BR-001.1 Authentication required

- **Statement:** When a user is not authenticated, the system must deny access to protected Administrator and Resident functions.
- **Rationale:** Prevent anonymous changes to inventory or requests.
- **Examples:** Pass — signed-in resident opens catalog. Fail — anonymous user opens approve-request action.
- **Affects:** REQ-002, REQ-003, REQ-021

### BR-001.2 Role separation

- **Statement:** When a user’s role is Resident, they must not perform Administrator-only actions (tool CRUD, approve/reject, mark returned). When role is Administrator, they must not submit resident rental requests in this POC.
- **Rationale:** Matches association operating model for MVP/POC.
- **Examples:** Pass — admin approves request. Fail — resident calls approve API/action.
- **Affects:** REQ-003, REQ-021

### BR-001.3 Date validity

- **Statement:** When a rental request is submitted, start date must be today or later and end date must be on or after start date.
- **Rationale:** Avoid nonsensical bookings; keep POC rules minimal.
- **Examples:** Pass — start=tomorrow, end=tomorrow+2. Fail — end before start; start yesterday.
- **Affects:** REQ-010

### BR-001.4 Capacity from approved rentals only

- **Statement:** When checking capacity for a tool type over a date range, only approved not-yet-returned rentals that overlap that range consume quantity. Pending, rejected, cancelled, and returned rentals do not consume capacity.
- **Rationale:** Allows competing pending asks; admin decides; prevents double-booking of stock.
- **Examples:** Pass — 3 total, 2 approved overlapping → max new request qty 1. Fail — system counting a pending request as reserved.
- **Affects:** REQ-011, REQ-012, REQ-017

### BR-001.5 No overbooking on approve

- **Statement:** When an Administrator attempts to approve a pending request and remaining capacity is less than the requested quantity, the system must reject the approval action (request stays pending unless admin rejects it separately).
- **Rationale:** Inventory integrity.
- **Examples:** Pass — approval blocked with clear reason. Fail — approval succeeds and stock goes negative.
- **Affects:** REQ-017

### BR-001.6 No auto-reject of competitors

- **Statement:** When one overlapping pending request is approved, other overlapping pending requests remain pending until manually rejected or cancelled.
- **Rationale:** PO choice for POC — admin controls messaging/outcomes.
- **Examples:** Pass — two pending remain after one approve. Fail — system auto-rejects the other.
- **Affects:** REQ-018

### BR-001.7 Approved stock freed only by return

- **Statement:** When a rental is approved, its quantity remains reserved until the Administrator marks it returned; there is no cancel-approved action in this POC.
- **Rationale:** PO choice — return is the single release path.
- **Examples:** Pass — early return frees stock. Fail — admin “cancels” approved and stock frees without return.
- **Affects:** REQ-019, REQ-020

### BR-001.8 Delete and quantity floor

- **Statement:** When open rentals (pending or approved-not-returned) exist for a tool type, delete is blocked. When lowering total quantity, the new total must be ≥ the maximum reserved quantity implied by approved rentals on any date.
- **Rationale:** Keep catalog consistent with bookings.
- **Examples:** Pass — total lowered to exactly the reserved floor. Fail — delete while pending exists; total set below reserved.
- **Affects:** REQ-005, REQ-006

### BR-001.9 Inactive catalog visibility

- **Statement:** When a tool type is Inactive, Residents must not start new requests for it; existing in-flight rentals continue until returned/rejected/cancelled per other rules.
- **Rationale:** Soft retirement without breaking open activity.
- **Examples:** Pass — inactive tool absent from resident request catalog. Fail — resident submits new request for inactive type.
- **Affects:** REQ-007, REQ-008

## 7. Validations

| Validation | Rule | Tied to |
| ---------- | ---- | ------- |
| V-001 | Credentials must match a configured static demo account | REQ-001, REQ-002 |
| V-002 | Tool name required; total quantity integer ≥ 1 on create; on edit ≥ reserved floor | REQ-004, REQ-005 |
| V-003 | Request quantity integer ≥ 1 and ≤ remaining capacity at submit | REQ-009, REQ-011 |
| V-004 | Start/end dates required; start ≥ today; end ≥ start | REQ-010 |
| V-005 | Approve only when request is pending and capacity sufficient | REQ-016, REQ-017 |
| V-006 | Reject only when request is pending | REQ-016 |
| V-007 | Cancel only by owning Resident and only when pending | REQ-014 |
| V-008 | Mark returned only when status is approved | REQ-020 |
| V-009 | Delete tool type only when no pending/approved-not-returned rentals | REQ-006 |

## 8. Constraints

- Web application POC only (no native mobile app).
- Single Administrator role (one static admin account).
- Mock/static authentication only — no self-registration, password reset, or in-app user provisioning.
- No online payments, email/in-app notifications, reporting/analytics, QR/barcode, tool images/uploads, maintenance module, multi-branch, audit logs, or third-party integrations in this POC.
- Overdue tracking and rental reminders are out of scope (even though date-based rentals exist).
- Partial quantity return (returning fewer units than requested) is out of scope — whole request returns in one step.

## 9. Risks

| ID       | Risk | Likelihood | Impact | Mitigation |
| -------- | ---- | ---------- | ------ | ---------- |
| RISK-001 | Admin forgets to manually reject overlapping pending requests after approving one, leaving confusing open asks | Medium | Medium | Surface clear capacity errors on approve; document admin habit; future: auto-reject enhancement |
| RISK-002 | Static demo credentials leak or are reused beyond POC | Medium | High | POC-only warning; hashed storage if persisted; rotate before any real deployment |
| RISK-003 | “Today” / timezone ambiguity causes start-date validation disputes | Low | Medium | Agree timezone in open questions before build |
| RISK-004 | Quantity + date overlap logic is easy to get wrong in implementation | Medium | High | Explicit capacity rules (BR-001.4); QA scenarios for overlapping ranges |

## 10. Out of scope

Per source input and interview (future / not POC):

- User registration; forgot password / reset; in-app user management
- Tool search/filtering; rental history views; dashboards; reports/exports
- Email / in-app notifications; reminders; overdue tracking
- Online payments; QR/barcode; tool images/file uploads; maintenance management
- Native mobile app; multi-admin; advanced permissions
- GPS; multi-branch inventory; audit logs; third-party integrations
- Admin cancel of approved rentals (without mark returned)
- Auto-reject of overlapping pending requests on approve
- Partial returns; max rental length; booking horizon limits
- Showing remaining capacity on the browse catalog (checked at submit only)

## 11. Open questions

| #   | Question | Owner | Status |
| --- | -------- | ----- | ------ |
| Q1  | Exact static usernames/passwords for 1 admin + 3 residents | PO | Open |
| Q2  | Timezone used to decide “start date not in the past” (e.g. association local) | PO | Open — default proposal: association local date | 
| Q3  | Initial seed list of tool types and quantities for the demo | PO | Open |
| Q4  | Is a rejection reason (free text) required, optional, or omitted in the POC? | PO | Open — default proposal: optional free text |
| Q5  | Must Residents see only their own requests, and Admins see all — confirm (assumed yes) | PO | Open — default assumed yes per Input §8 |
