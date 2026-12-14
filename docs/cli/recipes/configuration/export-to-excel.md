# Recipe: Export to Excel

> Download entity data to Excel and re-import after editing.

## When to Use

- "Export our metrics to Excel"
- "Download the org structure as a spreadsheet"
- "I need to bulk-edit disciplines in Excel"
- "Export and re-import [entity]"
- "How do I do bulk updates?"

## Required Context

Before starting, Claude should know:
- [ ] Which entity type to export (metrics, org-nodes, units, etc.)
- [ ] Optional: Whether they plan to re-import after editing

**If missing:** Claude will ask what they want to export.

---

## Step-by-Step

### Step 1: Identify the Entity

**Purpose:** Determine which entity to export.

**Entities supporting Excel export/import:**

| Domain | Entity | Command Prefix |
|--------|--------|----------------|
| `model` | inputs | `cap model inputs` |
| `model` | calculations | `cap model calculations` |
| `model` | metric-attribute-types | `cap model metric-attribute-types` |
| `model` | metric-framework-nodes | `cap model metric-framework-nodes` |
| `masterdata` | org-nodes | `cap masterdata org-nodes` |
| `masterdata` | disciplines | `cap masterdata disciplines` |
| `masterdata` | frameworks | `cap masterdata frameworks` |
| `masterdata` | units | `cap masterdata units` |
| `masterdata` | data-sources | `cap masterdata data-sources` |
| `masterdata` | discipline-attribute-types | `cap masterdata discipline-attribute-types` |
| `masterdata` | framework-attribute-types | `cap masterdata framework-attribute-types` |
| `masterdata` | org-node-attribute-types | `cap masterdata org-node-attribute-types` |
| `templates` | capture-templates | `cap templates capture-templates` |
| `templates` | report-templates | `cap templates report-templates` |
| `templates` | widget-templates | `cap templates widget-templates` |
| `templates` | dashboard-templates | `cap templates dashboard-templates` |
| `templates` | org-node-templates | `cap templates org-node-templates` |
| `data` | input-values | `cap data input-values` (requires `--template`) |
| `reporting` | computed-values | `cap reporting computed-values download-excel` (export only, no upload; requires `--template`, `--data-interval`, `--periods`) |

---

### Step 2: Download to Excel

**Purpose:** Export the current data.

**Command:**
```bash
cap <domain> <entity> download-excel -o <filename>.xlsx
```

**Examples:**
```bash
# Export all input metrics
cap model inputs download-excel -o inputs.xlsx

# Export org structure
cap masterdata org-nodes download-excel -o org-nodes.xlsx

# Export input values (requires capture template)
cap data input-values download-excel --template <capture-template-id> -o values.xlsx

# Export computed values (requires report template + data interval + periods)
cap reporting computed-values download-excel \
  --template <report-template-id> \
  --data-interval month \
  --periods "Jan 2026" \
  -o computed-values.xlsx
```

> **Note:** `-o` is the short flag for `--output`. If omitted, the file downloads to `{Entity}.xlsx` in the current directory.

**Present result:**
```
Downloaded to inputs.xlsx (245,862 bytes)

The file contains all input metrics with their current configuration.
You can now open it in Excel, make changes, and re-import.
```

---

### Step 3: Guide Editing (If Re-importing)

**Purpose:** Explain what can be safely edited.

**General rules:**
```
Editing Guidelines

1. DO NOT modify the ID column
   - Existing IDs identify records for updates
   - Leave ID blank for new records

2. DO NOT change column headers
   - Headers must match exactly for the upload to work

3. Safe to edit:
   - Name, Description, Reference fields
   - Numeric values (precision, sort order)
   - Enum values (use exact names from lookups)

4. Safe to add:
   - New rows with blank IDs → creates new records

5. Safe to delete:
   - Remove rows → those records are NOT deleted (just not updated)
   - To delete records, use the CLI delete command
```

**Input workbooks (`cap model inputs`) carry no ID column, so rules 1 and 4 above do not apply to them.** A row matches a saved input by its Name: a row whose Name
matches updates that input, and any other Name creates a new one. Renaming an input in the workbook therefore creates
a second input; rename it with `cap model inputs save` instead. The columns come in groups:

