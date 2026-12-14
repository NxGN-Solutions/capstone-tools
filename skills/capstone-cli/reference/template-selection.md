# Template Selection Guide

> Choose the right template type quickly, then run the matching CLI flow.

---

## Runtime Setup

```bash
cap config set api-url <capstone-api-url>
cap auth whoami
```

---

## Decision Matrix

| If you need to... | Use | Primary CLI |
|---|---|---|
| Enter raw values | **Capture Template** | `templates capture-templates`, `data input-values` |
| Analyze calculated/aggregated values in spreadsheet form | **Report Template** | `templates report-templates`, `reporting computed-values` |
| Define reusable chart/card behavior | **Widget Template** | `templates widget-templates`, `reporting widgets *` |
| Compose sections/tabs of widgets for end users | **Dashboard Template** | `templates dashboard-templates`, `reporting dashboards *` |
| Change reporting hierarchy lens | **Org Node Template** (used by report/dashboard templates; a report template can let viewers switch between several, see `showOrgNodeTemplateFilter`) | `templates org-node-templates` |

Dashboard templates own the rendered shell: header, filter region, tab strip, layout nodes, org-node template lens, and widget placement. Widget templates own the widget internals: title/description/footnote, data-item labels, chart/table/card/TextBlock styling, number formats, and tokenized text.

Use TextBlock widget templates for dashboard text areas, status notes, alerts, and explanatory content. Use layout-node callouts only for brief structural annotations. Table widgets should normally receive the org-node template lens from the dashboard; `widgetTemplate.orgNodeTemplateId` is legacy compatibility.

---

## End-to-End Flows

Template `list` commands return every template by default (up to 1000); `--limit` and `--offset` page on the server, and `--search` (widget and dashboard templates) filters names on the server.

### 1. Data Entry Flow (Capture Templates)

Use when users must submit raw `InputValues`.

`capture-templates list` needs the model management permission. A capturer or validator without it lists the sheets
with work waiting for them with `cap data my-work list --json` instead (each sheet carries its template `id`).

```bash
# Discover templates
cap templates capture-templates list --json

# Discover periods for the intended interval
cap data time-periods list --data-interval month --json

# List entered values through a capture template lens
cap data input-values list \
  --template <capture-template-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --json
```

#### Capture Template Design Patterns (for lean data entry)

Use these patterns when the goal is fast, low-noise manual capture.

| Capture Goal | Recommended Template Shape | Why |
|---|---|---|
| Single-location weekly entry | `dataGrouping=OrgNode`, `showOrgNodeFilter=true`, `allowMultiOrgNodeSelect=false`, `allowMultiTimePeriodSelect=true`, fixed `dataInterval` | Keeps scope to one selected location while allowing normal multi-week entry |
| Multi-location side-by-side entry | `dataGrouping=OrgNode`, `showOrgNodeFilter=true`, `allowMultiOrgNodeSelect=true` | Supports consistent entry across multiple locations |
| Capture per site, never for a group | `orgNodeLevelRule=Lowest`, `orgNodeLevelRuleOpen=false` | Viewers can tick only sites with no site under them, and see that rule with a lock |
| Picking a region means all its sites | `orgNodeCascade=true`, `orgNodeCascadeOpen=false` | Ticking a region ticks every site under it, and viewers can't switch it off |
| Focused input set (avoid dense model noise) | Constrain by `disciplines` and/or explicit `spreadsheetTemplateMetrics` | Prevents large grids from unrelated metrics |
| Stable import/export behavior | Prefer row-based layout first (`showMetricsInColumns=false`) | Easier to validate and troubleshoot |
| One sheet viewed by site or by discipline | `showDataGroupingFilter=true` with `allowedDataGroupingLevels` listing OrgNode and Discipline | Viewers switch the grouping instead of needing a second template |
| Several sites side by side per discipline | `dataGrouping=Discipline`, Then By `OrgNode`, `columnDataGroupingLevels=[OrgNode]`, `showMetricsInColumns=true` | One discipline row with a column block per site; each cell saves to its column's site |
| One row per input with a value per site | `dataGrouping=OrgNode`, `columnDataGroupingLevels=[OrgNode]`, `showMetricsInColumns=false` | Metric rows with one cell per site under each period |

Minimal verification loop before adopting a capture template:

```bash
# 1) Pull the template as users will use it
cap data input-values list \
  --template <capture-template-id> \
  --data-interval week \
  --periods "(W6) Feb 2 2026" \
  --json > /tmp/capture-check.json

# 2) Count data rows (capture surface area)
jq '[.rows[] | select(.isDataRow==true)] | length' /tmp/capture-check.json

# 3) Confirm expected metrics are present
jq -r '[.rows[] | select(.isDataRow==true) | .name] | unique' /tmp/capture-check.json
```

If the row count is much larger than expected, tighten template filters (org nodes, disciplines, metrics) before using it in production or demos.

### 2. Spreadsheet Analysis Flow (Report Templates)

Use when users need computed/aggregated numbers for review or export.

```bash
# Discover report templates
cap templates report-templates list --json

# Query computed values through report template filters
cap reporting computed-values list \
  --template <report-template-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --json

# Optional: export computed values
cap reporting computed-values download-excel \
  --template <report-template-id> \
  --data-interval month \
  --periods "Jan 2026" \
  -o computed-values.xlsx
```

