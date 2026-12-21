# Recipe: Create a Capture or Report Template

> Guided workflow for building a spreadsheet template from the CLI: a **capture template** (the grid people enter
> and validate input and narrative values in) or a **report template** (the grid that shows computed values).
> Both kinds share one payload; the report kind adds its own settings.
>
> **MCP alternative:** report templates can be created with `templates_reports_create` and saved with
> `templates_reports_save` (see [MCP tool reference](../../../capstone-mcp/reference/tools.md)). MCP has no capture template
> write tool and no template lint: use the CLI for those.

## When to Use

- "Create a capture sheet for the monthly energy inputs at each site"
- "Build a report of our KPIs by site, biggest first"
- "Copy this report but group it by discipline"
- "Why does my new calculation not show in the report?"

## Required Context

Before starting, know:

- [ ] Capture or report. Capture needs `Model.Manage` (delete: `Model.Delete`); report needs `Templates.Manage`
  (delete: `Templates.Delete`).
- [ ] Which metrics (and narratives) it shows, or which disciplines and frameworks pick them.
- [ ] How rows group (site, discipline, framework, or none) and which sites viewers may pick.
- [ ] The data interval (month, quarter, year...).

**If missing:** ask before building; a template with the wrong grouping or interval is easy to save and hard to spot.

---

## Step-by-Step

### Step 1: Start from the sample and the schema

```bash
export CAPSTONE_API_URL=<api url>
cap templates capture-templates sample --json | jq '.payload' > capture.json
cap templates report-templates sample --json | jq '.payload' > report.json
cap templates report-templates schema --json > report-schema.json   # field lookups (enum ids and names)
```

The sample's `placeholders` list the ids you must replace (`Replace with ...` names).

### Step 2: Fill in ids

```bash
cap model inputs list --json         # input metrics (capture rows)
cap model calculations list --json   # calculations (report rows)
cap masterdata org-nodes list --json
cap masterdata disciplines list --json
```

Decide how the template picks its rows:

| You want | Set | Notes |
|---|---|---|
| Exactly these metrics, in this order | `spreadsheetTemplateMetrics: [{ "metric": { "id": "..." }, "sortOrder": 0 }, ...]` | A picked list ignores the metric, discipline and framework attribute filters, and new metrics never appear until you add them. |
| Every metric of some disciplines | no `spreadsheetTemplateMetrics`; `disciplines: [{ "id": "..." }]` | List every discipline whose metrics you want: a discipline does not bring the ones below it. New metrics in the listed disciplines appear on their own. |
| Every metric of those disciplines except retired ones | as above, plus `metricAttributeFilters: [{ "id": "<attribute-type-id>", "selectedValues": [{ "id": "<Retired value id>" }], "exclude": true }]` | "Is not": metrics tagged with a selected value drop out; untagged and new metrics stay. A report without the same filter keeps showing the retired metric's history. `narrativeAttributeFilters` take `exclude` the same way. |
| Every site except closed ones | `orgNodeAttributeFilters: [{ "id": "<Site Status type id>", "selectedValues": [{ "id": "<Closed value id>" }], "exclude": true }]` | Closed sites drop out; untagged and new sites stay. It runs after data permissions, Limit to and default sites, so it never adds a site. A closed site whose child stays in still shows, as that child's parent. Discipline and framework attribute filters take `exclude` too; a framework one drops a metric linked to any framework node with the value. |

Row types (`includedDataTypes`) decide which kinds of rows show at all: capture takes Input and Narrative; a report
also takes Calculation. A new capture template defaults to Input, a new report to Input and Calculation.

Sites: `orgNodes` is the Limit to list (viewers never reach outside it) and `defaultOrgNodes` the starting pick,
inside it. When rows show one site at a time (no site level in the grouping, or viewers may regroup), a fixed site
filter (`showOrgNodeFilter: false`) must resolve to exactly one site.

### Step 3: Choose the layout

