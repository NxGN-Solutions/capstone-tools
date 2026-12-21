# Recipe: Verify Data

> Confirm that widgets, dashboards, and reports return expected data after configuration changes.

## When to Use

- "Does this widget template have data?"
- "Verify the dashboard shows values"
- "Check if my calculation is computing"
- "Test the widget I just created"
- "Show me what data the dashboard returns"
- After creating/updating widget templates, dashboards, or calculations

## Required Context

Before starting, Claude should know:
- [ ] What to verify — a widget template, dashboard, or report template
- [ ] Which org node to query (use `cap masterdata org-nodes list` to discover)
- [ ] Which periods to check (use `cap data time-periods list --data-interval <interval>` to discover)

**If missing:** Claude will discover these interactively.

---

## Quick Reference: Which Command to Use

| I want to... | Command | Key Flags |
|--------------|---------|-----------|
| Check a **single widget template** has data | `cap reporting widgets get-data` | `--org-node`, `--periods` (`--data-interval` optional) |
| Check a widget with **typed output** (JSON structure) | `cap reporting widgets info-card\|pie-chart\|xy-chart\|table\|gauge\|text-block` | `--org-nodes`, `--periods` (`--data-interval` optional) |
| Check **all widgets on a dashboard** at once | `cap reporting dashboards get-data` | `--org-node`, `--data-interval`, `--periods` |
| Check **computed values** via report template filter | `cap reporting computed-values list` | `--template`, `--data-interval`, `--periods` |
| **Download** computed values as Excel | `cap reporting computed-values download-excel` | `--template`, `--data-interval`, `--periods`, `-o file.xlsx` |
| **Download** the report view as PDF or Word | `cap reporting computed-values download-document` | `--template`, `--data-interval`, `--periods`, `--format pdf\|word`, `-o file.pdf` |
| **Download** a dashboard as PDF, Word or PowerPoint | `cap reporting dashboards download-document` | `<dashboard-template-id>`, `--org-node`, `--periods`, `--format pdf\|word\|pptx`, `-o file.pdf` |

---

## Step-by-Step

### Step 1: Verify a Single Widget Template

**Purpose:** Confirm a widget template returns data for the expected metrics and org nodes.

**Best command: `widgets get-data`** — returns CSV for easy reading; the interval comes from the widget unless you set one.

```bash
cap reporting widgets get-data <widget-template-id> \
  --org-node <org-node-id> \
  --periods "2026-01-20,2026-01-21,2026-01-22" \
  --json
```

> **Interval:** `--data-interval` is optional. A widget that fixes its interval always reads at its own; a widget that follows the dashboard reads at the interval you pass, else at its own default, else at the finest period type in `--periods`. Pass `--periods` names that match that interval.

**What to check:**
- Metric names appear in the output
- Values are non-empty for expected periods
- Values appear for the expected org nodes (including child nodes if the metric aggregates)
- A metric excluded at an org node has no row for that org node. That is "not applicable", not missing data
- When the metric or widget data item has bands, typed widget JSON echoes them:
  Info Card `dataItems[].bands` / `dataItems[].bandBounds`; Table `bands` plus
  per-cell `bandBounds`; XY `chartSeries[].bulletFillColours` and the two
  `showConditionalFormatting` flag. A
  missing metric bound yields `bandBounds: null` and no colour for that point.
- When an input or calculation override sets bands for an org node, Table JSON
  (and `data input-values list` JSON, or `data` in `reporting computed-values`
  JSON) also carries
  `orgNodeBands` (metric id → org node id → bands) for the nodes whose bands
  differ from the metric-level `bands`; `[]` there means no formatting at that
  node.

**Alternative — typed output for specific widget types:**

Use these when you need the structured JSON (e.g., to inspect chart series, pie slices, card items, or Table rows/columns):