For purpose-built comparison reports, prefer fixed cadence templates with
`allowMultiTimePeriodSelect=false` and `showOnlyRowsWithValues=true`. This keeps
the report to one matching period and suppresses rows that have no values for
that period.

Framework report templates use the same computed-values read surface. Use
`dataGrouping=Framework` on the saved report template, then optionally narrow
the runtime framework scope:

```bash
cap reporting computed-values list \
  --template <framework-report-template-id> \
  --framework-nodes <framework-node-id> \
  --data-interval year \
  --periods "FY 26" \
  --json
```

### 3. Visualization Flow (Widget Templates)

Use when building reusable chart/card definitions.

```bash
# Discover widget templates
cap templates widget-templates list --json

# Verify rendered widget data (type-agnostic, CSV payload)
cap reporting widgets get-data <widget-template-id> \
  --org-node <org-node-id> \
  --periods "Jan 2026" \
  --json

# Type-specific data (typed JSON payload)
cap reporting widgets info-card <widget-template-id> \
  --org-nodes <org-node-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --json

cap reporting widgets xy-chart <widget-template-id> \
  --org-nodes <org-node-id> \
  --data-interval month \
  --periods "Jan 2026,Feb 2026" \
  --json

cap reporting widgets table <widget-template-id> \
  --org-nodes <org-node-id> \
  --data-interval quarter \
  --periods "Q1 FY 26" \
  --json
```

Use `widgets xy-chart` when validating the dashboard XY render contract (`categoryAxes`, `valueAxes`, `chartSeries[].renderConfig`, `chartSeries[].metricMetadata`, `styleMetadata`, `diagnostics`, and no-data warnings).
Use `widgets table` when validating the dashboard table contract (`timePeriodColumns` with `summaryColumnIndexes` for a table's quarter and year columns, `metricColumns`, `gridRows`, `metadataColumns`, and `totalCount`). Use `widgets get-data` when an agent needs the legacy CSV compatibility payload and does not need dashboard table-render metadata.

#### Verifying value selection (Ranking & filters)

When a widget template carries a `valueSelectionConfig` (ordering, Top/Bottom
ranking, or value/null filtering), the typed `info-card` and `pie-chart` reads
emit a **selection-diagnostics** block so you can confirm the ranking and
filters took effect. Text output shows lines like:

```text
Value selection: 5 of 23 selected
Filtered by predicates: 12
Hidden by limit: 6
Selection warnings: <code>, <code>
```

- `Value selection: <selected> of <originalAuthorizedCount> selected` — how many
  metrics/series survived predicates and ranking out of the originally
  authorized set.
- `Filtered by predicates` — count removed by `predicates[]` (omitted when zero).
- `Hidden by limit` — count truncated by `rankMode` Top/Bottom + `rankLimit`
  (omitted when zero).
- `Selection warnings` — advisory projection / bounds warning codes (omitted
  when none).

In `--json` output the same data is available under `selectionDiagnostics`
(`originalAuthorizedCount`, `predicateFilteredCount`, `rankTruncatedCount`,
`warningCodes`). Use this to assert that a "Top 5" or filtered widget selected
the expected number of values before promoting a template.

`metric_not_applicable` in `warningCodes` means every metric the chart reads is
excluded at the selected org units, so no series or slices were drawn. The CLI
then does not add a no-data warning (`CLI_NO_DATA` / `noData`). Series or slices
at excluded org units are always left out, but while any metric still applies
the code is not added, and an empty chart is reported as no data.

### 4. Dashboard Composition Flow (Dashboard Templates)

Use when assembling multiple widgets into tabs/sections.

```bash
# Discover dashboard templates
cap templates dashboard-templates list --json

# Validate full dashboard data output
cap reporting dashboards get-data <dashboard-template-id> \
  --org-node <org-node-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --json
```

When validating a dashboard that uses an org-node template, test through `reporting dashboards get-data` or the browser renderer so every widget receives the dashboard-owned org-node template context. Type-specific widget commands are still useful for widget internals, but they do not replace dashboard-context verification.

---

## Common Agent Mistakes

| Mistake | Correct Pattern |
|---|---|
| Using `capture-templates` to inspect calculated values | Use `reporting computed-values list --template <report-template-id>` |
| Expecting `report-templates` to support raw data entry workflow | Use `data input-values *` with a `capture-template` |
| Mixing `--org-node` and `--org-nodes` for widgets | `widgets get-data` uses `--org-node`; type-specific widgets use `--org-nodes` |
| Forgetting period discovery | Run `cap data time-periods list --data-interval <interval>` first |
| Running docs examples before installing or extracting the CLI | Download the release package and use `cap` or `.\cap.exe` |
| Styling widgets from dashboard placement fields | Put widget chrome and text-slot styling in `widgetTemplate.styleConfiguration`; dashboard placement is layout-only |
| Using node callouts as content cards | Create a TextBlock widget template and place it on the dashboard |
| Hardcoding table widget org-node templates | Configure the org-node template on the dashboard so all widgets share the same hierarchy lens |

---

## Related Docs

- [Commands Reference](./commands.md)
- [Glossary](./glossary.md)