| Group | Columns |
|---|---|
| Metric Properties | Name, Friendly Name, Description, Reference, Discipline Path, Unit of Measure, Precision, Data Interval, Bands |
| Metric Applicability | Framework Assignments, Org Node Exclusions |
| Input Properties | Org Structure Aggregation Method, Time Period Aggregation Method, Allow Future Values (workbooks with the older "Allow Forecasted Data" header still upload), Require Validation, Require Data Capture |
| Input Data Feed | Name, Description, Data Source, Data Source Instruction, Org Node Overrides |
| Attributes | One column per attribute type |

- **Data feeds:** the first feed is on the input's row; each further feed is a row of its own below it with only the
  feed columns filled. The rows under an input are its whole feed list: a feed left out is removed. A feed row with
  an empty Name is ignored without an error, so it removes that feed too: never clear a feed's Name to edit it.
- **Sites in a feed instruction** are written as org-structure paths (`TargetOrgNodePath`), not ids, so a workbook moves
  between tenants. An instruction with `TargetOrgNodeId` is rejected.
- **Bands** use the workbook syntax: `;` between ranges, `lower:colours`, a trailing ` auto` for Auto-validate and
  ` !comment` to ask for a comment. See [Model Building](../../reference/model-building.md) for the rules.
- **Changing Data Interval deletes the input's values**, locked and approved included, as a save does. Check
  `cap model inputs impact <id>` before uploading such a change.

---

### Step 4: Upload Changes

**Purpose:** Re-import the edited spreadsheet.

**Command:**
```bash
cap <domain> <entity> upload-excel <filename>.xlsx --json
```

> **Every upload takes the path the same way.** Pass the spreadsheet as a bare path, as shown above;
> `-f <file>`, `--file <file>` and `--file=<file>` work too:
> ```bash
> cap templates widget-templates upload-excel widgets.xlsx --json
> cap templates dashboard-templates upload-excel -f dashboards.xlsx --json
> ```

> **Widget template text uses names.** In the Title, Subtitle, Description and
> Footnote columns, write metric tokens as `[Metric Name]` and, for TextBlock,
> InfoCard and Table rows, narrative tokens as `{Narrative Name}` or
> `{Narrative Name}|-1|`. Download writes names in the request language
> (fallback default). Upload matches narrative names case-insensitively;
> unknown or ambiguous narrative names, and GUIDs, are reported as row/column
> errors. In Pie, XY, Gauge and AI Summary rows a `{Name}` that matches a narrative is an error;
> other braces stay as literal text.

> **Capture and report templates carry their narratives.** The `Narrative Name`
> and `Narrative Sort Order` columns list each template's narratives, one per
> row below the template row. Uploading replaces the template's narratives with
> those rows (none listed removes them). A workbook without the `Narrative Name`
> column keeps the stored narratives. An unknown narrative name is a row error,
> and that template is not saved. See
> [commands reference](../../reference/commands.md) for the full rules.

> **Widget templates carry their metrics and axes.** A widget template's metric
> and axis rows replace the saved ones on upload: a metric row or an axis not in
> the workbook is removed. One row can hold an axis and a metric; to keep the
> axis, clear only that row's metric cells.

> **Dashboard templates are checked one by one.** Each dashboard in the workbook is checked with the same rules as
> `cap templates dashboard-templates lint`; a dashboard with errors is reported and skipped, and the rest are saved.
> A dashboard row needs at least one section or widget row under it.

> **Input uploads run in the background.** `cap model inputs upload-excel` sends the file, then waits for the result
> (`--timeout-seconds`, default 600). If it times out, the upload keeps running: check it with
> `cap model inputs upload-status <upload-id>`, using the id it printed. Each input is checked with the same rules as
> `cap model inputs lint`; an input with errors is reported and skipped, and the rest of the file is saved.

