# Recipe: Bulk Validate Data

> Approve or reject every value in a template's scope in one run, with one comment.

## When to Use

- "Approve this month's data in one go"
- "Sign off Q1 for Site A"
- "Reject everything captured for this site last month, it was loaded twice"
- "How many values would a bulk approval touch?"

For one value or a few chosen values, use `cap data input-values validate` or `cap data narrative-values validate`
instead ([commands](../../reference/commands.md#validate-data); for narrative text see
[Capture Narrative Text](./capture-narrative-text.md)).

## Required Context

Before starting, Claude needs:
- [ ] The template the validation sheet uses (a capture template ID)
- [ ] The data interval (`day|week|month|quarter|year`) and the period or period range
- [ ] At least one org node or discipline to decide for
- [ ] Approve or reject; for a reject, the reason
- [ ] The user has Data Validation Manage (or Data Capture Manage) and a data validation grant on the data, or the
      unrestricted validation scope: only values they may validate are scanned and decided

---

## Step-by-Step

### Step 1: Find the template and the scope

```bash
cap templates capture-templates list --json
cap masterdata org-nodes list --json
cap data time-periods list --data-interval month --json
```

**Present:** the template name, the org nodes and the periods you will use. Org node and discipline IDs are used
exactly as given: child nodes are not added. Leave out `--discipline-nodes` to include every discipline in the
template.

### Step 2: Preview

**Purpose:** count what a run would decide and skip, without writing anything.

```bash
cap data bulk-validation preview \
  --template <capture-template-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --org-nodes <org-node-id> \
  --json
```

**Read the counts per kind (inputs, narratives):**

| Field | Meaning |
|---|---|
| `eligible` | Values that will be decided |
| `overwrite` | Of those, values where your earlier decision is replaced |
| `locked` | Of those, locked values (still validated: locks block capture, not validation) |
| `withAttachments` | Of those, values that carry supporting files. A bulk decision opens none of them |
| `noPermission` | Skipped: the input or narrative doesn't apply at that org node, or (narratives) you validate that org node and that discipline but not the pair. Data without a data validation grant is not counted at all |
| `notRequired` | Skipped: validation isn't required for them |

`totalEligible` over `maxScopeItemCount` (20,000) means the run would be refused: narrow the periods, org nodes or
disciplines.

**Present:**
```
Bulk approve preview — Jan 2026, Site A
  Inputs:     42 to decide (3 replace your earlier decision, 0 locked, 2 with files)
  Narratives:  4 to decide
  Skipped:     5 not applicable or not yours, 12 not requiring validation

2 values carry files that a bulk decision won't open. Review them first?
Approve 46 values? (yes/no)
```

Bulk does **not** skip values others already decided or that were approved automatically, and a reject at a level
with no decision yet rejects an approved value ([details](../../reference/commands.md#bulk-validation)). If the user
only means "what waits for me", narrow the scope first.

### Step 3: Approve or reject

Only after the user confirms the preview:

```bash
cap data bulk-validation validate \
  --template <capture-template-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --org-nodes <org-node-id> \
  --result approve \
  --comments "January sign-off" \
  --json
```

A reject needs `--comments` with the reason, which the capturer sees:

```bash
cap data bulk-validation validate \
  --template <capture-template-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --org-nodes <org-node-id> \
  --result reject \
  --comments "Loaded twice; recapture from the meter readings" \
  --json
```

The comment is recorded on every decision, up to 1,000 characters.

**Read the result per kind:** `succeeded` counts decisions recorded; `failed` counts values deleted, made not
applicable, or no longer yours to decide between the run's check and its save. The run is saved in one transaction:
if it errors, nothing is saved.

### Step 4: Check the statuses

```bash
cap data input-values list \
  --template <capture-template-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --org-nodes <org-node-id> \
  --json
```

Each cell shows its validation status. A value with more levels to pass stays Validation In Progress after your
approval. For narratives, check with `cap data narrative-values list` instead.

---

## Error Handling

| Error | Meaning | What to do |
|---|---|---|
| `A comment is required to reject. Pass --comments.` | A reject needs a reason | Ask the user for the reason |
| `At least one --org-nodes or --discipline-nodes ID is required.` | No scope picked | Add an org node or a discipline |
| `--comments cannot exceed 1000 characters.` | Bulk comments are limited to 1,000 characters | Shorten the comment |
| `ScopeTooLarge` with a count | More than 20,000 values | Narrow periods, org nodes or disciplines and preview again |
| HTTP 403 | No Data Validation Manage or Data Capture Manage | The user needs the permission |
| All counts 0 | No access to the template, no data validation grant on this data, or nothing captured in the scope | Check the scope; an administrator grants the template or a data validation permission |

## Notes

- **Notifications:** the run is one event. Capturers of rejected input values are told through their notification
  rules; when narratives are decided, AI summaries of every discipline the run decided values in are refreshed.
- Scope rules (one org node without a site level, narratives without text, no CLI flag for All sites) are in the
  [command reference](../../reference/commands.md#bulk-validation).