```bash
# InfoCard — returns items with values, trend indicators
cap reporting widgets info-card <widget-template-id> \
  --org-nodes <org-node-id> \
  --data-interval day \
  --periods "2026-01-20,2026-01-21" \
  --json

# PieChart — returns slices with proportions
cap reporting widgets pie-chart <widget-template-id> \
  --org-nodes <org-node-id> \
  --data-interval day \
  --periods "2026-01-20" \
  --json

# XYChart — returns the browser-aligned render contract (JSON-only by design)
cap reporting widgets xy-chart <widget-template-id> \
  --org-nodes <org-node-id> \
  --data-interval day \
  --periods "2026-01-20,2026-01-21,2026-01-22" \
  --json

# Table — returns dashboard table grid rows, period columns, metadata columns, and totals
cap reporting widgets table <widget-template-id> \
  --org-nodes <org-node-id> \
  --data-interval quarter \
  --periods "Q1 FY 26" \
  --json
```

> **Note:** Type-specific commands use `--org-nodes` (plural, comma-separated); the `get-data` command uses `--org-node` (singular). `--data-interval` is optional for all of them, with the interval rule above.
> XY chart JSON includes `categoryAxes`, `valueAxes`, `chartSeries[].renderConfig`, authorized `chartSeries[].metricMetadata`, `styleMetadata`, `diagnostics`, `warnings`, and `noData`; use those fields to verify rendered chart behavior instead of parsing series titles.
>
> A Static XY chart whose series end at different offsets (a comparison series, such as the same quarters a year earlier) lays them over each other: `categoryAxes[0].categoryValues` then reads `Q1 FY 26 vs Q1 FY 25`, and the comparison series' value at that category is its Q1 FY 25 value.

#### Gauge

A gauge reads at **one** site; more than one `--org-nodes` id is refused ("A gauge shows one site").

```bash
cap reporting widgets gauge <widget-template-id> --org-nodes <org-node-id> --periods "Mar 2026"
```

Text output prints the value (with `(off the scale)` when it passes a set end of the scale), `Range:` (the range it
reads in), `Distance:` (to the nearest range edge, such as `0.03 above 2.00`), `Shape:`, a `Scale:` line and a table of
the range arcs (From, To, Colour). `No metric: the gauge has no row to read.` means the template has no metric row.
Check that the range name matches the metric's ranges at that site.

#### Text block

```bash
cap reporting widgets text-block <widget-template-id> --org-nodes <org-node-id> --periods "Mar 2026" --json
```

Check each slot's resolved text and its token spans: a metric token shows its formatted value, a narrative token the
narrative text. Narrative tokens resolve only for one site; with several `--org-nodes` they read "Select a single org
unit". Warnings name each metric with no value for the period. `get-data` refuses a text block: it has no data rows.

#### Table: matrix

A matrix table places each metric by its row and column attribute values. With the widget's formatting on, the text
output leaves out the rows and columns with nothing off target (no Watch or Bad value), as the dashboard does, and ends
with a line naming them: `Not shown, all clear: Site C, Water.` If every cell is clear it says `Every <row> and
<column> is all clear for <period>.` To see every value, use `--json` (it holds every row and column). A line such as
`2 metric(s) carry no value of one of the matrix's attributes, so have no cell.` means those metrics need the attribute
values set before they can appear.

#### Table: against target

A table with against target on adds `Target`, `Variance` and `Reading` columns and a line after the table:
`Against target, FY 26. Scale: shared, 0 – 4` (or `Scale: own per row`). Only the parts the template shows print:
`Target` with `showTargetColumn`, `Variance` with `showVarianceColumn` and `Reading` with `showTargetBar`; the line
drops its `Scale:` part while `showTargetBarMaximum` (or the bar) is off. Check each data row's Reading (Good, Watch or
Bad) against the metric's ranges or target metric; group and total rows leave these columns blank.

#### Table: share of site

A table with a share of the site prints `<period> / % of <site>` after each switched-on metric. Check one row by hand:
its value over the Total row's value for that period, to one decimal. Shares are rounded on their own, so a column can
add up to 99.9% or 100.1%. A `-` means the row or the site has no value you may see, the site's value is zero, or the
metric no longer adds up across sites (the template editor then warns).

#### Table: status column

A table with a status column prints `Status` after the row name and `Status reads <period>.` after the table. Check
each data row's status against the range its value in that period lands in (the value column the line names). A blank
status means no value, no ranges, or the widget's formatting is off.

For Table widgets, use both paths when validating full functionality: `widgets table` verifies the dashboard render contract, while `widgets get-data` verifies the legacy CSV compatibility output.

---