> **Calculations: formulas by name.** Download writes formulas with metric names; write them the same way. Each row is
> checked like `cap model calculations create`, and a refused new row also refuses the rows whose formulas use it.
> `upload-excel` waits for the result (up to 600 s, `--timeout-seconds`); use `upload-status <upload-id>` only for an
> upload that timed out. Error codes: [commands reference](../../reference/commands.md).

**Examples:**
```bash
# Re-import edited metrics
cap model inputs upload-excel inputs.xlsx --json

# Re-import input values
cap data input-values upload-excel -f values.xlsx --json
```

---

### Step 5: Handle Upload Results

**Purpose:** Process the response and address any errors.

#### Full Success

```
Upload successful: 42 record(s) imported

All changes have been applied.
```

#### Partial Success

```
Warning: Upload completed with errors: 40 imported, 2 error(s)

Row | Column | Error
----|--------|----------------------------------
13  | D      | Invalid discipline name
29  | F      | Unit of measure not found

To fix:
1. Correct the errors in your Excel file
2. Remove successfully imported rows (optional)
3. Re-upload: cap model inputs upload-excel inputs.xlsx --json
```

An input upload that skipped some inputs ends with exit code 6 and lists each refused row:

```
Warning: Upload succeeded with 1 error(s) and 0 warning(s): 1/2 input(s) imported
Severity | Type | Row | Column | Code | Error
---------+------+-----+--------+------+---------------------------------------------------------
Error    | -    | 5   | S      | -    | 'No Such Source' is invalid for InputDataFeedDataSource.
```

**Common errors and fixes:**

| Error | Cause | Fix |
|-------|-------|-----|
| "Not found" | Invalid reference (discipline, unit, etc.) | Use exact names from `list` commands |
| "Duplicate" | Two rows with same identifying fields | Remove the duplicate row |
| "Required field" | Empty cell in a required column | Fill in the value |
| "Invalid format" | Wrong data type (text in numeric column) | Use correct format |

---

### Step 6: Verify Changes

**Purpose:** Confirm the changes were applied correctly.

**Command:**
```bash
cap <domain> <entity> list --json
```

Or spot-check specific records:
```bash
cap <domain> <entity> get <id> --json
```

---

## Example Interaction

**User:** "I need to update the descriptions on all our input metrics"

**Claude:** I'll help you bulk-edit metric descriptions via Excel. Let me export them first.

```bash
cap model inputs download-excel -o inputs.xlsx
```

Downloaded to `inputs.xlsx`. The file contains all input metrics with columns for ID, Name, Description, Discipline, Unit, etc.

**Edit the Description column** for the metrics you want to update, then save the file.

**Important:**
- Don't change the ID column
- Don't modify column headers

Ready to re-import when you're done editing.

**User:** "Done, file is updated"

**Claude:**
```bash
cap model inputs upload-excel inputs.xlsx --json
```

Result: 35 metrics updated successfully, 0 errors.

All description changes have been applied.

---

## Variations

### Export-Only (Reporting)

If the user just wants data for external use (no re-import):

```bash
# Export computed values for a report
cap reporting computed-values download-excel \
  --template <report-template-id> \
  --data-interval quarter \
  --periods "Q1 FY 26" \
  -o q1-report.xlsx
```

### Bulk Create via Excel

To create many new records at once:
1. Download to get the column format: `cap <domain> <entity> download-excel -o template.xlsx`
2. Add new rows with blank ID column
3. Upload: `cap <domain> <entity> upload-excel template.xlsx --json`

### Round-Trip Workflow

The full export → edit → import cycle:
```bash
# 1. Export
cap masterdata units download-excel -o units.xlsx

# 2. Edit in Excel (add new units, update descriptions)

# 3. Re-import
cap masterdata units upload-excel units.xlsx --json

# 4. Verify
cap masterdata units list --json
```

---

## Related Recipes

- [Bulk Import Data](../data-management/bulk-import.md) — Import input values specifically ✅
- [Create Metric Wizard](./create-metric.md) — Create individual metrics ✅
- [Discover Tenant Structure](../exploration/discover-tenant-structure.md) — See what entities exist ✅
