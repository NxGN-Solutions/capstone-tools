# Output Formats

> How the CLI formats responses in table and JSON modes.

---

## Output Modes

Every command supports two output modes:

| Mode | Flag | Stdout | Stderr | Use Case |
|------|------|--------|--------|----------|
| **Table** (default) | (none) | Formatted ASCII table | Errors, warnings | Human reading |
| **JSON** | `--json` | Structured JSON | JSON errors/warnings | AI/automation, piping |

**Tip:** Always use `--json` when the output will be processed programmatically.

---

## JSON Contract Versions

Default `--json` output remains the existing per-command shape. This keeps
current scripts working: list commands still return their list envelope, get
commands still return their entity-specific envelope, and create/save/delete
commands still return the legacy success object shown below.

For automation that wants a stable top-level contract, set
`CAPSTONE_OUTPUT_VERSION=2` before running commands. Commands that use the
shared formatter then wrap JSON output as:

```json
{
  "ok": true,
  "data": {},
  "error": null,
  "warnings": [],
  "meta": {
    "outputVersion": 2,
    "command": null
  }
}
```

Errors in this mode use the same top-level fields with `ok: false`, `data:
null`, and an error object containing `code`, `message`, `details`, and
`retriable`.

Some commands expose a command-specific `--output-version` option for wrapped
detail envelopes. Prefer `cap schema --json` for command-specific arguments;
the environment variable controls only the shared formatter envelope.

---

## Exit Codes and Error Classification

Use the process exit code for automation decisions. Use `cap schema --json` for
the live contract; the stable categories are:

| Exit code | Meaning | Typical causes |
|-----------|---------|----------------|
| `0` | Success | Command completed normally; valid analysis requests with no data are still success with diagnostics or warnings. |
| `1` | General CLI failure | User cancellation, local process failure, or unexpected CLI exception. |
| `2` | Validation/client-actionable failure | Unknown command, invalid option, missing argument, local file/schema validation, not found, API `400`, `404`, `409`, or `422`. |
| `3` | Authentication/tenant failure | Missing/expired auth, missing tenant, API `401` or `403`. |
| `4` | Server/API/network failure | Network failure, API `429`, API `5xx`, malformed API response, or an async Excel upload that ended `Failed` (an input value upload with any row error ends `Failed`). |
| `5` | Timeout | API `408`, CLI-controlled polling/command timeout, or a request that took longer than the CLI waits (`cap config set timeout`, 30 seconds by default, up to 300). The message says how to raise the wait; check whether a change was saved before you repeat it. |
| `6` | Partial result | Imports/uploads/checks that completed with row/item errors or strict audit findings. |

Machine-readable errors are written to stderr in JSON mode. In output v2 they
use the same top-level envelope with `ok: false`, `data: null`, and
`error.code`, `error.message`, `error.details`, and `error.retriable`.

Invalid local JSON input files are validation errors (`2`). Malformed API
responses are server/API contract failures (`4`) and use the shared response
format error path. API rate limiting (`429`) is retriable and exits `4`, not
validation.

---

## List Output (Collections)

### Table Mode

```
ID         | Name                  | Discipline        | Unit
-----------|-----------------------|-------------------|--------
<id>  | Electricity Usage     | Energy            | kWh
<id>  | Water Consumption     | Water             | kL
<id>  | Safety Incidents      | Health & Safety   | count
```

- Column widths auto-size to fit the longest value
- IDs are truncated to 8 characters + `...` for readability
- Columns are separated by ` | ` with a divider row

### JSON Mode

```json
{
  "items": [
    {
      "id": "<id>",
      "name": "Electricity Usage",
      "discipline": "Energy",
      "unit": "kWh"
    },
    {
      "id": "<id>",
      "name": "Water Consumption",
      "discipline": "Water",
      "unit": "kL"
    }
  ]
}
```

- Full IDs (not truncated)
- Property names in `camelCase`
- Null values omitted
- Pretty-printed with indentation

---

## Tree List Output (Hierarchical Entities)

Org nodes, disciplines and frameworks are trees, but `list` prints them as flat rows in tree order. Each row carries
its full path (names joined with `->`) and its parent's id. Use those to rebuild the tree; top-level nodes are the
rows with no `parentId` key (JSON output leaves empty fields out, such as a missing description).

### Table Mode

```
Tenant: ESG Demo

ID       | Name     | Description | Path                  | Parent ID | Template
---------|----------|-------------|-----------------------|-----------|---------
019c...  | Group    | -           | Group                 | (root)    | -
019c...  | North    | -           | Group->North          | 019c4...  | -
019c...  | Shaft 1  | -           | Group->North->Shaft 1 | 019c4...  | -

Showing 3 of 3 org nodes
```

`masterdata org-nodes list` shows the parent id. Its template column is `-` unless you list an org node template's
org nodes with `--template <id>`; it then shows that template's id. `masterdata disciplines list`,
`masterdata frameworks list` and the `model` aliases show the parent's path instead.

### JSON Mode

```json
{
  "tenant": "ESG Demo",
  "attributeTypes": ["Country"],
  "data": [
    {
      "id": "<id>",
      "name": "Group",
      "path": "Group",
      "attributeValues": [""]
    },
    {
      "id": "<id>",
      "parentId": "<group id>",
      "name": "North",
      "path": "Group->North",
      "attributeValues": ["South Africa"]
    }
  ],
  "pagination": { "offset": 0, "limit": 2, "total": 2 }
}
```

- `attributeValues` lines up with `attributeTypes`, one value per attribute type.
- With no `--limit`, every matching row is returned and `limit` equals `total`. `total` always counts every match,
  not only the rows on this page.
- Narrow the list with `--parent <id>` (that node and everything under it), `--search <text>` (name, description or
  path), and `--limit` / `--offset`.

---

## Single Entity Output (Get)

### Table Mode

```
Field                    Value
------------------------ ------------------------------------------
ID                       <id>
Name                     Electricity Usage
Description              Monthly electricity consumption at site
Discipline               Environmental > Energy
Unit                     kWh
Data Interval            Month
Org Aggregation          Sum
Time Aggregation         Sum
```

- Key-value pairs with label padding for alignment

### JSON Mode

Returns the full entity DTO:

