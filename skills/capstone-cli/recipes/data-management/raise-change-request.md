# Recipe: Raise a Change Request

> Propose new values for locked or validated data, submit them for approval, and follow them through.

## When to Use

- "This period is locked, but the value is wrong"
- "Raise a change request for March"
- "Correct a validated value"
- "What happened to my change request?"
- "My change request was rejected, now what?"

## Required Context

Before starting, Claude needs:
- [ ] The value(s) to change: input or narrative, site, period, and the new value
- [ ] The reason: Late Capture, Error in Capture, Audit or Other (Other needs a short explanation)
- [ ] The user holds Data Capture Manage or Data Validation Manage, plus capture permission on every input and
      narrative at that site (the request is refused otherwise)

The tenant also needs at least one change request level (`cap data lookups get change-request-validation-levels`).
Without one, nobody can approve the request and it stays waiting.

---

## Step-by-Step

### Step 1: Find the Value

**Purpose:** Confirm the current value and get the ids the request needs.

```bash
cap data input-values list --template <capture-template-id> --data-interval month --periods "Aug 2026" --org-nodes <org-node-id>
```

```
Org Node | Metric                             | Unit of Measure | Period   | Value | Status   | Locked | Attachments
---------+------------------------------------+-----------------+----------+-------+----------+--------+------------
Safety   | Near misses reported (contractors) | Total Number    | Aug 2026 | 786   | Approved | Yes    | 0
```

Add `--json` for the ids: each row's `metricId` (the input) and `orgNodeId`, and `timePeriodColumns[].inputValue`
(`id`, `value`, `isLocked`). Then the period and the reasons:

```bash
cap data time-periods list --data-interval month --json     # the period's name, startDate and endDate
cap data lookups get change-request-reasons
```

A change request can carry any value, locked or not. The app offers one only on a locked value, because an open value
is simply edited (see [Enter Data](./enter-data.md)).

---

### Step 2: Build the Request File

**Purpose:** One request for one site and interval, with every value to change.

```json
{
  "changeRequestNumber": 0,
  "orgNode": { "id": "<org-node-id>" },
  "changeRequestStatus": { "id": 0 },
  "timePeriodType": { "id": 2 },
  "timePeriods": [
    { "name": "Aug 2026", "timePeriodType": 2, "startDate": "2026-08-01T00:00:00Z", "endDate": "2026-08-31T23:59:59Z" }
  ],
  "changeRequestReason": { "id": 1 },
  "note": "Near misses were double counted",
  "statusChanges": [],
  "inputs": [
    {
      "input": { "id": "<input-id>" },
      "values": [
        { "timePeriod": { "name": "Aug 2026", "timePeriodType": 2, "startDate": "2026-08-01T00:00:00Z", "endDate": "2026-08-31T23:59:59Z" }, "value": 780 }
      ]
    }
  ],
  "narratives": []
}
```

- `changeRequestStatus` 0 saves a draft; 1 submits at once.
- `timePeriodType`: 0 Day, 1 Week, 2 Month, 3 Quarter, 4 Year. Reasons: 0 Late Capture, 1 Error in Capture, 2 Audit,
  3 Other (add `otherReason`).