### Step 2: Verify an Entire Dashboard

**Purpose:** Confirm all widgets on a dashboard return data in a single call.

```bash
cap reporting dashboards get-data <dashboard-template-id> \
  --org-node <org-node-id> \
  --periods "FY 26" \
  --json

# Viewer default Month + FY 26 window (name lookup searches every type):
cap reporting dashboards get-data <dashboard-template-id> \
  --org-node <org-node-id> \
  --data-interval month \
  --periods "FY 26" \
  --json

# Explicit match-selected (no request interval):
cap reporting dashboards get-data <dashboard-template-id> \
  --org-node <org-node-id> \
  --data-interval match-selected \
  --periods "FY 26" \
  --json
```

**Response:** CSV containing all metric values across all widgets on the dashboard, broken down by org node and period.

**What to check:**
- All expected metrics appear (match against the dashboard's widget templates)
- Values are present — empty cells indicate missing data or misconfigured calculations
- Org node hierarchy appears (e.g., Example Enterprise, Example Enterprise->Example Site 1, etc.)
- Calculation-derived metrics have computed values (not just input metrics)
- Extra period columns besides `--periods` usually come from pinned or Static-range widgets (the CSV is a union). Inspect one widget with `reporting widgets xy-chart` / `table` / `info-card`.

**Optional flags:**

| Flag | Description |
|------|-------------|
| `--layout-node <id>` | Check only a specific section (get the node ID from `dashboard-templates get`) |
| `--scope peers` | Include the layout node's widgets and its sibling sections' widgets, without their subsections (default: `descendants` = the layout node and everything under it) |

**Example — verify a specific tab on a tabbed dashboard:**
```bash
# First, get the dashboard structure to find the tab's node ID
cap templates dashboard-templates get <dashboard-id> --json

# Then query just that tab
cap reporting dashboards get-data <dashboard-id> \
  --layout-node <tab-node-id> \
  --org-node <org-node-id> \
  --data-interval day \
  --periods "2026-01-20" \
  --json
```

---

### Step 3: Verify Computed Values via Report Template

**Purpose:** Check calculated metric values through a report template's filter lens — useful when you don't have a dashboard but want to verify calculations are producing values.

```bash
cap reporting computed-values list \
  --template <report-template-id> \
  --data-interval day \
  --periods "2026-01-20,2026-01-21" \
  --json
```

**Optional filters:**

| Flag | Description |
|------|-------------|
| `--org-nodes <id>` | Filter to specific org node |
| `--discipline-nodes <id>` | Filter to specific discipline |
| `--framework-nodes <id>` | Filter to specific framework |
| `--metric-types input` | Show only input metrics |
| `--metric-types calculation` | Show only calculated metrics |
| `--metric-types narrative` | Show only the comments (narratives), on a template that includes them |
| `--metric-types input,calculation` | Show the figures without the comments |

**Download as Excel:** this gives the report view as the viewer's Download → Excel does: one sheet with the title and header lines, then the report's own rows, group headings and columns, values as numbers. A capture or validation progress template downloads the same way, with its figures and totals.
```bash
cap reporting computed-values download-excel \
  --template <report-template-id> \
  --data-interval day \
  --periods "2026-01-20,2026-01-21" \
  -o computed-values.xlsx
```

**Download as PDF or Word:** this gives the report view as the viewer's Download menu does, with group rows, full narratives and band colours. It takes the same filters as `download-excel`; `--format` is `pdf` (default) or `word`.
```bash
cap reporting computed-values download-document \
  --template <report-template-id> \
  --data-interval quarter \
  --periods "Q2 FY 27" \
  --format word \
  -o report.docx
```

**Download a dashboard as PDF, Word or PowerPoint:** this gives the dashboard as the viewer's Download menu does: a header with the site, interval and periods, then every section and widget in order. PDF and Word are landscape A4. PowerPoint (`--format pptx`) is a 16:9 deck: a title slide, then one slide per section that holds widgets, continued on further slides when its rows do not fit; wide tables split into column groups. Tables print every row, Info Cards and Text Blocks print their values and text. Charts and AI Summaries are drawn in the browser, so a CLI download shows a short placeholder in their place, in every format; download from the dashboard viewer to include them. Omit `--data-interval` to use the dashboard's default interval. `--formatting off` leaves out band colours. Without `-o` the file is named as the viewer names its download: dashboard, site and periods, for example `Group ESG Overview - Mining Group - FY 26.pdf` (or `.docx`, `.pptx`).
```bash
cap reporting dashboards download-document <dashboard-template-id> \
  --org-node <org-node-id> \
  --periods "Q2 FY 27" \
  --format pdf
```

---

### Step 4: Discover Available Periods

**Purpose:** Find valid period names for the data interval you're querying.

```bash
cap data time-periods list --data-interval day --json
cap data time-periods list --data-interval month --json
cap data time-periods list --data-interval quarter --json
```

Period names are what you pass to `--periods`. For daily intervals, these are dates like `2026-01-20`. For monthly, names like `Jan 2026`. For quarterly, `Q1 FY 26`. For yearly, `FY 26`.

---

## Example Interaction

**User:** "I just created a Cola Price Premium widget — does it have data?"

**Claude:**
```bash
# First, discover the org node and recent periods
cap masterdata org-nodes list --json
# → Example Enterprise: <id>

cap data time-periods list --data-interval day --json
# → Recent: 2026-01-20, 2026-01-21, 2026-01-22

# Verify widget data (the template reads daily, so no --data-interval is needed)
cap reporting widgets get-data <id> \
  --org-node <id> \
  --periods "2026-01-20,2026-01-21,2026-01-22" \
  --json
```

**Result:**
```
Org Node Path, Metric Name, ..., 2026-01-20, 2026-01-21, 2026-01-22
Example Enterprise, Cola Price Premium %, ..., 1.3, 14.1, -7.5
Example Enterprise->Example Site 1, Cola Price Premium %, ..., 3.6, 24.7, -0.7
Example Enterprise->Example Site 2, Cola Price Premium %, ..., -7.8, 4.6, -19.1
Example Enterprise->Example Site 3, Cola Price Premium %, ..., -22.4, , 5.0
```

Widget is returning data at all org levels. Example Site 3 on Jan 21 is empty — likely no Orange RPU data for that day.

---

## Troubleshooting: No Data

> **Check auth & tenant FIRST.** Before blaming the calculation engine, formulas,
> phase, or aggregation, confirm you are actually connected to the right tenant.
> An empty result with exit code `0` can mean a wrong tenant, an ambient
> `CAPSTONE_API_KEY` shadowing your OAuth login (which resolves to the empty
> bootstrap tenant), or insufficient permissions — not missing data. Run
> `cap status` and `cap auth doctor`, then confirm identity/tenant with
> `cap auth whoami` before working through the table below.

If values are empty:

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| **Every** command returns empty / no rows (exit `0`) | Wrong tenant, ambient `CAPSTONE_API_KEY` shadowing OAuth, or no permission | Run `cap status`, `cap auth doctor`, `cap auth whoami` **first** — this is the #1 cause, not calc lag |
| All values empty for a calculation | Calculation engine hasn't processed yet | Wait 15-30 seconds and retry |
| All values empty after waiting | Formula references a non-existent metric ID | Check formula with `cap model calculations get <id> --json` and verify all `[id]` references exist in `cap model metrics list --json` |
| Values appear after simple formula but not complex | Calculation engine stuck from prior bad formula | Save a simplified formula first (remove IF/THEN), wait for values, then restore full formula |
| Input metric has values but calculation doesn't | `calculationPhase` may be wrong | Ensure `After Aggregations` (id: 1) for formulas that reference other calculations |
| Values at enterprise level but not sites | `orgStructureAggregationMethod: None` | Expected — means the metric doesn't roll up. Check if the formula references site-level inputs |
| Validator reports "Missing dependency" | False positive (known issue) | Don't rely on validator — check actual computed values instead |

---

## Related Recipes

- [Build Dashboard](../configuration/build-dashboard.md) — Create dashboards (Step 6 covers data verification)
- [Create Widget Template](../configuration/create-widget-template.md) — Create widgets
- [Talk to Your Dashboard](../exploration/talk-to-your-dashboard.md) — Analyze dashboard data in depth
- [Generate Narrative](./generate-narrative.md) — Write summaries from computed values