| Goal | Settings |
|---|---|
| One row per metric, sites as groups, periods as columns | `dataGrouping: { "id": 1 }` (OrgNode), `showMetricsInColumns: false` |
| Sites as rows, metrics as columns | `dataGrouping: { "id": 1 }`, `showMetricsInColumns: true` |
| One site, periods down, metrics across | `dataGrouping: { "id": 0 }`, `showMetricsInColumns: true`, `showTimePeriodsInRows: true` |
| Viewers regroup by site or discipline | `showDataGroupingFilter: true`, `allowedDataGroupingLevels: [{ "id": 1 }, { "id": 2 }]` |
| Report: sites ordered by a figure | `rowOrder: { "metric": { "id": "..." }, "timePeriodOffset": 0, "highestFirst": true }` (site rows, no discipline or framework level above them) |
| Report or table: each quarter and year after its months | `showQuarterColumn: true`, `showYearColumn: true` (Value, periods as columns; a table also needs metric values and no Against target) |
| Report: each row's target and comment beside its value | `rowColumns: [{ "key": "target", "header": "Target", "kind": { "id": 0 }, "place": { "id": 0 }, "showAs": { "id": 2 }, "rule": { ... } }]` (`showAs` on a Metric column: 0 Value, 1 Bar, 2 Value and bar), picks in `spreadsheetTemplateMetrics[].rowCells`, `valuesHeader: "Daily Production"` (Value, metrics as rows, periods as columns, no level on columns) |

Default to metrics as rows (`showMetricsInColumns: false`). With many metrics, columns make the grid too wide to
use; keep metrics as columns for a small KPI set where the grid stays narrow, such as one period and a handful of
metrics across sites. Give the template a one-line description (about 70 characters at most): it shows on the template
gallery card, and longer text makes the cards huge. Put no usage instructions in it.

Capture templates always use the physical org structure: leave `orgNodeTemplate` empty (the capture payload has
no structure switch). A row order moves only sites whose siblings have no sites below them; a parent and its
siblings stay in name order. The full field list is in
[commands reference](../../reference/commands.md#get-schema-and-sample-for-capture-and-report-templates).

### Step 4: Lint

```bash
cap templates capture-templates lint --file capture.json
cap templates report-templates lint --file report.json --json | jq '{errors, warnings, notes, counts}'
```

Errors are exactly what save would refuse (exit code 2). Warnings (no default site, no interval, narratives outside
the interval or scope, a slow wide grid, a template that shows no rows) never block. Notes never block either; one
names each `disciplines` or `frameworks` pick that leaves out the nodes below it. `counts` shows how many metrics,
narratives and sites the template resolves to.

### Step 5: See what it will show

```bash
cap templates report-templates resolve-content --file report.json
```

This prints the metrics and narratives by name, the same list the web editor shows behind "See list". If a metric is
missing, check its row type, its discipline, and whether it is excluded at every site the template allows.

### Step 6: Create

```bash
cap templates capture-templates create --file capture.json --json
cap templates report-templates create --file report.json --json
```

The result carries the new `id` and any lint warnings.

### Step 7: Verify the data flows

```bash
# Capture: the grid people will fill in
cap data input-values list --template <capture-id> --data-interval month --periods "Jan 2026" --json \
  | jq '[.rows[] | select(.isDataRow==true)] | length'

# Report: the computed values
cap reporting computed-values list --template <report-id> --data-interval month --periods "Jan 2026" --json
```

A zero row count usually means the sites, row types or interval exclude everything: go back to Step 5.

### Step 8: Change or remove it later

```bash
cap templates report-templates get <id> --json > report.json   # edit, then:
cap templates report-templates save --file report.json
cap templates report-templates delete <id>
```

A save replaces the template: send back every field you want to keep (`get --json` gives them all, including
`rowOrder`). Each delete removes only its own kind: a report template's id given to `capture-templates delete` deletes
nothing and prints `capture template with ID <id> was already absent.` (exit 0), and the reverse. A report that a dashboard widget opens as its linked report cannot be deleted; the refusal
names the dashboard templates to change first.

---

## Common Problems

| Symptom | Cause | Fix |
|---|---|---|
| A new metric does not show | The template picks its metrics | Add it to `spreadsheetTemplateMetrics`, or remove the picked list |
| `MetricsInColumnsRequiresGrouping` | Metrics as columns with no grouping level | Add a grouping level, or set `showTimePeriodsInRows: true` |
| `SingleOrgNodeRequired` | Fixed site filter with several sites while rows show one site at a time | Pick one default site, or open the site filter |
| `CaptureRequiresCanonicalStructure` | A capture template with an `orgNodeTemplate` | Leave it empty: capture templates use the physical structure only |
| Capture-only user cannot list templates | `capture-templates list` needs `Model.Manage` | Use `cap data my-work list --json` |

## Related

- [Template selection](../../reference/template-selection.md): which template to query for which job.
- [Verify data](../reporting/verify-data.md)
- [Create widget template](./create-widget-template.md): dashboard tables reuse the report layout rules.
