# Recipe: Close a Reporting Period

> Lock a range of periods for a set of sites and disciplines, check what it closed, and open a narrow gap for a
> correction.

## When to Use

- "Lock last quarter"
- "Close Q1 for the whole group"
- "Freeze the 2025 figures for the audit"
- "Unlock February at one site so they can fix a value"
- "Why can't I edit this value?"

## Required Context

Before starting, Claude needs:
- [ ] The interval and periods to close, for example quarter `Q1 FY 25`, or months `Jan 2025` to `Mar 2025`
- [ ] The scope: site (org node) ids, discipline ids, or both. Leaving one side out means all of it
- [ ] A description saying why, for example "Q1 FY 25 close". It is required and shows on every locked value
- [ ] The user holds the data administration permission (the Data Administrator role). Other users are refused

How a lock behaves:

- **The newest lock or unlock over a value decides.** An unlock after a lock opens the cells it covers; a later lock
  closes them again.
- **A lock covers every period that lies wholly in its range, at every interval.** A year lock closes its quarters and
  months. A lock on one month or quarter does not close the quarter or year that starts with it, and a week that runs
  across either end of the range stays open. Lock the whole span you mean to close.
- **A lock covers input values and narrative values**, including empty cells: nobody can capture a first value into
  a locked cell.
- **Picking a site or discipline includes everything under it at the time of the lock.** A site added under that
  parent later is not covered.
- **Only sites of the main org structure can be locked.** Sites from an org node template (another view of the same
  sites) are refused.
- **What still works on locked values:** validation, and change requests (an approved request writes into a locked
  period; see [Raise a Change Request](./raise-change-request.md)).

---

## Step-by-Step

### Step 1: Find the Periods and the Scope

**Purpose:** Get the exact period names and the ids to lock.

```bash
cap data time-periods list --data-interval quarter --json      # period names, startDate, endDate
cap model org-nodes list --json                                 # site ids; the top site covers every site
cap model disciplines list --json                               # discipline ids
```

Use the period names exactly as `time-periods list` prints them.

---

### Step 2: Check the Scope Is Open

**Purpose:** See what is captured and whether anything is already locked, before you change it.

```bash
cap data input-values list --template <capture-template-id> --data-interval quarter --periods "Q1 FY 25" --org-nodes <org-node-id> --json
cap data narrative-values list --capture-interval quarter --periods "Q1 FY 25" --org-nodes <org-node-id> --discipline-nodes <discipline-id> --json
```

Each cell carries `isLocked`. If some cells are already locked, a later unlock of this range opens them too: note
them, so you can lock them again afterwards.

---

### Step 3: Lock the Range

```bash
cap data data-lock lock \
  --data-interval quarter \
  --periods "Q1 FY 25" \
  --org-nodes <org-node-id> \
  --discipline-nodes <discipline-id> \
  --description "Q1 FY 25 close" \
  --json
```

- `--periods` takes one period name, or a start and end name separated by a comma (`"Jan 2025,Mar 2025"`). You can
  use `--start-period` and `--end-period` instead. Both ends use the `--data-interval` you pass.
- `--org-nodes` and `--discipline-nodes` take comma-separated ids. Pass at least one of them.

**Output (`--json`):** `success` is `true` and `id` is the new lock's id. Without `--json`:

```
Data lock operation accepted with ID: <lock-id>
```

The lock applies at once. People with a notification rule for the Data Lock Applied event are notified.

---

### Step 4: Check What It Closed

```bash
cap data input-values list --template <capture-template-id> --data-interval quarter --periods "Q1 FY 25" --org-nodes <org-node-id> --json
cap data narrative-values list --capture-interval quarter --periods "Q1 FY 25" --org-nodes <org-node-id> --discipline-nodes <discipline-id> --json
```

Every cell in scope now shows `isLocked: true`. On input value cells, `lockOperationId` names your lock, and
`lockOperations` gives each lock's description, who applied it and when. The table output shows `Yes` in the `Locked` column.

Each value's history also shows the lock, with who applied it and the description:

```bash
cap data input-values history --metric <input-id> --org-node <org-node-id> --data-interval quarter --start-date 2025-01-01 --json
cap data narrative-values history <narrative-value-id> --json
```

Every lock and unlock across the workspace, with who and when, is in the Data Change Log:

```bash
cap data changes list --how DataLocks --since 2025-01-01
```

---

### Step 5: Open a Gap for a Correction

**Purpose:** Let one site fix one value while the rest stays closed. Prefer a change request when the fix needs
approval (see [Raise a Change Request](./raise-change-request.md)); unlock when the site must recapture.

```bash
cap data data-lock unlock \
  --data-interval quarter \
  --periods "Q1 FY 25" \
  --org-nodes <one-site-id> \
  --discipline-nodes <discipline-id> \
  --description "Reopen Q1 FY 25 at <site> for the water correction" \
  --json
```

After the site has saved its fix, lock the same scope again with the same command and `lock`:

```bash
cap data data-lock lock \
  --data-interval quarter \
  --periods "Q1 FY 25" \
  --org-nodes <one-site-id> \
  --discipline-nodes <discipline-id> \
  --description "Re-lock Q1 FY 25 at <site> after the water correction" \
  --json
```

Check with Step 4 that every cell is locked again.

---

## Example Interaction

**User:** Lock Q1 FY 25 for the whole group.

**Claude:**
1. Lists the quarter periods and confirms `Q1 FY 25` exists.
2. Finds the top site's id with `cap model org-nodes list --json`.
3. Checks the inputs and narratives for Q1 FY 25: nothing locked yet.
4. Asks for the description, or proposes "Q1 FY 25 close".
5. Runs `cap data data-lock lock --data-interval quarter --periods "Q1 FY 25" --org-nodes <top-site-id> --description "Q1 FY 25 close" --json`.
6. Lists the values again: every cell shows `isLocked: true`. Notes that the quarter's three months are closed too, and the year is not.

---

## Errors

| What you see | Why | What to do |
|---|---|---|
| `At least one --org-nodes or --discipline-nodes ID is required.` | Neither scope was passed | Pass sites, disciplines or both |
| `--description is required for audit history.` | No description | Add `--description "..."` |
| `End period '<end>' ends before start period '<start>'.` | The range is backwards | Swap the periods |
| A period name is not found | The name is not a period of that interval | Copy the name from `cap data time-periods list --data-interval <interval>` |
| `Data locks apply to the canonical org structure; an org node is not part of it.` | A site from an org node template | Use the site's id from `cap model org-nodes list` |
| 403 | The user lacks the data administration permission | Ask a data administrator |
| A later save is refused: `Locked ... cannot be edited directly. Active DataLockOperation <id>: <description>` | The value is locked | Use a change request, or unlock (Step 5) |

## Related

- [Commands: Data Locks](../../reference/commands.md#data-locks)
- [Raise a Change Request](./raise-change-request.md)
- [Enter Data](./enter-data.md)
- [Bulk Validate Data](./bulk-validate-data.md)