- Put only the values that change in the request.
- The field rules are in [Change Requests](../../reference/commands.md#change-requests).

---

### Step 3: Create the Draft

```bash
cap data change-requests create --file change-request.json
```

**Output:**
```
Created change request with ID: <change-request-id>
```

Run `create` once. It always makes a new request, so running it again (or retrying after a timeout) leaves a second
draft. If unsure whether it went through, check `cap data change-requests list --view raised-by-me` first.

Read the request back, with its number:

```bash
cap data change-requests get <id>
```

```
ID            : <change-request-id>
Number        : 9
Status        : Draft
Reason        : Error in Capture
Other Reason  : -
Note          : Near misses were double counted
Org Node      : Operation 2 (Mining Group->Operation 2)
Period Type   : Month
Inputs        : 1
Workflow Steps: 4

Item                               | Period   | Value | Status | Waiting On | Last Decision
-----------------------------------+----------+-------+--------+------------+--------------
Near misses reported (contractors) | Aug 2026 | 780   | Draft  | -          | -
```

`Value` is the requested value. `get` does not show the current value; the user saw it in Step 1.

---

### Step 4: Submit for Approval

**Purpose:** Send the draft to the approvers. Confirm with the user first: a submitted request can no longer be
edited.

```bash
cap data change-requests get <id> --json > change-request.json
# set "changeRequestStatus": { "id": 1 } in the file, leave everything else as get returned it
cap data change-requests save --file change-request.json
```

**Output:**
```
Saved change request with ID: <change-request-id>
```

Send `statusChanges` back as `get` returned it: an entry left out is deleted from the request's history. Saving it
again changes nothing while it waits for its first decision; after that the save is refused.

`get` now shows each value waiting at the first level:

```
Item                               | Period   | Value | Status              | Waiting On | Last Decision
-----------------------------------+----------+-------+---------------------+------------+--------------
Near misses reported (contractors) | Aug 2026 | 780   | Validation Required | Validator  | -
```

---

### Step 5: Follow the Request

**Purpose:** Find your requests and where they wait.

```bash
cap data change-requests list --view raised-by-me --counts
```

```
Waiting on me: 1 requests (1 values) · Raised by me: 6

# | Status              | Reason           | Org Node                  | Interval | ... | Items                              | Requested By | Raised     | Waiting On    | Clashes | Last Rejection
--+---------------------+------------------+---------------------------+----------+-----+------------------------------------+--------------+------------+---------------+---------+---------------
9 | Validation Required | Error in Capture | Mining Group->Operation 2 | Month    | ... | Near misses reported (contractors) | Tester A     | 2026-12-03 | Validator (1) | -       | -
```

The list shows numbers; `get`, `validate` and `delete` take the id. From a number:

```bash
cap data change-requests list --number 9 --json | jq -r '.rows[0].id'
```

```
<change-request-id>
```

`Clashes` names other pending requests on the same value: only one of them can be approved.

---

### Step 6: After the Decision

An approver decides each value (see [Review Approvals](./review-approvals.md)). An approved value is written at once,
also into the locked period:

```bash
cap data input-values get <input-value-id>
```

```
Value      : 780
Status     : Approved through CR-9
Locked     : Yes
```

```bash
cap data input-values history --metric <input-id> --org-node <org-node-id> --data-interval month --start-date 2026-08-01
```

```
ID           | Change  | Changed By | Changed Date     | Description
------------+---------+------------+------------------+-------------------------------------------------
<history-id> | Lock    | Tester A   | 2026-12-01 11:01 | Changed Status to Lock; Rehearsal lock
<history-id> | Update  | Tester A   | 2026-12-03 15:09 | Updated Value from 786 to 780 (change request 9)
<history-id> | Approve | Tester C   | 2026-12-03 15:09 | Approved through change request 9
<history-id> | Approve | System     | 2026-12-03 15:09 | Auto-validated: value 780 in band 1 (any value)
```

The change is credited to the person who raised the request, and the approval to the approver. A metric with
validation bands also gets its usual automatic check on the new value.

---

### Step 7: A Rejected Request

A rejected request is final. `get` shows who rejected it and why:

```
Item                               | Period   | Value | Status   | Waiting On | Last Decision
-----------------------------------+----------+-------+----------+------------+---------------------------------------------------------
Near misses reported (contractors) | Aug 2026 | 775   | Rejected | -          | Rejected · Manager · Tester A · 2026-12-03: wrong period
```

To propose corrected values, raise a new request (Step 2). Don't reopen the rejected one. Saving it back as `get`
returned it is refused (`Error: Failed to save change request: HTTP 400 A change request can only be saved as a draft
or submitted for validation.`). Saving it with its `statusChanges` removed and status 0 would reopen it, but that deletes the
rejection and its history.

---

### Step 8: Delete a Draft

```bash
cap data change-requests delete <id>
```

```
Deleted change request with ID: <change-request-id>
```

A draft, or a submitted request with no approved value, can be deleted by the person who raised it (or a Data
Administration Manage holder). That is also how to withdraw a submitted request. Once any value is approved,
delete is refused: `An approved change request cannot be deleted.`

---

## Error Handling

| Error | Cause | Resolution |
|-------|-------|------------|
| `Add at least one value before submitting the change request.` | Submitted with no changed value | Add the values, or save as a draft (status 0) |
| `A change request cannot be saved as <status> while it is <status>.` | The request is no longer a draft | Raise a new request, or delete it first if nothing is approved |
| `A change request can only be saved as a draft or submitted for validation.` | Reopening a rejected request, or a status other than 0 or 1 | Raise a new request |
| `A change request must contain at least one item (input or narrative).` | Saved with empty `inputs` and `narratives` | Add the values to change |
| `Only the person who created this change request, or a data administrator, can change it.` | Saving someone else's request | Ask the person who raised it |
| `Change request organization node is not available for capture.` | The org node id is empty or unknown, or the site belongs to an org node template | Use the organization's own site id |
| `Other comments are required when comment type is 'Other'` | Reason Other without `otherReason` | Add `otherReason` |
| HTTP 403 | Missing a Manage permission or capture permission on an item | Ask an administrator for the permission |

---

## Related Recipes

- [Review Approvals](./review-approvals.md) — Decide change requests ✅
- [Enter Data](./enter-data.md) — Capture values in open periods ✅
- [Bulk Import Data](./bulk-import.md) — Import many values via Excel ✅
