# Recipe: Capture Narrative Text

> Write a narrative's text for one site and period, take it through validation, and check the rolled-up text that
> dashboards and reports read.

## When to Use

- "Write the water commentary for Site A for March"
- "Approve (or reject) the narrative text Site A submitted"
- "Fix the rejected narrative and send it back"
- "Does the group-level narrative show Site A's new text yet?"

For figures use [Enter Data](./enter-data.md). For a written summary of performance from figures, use
[Generate Narrative](../reporting/generate-narrative.md). To set a narrative up first, use
[Create Narrative](../configuration/create-narrative.md).

## Required Context

- [ ] **Narrative**: name or id, and its capture interval
- [ ] **Site**: the org node that writes the text
- [ ] **Period**: the capture period's start date (`yyyy-MM-dd`)
- [ ] **Text**, and an optional comment
- [ ] To read rolled-up text: a report template that lists the narrative

## How narrative text behaves

- **No draft.** A save stores captured text. Its status (`status.name`) becomes "Validation Required" when the narrative
  (or its site setting) requires validation and the tenant has validation levels; otherwise "Approved".
- **Changing text or comment** resets the status the same way and clears earlier approvals. Adding a file does not.
- **Rejected text** goes back only through a corrected `save`. `submit` refuses rejected text, text already in
  validation, a locked period and an excluded site; it re-sends saved text that is Validation Required or Approved.
- **Blank text clears.** `"text": ""` removes the text in the request's language; a value with no text, comment or file
  left is deleted. Leaving `text` out keeps it.
- **Locks.** A locked period refuses the save, new files and `submit`; use a change request
  ([Review Approvals](./review-approvals.md)). Validation is not blocked by locks.
- **Excluded sites** refuse the save.
- **Reports show saved text before approval**, whatever its status, rejected text included, once the roll-up has run
  (seconds; Step 6). Only AI summaries leave rejected text out.

---

## Step-by-Step

### Step 1: Resolve the narrative, site and period

```bash
cap model narratives list --json                 # id, capture interval, Require Validation
cap masterdata org-nodes list --json             # site id
cap data time-periods list --data-interval quarter --json   # period names and start dates
```

### Step 2: Look at the cell first

```bash
cap data narrative-values get-by-context --narrative <narrative-id> --org-node <org-node-id> \
  --period-type quarter --start-date 2026-10-01 --json
```

`isMissing: true` means the cell is empty. Otherwise `narrativeValueId`, `text` and `status` show what is there; a save
replaces that text, so confirm with the user before overwriting.

### Step 3: Save the text

`timePeriodType` ids: Day 0, Week 1, Month 2, Quarter 3, Year 4. The period type must equal the narrative's capture
interval.

```bash
cat <<'EOF' | cap data narrative-values save --json
{
  "narrativeValues": [
    {
      "text": "Water use fell 8% after the cooling-tower repair.",
      "comments": "Source: March meter readings",
      "narrative": { "id": "<narrative-id>" },
      "orgNode": { "id": "<org-node-id>" },
      "timePeriodType": { "id": 3, "name": "Quarter" },
      "startDate": "2026-10-01T00:00:00Z"
    }
  ]
}
EOF
```

A locked period answers 409. Files go through `cap data input-values attachments upload`.

### Step 4: Check the status

```bash
cap data narrative-values get-by-context --narrative <narrative-id> --org-node <org-node-id> \
  --period-type quarter --start-date 2026-10-01 --json      # narrativeValueId, status
```

`status.name` "Approved" means no validation applies; go to Step 6.

### Step 5: Approve or reject

```bash
cap data narrative-values validate <narrative-value-id> --result approve --comments "Checked" --json
cap data narrative-values validate <narrative-value-id> --result reject --comments "Add the litres saved" --json
```

A reject needs `--comments`. The decision is taken at your highest validation level you have not decided yet, so with
several levels each level approves in turn. A validator with access to all validation levels stays on the level
already decided (or the highest); approving again replaces that decision, so further levels need another validator.