```json
{
  "tenant": "Example Tenant",
  "id": "<id>",
  "name": "Electricity Usage",
  "description": "Monthly electricity consumption at site",
  "discipline": {
    "id": "<id>",
    "name": "Energy",
    "path": "Environmental > Energy"
  },
  "unitOfMeasure": {
    "id": "<id>",
    "name": "kWh"
  },
  "dataInterval": { "id": 2, "name": "Month" },
  "orgStructureAggregationMethod": { "id": 0, "name": "Sum" },
  "timePeriodAggregationMethod": { "id": 1, "name": "Sum" }
}
```

---

## Create / Save / Delete Output

### Table Mode

```
Created Metric with ID: <id>
```

```
Deleted Metric with ID: <id>
```

### JSON Mode

**Create / Save:**
```json
{
  "success": true,
  "id": "<id>"
}
```

**Delete:**
```json
{
  "success": true,
  "deleted": "<id>"
}
```

---

## Narrative Output

Narrative commands follow the same table/JSON split, with API contract objects
inside CLI envelopes:

| Command | JSON Shape |
|---------|------------|
| `cap model narratives list --json` | `{ "tenant": "...", "data": [NarrativeTreeGridRow], "pagination": {...} }` |
| `cap model narratives get <id> --json` | `{ "tenant": "...", "narrative": NarrativeDTO }` |
| `cap data narrative-values list --json` | `{ "tenant": "...", "data": GetNarrativeValueTreeGridListResponse }` |
| `cap data narrative-values get <id> --json` | `{ "tenant": "...", "narrativeValue": NarrativeValueDTO }` |
| `cap data narrative-values history <id> --json` | `{ "tenant": "...", "narrativeValueId": "...", "changes": [NarrativeValueChangeDTO] }` |
| `cap data change-requests list --json` | `{ "rows": [ChangeRequestGridRow], "totalCount": 3, "view": 4 }` (the API's list response; no tenant envelope). Each row's `id` is the id `get`, `validate` and `delete` take |
| `cap data change-requests list --counts --json` | the same, plus `"counts": { "waitingOnMeRequests": 1, "waitingOnMeValues": 2, "raisedByMe": 3 }` |
| `cap data change-requests get <number-or-id> --json` | the request itself, as the API returns it (no tenant envelope): `id`, `changeRequestNumber`, `orgNode`, `changeRequestStatus`, `timePeriodType`, `timePeriods`, `changeRequestReason`, `note`, `requestedBy`, `statusChanges`, `inputs`, `narratives`, `workflowSteps`, `listUnits` (for each input on a list unit, keyed by input id: the unit's `id`, `name` and `entries`, each with `id`, `number`, `name` and `translatedNames`; left out when no input is on a list), and your own rights on it: `userCanValidate`, `userCanEdit`, `userDecidableValueCount`, `userClashValueCount`. Each input and narrative carries its `discipline`. Each input and narrative value carries `validationStatus`, `awaitingLevelId`, `awaitingLevelName`, `userDecidedAtAwaitingLevel`, `decisions`, `access` (`CanDecide`, `OtherLevel` or `NoPermission`) and `clash` (other pending requests on the same value). An input value adds `value` and `originalValue` (the value it replaces); a narrative value adds the new `translations` and `comments` and the stored `originalTranslations`, `originalComments` and `originalAttachments`. The stored originals are filled only while the request is open (Draft or waiting for a decision). Each time period carries `name`, `timePeriodType` (the number), `startDate`, `endDate`, `parent` and `children`. A field with no value is left out |
| `cap data change-requests create --file <f> --json` (and `save`) | `{ "success": true, "id": "...", "number": 9 }`; `number` is the request's CR number |
| `cap data change-requests validate <number-or-id> --json` | `{ "id": "...", "result": "approved", "decisions": { "items": [ { "inputValueId": "...", "changeRequestId": "...", "outcome": "Approved", "valueStatus": 3 } ], "summary": { "approved": 1, "movedOn": 0, "recorded": 0, "rejected": 0, "skipped": 0 } } }` |
| `cap data change-requests delete <number-or-id> --json` | `{ "success": true, "deleted": "..." }` |
| `cap data data-lock lock|unlock --json` | `{ "tenant": "...", "success": true, "id": "...", "action": "lock|unlock", ... }` |

Use `--json` for every step in an automated narrative workflow. Table output is
for humans and may truncate IDs.

---

## Excel Upload Output

### Table Mode (Success)

```
Upload successful: 42 Metric(s) imported
```

### Table Mode (Partial Success)

```
Warning: Upload completed with errors: 40 imported, 2 error(s)
Row | Column | Error
----|--------|----------------------------------
4   | C      | Invalid metric name format
6   | E      | Duplicate entry
```

The table shows the cell as Excel does: row 4, column C is cell C4. A `-` means the issue has no cell (for example an interrupted async upload). File-level errors such as an empty worksheet point at row 1, column A.

### JSON Mode

```json
{
  "items": [
    { "id": "...", "name": "Metric A" },
    { "id": "...", "name": "Metric B" }
  ],
  "uploadErrors": [
    {
      "rowIndex": 3,
      "columnIndex": 2,
      "errorMessage": "Invalid metric name format"
    }
  ],
  "isValid": false
}
```

- `isValid: true` means all rows imported successfully
- `isValid: false` means some rows had errors (partial success)
- `items` contains successfully imported records
- `uploadErrors` lists row/column/message for each failure; `rowIndex` and `columnIndex` are 0-based (cell C4 is `rowIndex` 3, `columnIndex` 2), a negative or null index means no cell, and file-level errors use `0` / `0`
- `uploadWarnings` lists row/column/message for rows that imported but need attention, such as a reference to a metric that is not imported yet; warnings do not make `isValid` false

Async uploads (inputs, calculations, input values) report both in `errors`; an entry with `"severity": "Warning"` is a warning. A succeeded upload with only warnings exits `0`; a succeeded upload with errors exits `6`; a `Failed` upload exits `4` (`ServerError`). An input value upload saves nothing when any row has an error, so it ends `Failed` and exits `4`, not `6`.

---

## Excel Download Output

### Table Mode

```
Downloaded to /path/to/metrics.xlsx (2,458,624 bytes)
```

### JSON Mode

```json
{
  "filePath": "/path/to/metrics.xlsx",
  "fileSize": 2458624
}
```

`reporting computed-values download-excel` and `download-document` print the
same line and JSON object.

---

## Computed Values and Data Availability Output

### `reporting computed-values list`

Table mode prints the tenant, one row per value, and a count line. The columns
are Org Node, then Row Group, Discipline and Framework when the report needs
them, Metric, the report's metadata columns, Period and Value. A value is
rounded to the metric's precision; a cell with no value prints empty.

```text
Tenant: <tenant>

Org Node | Metric            | Period   | Value
---------+-------------------+----------+------
Site A   | Electricity Usage | Jan 2026 | 1250
Site A   | Water Withdrawal  | Jan 2026 | 310.5

2 value(s) shown from 2 row(s) (total rows: 2, skip: 0, take: 500)
```

A report template with Quarter column or Year column on adds, after the picked periods each one holds, the stored
figure for that quarter or financial year: its Period reads `Q3 FY 27` or `FY 27`. It is the figure the report shows at
that interval, for the whole quarter or year even when only part of it was picked.

A report template with columns for each row prints them after the values as a second table: one line per metric row
(the cells read one period, so they don't repeat per period), Org Node, Metric, then each column by its header, the
columns before the values first. A row with nothing in a column prints it empty. The values header is in `--json`
output only (`valuesHeader`); the table keeps the period's name. A column shown as a bar prints each row's figure; when
every row of the report shares one bar scale its header carries the scale's ends (`Plan: 0 – 1500`), as on screen.
In `--json` the column's `showAs`, `shareScale`, `scaleMin` and `scaleMax`, and each cell's `scale`, `spans` and
`targets`, carry the bar.

```text
Columns for each row read 16 Dec 2026.
Org Node | Metric    | Target | Note
---------+-----------+--------+----------------
Mine A   | Ore mined | 1,200  | Crusher down 2h
Mine A   | Grade     |        |
```

With no data rows it prints `No data found for the specified template and filters.` and exits `0`.

JSON mode returns the full nested response, not the flattened table:

| Field | Description |
|-------|-------------|
| `tenant` | Tenant display name |
| `data` | The report grid: `timePeriodColumns` (each with `name`, `startDate` and `timePeriodType`, the interval's number: 2 month, 3 quarter, 4 year), `summaryColumnIndexes` (the positions in `timePeriodColumns` of the template's quarter and year columns; an empty list when it has none), `metricColumns`, `columnGroups`, `metadataColumns`, `rows` (each with `timePeriodColumns[]` cells holding `metricValue` or `metricColumns[]`, in the same order as `timePeriodColumns`), `totalCount`, `bands`, `orgNodes`, `rowColumns` and `valuesHeader` when the report has columns for each row (the shape `reporting widgets table --json` uses for a table's), and, on a completion template, the progress fields |
| `pagination` | `offset`, `limit` (the `--skip` and `--take` used) and `total` (`data.totalCount`) |
| `filters` | The flag values the command was run with |
| `warnings` | Fixed reminders, such as using `cap data time-periods list` for `--periods` values |

Fields with no value are left out.

### `reporting computed-values audit`

Table mode prints a verdict, the counts, the model state when `--current` or
`--target-model-version` is given, and a findings table when there are findings.
Warnings go to stderr.

```text
Computed-values audit found issues.
Metrics: requested 2, found 1; data rows 3; non-null values 3
Model state: target 42, model 42, calculation 42, settled yes
Warning: Use 'cap data recalculation wait <targetModelVersion> --json' before final verification after seed/model changes.
Code            | Severity | Message
----------------+----------+---------------------------------------------------------------------------------
MISSING_METRICS | error    | One or more requested metrics were not present in the computed-values response.
```

A passing audit prints `Computed-values audit passed.` and no findings table.

JSON mode writes one object (warnings are inside it, not on stderr):

| Field | Description |
|-------|-------------|
| `tenant` | Tenant display name |
| `passed` | `true` when there are no findings |
| `strict` | Whether `--strict` was given |
| `summary` | `requestedMetricCount`, `foundMetricCount`, `dataRowCount`, `nonNullValueCount`, `selectedPeriods` (period names) |
| `modelState` | Only with `--current` or `--target-model-version`: `targetModelVersion`, `modelVersion`, `calculationVersion`, `isCalculated`, `isPersisted`, `settled`, `stalled`, `recommendedWaitCommand` and related fields |
| `findings` | `code` (`STALE_MODEL_STATE`, `NO_DATA_ROWS`, `NO_VALUES`, `MISSING_METRICS`), `severity`, `message`, `details` |
| `missingMetricIds` | Requested metric IDs not in the response |
| `data` | The same grid as `computed-values list --json` |
| `metricDetails` | Only with `--include-metric-details` |
| `filters` | The flag values the command was run with |
| `warnings` | The reminder to run `cap data recalculation wait` after model changes, plus any model-state warnings |

The audit exits `0`, or `6` when `--strict` is given and there are findings.

### `data availability`

Table mode:

```text
Tenant: <tenant>

Scope: tenant-wide
Metrics checked: 42
Org nodes: 5
Interval: month
Contract: data-bearing periods. Use 'cap data time-periods list' as the authoritative source for reporting --periods values.

Date Range: 2025-01-01 to 2025-03-01

Name     | Start      | End        | Type
---------+------------+------------+------
Jan 2025 | 2025-01-01 | 2025-01-31 | Month
Feb 2025 | 2025-02-01 | 2025-02-28 | Month
Mar 2025 | 2025-03-01 | 2025-03-31 | Month

3 period(s) with data
```

`Scope` says where the checked metrics came from: `dashboard` with
`--dashboard-template`, `tenant-wide` without it, or `none` when nothing is in
scope. With no data, the lines after `Contract` are replaced by
`No data found for the specified criteria.`

JSON mode:

```json
{
  "tenant": "<tenant>",
  "contract": "data-bearing-periods",
  "reportingPeriodSourceCommand": "cap data time-periods list --data-interval <type> --json",
  "warnings": [
    "Data availability reports periods with data. Reporting --periods values should be selected from data time-periods list."
  ],
  "data": {
    "dataInterval": 2,
    "earliestDate": "2025-01-01T00:00:00Z",
    "latestDate": "2025-03-01T00:00:00Z",
    "availablePeriods": [
      { "id": "<period-id>", "name": "Jan 2025", "timePeriodType": 2, "startDate": "2025-01-01T00:00:00Z", "endDate": "2025-01-31T23:59:59Z" }
    ],
    "scope": { "metricCount": 42, "orgNodeCount": 5, "resolvedFrom": "tenant-wide" },
    "contract": "data-bearing-periods",
    "reportingPeriodSourceCommand": "cap data time-periods list --data-interval <type> --json",
    "warnings": [
      "Data availability reports periods with data. Reporting --periods values should be selected from data time-periods list."
    ]
  }
}
```

`dataInterval` and `timePeriodType` are numbers: `0` day, `1` week, `2` month,
`3` quarter, `4` year. `earliestDate` and `latestDate` are left out when no
period has data.

---

## Widget Data Output

Widget commands have two output families:

| Command | Output Shape | Use Case |
|---------|--------------|----------|
| `cap reporting widgets get-data` | Legacy CSV compatibility object with `format`, `periods`, `sourceMetadata`, and `csvCompatibility.rawCsv` | Backward-compatible widget extraction when typed render commands are not available |
| `cap reporting widgets info-card` | Typed info-card DTO | Dashboard card render validation |
| `cap reporting widgets pie-chart` | Typed pie-chart DTO | Slice, share and Other validation |
| `cap reporting widgets xy-chart` | Typed XY-chart render DTO, JSON-first | Browser-aligned series, axis, value, render metadata, and metric metadata validation |
| `cap reporting widgets table` | Typed Table render DTO | Dashboard grid/table render validation; `titleContent`, `descriptionContent` and `footnoteContent` carry the resolved text and token spans as for Text Block |
| `cap reporting widgets gauge` | Typed gauge render DTO | One site's value on a dial: value, range name, distance to the nearest range edge, off-scale flag, scale settings and the range arcs |
| `cap reporting widgets text-block` | Typed TextBlock render DTO | Resolved text slots, token spans (metric, trend, period, narrative), warnings. Each text slot keeps one warning per token; the top-level `warnings` hold one per missing metric, named by its friendly name (`Lost-time injury rate has no value for the selected period.`), and one unnamed warning for restricted metrics |

Typed widget render contracts keep raw numeric values numeric and expose
formatted strings only for display fields such as Info Card values, Text Block
metric tokens, Pie legend/center labels, and Table cell display values. These
formatted display strings use the shared server formatter with invariant
thousands grouping and the metric precision; unit symbols are applied according
to the unit's configured prefix/suffix position.
A metric token written with its own number format (`[metric-id]#format(M,2)`)
is formatted with it: its span's `formattedValue` reads "1.53M tCO₂e", its
`precision` is the precision shown, and its `tokenText` keeps the format as
written. A token on a metric on a list unit (a rating) whose value is an entry
has its words as `formattedValue` ("Major"), or "4" / "Major (4)" with
`#format(number)` / `#format(text and number)`; `rawValue` stays the number.
A `#trend` on such a token has no `trend` part and its `tokenKind` is a value.

Narrative token spans (Info Card, Text Block and Table, `tokenKind: 4`) carry
`sourceNarrativeId` and return the narrative value's plain text with line
breaks kept. They have no numeric value. Their `valueState` can also be
`NotApplicable` (`5`) or `AmbiguousOrgNode` (`6`). Their `periodName` is the
period the text was written for: the capture period on a shorter interval, else
the period read. A `{narrative-id}#period` token is a period span
(`tokenKind: 2`) with `sourceNarrativeId` and that name as `formattedValue`.

Metric token spans and Info Card items can also be `NotApplicable` (`5`) when
the metric is excluded at the org unit. The value is "n/a", with no unit, no
bands and no warning. A metric token is `NotApplicable` only when the metric is
excluded at every selected org unit.

An Info Card item on a list unit also carries `listUnit` (`id` and `entries`, each
with `number` and `name`; the unit `name` and entry ids are left blank), so a client can name the value's range by the
entries it holds; it is left out for other units. Gauge values (`value.listUnit`, `value.listValueDisplay`), pie slices
and a Metric value centre (`listUnit`) carry it the same way; a gauge's `value.value` and a slice's or centre's
`formattedValue` already name the entry,
and over ratings a gauge has no distance, a pie's Total centre shows `–` and its Other slice only its share.

Reading spans (`#reading`, and an Info Card's `#list`) carry `reading`:
`displaySeverity`, `word`, `accessibleLabel` and `icon`, the range icon the
dashboard draws on the chip: the icon of the range the value lands in, or for
a `#list` the one all its values share; `null` draws the reading's own icon.
AI Summary insights (`cap reporting dashboards get-insights`) carry
`severityIcon` beside `severity` the same way: the icon the insight's worst
values share, else `null`.

### XY Chart JSON Mode

`cap reporting widgets xy-chart <id> --json` returns the same server-owned XY render contract consumed by the browser renderer and MCP dashboard renderer. Use it for automation that needs to inspect how an XY chart will render, not just whether metric values exist.

Top-level fields:

| Field | Type | Description |
|-------|------|-------------|
| `id` | GUID | Widget/template identifier from the render response |
| `title` | string/null | Widget title |
| `categoryAxes` | array | Category axis definitions and rendered category labels |
| `valueAxes` | array | Value axis definitions, titles, and dynamic-axis flags. An axis whose series all read one list unit (a rating) with one `listValueDisplay`, none stacked, also carries `listUnit` and `listValueDisplay`: the axis names its entries |
| `chartSeries` | array | Rendered series; each item can include legacy fields plus `renderConfig` and `metricMetadata`. A series on a list unit also carries `listUnit` (`id` and `entries`, each with `number` and `name`) and `listValueDisplay` (`Text`, `Number` or `TextAndNumber`; omitted means Text); its `displayMetadata` texts already read as entries, and `xy-chart` and `preview` print each value as its entry, such as `Jan 2026: Major (4)` |
| `styleMetadata` | array | Schema-limited style metadata for chart-internal elements such as series and axes |
| `invertAxes` | boolean | The chart is drawn horizontally (bars across, periods on the left); series `renderConfig.orientation` says the same per series |
| `showLegend` | boolean | Widget legend setting |
| `showRangeInTooltip`, `showAxisHoverLabel` | boolean | The template's tooltip settings (default true). They change tooltips only: range labels are always sent |
| `outlineInRangeColour` | boolean | True when the template's `styleConfiguration.rangeColours` is `strong` or `custom`: a range-coloured column is outlined in its range colour, not its series colour. False (the default) keeps the series outline |
| `warnings` | array | Human-readable warnings, including no-data guidance |
| `noData` | object/null | Structured no-data diagnostic when selected periods return no values |
| `diagnostics` | array | Structured render diagnostics for automation and audit. Author notes such as `XyReferenceLineNoValue` (a reference-line row with no value, so no line is drawn) have severity `info` and are not part of `displayMetadata` or `accessibilityMetadata`: readers never see them |
| `bridgeCompare` | object/null | A bridge whose bar follows the dashboard's comparison site: `ownOrgNodeId` and `ownName`, the site that bar starts on (null when you can't see that site). `null` for every other chart |
| `referenceLines` | array/omitted | Lines and zones across the plot: `valueAxisName`, `value`, `toValue` (a zone), `label` (with the formatted value), `valueText` (the formatted value alone), `color` (hex), `strokeDashArray`, `width`, `source` (`fixed` from the axis, `metric` from a reference-line row), `dataItemIndex`, `showLabel` (false when the label is not drawn on the plot). A metric line over time also carries `showInLegend` and `showInTooltip` (its row's), `precision`, `symbol` and `symbolIsPrefix`, and, when its value changes or a period has none, `values` (one per category, `null` where none: it draws as a step and `value` is its last value) |
| `valueRows` | array/omitted | Value rows drawn as chips under the categories: `name`, `sourceDataItemId`, `dataItemIndex`, `valueTexts` (one per category, the formatted text such as `+11.5 %`, `null` where none), `colours` and `textColours` (the range's background and text colour per category, tokens or hex; `null` leaves the default), `rangeLabels` (the range in words, as the tooltip shows it), `rangeIcons` (the range's icon) and `showInTooltip`. The range lists are omitted when the row has no ranges; the web and MCP leave the colours off while conditional formatting is off. `cap reporting widgets xy-chart` and `widget-templates preview` print them under `Value rows:`, e.g. `- YoY: Q1 FY 26: +11.5 % (0 % and above), Q2 FY 26: +12.1 % (0 % and above)` |
| `height` | number/omitted | The plot's exact height in px while the chart is Fixed; omitted otherwise |
| `minHeight` | number/omitted | The least the plot draws on a horizontal Grow chart, in px: it fills its placement like Fit and grows past it when the bars need more room; omitted otherwise |

Value axes also carry `minimum`, `maximum`, `logarithmic`, `percentStacked`, `majorStep` and `minorTicksPerStep` when set, and always `side` (0 left, 1 right; bottom and top on a horizontal chart). The axes come in their stored order, so within a side the first is drawn nearest the plot. `cap reporting widgets xy-chart` prints each axis with its side, e.g. `Axes: GJ (left), GJ/t (right)`. Each series' `renderConfig` carries `stackGroup` (2 or more for a second stack), `lineShape` (`smooth`, `step`) when set (a reference-line row is never a series: it is a `referenceLines` entry), and banded series carry `bulletRangeLabels` beside `bulletFillColours` (each point's range in words, as tooltips show it). Omitted members are unset, so charts without these settings read as before.

**Bridge charts.** A chart with `chartKind` Bridge (id 1) returns one series of floating bars: each category is a bar (the From bar, the steps, any "Smaller …" and "Other changes" bars, the To bar), `renderConfig.values` holds each bar's top and `renderConfig.openValues` its bottom, `stepKinds` says which it is (`from`, `step`, `smaller`, `other`, `to`), `pointFillColours` its hex fill, `pointDirections` its reading (`total`, `good`, `bad`, `neutral`) and `pointNotes` a note such as `no data`. `cap reporting widgets xy-chart` and `widget-templates preview` print a bridge as a step table: Step, Kind, Change (signed for a step), Running total and Note. The diagnostics `XyBridgeRemainder`, `XyBridgeBarMissing` and `XyBridgeNoChildren` say what the steps leave, which bar has no value, and that a site has no sites under it.

**Bullet charts.** A chart with `chartKind` Bullet (id 2) returns one series with a category per metric row, drawn sideways. Its `renderConfig` holds, one entry per row:
- `values`: the row's total
- `rowScales`: `{min, max}`, from zero
- `rangeSpans`: the row's ranges as `{from, to, color}`, a null end running to the scale end
- `targets`: the row's target metric's total, or where its ranges turn good; one tick, or two for a good window
- `valueTexts`, `targetTexts` and `varianceTexts`: as the chart prints them, e.g. `0.7 % below 95.0 %` or `within target`
- `readings`: the range reading at the value, 0 none, 1 good, 2 watch, 3 bad
- `valueStates`: `ok`, `noData` or `notApplicable`
- `pointFillColours`: the bar's hex colour: the row's own colour, else the chart's Series colour, else its row's slot in the chart's colours (`styleConfiguration.palette`), else charcoal

`showScaleLabels` is true when the rows with a value share a unit and their scale ends are within 10× of each other; every row, including `noData` and `notApplicable` rows, then has that one scale and the series `symbol` is its unit. The axis is then labelled in the magnitude the `numberFormat` entry of `styleMetadata` gives as `axisValue.magnitude` (the chart's choice, else one picked from the scale end), so every step reads alike, e.g. `$200M`. `cap reporting widgets xy-chart` and `widget-templates preview` print a bullet as a table: Metric, Value, Target, Against target and Reading. The author notes `XyBulletNoRanges`, `XyBulletNoGoodRange` and `XyBulletTargetNoValue` name a row that has no target.

**Scatter charts.** A chart with `chartKind` Scatter (id 3) returns one series of points, one per site, drawn upright (`invertAxes` false). `categoryAxes[0].categoryValues` names the sites in point order. Its `renderConfig` holds, one entry per point:
- `values`: the Up value; `valueAxisKey` names the Up axis
- `xValues`: the Across value; `xValueAxisKey` names the Across axis, drawn along the bottom; that value axis also carries `across: true`, which holds when no site has a point
- `sizeValues`: the Size value, omitted without a Size row
- `pointRadii`: the point's radius in px, by area: 28 for the largest Size value, at least 6 (6 for a value of zero or less, or none), 8 for every point without a Size row
- `pointTexts`: the tooltip lines as the chart prints them, Across, Up and Size, each with its value and unit (and range when shown); under Average the Size line ends "a period (average)"
- `pointFillColours`: the point's hex colour with formatting off; `bulletFillColours` its Up range colour with formatting on
- `pointSiteKeys`: the site id, for opening the site; omitted when the points are a metric attribute's values
- `pointOffsets`: the point's shift in px, `[right, up]`, so points on the same Across and Up values sit side by side (up to three a column, a diameter plus 6 px apart); omitted when no two points share one

With a Colour row (role 9), `bulletFillColours` (and the range label and icon) come from the Colour row; each `pointTexts` line keeps its own row's range, and the Colour row's value is a line after Size.

**Scatter by metric attribute.** With `scatterPointAttributeTypeId` and `scatterRowAttributeTypeId` set, `categoryAxes[0].categoryValues` names the point attribute's values (SR-01, SR-02 …) in natural order, and the points read the site the request names. `pointTexts` ends with the Up metric's other attribute values (`Risk owner: CFO`). Author notes: `XyScatterPointsLeftOut` names the points missing an Across or Up value, `XyScatterPointShared` says two metrics fit one point and part (the first by name is drawn), `XyScatterRowNeedsMatchValue` names a row whose metric has no value of the Rows match by attribute.

Reference lines whose `valueAxisName` is the Across axis stand upright. A site missing an Across or Up value has no point; the author note `XyScatterSitesLeftOut` names it. `cap reporting widgets xy-chart` and `widget-templates preview` print a scatter as a table: Site (Point when the points are attribute values), Across, Up and Size, then Details (the Colour line and attribute lines) when a point has more lines.

Series colours (`strokeColour`, `renderConfig.strokeColour`, `renderConfig.fillColour`) and reference-line `color` are hex. Band colours (`bulletFillColours`), bullet stroke colours and the colours in `styleMetadata` may be colour token names such as `danger` or `success-subtle`, as band colours are on Info Card and Table. Under the template's range colours, `bulletFillColours` is the drawn colour (the strong shade's token, such as `danger`, or the template's own colour for the colour family, a token or `#RRGGBB`), while value-row `colours` stay as stored. A consumer that draws them resolves the token to its colour.

Each `chartSeries[].renderConfig` is the authoritative render contract for that series:

| Field | Description |
|-------|-------------|
| `seriesKey` | Stable response-local identifier for diagnostics and style metadata |
| `sourceDataItemId`, `sourceMetricId`, `sourcePartitionKey`, `sourcePartitionLabel` | Source widget data item, metric, and optional partition identity |
| `displayLabel` | Label used by the browser/CLI/MCP renderers |
| `configuredSeriesType`, `renderSeriesType` | Authored type and final rendered type (`Column`, `Line`, `Area`; a `Bar` saved before Save folded it renders as `Column`) |
| `orientation` | `vertical` or `horizontal` |
| `categoryAxisKey`, `valueAxisKey` | Axis assignment used for rendering |
| `sortOrder`, `renderLayer` | Ordering metadata for legend/data alignment and draw layering |
| `isStacked`, `showInLegend`, `showInTooltip`, `showBullets` | Per-series render behavior |
| `strokeColour`, `fillColour`, `strokeWidth`, `strokeDashArray`, `bulletRadius`, `styleKey` | Per-series style metadata |
| `singlePeriodCategoryKey`, `singlePeriodCategoryLabel` | Category labels used when each series renders as a single aggregate point |
| `rowLabel` | The row's name without its site. Sent only when the chart totals its periods and two or more rows split by site share at least one site; every drawn row then carries it. Renderers draw one category per site (`singlePeriodCategoryKey`), one more per row not split by site, and one series per row, named by this label, and every series of a row has one colour |
| `comparisonRoleKey`, `comparisonRoleLabel`, `comparisonRoleOrder`, `comparisonRoleSource` | Optional model-derived comparison semantics; labels are not used as chart logic |
| `values` | Values aligned to the rendered categories; can contain `null` gaps |
| `diagnostics` | Series-specific render diagnostics |

Each `chartSeries[].metricMetadata` is emitted only when the metric is available in the caller's authorized reporting scope. It contains model-owned metric semantics and formatting such as `metricType`, `disciplinePath`, `frameworkPaths`, `attributeValues`, unit symbol, precision, aggregation methods, calculation phase, and formula flags. Missing or redacted metadata is reported in `diagnostics`.

Minimal shape:

```json
{
  "title": "Production Trend",
  "categoryAxes": [
    { "name": "Period", "categoryPropertyName": "Period", "categoryValues": ["Jan 2026", "Feb 2026"] }
  ],
  "valueAxes": [
    { "name": "Volume", "title": "Tonnes", "dynamicAxis": true }
  ],
  "chartSeries": [
    {
      "title": "Actual tonnes",
      "values": [55.0, 61.0],
      "renderConfig": {
        "seriesKey": "xy:actual",
        "sourceMetricId": "<metric-id>",
        "displayLabel": "Actual tonnes",
        "renderSeriesType": { "id": 0, "name": "Column" },
        "orientation": "vertical",
        "categoryAxisKey": "Period",
        "valueAxisKey": "Volume",
        "sortOrder": 0,
        "renderLayer": 10,
        "showInLegend": true,
        "showInTooltip": true,
        "strokeColour": "#1e88e5",
        "values": [55.0, 61.0],
        "comparisonRoleSource": "none",
        "diagnostics": []
      },
      "metricMetadata": {
        "metricId": "<metric-id>",
        "metricName": "Actual tonnes",
        "metricType": "Input",
        "unitOfMeasureSymbol": "t",
        "precision": 1,
        "attributeValues": {}
      }
    }
  ],
  "styleMetadata": [],
  "diagnostics": [],
  "warnings": [],
  "noData": null
}
```

### Pie Chart Widget JSON Mode

`cap reporting widgets pie-chart <id> --json` returns the shared pie/donut
render contract at the top level. It is not wrapped under `template`,
`widgetTemplate`, or `data`. Donut center content is resolved under `center`:
static text uses `center.text`, while Metric Value centers include
`center.label`, `center.value`, and `center.formattedValue`. When
`centerMetricLabel` is blank, the server resolves `center.label` from the metric
friendly name, then the metric name.

Top-level fields:

| Field | Meaning |
|---|---|
| `id` | Widget/template identifier from the render response |
| `title`, `description`, `footnote` | Display text after template resolution |
| `pieChartWidgetType` | Rendered Pie/Donut type |
| `pieShape` | `{ id: 0, name: "Full Circle" }` or `{ id: 1, name: "Half Circle" }`, the top half |
| `showLegend` | Whether legend rendering is enabled |
| `styleConfiguration` | Server-resolved chart-wide bounded style slots |
| `centerNumberFormat` | Donut Metric Value center display format, when configured |
| `center` | Resolved donut center metadata, when configured. A Total or Percentage center reuses `label`, `value` and `formattedValue` |
| `labelDisplay` | Slice-label and tick visibility derived from `sliceLabelMode` |
| `legend` | Resolved legend visibility, value mode, and item labels/values |
| `dataItems[]` | Rendered slices with values, labels, colour, source identity, presentation, and number format |
| `styleWarnings`, `warnings`, `noData` | Non-fatal diagnostics and empty-data state |
| `dataWarnings` | What the data leaves the pie unable to draw well (`PieNegativeValuesLeftOut`, `PieManySlices`, `PieNoValues`, `PieMixedUnits`), each with `code` and `message`; never stops the render |

Legend values and slice labels are resolved per data item. `dataItems[].legendValue` is populated only when the visible legend row should include the formatted value. `dataItems[].sliceLabel` follows `sliceLabelMode`. The aggregate legend block also exposes `legend.valueMode` and `legend.items[]` for dashboard render parity.

Styled Pie/Donut output also includes the server-resolved styling and automation
metadata used by browser dashboards and MCP apps:

| Field | Meaning |
|---|---|
| `styleConfiguration` | Template-level bounded style slots such as `panel`, `chartArea`, `slices`, `sliceLabels`, `ticks`, `legendValues`, `donutCenter`, and `stateMessages` |
| `centerNumberFormat` | Donut Metric Value center display format, when configured |
| `dataItems[].presentation` | Source data-item non-fill presentation for slice labels, tooltip, legend marker, legend label, and legend value |
| `dataItems[].numberFormat` | Source data-item value display format |
| `dataItems[].sourceDataItemKey` | Stable source identity used to connect runtime slices back to configured data items where available |
| `dataItems[].dataItemIndex` | Position in the template's `dataItems` of the row the slice came from; slices a row splits into share it; none for a filtered pie's slices |
| `dataItems[].notDrawn` | `true` for a negative value: the pie leaves it out of the ring and only the legend lists it. Text mode prints its value with `(not drawn)` |
| `dataItems[].share`, `dataItems[].formattedShare` | The slice's share of the drawn total (0 to 1) and as shown (`"30.3%"`, one decimal, `"<0.1%"` for a tiny positive share). The shown shares of a pie, Other included, add up to 100.0%. Null when the slice isn't drawn, has no value, or the total is 0. Text mode prints it in the `Share` column |
| `dataItems[].isOther` | `true` for the slice that groups small slices (`otherSliceMode`): drawn last, no `dataItemIndex`, `sourceDataItemKey` `other`. Text mode prints its label as `Other (5 slices)` |
| `dataItems[].otherMembers[]`, `dataItems[].otherMemberCount` | What Other holds, largest first, at most 10, each with `label`, `formattedValue` and `formattedShare`; `otherMemberCount` counts them all |

The server builds every display string, so `dataItems[].sliceLabel`, `legendValue` and `tooltipValue` already contain the share when the template shows percent. Read those strings, not `share`, to print what the dashboard shows.
| `styleWarnings` / `dataItems[].styleWarnings` | Non-fatal inherited/default style warnings, such as contrast warnings that cannot be resolved at save time |
| `selectionDiagnostics` | Value-selection counts, warnings, and rank/page metadata when widget-level or data-item value selection is configured |

### Table Widget JSON Mode

`cap reporting widgets table <id> --json` returns the shared table/grid render contract:

```json
{
  "title": "Ambient Noise by Site",
  "timePeriodColumns": [
    { "name": "Q1 FY 26", "timePeriodType": 3, "startDate": "2026-01-01T00:00:00", "endDate": "2026-03-31T00:00:00" }
  ],
  "metricColumns": [],
  "metadataColumns": [
    { "field": "unitOfMeasure", "headerName": "Unit" }
  ],
  "gridRows": [
    {
      "id": "<metric-id>",
      "name": "Ambient Noise",
      "path": "Environment -> Ambient Noise",
      "isDataRow": true,
      "unitOfMeasure": { "id": "<unit-id>", "name": "dB(A)" },
      "precision": 2,
      "timePeriodColumns": [
        { "metricValue": 61, "precision": 2 }
      ],
      "metadataValues": { "unitOfMeasure": "dB(A)" }
    }
  ],
  "totalCount": 1,
  "orgNodeId": "<org-node-id>",
  "missingValuePlaceholder": "-"
}
```

### Table Widget Table Mode

Without `--json`, the CLI prints a readable table using `gridRows`,
`metadataColumns`, `timePeriodColumns`, and `metricColumns`, followed by row
counts.

```text
Ambient Noise by Site

Name          | Unit  | Q1 FY 26
--------------+-------+---------
Ambient Noise | dB(A) | 61

1 row(s) shown
```

A matrix table prints one row per value of the row attribute, headed `<row attribute> · <period>`, and one column per
value of the column attribute. With the widget's formatting on, rows and columns with no Watch or Bad value are left
out, as on the dashboard, and a line names them:

```text
Not shown, all clear: Site C, Site D, Water, Waste.
```

When nothing is off target the line reads `Every <row attribute> and <column attribute> is all clear for <period>.`
With formatting off every value prints and there is no line. Metrics that carry no value of one of the two attributes
have no cell; the CLI says how many (`2 metric(s) carry no value of one of the matrix's attributes, so have no cell.`).
`--json` returns every row and column; the `matrix` block holds `rowHeader` and `columnHeader` (the two attribute
names), `periodName` (the combined periods, such as `Jan 2026 – Mar 2026, Average`), `allClearRowKeys` and
`allClearColumnKeys` (what the text output and the dashboard hide with formatting on) and `metricsLeftOut`.

A list table that shows only rows off target (`showOnlyOffTarget`) prints only those rows, then a line naming the first
five all-clear rows it left out:

```text
Not shown, all clear: Site B, Site C, Site D, Site E, Site F and 2 more.
```

When every row is all clear it prints `Every row is all clear for <period>.` instead of the table. With the widget's
formatting off every row prints, then `Off target needs Conditional Formatting. With it off, every row shows.`
`--json` carries the `offTarget` block (`applied`, `suspended`, `hiddenCount`, `hiddenNames`, `periodName`).

When the widget marks pending change requests (`showChangeRequests`), each cell carries `changeRequestCount`; it is
left out when zero.

A table with against target on adds `Target`, `Variance` and `Reading` columns (Good, Watch or Bad; blank on group,
calculation input and total rows) and a scale line after the table:

```text
Against target, FY 26. Scale: shared, 0 – 4
```

`Scale: own per row` when the rows do not share one unit within 10×. Only the columns the template shows print:
`Target`, `Variance`, and `Reading` for the bar; while the bar maximum is off the line reads just
`Against target, FY 26.` `--json` carries the same in `againstTarget` (`rows[]` with the target, variance and reading
text, `shareScale`, `scaleMin`, `scaleMax`, and `showTarget`, `showVariance`, `showBar`, `showBarMaximum`, the last
false whenever the bar is off). Scale numbers print whole numbers as they are and other numbers with up to four decimals and thousands separators (`0.125`, `1,500.5`).

A table with a share of the site adds `<period> / % of <site>` after each switched-on metric's value column, with each
row's share of the dashboard site's own figure (`1.0%`, `<0.1%`, `-` when blank) and `100.0%` on the Total row.
`--json` carries the same in `share` (`siteName`, `metricIds`, `rows[]` with `rowId` and `cells[]`, `total`; each cell
has `metricId`, `periodIndex`, `value` and `text`).

A table with a status column adds a `Status` column after the row name, with the label of the range each data row's
value lands in (blank on group, total and unmarked rows, and while the widget's formatting is off), and a line after
the table:

```text
Status reads Sep 2026.
```

`--json` carries it in `status`: `periodName`, `shape` (`Dot` or `RangeIcon`) and `rows[]` with `rowId`,
`label` (the range's name, else its limits), `reading` (`NoVerdict`, `Good`, `Watch`, `Bad`), `colour` and `icon`. A row with no mark is left out.

A table with columns for each row prints each column under its header where the template places it: before-values
columns after the metadata columns, after-values columns last (after Against target). A metric cell prints the
server's formatted text; a narrative cell prints its text on one line, cut to 80 characters (`--json` keeps the line
breaks); a cell the row didn't pick, and every cell on group and total rows, is blank. A values header replaces the
period's name over the value column. A line after the table names the period the columns read:

```text
Row        | Daily Target | Daily Production | Target | Variance           | Daily Comments            | Actual MTD
-----------+--------------+------------------+--------+--------------------+---------------------------+-----------
Bulk waste | 31,510       | 28818.00         | 31,510 | 2,692 below 31,510 | * Lightning alert * Rain  | 363,849

Columns for each row read 13 Nov 2026.
```

A column shown as Bar or Value and bar prints its figure too: the command line draws no bars. When every row's bar
shares one scale the header names it, for example `% of target: 0 – 150`.

`--json` carries them in `rowColumns`: `periodName`, `columns[]` (`key`, `header`, `kind`, `place`, `showAs`,
`shareScale` (true when every row's bar shares one scale) and then `scaleMin` and `scaleMax`; before-values columns
first) and `rows[]` with `rowId` and `cells[]`
(`key`, `metricId`, `value`, `text`, `bands`, `bandBounds`, `bandIntervals`, `narrativeText`, and in a bar column a cell
with a value also `scale` (`min`, `max`), `spans` (the metric's ranges along the bar) and `targets` (where the ranges
turn good)), plus `valuesHeader` when the table sets one and shows one period.

`widgets table` takes plural `--org-nodes`; `--data-interval` is optional (a table that fixes its interval reads at its
own; a following table's interval is only the default). `widgets get-data` uses singular `--org-node`; its
`--data-interval` works the same way. In both `get-data` CSVs a rating (a value picked from a list unit) is written as
its words (`Major`, quoted when it holds a comma); a value that is not on the list keeps its
number.

---

## Error Output

Errors are written to **stderr** (not stdout), so they don't interfere with piped JSON output.

### Table Mode

```
Error: Metric not found
  id: <id>
  resourceType: Metric
```

Auth errors include a hint:
```
Error: Authentication required
  Hint: Run 'cap auth login' to authenticate
```

### JSON Mode

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Metric not found"
  }
}
```

### JSON Mode With `CAPSTONE_OUTPUT_VERSION=2`

```json
{
  "ok": false,
  "data": null,
  "error": {
    "code": "NOT_FOUND",
    "message": "Metric not found",
    "details": null,
    "retriable": false
  },
  "warnings": [],
  "meta": {
    "outputVersion": 2,
    "command": null
  }
}
```

### Error Codes

| Code | Meaning | Resolution |
|------|---------|------------|
| `AUTH_REQUIRED` | Not logged in | Run `cap auth login` |
| `AUTH_EXPIRED` | Token expired | Re-run command (auto-refresh) or `cap auth login` |
| `TENANT_REQUIRED` | No tenant selected (OAuth) | Run `cap auth switch-tenant <id>` |
| `API_KEY_TENANT_UNRESOLVED` | The API key's tenant could not be resolved | Check that `CAPSTONE_API_KEY` is valid and `CAPSTONE_API_URL` points at the API it was issued for |
| `NOT_FOUND` | Entity doesn't exist | Verify ID with `list` command |
| `VALIDATION_ERROR` | Invalid input data | Check JSON structure matches DTO |
| `API_ERROR` | Server-side error | Check API status, retry |
| `NETWORK_ERROR` | Connection failed | Check network, verify API URL in config |
| `FORBIDDEN` | No permission | Check user roles and data permissions |

---

## Warning Output

Warnings are written to **stderr** in both modes.

### Table Mode

```
Warning: Upload completed with errors: 40 imported, 2 error(s)
```

### JSON Mode

```json
{
  "warning": "Upload completed with errors: 40 imported, 2 error(s)"
}
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Legacy or uncategorized error |
| `2` | Validation/client input error |
| `3` | Authentication, authorization, or tenant-selection error |
| `4` | Network, API, or server-side error |
| `5` | Timeout waiting for a terminal state |
| `6` | Partial result: useful output was returned with row/item warnings or recoverable errors |

Use the exit code together with stderr JSON or the v2 envelope error object.
For example, `cap data recalculation wait ... --json` returns exit code `5`
when the model state does not settle before the timeout, or when it stops
early because computed values stopped persisting (`stalled: true`), while
stdout still contains the latest model-state payload for analysis.

---

## Piping and Composition

JSON mode is designed for piping:

```bash
# Get metric IDs and pipe to another tool
cap model metrics list --json | jq '.items[].id'

# Chain commands
METRIC_ID=$(cap model inputs create --file input.json --json | jq -r '.id')
cap model inputs get $METRIC_ID --json
```

Table mode is designed for human reading:

```bash
# Quick scan
cap model metrics list

# Filtered view (combine with grep)
cap model metrics list | grep "Energy"
```

---

## See Also

- [Commands Reference](./commands.md) — Full command listing
- [Glossary](./glossary.md) — Term definitions
- [SKILL.md](../SKILL.md) — CLI overview
