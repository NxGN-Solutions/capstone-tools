# Recipe: Review Approvals

> Decide the change requests waiting for you: approve or reject their values.

## When to Use

- "What needs approval?"
- "Review pending changes"
- "Any change requests waiting?"
- "Process the approval queue"
- "Approve/reject change requests"

For input and narrative values waiting for validation (not change requests), use `cap data input-values validate`
or `cap data bulk-validation` (see [Validate Data](../../reference/commands.md#validate-data)).

## Required Context

Before starting, Claude needs:
- [ ] The user holds **Data Validation Manage** and a **Change Request Approval** grant for the request's site,
      discipline and level (a parent site or discipline counts). Without them `validate` decides nothing.
- [ ] Optional: a site, period, person or metric to narrow the queue

---

## Step-by-Step

### Step 1: List What Waits for You

**Purpose:** See the requests with values at a level you hold that you have not decided yet, oldest first.

```bash
cap data change-requests list --view waiting-on-me --counts
```

**Output:**
```
Waiting on me: 1 requests (1 values) · Raised by me: 5

# | Status              | Reason           | Org Node                  | ... | Items                            | Requested By | Raised     | Waiting On    | Clashes | Last Rejection
--+---------------------+------------------+---------------------------+-----+----------------------------------+--------------+------------+---------------+---------+---------------
7 | Validation Required | Error in Capture | Mining Group->Operation 2 | ... | Near misses reported (employees) | Tester A     | 2026-12-03 | Validator (1) | -       | -
```

Two requests on the same value list each other under `Clashes`:

```
# | Status              | ... | Waiting On    | Clashes | Last Rejection
--+---------------------+-----+---------------+---------+---------------
4 | Validation Required | ... | Validator (1) | 5       | -
5 | Validation Required | ... | Validator (1) | 4       | -
```

- `Waiting On` names the level and how many values wait there.
- `Clashes` lists other pending requests on the same value. Only one of them can be approved (Step 4).

**If nothing waits:** the CLI prints `No change requests found.` To see decided requests:
`cap data change-requests list --view all --status approved,rejected,partly-approved`.

---

### Step 2: Get the Request Id

The list shows numbers; `get` and `validate` take the id:

```bash
cap data change-requests list --number 7 --json | jq -r '.rows[0].id'
```

```
<change-request-id>
```

---

### Step 3: Review the Request

```bash
cap data change-requests get <id>
```

**Output:**
```
ID            : <change-request-id>
Number        : 7
Status        : Validation Required
Reason        : Error in Capture
Other Reason  : -
Note          : Records from the second fuel card
Org Node      : Operation 2 (Mining Group->Operation 2)
Period Type   : Month
Inputs        : 1
Workflow Steps: 4

Item                             | Period   | Value | Status              | Waiting On | Last Decision
---------------------------------+----------+-------+---------------------+------------+--------------
Near misses reported (employees) | Aug 2026 | 710   | Validation Required | Validator  | -
```

`Value` is the requested value. `get` does not show the value it replaces or who raised the request. Show the
current value with `cap data input-values get <input-value-id>`, and the requester from the list's `Requested By`.

Present the request, then ask: approve or reject? A reject needs a reason.

---

### Step 4: Decide

```bash
cap data change-requests validate <id> --result approve --comments "Records checked"
cap data change-requests validate <id> --result reject --comments "Wrong period"
```

**Output:**
```
Change request <change-request-id>: approved 1, moved on 0, rejected 0, skipped 0.
```

`validate` decides every value of the request you can decide now, at the highest open level you hold. It decides the
whole request; deciding single values is done in the app.

The counts (approved, moved on, recorded, rejected, skipped) are explained under
[Validate](../../reference/commands.md#validate).

**Clash.** When another request waits on the same value, approving is refused:
```
Error: Failed to validate change request: HTTP 400 Another change request is waiting on the same values. Choose between them on the Change Request Approval sheet.
```
Ask which request should win. Reject the other one first, then approve:
```bash
cap data change-requests validate <other-id> --result reject --comments "Keep CR-4"
cap data change-requests validate <id> --result approve --comments "Records checked"
```
```
Change request <change-request-id>: approved 0, moved on 0, rejected 1, skipped 0.
```

---

### Step 5: Confirm the Result

An approved value is written straight away:

```bash
cap data input-values get <input-value-id>
```
```
Value      : 710
Status     : Approved through CR-7
Locked     : Yes
```

Repeat Steps 2–4 for the next request, then sum up: how many approved, rejected and skipped.

---

## Variations

### Filtering

```bash
# By person, metric or narrative (part of the name), or by CR number
cap data change-requests list --view waiting-on-me --search "Hours worked"

# By period (--periods needs --data-interval to match the period names)
cap data change-requests list --data-interval month --periods "Aug 2026"

# By site
cap data change-requests list --org-nodes <id>

# By status: only without --view, or with --view all
cap data change-requests list --view all --status validation-required,validation-in-progress
```

### Many Requests at Once

The CLI decides one request per `validate`. To decide many values across requests in one action, use the Change
Request Approval sheet in the app (up to 20,000 values; clashing values are left out).

### Diagnose a stuck or missing change

When a user reports a problem with a change they asked for, start from the list. It covers every period and interval
when you leave out `--periods`.

| User says | Run | Look at |
|---|---|---|
| "I changed a value but it didn't update" / "I can't edit this value" | `cap data change-requests list --search "<metric or narrative>"` | A row still `Validation Required` or `Validation In Progress` holds the value until it is decided. |
| "My change request is stuck" | `cap data change-requests list --search "<CR number or person>"` | `Waiting On` names the level that must decide. Many requests waiting on the same level usually means nobody holds that level for the discipline. |
| "My value went back" / "Why was it rejected?" | `cap data change-requests list --view all --search "<metric>" --status rejected,partly-approved` | `Last Rejection` gives the level, who rejected it, when and their comment. `Clashes` lists other pending requests on the same value. |

For the value-by-value detail of one request, run `cap data change-requests get <id>`.

---

## Error Handling

| Error | Cause | Resolution |
|-------|-------|------------|
| `Error: A comment is required to reject. Pass --comments.` | Reject without a reason | Add `--comments` |
| `HTTP 400 Another change request is waiting on the same values. …` | Clash with another pending request | Reject one of them first |
| `HTTP 400 This change request has already been rejected.` | Nothing left for you to decide | Refresh the list |
| `This change request has not been submitted for approval.` | The request is still a draft | Nothing to decide yet |
| `You have already validated this change request at all levels you are authorized for.` | You decided it already | The next level decides |
| `HTTP 403 You do not have permission to approve the values in this change request. …` | No Change Request Approval grant for its values' level, site or discipline | Ask an administrator |
| HTTP 403 | No Data Validation Manage | Ask an administrator |
| `--status works with --view all only; …` | `--status` with another view | Drop `--status`, or use `--view all` |

When nothing could be decided, `validate` fails with the reason instead of printing a summary.

---

## Related Recipes

- [Raise a Change Request](./raise-change-request.md) — Propose new values for locked data ✅
- [Enter Data](./enter-data.md) — Submit new data ✅
- [Bulk Import Data](./bulk-import.md) — Import data via Excel ✅