To fix rejected text, save the corrected text (Step 3): it is Validation Required again. `submit` refuses it.

To approve or reject every value in a template's scope at once, use [Bulk Validate Data](./bulk-validate-data.md).

### Step 6: Wait for the roll-up

```bash
cap data narrative-aggregation wait --timeout-seconds 600 --stall-seconds 360 --json
```

It ends when every change so far is rolled up. Exit code 5 means it timed out, or stalled (caught-up-to did not move
for `--stall-seconds`, 60 by default): check
`cap data narrative-aggregation status --json` and `log --failed` (`download-excel --failed` keeps that list as a
workbook); Retry waiting is only in the web app (System >
Narrative Aggregation Log). On a freshly started system the first roll-ups can take about five minutes, hence the long
timeout and stall window. AI summaries arrive about two minutes after the last change.

### Step 7: Read the rolled-up text

Rolled-up text (parent sites, longer periods, summary narratives) is read through a report template that includes
narratives, not through `narrative-values`. Reports return 500 rows a page by default (`--take` up to 1000, page
with `--skip`), so narrow to the site and the narrative's discipline (`cap model narratives get <narrative-id> --json`
gives `narrative.discipline.id`):

```bash
cap reporting computed-values list --template <report-template-id> --data-interval quarter --periods "Q1 FY 27" \
  --org-nodes <parent-org-node-id> --discipline-nodes <discipline-id> --json
cap reporting computed-values list --template <report-template-id> --data-interval year --periods "FY 27" \
  --org-nodes <parent-org-node-id> --discipline-nodes <discipline-id> --json
```

Find the narrative's row (`data.rows[]` by `name`) and read `timePeriodColumns[].narrativeValue.text` (or
`narrativeColumns[].text` when sites or periods are on columns), with `status` (a number here: 0 Validation Required,
1 Rejected, 2 Approved, 3 Validation In Progress) and `isAiGenerated`. A parent site set to Compile lists each site's
text under its path below the parent (a direct child under its name, "Operation 2:"); a longer period set to Compile
lists each period ("Q1 FY 27:"). The site and period you wrote show your text as saved. Check `pagination.total`
against the page size.

---

## Example Interaction

**User:** "Write the water commentary for Operation 2 for Q1 FY 27 and approve it."

**Claude:** Water commentary is captured quarterly and needs validation. The cell is empty
(`get-by-context` → `isMissing: true`). Saving:

```
Water commentary · Operation 2 · Q1 FY 27
"Water use fell 8% after the cooling-tower repair."
```

Saved: Validation Required. Approving it at your validation level... Approved. After the roll-up (a few seconds),
Mining Group shows it under "Operation 2:" for Q1 FY 27 and FY 27.

---

## Verify

```bash
cap data narrative-values history <narrative-value-id> --json    # save, validation and clear entries
cap data narrative-values list --capture-interval quarter --periods "<period name>" --org-nodes <org-node-id> --json
```

## Undo

Save blank text and a blank comment in one save. With no text, comment or file left this deletes the value, so only
clear text you wrote; text that was there before has to be saved back as it was.

```bash
cat <<'EOF' | cap data narrative-values save --json
{
  "narrativeValues": [
    {
      "text": "",
      "comments": "",
      "narrative": { "id": "<narrative-id>" },
      "orgNode": { "id": "<org-node-id>" },
      "timePeriodType": { "id": 3, "name": "Quarter" },
      "startDate": "2026-10-01T00:00:00Z"
    }
  ]
}
EOF
```

`deletedNarrativeValueIds` lists the deleted value. The cell's history stays.

## Related

- [Commands: Narrative Workflow](../../reference/commands.md#narrative-workflow)
- [Commands: Narrative Roll-up Status](../../reference/commands.md#narrative-roll-up-status-hb-652)
- [Clear a Narrative Value](../../reference/model-building.md#clear-a-narrative-value)
- [Bulk Validate Data](./bulk-validate-data.md)
