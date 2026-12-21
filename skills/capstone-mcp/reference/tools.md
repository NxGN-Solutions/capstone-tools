# MCP Tool Reference

> Complete reference for all 71 Capstone MCP tools with parameters, response formats, and usage examples.

## Reading and changing data

Every tool has a readable title (for example "Delete widget template") and tells your AI client whether it only reads. All tools only read except these 14:

| Tools | What they change | Can destroy or overwrite |
|-------|------------------|--------------------------|
| `data_inputValues_save`, `templates_widgets_save`, `templates_reports_save`, `templates_dashboards_save`, `system_tenantAiConfig_set` | Overwrite saved values, templates or the tenant's AI settings | Yes |
| `templates_widgets_delete`, `templates_reports_delete`, `templates_dashboards_delete` | Delete a template | Yes |
| `templates_widgets_create`, `templates_reports_create`, `templates_dashboards_create` | Add a new template | No |
| `auth_switchTenant` | Your default tenant, also in the web app | No |
| `auth_login`, `auth_logout` | The sign-in saved on this computer | No |

No tool reaches outside Capstone. `apps_widget_aiSummary` and `apps_dashboard_render` (for a dashboard with an AI Summary) only read, but a call may use the tenant's AI budget, as the dashboard's AI Summary does in the web app. Clients can use these labels to ask you before a tool changes data.

---

## Authentication (6 tools)

### `auth_login`

Login to Capstone using Identity OIDC (PKCE). Opens a browser. While the login waits, the authorize URL is also sent to the MCP client as a log message (logger `auth`) and written to stderr, so you can complete login when no browser opens (`CAPSTONE_NO_BROWSER=1` skips opening one).

No parameters. Identity chooses the SSO provider (typically Microsoft).

**Returns:** Login status message with authenticated user identity and the authorize URL.

---

### `auth_logout`

Revokes the Identity refresh token (`POST {issuer}/connect/revoke`) and always clears local credentials, even if revoke fails.

No parameters.

**Returns:** Confirmation message.

---

### `auth_whoami`

Get current user identity, tenant context, roles, and accessible templates.

No parameters.

**Returns:** Text with the user's email, name and current tenant (from `GET Security/UserPreferences`). With an API key it adds that the key is scoped to one tenant and cannot switch. When the caller holds `Security.View`, it also lists their roles and how many dashboards, capture templates and report templates are granted to them directly. The counts leave out "Authorize all" access and org node templates, and the line is omitted when every count is zero.

---

### `auth_tenants_list`

List available tenants accessible to the current user.

No parameters.

**Returns:** Tenant names and IDs, with the current tenant marked (`POST System/Tenants/GetLookupList`).

---

### `auth_switchTenant`

Switch to a different tenant. It becomes your default tenant for future sessions, in the web app too.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tenantId` | string (ID) | Yes | Tenant ID to switch to (from `auth_tenants_list`) |

**Returns:** Confirmation with new tenant name. Invalidates cached resources. Your name, language and time zone are kept. When Identity requires you to sign in again before the new tenant is active, the result says so: run `auth_logout`, then `auth_login`. An API key cannot switch: keys are scoped to a tenant when they are created.

---

### `auth_languages_list`

List the languages configured in the Capstone platform, with their codes and the platform language IDs used by localisation and preference APIs.

No parameters.

**Returns:** One line per language: name, code and platform ID (`POST System/Localisation/Languages/GetLookupList`).

---

## Model Read (12 tools)

### `model_metrics_list`

List metrics as formatted text: name (with the friendly name when there is one), type, discipline,
unit and precision, data interval, calculation phase, org and time aggregation, formula and ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Search by metric name (case-insensitive substring match) |
| `metricType` | string | No | Filter by type: `input`, `calculation` (or `calc`), or omit for all. Any other value also lists all metrics. |
| `disciplineId` | string (ID) | No | Filter by discipline ID |
| `limit` | int | No | Maximum results, 1 to 1000 (default: 500). A value outside that range returns an error. |

**Returns:** Formatted text (not JSON), one metric per line, from `POST Model/Metrics/GetTreeGridList`:

- a summary line with the number of metrics and how many are inputs and calculations;
- a `Disciplines:` line with the number of metrics in each discipline;
- a `Name | Type | Discipline | Unit | Interval | Phase | OrgAgg | TimeAgg | Formula | ID` header and one row per
  metric. Type is `Input` or `Calc`; Unit shows the precision as `(p2)`; Phase is `Before Aggregations` or
  `After Aggregations` for a calculation and empty for an input. A metric with a friendly name shows it after its
  name as `[Friendly: …]`. A formula is printed on one line.

When the number of rows reaches `limit`, a closing line says only the first `limit` results are shown.

Example:
```
Metrics (3 items: 2 Input, 1 Calculation)
Disciplines: Energy (3)
Name | Type | Discipline | Unit | Interval | Phase | OrgAgg | TimeAgg | Formula | ID
Electricity Consumption [Friendly: Electricity used] | Input | Energy | kWh (p2) | Month |  | Sum | Sum |  | <id>
Diesel Consumption | Input | Energy | kWh (p2) | Month |  | Sum | Sum |  | <id>
Total Energy | Calc | Energy | kWh (p2) | Month | Before Aggregations | Sum | Sum | [Electricity Consumption] + [Diesel Consumption] | <id>
```

> **Tip:** Inputs and Calculations are **types of Metrics**, not separate entities. Use the `metricType` parameter to filter.

---

### `model_metrics_get`

Get the details of a single metric: discipline, metric type, formula and calculation phase, unit, interval,
precision and aggregation methods.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Metric ID to retrieve (from `model_metrics_list`) |

**Returns:** Formatted metric details (not JSON). It reads `POST Model/Metrics/GetTreeGridList` and finds the metric
in that one page, so it only finds a metric among the first 1000 metrics of the workspace. A metric past that
returns "Metric not found".

`Type:` prints `Metric`; whether it is an input or a calculation is the `Metric Type` line. `Friendly Name`,
`Formula`, `Calculation Phase` and the aggregation lines appear only when the metric has them. Example for a calculation:
```
Metric: Energy Intensity
Friendly Name: Energy per tonne
==============================

ID: <id>
Type: Metric

Classification:
  Discipline: Energy
  Discipline Path: Energy
  Metric Type: Calculation
  Formula: DIV([Total Energy], [Production], null)
  Calculation Phase: After Aggregations

Measurement:
  Unit of Measure: kWh/t
  Data Interval: Month
  Precision: 2 decimal places
  Org Aggregation: Average
  Time Aggregation: Sum

Editable: Yes
```

An input prints `Metric Type: Input` and has no `Formula` or `Calculation Phase` line.

---

### `model_inputOverrides_list`

List input overrides. One row is an input metric at an org node.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Metric name contains this text |
| `orgNodeId` | string (ID) | No | Only overrides for this org node |
| `disciplineId` | string (ID) | No | Only overrides in this discipline |
| `limit` | int | No | Maximum rows (default: 200) |

**Returns:** Text rows with id, site, discipline, unit, precision, validation, capture, and bands (`Metric bands`, `None (formatting off)`, or a count), and the total when more rows match. With no `orgNodeId`, every org node's overrides are listed. The search runs on the server, so a match past the first `limit` rows is still found. `GET` is not used; the call is `POST Model/InputOverrides/GetGridList`.

### `model_inputOverrides_get`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Input override ID |

**Returns:** Text for one override, including each band's name (in quotes, when it has one), bounds and colour, for example `"Over budget" 90: danger-subtle`. `GET Model/InputOverrides?id=`.

### `model_calculationOverrides_list`

List calculation overrides. Same shape as input overrides, without validation and capture flags. Calculation bands reject comment-required and auto-validate.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Metric name contains this text |
| `orgNodeId` | string (ID) | No | Only overrides for this org node |
| `disciplineId` | string (ID) | No | Only overrides in this discipline |
| `limit` | int | No | Maximum rows (default: 200) |

**Returns:** Text rows with the site, as for input overrides. `POST Model/CalculationOverrides/GetGridList`.

### `model_calculationOverrides_get`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Calculation override ID |

**Returns:** Text for one override. `GET Model/CalculationOverrides?id=`.

### `model_inputs_lint`

Check an input definition without saving it. Errors are exactly what saving would reject. Warnings and notes never block a save: a warning is a risk, such as `DataIntervalChangeDeletesValues` (changing the data interval deletes every stored value of the input, locked and approved ones included); a note is worth knowing but harmless, such as `NameSimilarToExisting` (a name close to an existing metric's).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `inputJson` | string (JSON) | One of the three | The input definition, as posted to save |
| `inputId` | string (ID) | One of the three | A saved input to lint as it is |
| `all` | bool | One of the three | Lint every saved input and return a summary |

**Returns:** One line per issue, errors first, then warnings, then notes: `Error   [Code] field: message`, `Warning …`, `Note    …`, then a count line; or "No issues found in the input." With `all`, the summary described under `model_calculations_lint`. `POST Model/Inputs/Lint`.

### `model_calculations_lint`

Check a calculation without saving it, with the codes the web editor, CLI and Excel upload use. Errors are exactly what saving would reject: the formula's own errors (`FormulaRequired`, `FormulaSyntax`, `FormulaUnknownMetric`, `FormulaUnknownFunction`, `FormulaFuturePeriod`, `FormulaCircular`, each placed on its line and column except an empty formula's `FormulaRequired`; a circular formula sits on the reference that closes the cycle), `CalculationPhaseRequired`, both aggregations when results add up (`TimeAggregationRequired`, `OrgAggregationRequired`) and the shared metric rules. Warnings never block a save: `PhaseDiffersFromSuggestion` (the formula's shape suggests the other phase, with the reason), `BeforeOperandBlank` (an operand is blank when results add up), `BeforeInputLongerThanInterval` (an input captured less often with Sum, Last value or None is split, put in the last period or blank before the formula runs; a repeated Average, Min or Max factor doesn't warn) and `BeforeRollDownNotReported` (Roll Down hides the results from reports).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `calculationJson` | string (JSON) | One of the three | The calculation definition, as posted to save; the formula may use metric names or ids |
| `calculationId` | string (ID) | One of the three | A saved calculation to lint as it is |
| `all` | bool | One of the three | Lint every saved calculation and return a summary (the phase audit) |

**Returns:** For one calculation, the same lines as `model_inputs_lint`. With `all`: `Linted N calculations: X with errors, Y with warnings.`, then one line per code (`Error   FormulaUnknownMetric (1): Diesel intensity`, `Warning PhaseDiffersFromSuggestion (2): …`), then `Failing: …` with the calculations saving would refuse. `GET Model/Calculations?id=` for each, then `POST Model/Calculations/Lint`.

---

### `model_orgNodes_list`

List organization structure (hierarchical tree of locations, regions, business units).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Filter by name or description (case-insensitive substring match) |
| `parentId` | string (ID) | No | Keep this org node and everything below it. An unknown ID returns `Org node '<id>' not found.` |
| `limit` | int | No | Maximum results to return (default: 200, capped at the platform page-size maximum) |

Only the org nodes the signed-in user may see are listed. `parentId` is applied first, then `search`, then `limit`.

**Returns:** text, not JSON: a header line with the count (`… of N total` when `limit` cut the list), then one
pipe-separated row per org node, with one extra column per org node attribute type:

```text
Organization Structure (6 nodes)
Name | ID | Parent | Parent ID | Children | Path | Description | Region
Mining Group | <id> |  |  | 3 | Mining Group |  |
Operation 1 | <id> | Mining Group | <id> | 2 | Mining Group->Operation 1 |  | North
Sub Operation 1 | <id> | Operation 1 | <id> | 0 | Mining Group->Operation 1->Sub Operation 1 |  | North
```

Paths use `->` between levels. There is no level column: count the `->` separators, or follow `Parent ID`.

---

### `model_frameworks_list`

List reporting frameworks (GRI, SASB, CDP, TCFD, etc.) configured in the tenant.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Filter by name or description (case-insensitive substring match) |
| `parentId` | string | No | Only this framework item and everything under it |
| `limit` | int | No | Maximum results to return (default: 200; a value above the platform page-size maximum is refused) |

**Returns:** A text list, one framework item per line (not indented; a top-level item's path has no `->`): name, ID, number of children, full path
(names joined with `->`), description, then one column per framework attribute type with the item's value. The first
line gives the count, and a closing line says when more items exist than were shown.

---

### `model_metricFrameworkNodes_list`

List one page of metrics (inputs and calculations) with whether each is linked to a framework item, sorted by name,
with the total. The same list as the Metric Framework Assignments screen; it shows only the metrics you may view.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `frameworkNodeId` | string | No | Framework item ID from `model_frameworks_list`; omit to flag metrics linked to any framework item |
| `search` | string | No | Metric name contains (case-insensitive, on the server) |
| `metricType` | string | No | `input` or `calculation` |
| `disciplineId` | string | No | Discipline ID |
| `linkedOnly` | bool | No | Only the linked metrics (to `frameworkNodeId`, or to any framework item when it is omitted) |
| `limit` | int | No | Page size (default: 100); a value above the platform maximum is refused |
| `offset` | int | No | Metrics to skip, for the next page (default: 0) |

**Returns:** `Name | Linked | Discipline | ID` rows, a "Metrics 1–100 of N (L linked on this page)" header, a
"T metrics in all, K linked." line, and the offset for the next page when more match.

---

### `model_disciplines_list`

List disciplines (metric categories like Environmental, Social, Governance).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Match name or description (case-insensitive substring) |
| `parentId` | string | No | Only this discipline and every discipline below it; it must be a discipline you can see, or the tool answers "not found" |
| `limit` | int | No | Maximum results, capped at the platform page-size maximum (default: 200) |

**Returns:** Text: a header row naming the columns, the attribute types among them, then one line per discipline with
its name, id, child count, path, description and attribute values.
Only disciplines the caller holds a View or Edit grant on are listed, or all with All Data
(View) or All Data (Edit). Disciplines are changed through the CLI, not the MCP server.

---

## Data Operations (12 tools)

### `data_timePeriods_list`

List the tenant's time periods, optionally for one interval.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `periodType` | string | No | `day`, `week`, `month`, `quarter` or `year`. Leave it out for every enabled interval |
| `limit` | int | No | Maximum periods returned (default 100, max 1000) |

**Returns:** Text, not JSON: a "Time Periods (N items)" heading, then one section per interval
(`## Days` through `## Years`) listing each period as `name  (start to end)` with dates as `yyyy-MM-dd`.

With `periodType: "month"` and `limit: 3` on a tenant whose periods start in October 2023:

```text
Time Periods (3 items)
============================
Filter: month

## Months
└─ Oct 2023  (2023-10-01 to 2023-10-31)
└─ Nov 2023  (2023-11-01 to 2023-11-30)
└─ Dec 2023  (2023-12-01 to 2023-12-31)

Showing first 3 results. Use limit parameter for more.
Use period names (e.g. 'Jan 2025,Feb 2025') with data_inputValues_list and data_computedValues_list.
```

The limit is applied from the start of the tenant's history, so the oldest periods come first, and the "Showing first N
results" line appears whenever N periods were returned. With several years of history the default 100 can stop before
recent periods: pass `periodType` and raise `limit` (up to 1000). That reaches recent months, quarters and years, but
not recent days on a history longer than about 2.7 years (1000 days); there, use `data_availability` or the period names
directly (days are `yyyy-MM-dd`).

**Period name formats by interval:**

| Interval | Example Names |
|----------|---------------|
| `day` | `2026-01-15` |
| `week` | `(W5) Jan 26 2026` |
| `month` | `Jan 2026` |
| `quarter` | `Q1 FY 25` |
| `year` | `FY 25` |

Names are matched exactly (case is ignored), so pass them as listed: `FY 25`, not `FY 2025`; `Jan 2026`, not `Jan 26`.

---

### `data_availability`

Check which time periods have data. Useful for finding periods to query before calling data tools.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `dataInterval` | string | No | `day`, `week`, `month` (default), `quarter`, `year`. Any other word is an error |
| `orgNodeIds` | string | No | Comma-separated org node IDs to check. Entries that are not valid IDs are dropped without a warning |
| `dashboardTemplateId` | string | No | Dashboard template ID; checks only the metrics on that dashboard. An invalid ID is dropped without a warning, so every metric is checked |

**Returns:** Text: the scope checked (`tenant-wide`, `dashboard` with a dashboard template, or `none` when no site you can see is in scope; the number of metrics, and of org nodes when the scope counts any: when `orgNodeIds` is given, or the user can see only some sites), the earliest and latest date with data, then the names of every period of that interval from the first date to the last, grouped by the calendar year of each period's start, newest year first:

```
Data Availability
=================

Scope: tenant-wide
  Metrics checked: 42
  Interval: month

Date Range: 2024-11-01 to 2025-03-01

Available Periods (5):
  2025: Jan 2025, Feb 2025, Mar 2025
  2024: Nov 2024, Dec 2024

Use period names (e.g. 'Oct 2025', 'FY 26') with data_inputValues_list and data_computedValues_list.
```

It gives the span of the data, not how complete it is: a period between the first and the last is listed even when it holds no data. When nothing has data the reply says `No data found for the specified criteria.`

---

### `data_inputValues_list`

Query raw input data (manually entered or imported values) with validation status and lock state. Returns a compact pivot table: one row per metric×org, time periods as columns. Use a capture template ID (from `templates_captures_list`) OR pass `templateJson` for ad-hoc queries. For calculated/aggregated results, use `data_computedValues_list` instead. When the template places grouping levels on columns, each pivot row takes its org node, discipline and framework from the column's group, with Discipline or Framework columns added for those levels.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `templateId` | string (ID) | Conditional | Capture template ID (from `templates_captures_list`). Optional if `templateJson` is provided. |
| `templateJson` | string (JSON) | Conditional | Inline capture template JSON (alternative to `templateId`). Minimum: `{"name":"Ad-hoc","dataGrouping":{"id":1},"spreadsheetTemplateMetrics":[{"metric":{"id":"METRIC_GUID"},"sortOrder":0}]}`. `dataGrouping` id: 0=None, 1=OrgNode, 2=Discipline, 3=Framework. Optional `additionalDataGrouping` is an ordered list of `{id: 1|2|3}` Then By levels. Get metric IDs from `model_metrics_list`. |
| `timePeriodNames` | string | No | Comma-separated period names (e.g., `Jan 2025,Feb 2025`) |
| `periodType` | string | No | `month`, `quarter`, or `year` — alternative to `timePeriodNames` |
| `periodCount` | int | No | Number of recent periods (default: 4, used with `periodType`) |
| `dataInterval` | int | No | Day=0, Week=1, Month=2 (default), Quarter=3, Year=4 |
| `orgNodeIds` | string | No | Comma-separated org node IDs, each that org node only (not its descendants). Held inside the template's Limit to org nodes (inside its defaults when `showOrgNodeFilter` is false); omit to use the template defaults (there is no All sites switch). The template's site attribute filter then keeps matching org nodes plus their ancestors among these |
| `disciplineNodeIds` | string | No | Comma-separated discipline IDs, held inside the template's Limit to disciplines the same way |
| `frameworkNodeIds` | string | No | Comma-separated framework IDs, held inside the template's Limit to frameworks the same way |
| `metricNames` | string | No | Include only metrics matching these names (comma-separated, case-insensitive substring match, e.g. `Revenue,Profit`) |
| `excludeMetricNames` | string | No | Exclude metrics matching these names (comma-separated, case-insensitive substring match, e.g. `Change %`) |
| `limit` | int | No | Maximum pivot rows to return (default: 500) |
| `offset` | int | No | Number of pivot rows to skip for pagination (default: 0) |

**Returns:** Text, not JSON: a header (`Input Values (N pivot rows)`, the interval, any metric filters), then a pipe-separated table, one row per metric and org node with at least one value:

```
OrgNode | Metric | Unit | Status | Files | Jan 2025 | Feb 2025
Site A | Electricity Consumption | kWh | Validation Required | 1 | 15,000.50 | -
```

**Key points:**
- `OrgNode` appears when the grid groups by org node or places a site level on its columns; `Discipline` and `Framework` columns appear only when those levels are on the template's columns
- One `Status` per row, not per cell: the most urgent status of the row's values (Rejected, then Validation Required, then Validation In Progress, then Approved), or `Locked` when any value in the row is locked
- `Files` counts the files on the row's values
- A cell with no value shows `-`; rows with no values at all are left out
- A value on a list unit (Impact, Status) shows as its entry text and number, such as `Major (4)`; a number that is no longer an entry shows as the number
- A template set to show only rows off target lists only rows with a value its ranges colour Watch or Bad and adds `Note: Showing only rows off target (N all clear not shown).`, as `data_computedValues_list` does
- No value IDs are returned. To change a value, call `data_inputValues_save` in create mode (metric, org node, period start, period type); it updates the stored value if one exists
- The footer says how many rows are shown and, when there are more, which `offset` to use next

> **Period resolution:** Specify periods either by name (`timePeriodNames`) or by type+count (`periodType` + `periodCount`). Use `data_timePeriods_list` to see available period names.

---

### `data_inputValues_save`

Save input values. Each item either updates a stored value by its `id` or names the cell to write by metric, org node and period.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `values` | JSON array, or a JSON string holding that array | Yes | Items to save (see below) |

**Update an existing value** (`id` from `cap data input-values list --json`; `data_inputValues_list` does not return ids):
```json
{ "id": "<input-value-id>", "value": 1500, "comments": "Meter reading" }
```

**Create or overwrite by cell** (all five fields are needed):
```json
{
  "metricId": "<metric-id>",
  "orgNodeId": "<org-node-id>",
  "startDate": "2025-03-01",
  "timePeriodType": "month",
  "value": 1500,
  "comments": "Meter reading"
}
```

- `timePeriodType` is a string: `day`, `week`, `month`, `quarter` or `year`. `startDate` must be the start of a period of that type.
- If the cell already has a value, create mode overwrites it, so the same item saved twice gives the same result.
- `value` is required on every item: this tool cannot clear a value. Clear values in the web app.
- `value` is a number. On an input with a list unit (a rating, a status) it may also be the entry's name as text, in any case, in the user's language or the tenant's default: `"value": "Major"`. `"Major (4)"` and the number `4` work too. A number written as text (`"12.5"`) saves as that number.
- An item with neither a non-empty `id` nor all create fields is an error for that item.

**Units:** the value is read in the unit the capture grid shows for that org node — the node's own unit override when one exists, otherwise the metric unit. The tool resolves that unit for you, and the API converts it to the stored metric unit with the unit conversion (a fixed factor, or the factor metric's value for that node and period).

**Comments:** add `"comments": "..."` to explain a value. Omitting it keeps the stored comment; `""` clears it.

**Files:** saving never changes a value's attached files.

**Excluded org nodes (`OrgNodeExcluded`):** an input excluded at an org node cannot be captured there; the capture grid shows the cell as n/a. If any value targets such an (input, org node) pair, the save fails with 400 and nothing in the request is saved; the error reads `'<input>' at '<org node>' for <period>: The input is excluded at this org node and cannot be captured there.` The exclusion covers that org node only, not its children.

**Future periods (`FuturePeriodNotAllowed`):** an input whose `allowFutureValues` is `false` takes values up to the current period of its interval (today, this week, month, fiscal quarter or fiscal year). If any value sets a new or changed number for a period that starts after today (UTC), the save fails with 400 and nothing in the request is saved; the error reads `'<input>' at '<org node>' for <period>: Future values are off for this input, so a period after today cannot take a value.` Restating a stored future number and saving a comment on it still work (clear a stored future value in the web app).

**Names not on the list (`ValueNotOnList`):** if any value is a name the input's list does not have, the save fails with 400 and nothing in the request is saved; the error names the entries: `'<input>' at '<org node>' for <period>: 'Huge' is not an entry of Impact. Pick one of: Minor (1), Major (4).` A name on an input that takes numbers fails the same way (`ValueNotANumber`): `… 'Major' is not a number; this input takes a number.`

**Partial success:** items are checked one by one before saving. An item that is invalid (no value, a value that is neither a number nor text, bad id or date, unknown period, value not found, value locked) is skipped and the valid ones are saved. The reply starts `Successfully saved N input value(s).` and ends with `Skipped N item(s):` and the reason for each. If no item is valid, nothing is saved and the reply starts `No valid input values to save.`

**Returns:** Text. Values saved in a range that needs a comment, without one, are listed by id: ask the user why each value is correct, then save it again with `comments`.

> **Only list and save.** MCP has no other input value tools. Approving or rejecting values, Excel download and upload and attached files go through the web app or the Capstone CLI (`cap data input-values`). Who changed, approved or rejected values, and how, is in [`data_changes_list`](#data_changes_list).

---

### `data_computedValues_list`

**Primary data analysis tool.** Returns a compact pivot table: one row per metric×org, time periods as columns. Use a report template ID (from `templates_reports_list`) OR pass `templateJson` for ad-hoc queries. Set `dataInterval` for granularity: 0=day, 1=week, 2=month, 3=quarter, 4=year. Use for monthly summaries, weekly trends, daily drill-downs, cross-site comparisons. Returns read-only calculated results. When the template places grouping levels on columns, each pivot row takes its org node, discipline and framework from the column's group, with Discipline or Framework columns added for those levels.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `templateId` | string (ID) | Conditional | Report template ID (from `templates_reports_list`). Optional if `templateJson` is provided. |
| `templateJson` | string (JSON) | Conditional | Inline report template JSON (alternative to `templateId`). Minimum: `{"name":"Ad-hoc","dataGrouping":{"id":1},"spreadsheetTemplateMetrics":[{"metric":{"id":"METRIC_GUID"},"sortOrder":0}]}`. `dataGrouping` id: 0=None, 1=OrgNode, 2=Discipline, 3=Framework. Optional `additionalDataGrouping` is an ordered list of `{id: 1|2|3}` Then By levels. Optional `expandCalculations` / `expandCalculationsMaxDepth` (1..20) nest formula dependencies under calculation rows. Get metric IDs from `model_metrics_list`. |
| `timePeriodNames` | string | No | Comma-separated period names (e.g., `Jan 2025,Feb 2025`) |
| `periodType` | string | No | `month`, `quarter`, or `year` — alternative to `timePeriodNames` |
| `periodCount` | int | No | Number of recent periods (default: 4, used with `periodType`) |
| `dataInterval` | int | No | Day=0, Week=1, Month=2 (default), Quarter=3, Year=4 |
| `orgNodeIds` | string | No | Comma-separated org node IDs, each that org node only (not its descendants). Held inside the template's Limit to org nodes (inside its defaults when `showOrgNodeFilter` is false); omit to use the template defaults (there is no All sites switch). The template's site attribute filter then keeps matching org nodes plus their ancestors among these |
| `orgNodeTemplateKey` | string | No | Org structure: an org node template ID or `physical`; omit for the template's default structure. Only templates with `showOrgNodeTemplateFilter: true` can switch, and the key must be one of their allowed structures (see `templates_reports_get`); any other key returns no rows. An inline `templateJson` needs `showOrgNodeTemplateFilter: true` to switch. `orgNodeIds` must belong to the chosen structure |
| `disciplineNodeIds` | string | No | Comma-separated discipline IDs, held inside the template's Limit to disciplines the same way |
| `frameworkNodeIds` | string | No | Comma-separated framework IDs, held inside the template's Limit to frameworks the same way |
| `metricNames` | string | No | Include only metrics matching these names (comma-separated, case-insensitive substring match) |
| `excludeMetricNames` | string | No | Exclude metrics matching these names (comma-separated, case-insensitive substring match, e.g. `Change %`) |
| `metricIds` | string | No | Only these metrics (comma-separated metric IDs from `model_metrics_list`): the report's rows for them, or their columns when it shows metrics in columns. IDs the report does not hold are ignored; entries that are not valid IDs are skipped with a warning. Narrative rows are left out while it is set. Omit for every metric |
| `includeMetricDetails` | bool | No | Include metric formula, aggregation, and discipline info section (default: false) |
| `limit` | int | No | Maximum pivot rows to return, 1 to 1000 (default: 500); a value outside that range is an error |
| `offset` | int | No | Number of pivot rows to skip for pagination (default: 0) |

> **Time period precedence:** If both `timePeriodNames` and `periodType`/`periodCount` are provided, `timePeriodNames` takes priority. If neither is provided, the tool refuses and asks for one; use `data_timePeriods_list` or `data_availability` to find period names.

**Returns:** Text, not JSON: a header (`Computed Values (N pivot rows)`, the interval, any `metricNames` / `excludeMetricNames` filters, the metric details section when `includeMetricDetails` is true), then a pipe-separated table, one row per metric and org node, with one column per time period, a footer saying how many rows are shown and, when there are more, which `offset` to use next, and a closing `Note:` line. A Capture or Validation completion template shows each cell's state or share done, with a Total column; with `showWhoIsNext` on it adds a last **Who is next** column naming who captures or validates next (roles separated by `; `). A value on a list unit shows as its entry text and number, such as `Major (4)`.

```
Computed Values (2 pivot rows)
Interval: Quarter

OrgNode | Metric | Unit | Q1 FY 25 | Q2 FY 25
Site A | GHG Emissions | tonnes CO2e | 1,850.00 | 1,720.50
Site A | Energy Use | kWh | 485,000 | -

Showing 2 of 2 pivot row(s).

Note: Computed values are calculated results (read-only).
```

**Key points:**
- Values are formatted text, rounded to the metric's precision with `,` thousands separators: remove the commas before doing arithmetic
- A cell with no value shows `-`; a row is listed even when all its cells are `-`, unless the template shows only rows with values or only rows off target
- A template set to show only rows off target lists only rows with a value its ranges colour Watch or Bad, and adds `Note: Showing only rows off target (N all clear not shown).`; when the template's conditional formatting is off it shows every row and says `Note: Off target needs Conditional Formatting; showing every row.` A scope with more values than the server checks at once is refused with a message to pick fewer sites or periods
- `OrgNode` (the org node's path) appears when the reply's rows are split by site or a site level is on the template's columns; otherwise each row is one metric; `Discipline` and `Framework` columns appear only when those levels are on the template's columns
- There are no row IDs or numeric fields to read: identify a row by its org node and metric name
- A report template with Quarter column or Year column on adds, after the picked periods each one holds, a column for
  that quarter or financial year (for example `Nov 2026 | Q3 FY 27 | FY 27`). The header then adds a line naming each
  column's interval: `Columns: Nov 2026 (Month), Q3 FY 27 (Quarter, stored total), FY 27 (Year, stored total)`. A
  stored total is the figure the report shows at that interval, for the whole quarter or year even when only part of
  it was picked: never add the columns before it to get it
- A report template with columns for each row lists them after the pivot under `Columns for each row (<period>):`, one
  line per metric row: `  Ore mined: Target 1,200 (Ore target); Note Crusher down 2h`, with the metric a figure was
  read from in brackets and `-` where the row shows nothing. `Values header: <text>` comes first when the report sets
  one. A column shown as a bar adds a line under the heading: `  Plan: 0 – 1500, bar, one scale for every row` when
  every row of the report shares the scale, or `  Plan: bar, each row on its own scale` when the rows' units differ
- Warnings (for example skipped invalid IDs, period names not found, or `No orgNodeIds provided; defaulted to tenant root org node …` when neither the call nor the template names a site) are added as `Warning:` lines at the end

**Capture and validation progress.** On a report template whose `measure` is Capture (1) or Validation (2) completion, the output starts with the measure, "Counted over the data you may view." when the caller's data access is restricted, the total (for example `Captured: 46%, 6 of 13`) and the whole-period figure of each group in the first two levels. Each cell shows the state of a single value (`Captured`, `Not captured`, `Awaiting validation`, `In validation`, `Validated`, `Rejected`), or the share done of several (`46%`), `Not due` when nothing in it is due yet and `·` when nothing is expected; a Total column gives each row's whole-period figure. Counts cover expected values that are due: a value counts in the column that holds its period (a column shorter than the item's interval holds the period's last day, so a quarterly input sits in the quarter-end month; a longer one holds the period that starts in it, so a week sits in the month it starts in), and a period is due once its last day is before today's UTC date.

> **Note:** Computed values are read-only calculated results. Use `data_inputValues_save` to modify source data.

---

### `data_computedValues_query`

**Ad-hoc computed values query.** Query specific metrics by ID without needing a report template. Use this when you know which metrics you want — constructs an inline template and calls the same API endpoint as `data_computedValues_list`.

For template-based queries where a report template already defines the metric set, use `data_computedValues_list` instead.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `metricIds` | string | Yes | Comma-separated metric IDs to query |
| `orgNodeIds` | string | No | Comma-separated org node IDs. When any are provided, results are grouped by org node (an `OrgNode` column). |
| `orgNodeTemplateKey` | string | No | Org structure: an org node template ID or `physical`; omit for the physical structure. Org node IDs must belong to that structure. |
| `dataInterval` | int | No | Day=0, Week=1, Month=2 (default), Quarter=3, Year=4 |
| `timePeriodNames` | string | No | Comma-separated period names (e.g., `Jan 2025,Feb 2025`) |
| `periodType` | string | No | `month`, `quarter`, or `year` — alternative to `timePeriodNames` |
| `periodCount` | int | No | Number of recent periods (default: 4, used with `periodType`) |
| `excludeMetricNames` | string | No | Exclude metrics matching these names (comma-separated, case-insensitive substring match, e.g. `Change %`) |
| `includeMetricDetails` | bool | No | Include metric formula, aggregation, and discipline info section (default: false) |
| `limit` | int | No | Maximum pivot rows to return, 1 to 1000 (default: 500); a value outside that range is an error |
| `offset` | int | No | Number of pivot rows to skip for pagination (default: 0) |

> **Time period precedence:** Same as `data_computedValues_list` — `timePeriodNames` takes priority over `periodType`/`periodCount`.

**Returns:** Text in the same pipe-separated table as `data_computedValues_list` (formatted values, `-` for no value), with a different header and no closing `Note:` line:

```
Computed Values (Ad-hoc Query, 1 pivot rows)
Interval: Month

OrgNode | Metric | Unit | Jan 2025 | Feb 2025
Site A | Revenue | USD | 1,200,000.00 | 1,150,000.00

Showing 1 of 1 pivot row(s).
```

The header shows `Excluding:` when `excludeMetricNames` is set; there is no completion summary, Total or Who is next column. Entries in `metricIds` or `orgNodeIds` that are not valid IDs are skipped with a `Warning:` line; if no metric ID is valid the tool returns an error.

**Example workflow:**
```
1. model_metrics_list(search="Revenue")  → find metric IDs
2. model_orgNodes_list(search="Site 1")  → find org node ID
3. data_computedValues_query(
     metricIds="<revenue-id>,<cost-id>",
     orgNodeIds="<site-id>",
     dataInterval=2,
     periodType="month",
     periodCount=6
   )
```

This bypasses the template discovery workflow — no need to list templates, guess which one covers your metrics, then query.

---

### `data_narrative_aggregation_status`

**Narrative roll-up status.** Whether the workspace's rolled-up narrative text has caught up with narrative changes: the narrative version, how far the roll-ups have caught up, and how many narratives wait, failed or have waited past the stuck time. No parameters. Read-only. The log is in the web app and the CLI (`cap data narrative-aggregation log`); Retry waiting is in the web app only.

**Returns:** A short status: up to date at a version, or catching up with the waiting, failed and stuck counts.

**Needs:** any page's view permission, as the header (HB-678).

---

### `data_integration_status`

**Integration status.** Whether each data source with feeds (SQL Server, PostgreSQL, Xero, Sage Payroll) and each data export whose schedule still runs ran on time. A data source is overdue when any of its feeds is: a feed on the import interval after twice the interval without a read, a feed on a schedule (its own or its data source's) one hour after a time it missed, and then the feed and the read it missed are named. An export is overdue one hour after its scheduled time, in its own time zone, passed without a run. A newest run that failed counts as failed, not overdue. No parameters. Read-only. Check it when imported values look missing or stale. It names sources but never a run's error text: that is in the web app (System > Integration Log) and the CLI (`cap data integration log --failed`).

**Returns:** A short status: all watched data sources and exports ran on time (with the last run), or how many need attention, each failed or overdue source by name with when it failed or turned overdue, the sources that have not had their first run yet, and where to read why.

**Needs:** any page's view permission, as the header.

---

### `data_recalculation_status`

**Calculation status.** Whether calculated values have caught up with the model. It answers one of five: not run yet;
failed (the version, then each failing metric and its message); running (calculated up to version N of M); saving their
results at a model version; or up to date at a model version. It checks for a failure before a newer change, so a
failed run with a change waiting reads as failed here, while the web header already shows it calculating. No
parameters. Read-only. Needs any page's view permission.

---

### `data_myWork`

**What waits for me.** Per data gallery (capture, validation, change request approval): the gallery totals and the
sheets with waiting work, busiest first; a sheet that holds the gallery's whole total comes last. Capture counts values
to capture and rejected values to fix, validation the values waiting for your level, approval the change request values
you can decide now. Counts only your own sites, disciplines and levels: the same numbers as your home page and the
galleries' My work tab. A gallery you cannot open shows "nothing waiting".

| Parameter | Type | Description |
|-----------|------|-------------|
| `gallery` | string | Optional: `capture`, `validation` or `approval`. Empty = all three. |

---

### `data_changeRequests_list`

**Change requests.** The view counts (requests and values waiting on me, raised by me), then the requests in one view:
number, status, site, inputs and narratives, who raised it and when, values and how many are yours to decide. Read-only:
raise and decide change requests in the CLI or the app. Waiting on me lists the longest-waiting first; the other views
list the newest first.

| Parameter | Type | Description |
|-----------|------|-------------|
| `view` | string | Optional: `waiting-on-me`, `raised-by-me`, `rejected` or `all`. Empty = the web's choice (Waiting on me for approvers, Raised by me for everyone else). |
| `limit` | int | Requests to show, 1–100 (default 20). A value outside that range is clamped to it. |

### `data_changes_list`

**Data Change Log.** Who added, changed, cleared, submitted, locked or unlocked which input or narrative value, when,
how, and the value before and after; or who approved or rejected it, at which level, how and why. Newest first, as
Data Management > Data Change Log and `cap data changes list` show it. Read-only. Reads the last 30 days unless
`since` is given. Needs the Data Capture or Data Validation view permission; the rows are those of the metrics and
sites the person's data access lets them see. Setup changes are in `system_configuration_history_list`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `view` | string | No | `changes` (default): value changes and data locks; `validation`: every approval and rejection; `rejected`: rejections only |
| `metricId` | string (ID) | No | An input's or narrative's rows |
| `siteId` | string (ID) | No | A site's rows, with the data locks that cover it |
| `user` | string | No | The name the log shows, the user's email or id; `System` for automatic changes. Looked up among the people with rows in the dates asked for |
| `how` | string | No | `changes` view: `CaptureSheet`, `ExcelUpload`, `Cli`, `ApiKey`, `Import`, `ChangeRequest`, `DataLocks`, `AiSummary`, `SetupChange` or `Unknown` |
| `change` | string | No | `changes` view: `Added`, `Updated`, `Cleared`, `Submitted`, `Locked` or `Unlocked` |
| `decision` | string | No | `validation` and `rejected` views: `Approved`, `Rejected` or `AutoValidated` |
| `levelId` | string (ID) | No | `validation` and `rejected` views: decisions at this validation level |
| `since` | string | No | First day (ISO `yyyy-MM-dd`, UTC). Default: 30 days ago |
| `until` | string | No | Last day (ISO `yyyy-MM-dd`, UTC), included |
| `limit` | number | No | Rows to return (default 100) |
| `offset` | number | No | Rows to skip (default 0) |

Names ignore case. A filter for another view, an unknown name or an ID that is not a GUID is refused rather than
ignored. Without the view permission the tool says the person cannot open the Data Change Log.

**Returns:** The total, then one line per row: when (UTC), metric (`Deleted metric` when it no longer exists; the
disciplines for a data lock), site, period, how (with the upload's file name, the import's data source, or
`Change request N`), change or decision (with its level and how it was decided), before -> after (the numbers, a list
input's as its entry and number such as `Moderate (2) -> Major (3)` from today's list; a narrative's text, a
decision's comment, or a lock's description), unit, who, and the validation status after
(`POST DataManagement/DataChanges/GetGridList`).

## Reporting (3 tools)

### `reporting_completion_followUps`

**People to follow up.** Who is late with data capture or validation across the workspace, most late values first:
each person's values to capture, to validate per level and rejected values to fix, their sites and the oldest late
month. Late means not captured or not validated for a month that ended within the last 12 months, counted as the
progress reports count. It always covers the whole workspace over the last 12 closed months (stopping earlier when the
workspace's last reporting year has ended). "Nobody assigned" is late work nobody can act on. No parameters. Read-only.

**Needs:** Data Validation manage; a caller without it is refused. Only holders of All Data (View), or unrestricted
data access, get the list; any other validation manager gets `available: false` (the home page then hides the section),
and the tool says the list is not available.

**Returns:** How many people are late, then one line per person.

### `reporting_dashboards_getData`

Get all widget data from a dashboard as CSV. A widget that fixes its interval ignores the request interval; a following widget's interval is only the default. Pass `dataInterval` to set the interval for following widgets. Best for: full dashboard export, cross-widget correlation.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `dashboardTemplateId` | string (ID) | Yes | Dashboard template ID (from `templates_dashboards_list`) |
| `orgNodeId` | string (ID) | Yes | Organization node ID |
| `timePeriodNames` | string | No | Comma-separated period names |
| `periodType` | string | No | `month`, `quarter` (default), or `year` |
| `periodCount` | int | No | Number of recent periods (default: 4) |
| `scope` | string | No | `descendants` (default): every section of the dashboard, nested sections included. `peers`: the top-level sections, without their nested sections. Any other value is read as `descendants`. The tool takes no layout node, so it always reads from the top of the dashboard |
| `dataInterval` | int | No | `0=day`, `1=week`, `2=month`, `3=quarter`, `4=year`; ignored by widgets that fix their interval; a following widget's interval is only the default |
| `orgNodeTemplateKey` | string | No | Org structure for a dashboard that lets viewers switch it (`showOrgNodeTemplateFilter: true`): an org node template ID or `physical`; omit for the dashboard default. A key outside the dashboard's allowed structures is refused (403). `orgNodeId` must belong to that structure |

**Returns:** CSV data for all widgets on the dashboard, in the same columns as `reporting_widgets_getData` (a rating given as its words). Use for cross-widget correlation analysis.

MCP has no tool to download a dashboard as a PDF, Word or PowerPoint document; use the web app or `cap reporting dashboards download-document`.

---

### `reporting_widgets_getData`

Get one widget's data as CSV. Use a widget template ID (from `templates_widgets_list`) OR pass `templateJson` for ad-hoc queries: a template sent inline is used as sent and needs no saved ID. Supports Info Card, Pie Chart, XY Chart, Table and Gauge templates; a Text Block is refused (use `apps_widget_textBlock`), and an AI Summary has no data rows ("No data found"; use `apps_widget_aiSummary`). A widget that fixes its interval ignores the request interval; a following widget's interval is only the default. Pass `dataInterval` to set the interval for following widgets.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `widgetTemplateId` | string (ID) | Conditional | Widget template ID (from `templates_widgets_list`). Optional if `templateJson` is provided. |
| `templateJson` | string (JSON) | Conditional | Inline widget template JSON (alternative to `widgetTemplateId`). Required fields: `name`, `widgetType` (`{"id":0}` InfoCard, 1 PieChart, 2 XYChart, 4 Table, 7 Gauge), `dataRangeMode` (`{"id":0}`), `metricSelectionMode` (`{"id":0}`). Static widgets list their metrics in `dataItems`. Table templates use `dataGrouping` (`0` None, `1` OrgNode, `2` Discipline, `3` Framework), optional `additionalDataGrouping`, `dataItems` (metrics) or the metric scope filters, optional `narratives`, `showMetricValue`, `showMetricsInColumns`, `metricPropertyColumns`, `metricAttributeTypeIds` and `missingValuePlaceholder`. Optional `discipline` (`{"id":"ID"}`) only files the widget in the widget list. Get metric/discipline IDs from `model_metrics_list` and `model_disciplines_list`. An inline template is capped at 1,000 rows (org nodes × metrics) and at the report grid's cell limit (rows × periods); a larger one is refused with a 400 naming the count. |
| `orgNodeId` | string (ID) | Yes | Organization node ID (from `model_orgNodes_list`) |
| `timePeriodNames` | string | No | Comma-separated period names (e.g., `Q1 FY 25,Q2 FY 25`) |
| `periodType` | string | No | `month`, `quarter`, or `year` — alternative to `timePeriodNames` |
| `periodCount` | int | No | Number of recent periods (default: 4, used with `periodType`) |
| `dataInterval` | int | No | `0=day`, `1=week`, `2=month`, `3=quarter`, `4=year`; ignored by widgets that fix their interval; a following widget's interval is only the default |

**Returns:** CSV with one row per site and metric: `Org Node Path`, `Metric Name`, `Friendly Name`, `Metric Description`, `Unit of Measure`, `Discipline Path`, `Data Interval`, `Precision`, then one column per period. A rating (a value picked from a list unit) is given as its words ("Major"); a value that is not on the list keeps its number. It lists the widget's figures, not its drawn layout: a gauge, a pie or a matrix table comes back as the same site-by-metric rows.

The table render endpoint behind `apps_widget_table` (`Reporting/Widgets/GetTableData`) no longer accepts an inline template; it renders saved templates only. Draft table templates render through `POST Templates/WidgetTemplates/Preview`, which pages like a dashboard table. A `GetTableData` request without `take` returns every row (the response's `pageSize` names the table's Rows per page, else 50, its `maxHeightPx` the grid's on-screen maximum height, `null` when the table fits its rows, and its `defaultExpandedLevels` how many levels of row groups a dashboard viewer starts with open, `null` for every group open); `apps_dashboard_render` and `apps_widget_table` page through every row 1000 at a time (`apps_widget_table` stops at `limit` when one is given), as `cap reporting widgets table` does without `--take`.

`apps_widget_table` renders a table with periods as rows one row per row and period, with a Period column before the metric columns, as the dashboard does. Column headers name their column groups first when a level is on columns.

`apps_widget_table` and the tables in `apps_dashboard_render` draw a table's status mark before each row name, as the dashboard does: a dot in the range's colour, or under Range icon the range's icon (always solid; the table's `rangeIcon` style does not apply to it), with the range's name as its hover title. It is blank while the widget's formatting is off; the empty header cell's tooltip names the period read. Value cells draw no range icons, and the range style does not change this view's cells.

`apps_widget_table` renders Against target with only the parts the widget shows (`showTargetColumn`, `showVarianceColumn`, `showTargetBar`), in that order after the values: the bar as a drawing and, for a row on its own scale while `showTargetBarMaximum` is on, the scale's maximum after it, as the dashboard does. The bar column's header names the shared scale only while the maximum shows. Scale numbers print whole numbers as they are and other numbers with up to four decimals and thousands separators (`0.125`, `1,500.5`).

`apps_widget_table` and the tables in `apps_dashboard_render` show a table's columns for each row where the template places them, as the dashboard does: before-values columns before the values, after-values columns last (after Against target). A metric cell shows the server's formatted text, a narrative cell its text with its line breaks, and a cell the row didn't pick the table's empty-cell text; each header's tooltip names the period read. A column shown as Bar draws the bar from the picked metric's own ranges, with a tick where they turn good and a plain bar for a metric without ranges; Value and bar shows the figure before it. Bars that share one scale name it in the header (`% of target: 0 – 150`); otherwise each bar shows its own end. A values header replaces the period's name over the value column, with the period as its tooltip.

`apps_widget_table` renders a metric with `showShare` on with a `<period> - % of <site>` column after its value column: each row's share of the dashboard site's own figure (`4.0%`, `<0.1%`), `100.0%` on the Total row, and the table's empty-cell text where the share is blank (no row or site figure, a site figure of 0, or a metric that no longer adds up across sites). The header's tooltip names the metric.

`apps_widget_table` and the tables in `apps_dashboard_render` show a value on a list unit (Impact, Status) as the metric's `numberFormat.listValueDisplay` asks, as the dashboard does: its entry text (`Major`, the default), text and number (`Major (4)`), or the number; a value that is not on the list shows its number.

`apps_widget_table` renders a matrix table with the row attribute and period over the row labels, one column per column value and, with the widget's conditional formatting on, only the rows and columns with a value off target, plus a line naming the ones it hides.

---

## Notifications (1 tool)

### `notifications_deliveryLog_summary`

**Failed emails.** Notifications sent since a date and how many failed (the home page's count), then the latest 10
failures: when (UTC), which rule, and the recipient and error where you may see them. Read-only.

| Parameter | Type | Description |
|-----------|------|-------------|
| `days` | int | Days back, today included (UTC), 1–90 (default 7). |

**Needs:** Master data view; recipients and errors need Master data manage.

---

## Templates — Discovery (7 tools)

### `templates_dashboards_list`

List dashboard templates (name + ID). Use the ID with: `reporting_dashboards_getData` for CSV data export, `apps_dashboard_render` for visual HTML rendering. Dashboard names indicate their content (e.g. 'Executive P&L Overview', 'Production Performance').

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Filter by name on the server (case-insensitive substring match) |
| `limit` | int | No | Maximum results to return (default: 100); the header gives the total that match |

**Returns:** Grid of dashboard templates with name, description, and ID.

**Response structure:**
```json
{
  "gridRows": [
    { "id": "dash-id", "name": "ESG Executive Dashboard", "description": "Overview of ESG performance" },
    { "id": "dash-id", "name": "Operations Dashboard", "description": "Operational KPIs" }
  ]
}
```

---

### `templates_widgets_list`

List widget templates (name + ID). Widget names encode their content: 'Subject | Qualifier | Interval | Type'. Use the ID with: `reporting_widgets_getData` for CSV data, `apps_widget_infoCard`/`apps_widget_pieChart`/`apps_widget_xyChart`/`apps_widget_table`/`apps_widget_gauge`/`apps_widget_textBlock` for rendered HTML widgets. `apps_widget_aiSummary` takes a dashboard section (`dashboardTemplateNodeId`), not a widget template ID. Search names to find widgets matching a user's request.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Filter by name on the server (case-insensitive substring match) |
| `limit` | int | No | Maximum results to return (default: 100); the header gives the total that match |

**Returns:** Plain text: a header with the total and the number shown, then each template's name and ID. It doesn't give the widget type; read it from the name, or from `widgetType` in `templates_widgets_get`.

**Response structure:**
```text
Widget Templates (2 total, showing 2)
=================================

  Emissions Card
    ID: wt-id
  Energy Mix
    ID: wt-id
```

**Widget Types** (`widgetType.id` in the template JSON):

| ID | Name | Use Case |
|----|------|----------|
| 0 | InfoCard | Single KPI value with optional comparison |
| 1 | PieChart | Part-to-whole relationships, breakdowns |
| 2 | XYChart | Time series, trends, multi-metric comparison |
| 3 | AISummary | Generated findings for a dashboard section or picked metrics |
| 4 | Table | Tabular metric rows and formatted values |
| 6 | TextBlock | Title, subtitle, description and footnote text with tokens |
| 7 | Gauge | One metric at one site on a dial of its ranges |

---

### `templates_reports_list`

List available report templates (define which metrics appear in computed value queries).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Filter by name on the server (case-insensitive substring match) |
| `limit` | int | No | Maximum results to return (default: 100); the header gives the total that match |

**Returns:** Grid of report templates with name, description, and ID.

---

### `templates_captures_list`

List available capture templates (define which metrics appear in data entry forms).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Filter by name on the server (case-insensitive substring match) |
| `limit` | int | No | Maximum results to return (default: 100); the header gives the total that match |

**Returns:** Grid of capture templates with name, description, and ID.

---

### `templates_reports_get`

Get detailed configuration of a specific report template.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Report template ID |

**Returns:** Template configuration including `Filed Under` (the discipline the template is filed under in the template list, `-` when unfiled), `Card` (the gallery card look: icon, colour and image file name, plus `name below` when the card has a colour or image band and its name shows below it; `-` when none), the discipline and framework filters, the Limit to lists (`Org Nodes (Limit to)`, `Disciplines (Limit to)`, `Frameworks (Limit to)`) and the Default lists (`Default Org Nodes`, `Default Disciplines`, `Default Frameworks`), plus `showOnlyRowsWithValues` and `showRowsWithValuesFilter` (viewers can switch between all rows and rows with values), and the allowed grouping levels with `showDataGroupingFilter` (viewers can regroup by those levels in any order; `data_computedValues_list` always uses the default grouping), and `Column Levels`: the grouping levels placed on columns (`-` when every level is on rows). It also prints the `Org Structure` (the default structure; physical when none is set) and `showOrgNodeTemplateFilter` (Fixed, or viewers can switch). When viewers can switch, it lists the allowed structures (`Org Structures (Limit to)`; none means every structure the viewer can access) and `Allow Physical Structure`, and the call example includes `orgNodeTemplateKey`. `Measure` gives what the cells show: Value, Capture or Validation completion (see `data_computedValues_list`); on a completion template it also gives its completion bands (for example "below 40%: danger-subtle; 40% to 90%: warning-subtle; 90% and up: success-subtle"), with "(defaults)" when the template stores none. `Opens On` (the period viewers open on, printed as `Opens On: <name> (ID: <id>)`, for example `Latest Completed (ID: 0)`), `Row Order` (sites ordered by one metric's figure, printed as `Row Order: <metric> (ID: <id>), highest first, period offset 0`, or `Row Order: Name` for name order; `templates_reports_save` takes it as `rowOrder`), `Show Change Requests` (the report grid marks cells with a pending change request) and `Allow Change Requests Toggle` (viewers get a Change Requests switch); both default to false. `List Value Display` says how a value on a list unit shows: Text (the default), Number or TextAndNumber. When the template adds quarter and year columns it prints a line such as `→ After the picked periods, the stored quarter and year that hold them (showQuarterColumn, showYearColumn)`. A report with columns for each row prints `Columns For Each Row:` with each column's header, what it shows, where it sits, `bar` or `value and bar` when it shows a bar, and, for one that fills by attribute, the pick type and value ids and the type it matches on; then `Values Header:` and, under it, each listed metric's own picks (`  Ore mined: Target = Ore target; Note = Shift notes`), which win over a rule. It does not otherwise list the template's picked metrics or narratives, nor its row types: use `templates_reports_resolve_content` for what the template shows, or the CLI `templates report-templates get --json` (its `spreadsheetTemplateMetrics`) for the stored picks.

---

### `templates_reports_resolve_content`

List the metrics and narratives a report template resolves to, sorted by name: the same list the template editor shows behind "See list". The template's own scope applies (limit picks and attribute filters); your data permissions and viewer filters do not. A metric excluded at every site a viewer can pick (the "Limit to" sites, or the Default sites when the site filter is fixed) is not listed; exclusions never cascade to child sites. Needs the template management permission.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `templateId` | string (ID) | Conditional | Report template ID (from `templates_reports_list`). Optional if `templateJson` is provided. |
| `templateJson` | string (JSON) | Conditional | Inline report template JSON for a draft (alternative to `templateId`). Minimum: `{"name":"Draft","dataGrouping":{"id":0}}`. Without `spreadsheetTemplateMetrics`, every metric the filters allow is listed. |

Provide exactly one of `templateId` and `templateJson`.

**Returns:** `Resolves to {m} metrics and {k} narratives.`, then a `Metrics:` and a `Narratives:` list of names. Each list stops at 100 names and ends with `…and {n} more` when cut; the counts in the first line are always complete. Only report templates have this tool; capture templates are listed with the CLI `resolve-content` command.

---

### `templates_captures_get`

Get detailed configuration of a specific capture template.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Capture template ID |

**Returns:** Template configuration including `Filed Under` (the discipline the template is filed under in the template list, `-` when unfiled), `Card` (the gallery card look: icon, colour and image file name, plus `name below` when the card has a colour or image band and its name shows below it; `-` when none), the `Org Structure` (physical when none is set; capture templates can't switch it), the Limit to and Default lists for org nodes, disciplines and frameworks (as `templates_reports_get`), and data entry settings: `showRowsWithValuesFilter` (viewers can switch between all rows and rows with values), `showDataGroupingFilter` with the allowed grouping levels (viewers can regroup by those levels in any order), `Column Levels` (the grouping levels placed on columns), `showPendingFilter` (the capture and validation grids offer a "Needs my action" choice on the Rows filter) and `showOnlyPending` (they open on that choice: only values still to capture, or waiting for the viewing user's validation). `data_inputValues_list` does not apply the pending filter. `Show Change Requests` (the grids mark values with a pending change request) and `Allow Change Requests Toggle` (viewers get a Change Requests switch); both default to false. `List Value Display` says how a value on a list unit shows: Text (the default), Number or TextAndNumber. It does not list the template's picked metrics or narratives, nor its row types; there is no MCP resolve tool for capture templates, so use the CLI `templates capture-templates resolve-content`, or `get --json` for the stored picks.

---

## MCP Apps — Visualization (8 tools)

> **Date parameter note:** App tools use `startDate`/`endDate` (ISO format dates), unlike data tools which use `timePeriodNames` or `periodType+periodCount`. This is because Apps render visual time ranges, while data tools operate on discrete named periods. **Exceptions:** `apps_chart_render` (ad-hoc visualization) uses neither — data is provided inline. `apps_widget_aiSummary` takes a dashboard section as well as `startDate`/`endDate`.

### `apps_dashboard_render`

Render a full dashboard as interactive HTML with Chart.js charts. Use when the user wants to SEE a dashboard visually. For raw data analysis, use `reporting_dashboards_getData` (CSV) or `data_computedValues_list` (flexible aggregation) instead. Uses `startDate`/`endDate` (ISO yyyy-MM-dd), not period names.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `dashboardTemplateId` | string (ID) | Yes | Dashboard template ID |
| `orgNodeId` | string (ID) | Yes | Organization node ID |
| `startDate` | string | Yes | Start date (ISO format: yyyy-MM-dd) |
| `endDate` | string | Yes | End date (ISO format: yyyy-MM-dd) |
| `timePeriodType` | string | No | `day`, `week`, `month` (default), `quarter`, `year` |
| `orgNodeTemplateKey` | string | No | Org structure for a dashboard that lets viewers switch it: an org node template ID or `physical`; omit for the dashboard default. Every widget, tables included, the header and AI summaries run on it; a caller without a grant on the default gets 403 and must name a structure. `orgNodeId` must belong to that structure |

**Returns:** HTML with Chart.js visualizations rendered in Claude's conversation. The dashboard header (eyebrow, title, subtitle, badge) is resolved for the org node and period at the template's default interval, so header tokens such as `@[periods]` show their real text; a dashboard without a header shows its name. An empty AI Summary widget prints why it is empty, as `apps_widget_aiSummary` does. A Pie or XY chart whose metrics are all excluded at the org node renders "n/a" and is not reported as a widget error. A bridge bar that follows the dashboard's comparison site reads the dashboard's `defaultCompareOrgNode`, else its own site.

**Example call:**
```
apps_dashboard_render({
  dashboardTemplateId: "dash-id",
  orgNodeId: "org-id",
  startDate: "2024-10-01",
  endDate: "2025-03-31",
  timePeriodType: "quarter"
})
```

---

### `apps_widget_infoCard`

Render a KPI info card as HTML showing metric values with labels, units, and trend indicators, plus narrative text resolved in its title, description, and footnote. Use when the user wants to SEE a metric card. For raw numbers, use `reporting_widgets_getData` or `data_computedValues_list` instead. Uses `startDate`/`endDate` (ISO yyyy-MM-dd).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `widgetTemplateId` | string (ID) | Yes | Widget template ID (InfoCard type) |
| `orgNodeIds` | string | Yes | Comma-separated org node IDs |
| `startDate` | string | Yes | Start date (ISO format) |
| `endDate` | string | Yes | End date (ISO format) |
| `timePeriodType` | string | No | Period type (default: `month`) |

**Returns:** HTML info card with metric values, labels, and units. Narrative tokens (`{narrative-guid}`) in the title, description, and footnote render as HTML-encoded plain text with line breaks kept; see [Widget text tokens](#widget-text-tokens). An item whose metric is excluded at the org node reports `NotApplicable` with value "n/a" and no warning. The MCP card draws no range icons, so `styleConfiguration.rangeIcon` changes nothing here. A value's trend line draws as a picture with its caption (periods, values and target) under it; `styleConfiguration.trendLine.showLabels: false` hides the caption, and `dotColorBy` and `targetWidth` draw as on the dashboard.

---

### `apps_widget_pieChart`

Render a pie/donut chart as interactive HTML. Shows part-to-whole breakdowns
(e.g. cost structure, revenue mix). Use when the user wants to SEE a chart. For
raw numbers, use `data_computedValues_list` instead. Uses `startDate`/`endDate`
(ISO yyyy-MM-dd).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `widgetTemplateId` | string (ID) | Yes | Widget template ID (PieChart type) |
| `orgNodeIds` | string | Yes | Comma-separated org node IDs |
| `startDate` | string | Yes | Start date (ISO format) |
| `endDate` | string | Yes | End date (ISO format) |
| `timePeriodType` | string | No | Period type (default: `month`) |

**Returns:** HTML with the pie/donut chart and server-resolved render metadata.
For styled templates, the metadata includes the same contract used by browser
dashboards and CLI JSON: `styleConfiguration`, `centerNumberFormat`, `center`,
`labelDisplay`, `legend`, `dataItems[].sourceDataItemKey`,
`dataItems[].presentation`, `dataItems[].numberFormat`,
`dataItems[].legendValue`, `dataItems[].sliceLabel`, `pieShape`, `dataItems[].formattedShare`, style warnings, and
`selectionDiagnostics` when value selection is configured. A Half Circle shape draws the top half of the chart. Small slices
grouped into Other draw as one slice in the `otherSlice` colour (default grey `#8E96A8`); its tooltip lists the members and
"and N more", and the metadata lists the shares where it lists values. Each other slice takes its own colour, else the chart's
Slices colour, else the next of the chart's colours (`styleConfiguration.palette`, in drawn order), else its site's colour (`dataItems[].modelColour`, on a slice split by site), else the next of the same 8
built-in colours the dashboard uses. As elsewhere in the MCP chart, slice labels are not drawn on
the canvas and a donut centre (including Total and Percentage) is a line under the chart.

---

### `apps_widget_gauge`

Render a gauge as HTML: one metric's value at **one site** on an SVG dial of its ranges. Use when the user wants to SEE where a KPI sits against its ranges. For raw numbers, use `data_computedValues_list` instead. Uses `startDate`/`endDate` (ISO yyyy-MM-dd).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `widgetTemplateId` | string (ID) | Yes | Widget template ID (Gauge type) |
| `orgNodeIds` | string | Yes | The one org node the gauge reads at; the server refuses more than one ("A gauge shows one site") |
| `startDate` | string | Yes | Start date (ISO format) |
| `endDate` | string | Yes | End date (ISO format) |
| `timePeriodType` | string | No | Period type (default: `month`) |

**Returns:** HTML with the dial and, under it, the value, the name of the range it reads in and the distance to the nearest range edge ("0.03 above 2.00"), so the reading never rests on colour alone. The shape is a Half Dial (180°), an Arc Dial (270°) or Solid (270°, filled to the value, no needle). Each range is an arc in the colour the server sends: the gauge's own ranges as chosen, the metric's or site's ranges in their strong shade, as set, or in the template's colour for their colour family (the style's `rangeColours` and `rangeColourMap`); with conditional formatting off the arcs are grey. A thin tick marks each range edge. The scale works as an XY chart's value axis: a set minimum or maximum holds, an automatic end takes the value and every range edge, Start at zero pulls a positive low end to 0, and an automatic end past an open outer range ("2.00 and above") leaves room (the style's `rangeRoomPercent`, 10 % by default). A value past a set end pins the needle there and says "Off the scale"; on a log scale range edges at or below 0 are skipped.

---

### `apps_widget_xyChart`

Render a bar/line/area chart as interactive HTML (Chart.js). Shows trends, time series, multi-metric comparisons. Use when the user wants to SEE a chart. For raw numbers, use `data_computedValues_list` instead. Uses `startDate`/`endDate` (ISO yyyy-MM-dd).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `widgetTemplateId` | string (ID) | Yes | Widget template ID (XYChart type) |
| `orgNodeIds` | string | Yes | Comma-separated org node IDs |
| `startDate` | string | Yes | Start date (ISO format) |
| `endDate` | string | Yes | End date (ISO format) |
| `timePeriodType` | string | No | Period type (default: `month`) |
| `compareOrgNodeId` | string (ID) | No | A bridge bar that follows the dashboard's comparison site reads this site, as a dashboard's Compare with sends it; omit to read the bar's own site |

**Returns:** HTML with Chart.js bar/line/column chart. An axis with a major step labels every step, as the dashboard does, when that gives at most 50 steps; Chart.js draws no minor ticks between them. A series on a list unit (a rating) shows each value as its entry in the tooltip, as the row's List values says; an axis the response gives a `listUnit` marks and names only its entries, and so does a bullet's shared scale of ratings. A bridge (`chartKind` Bridge) draws as floating bars, From bar to To bar, in the colours the server gave each bar; the tooltip shows a step's change, signed. `apps_dashboard_render` draws a bridge widget the same way. A bullet (`chartKind` Bullet) draws sideways, a row per metric: its ranges in their colours, its value as a bar in the colour the server chose for the row (the row's, else the chart's Series colour, else its row's slot in `styleConfiguration.palette`, else charcoal) and a tick at each target, each row as its share of its scale. With a minimum height set, the chart is at least that tall and grows with its width. Rows on their own scales print no scale numbers; rows on one shared scale label the axis in the magnitude and decimals the chart's number format sends (`axisValue.magnitude`, `axisValue.precision`), with the unit, e.g. `$200M`. The tooltip shows the value, target and distance to it. `apps_dashboard_render` draws a bullet widget the same way. A scatter (`chartKind` Scatter) draws as bubbles, one per site, or one per value of the point attribute when it is set by metric attribute: its Across value along the bottom, its Up value up the side, the radius and colour the server sent (with formatting on, the Colour row's range colour, else the Up row's), its name beside it when Data labels is Always, and the tooltip lines the server wrote; lines and zones on the Across axis stand upright. Points on the same spot are shifted by the `pointOffsets` the server sent (animation off), at the server's spacing. `apps_dashboard_render` draws a scatter widget the same way. A chart that totals its periods with two or more series split by site that share a site (`renderConfig.rowLabel` set) draws one bar per site, plus one for each series not split by site: one dataset per series, named by its row, stacked or side by side as set, with sites in the order of the template's first series. `apps_dashboard_render` draws such a widget the same way.

---

### `apps_widget_table`

Render a table widget as HTML. Shows dashboard-shaped table rows, columns, formatted values, warnings, and truncation state. Use when the user wants to SEE a table widget. For CSV extraction, use `reporting_widgets_getData` instead. Uses `startDate`/`endDate` (ISO yyyy-MM-dd).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `widgetTemplateId` | string (ID) | Yes | Widget template ID (Table type) |
| `orgNodeIds` | string | Yes | Comma-separated org node IDs |
| `startDate` | string | Yes | Start date (ISO format) |
| `endDate` | string | Yes | End date (ISO format) |
| `timePeriodType` | string | No | Period type (default: `month`) |
| `limit` | int | No | Maximum rows to render (default: every row) |

**Returns:** HTML table with row headers, value columns, warnings, and truncation state. The MCP table draws no range icons in value cells, and a Range icon status mark is always solid, so `styleConfiguration.rangeIcon` changes nothing here. A list table that shows only rows off target (`showOnlyOffTarget`) renders those rows and a footnote naming the first five all-clear rows it left out (`Not shown, all clear: Site B, Site C and 3 more.`), or `Every row is all clear for <period>.`; the tool sends no dashboard switch, so the table's own choice applies.

---

### `apps_widget_textBlock`

Render a text block as HTML: its resolved title, subtitle, description and footnote, with token spans, warnings and style. Use when the user wants to SEE dashboard text or check metric- and narrative-aware tokens. A text block has no data series, so `reporting_widgets_getData` refuses it. Uses `startDate`/`endDate` (ISO yyyy-MM-dd).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `widgetTemplateId` | string (ID) | Yes | Widget template ID (TextBlock type) |
| `orgNodeIds` | string | Yes | Comma-separated org node IDs; narrative tokens resolve only for a single org node |
| `startDate` | string | Yes | Start date (ISO format) |
| `endDate` | string | Yes | End date (ISO format) |
| `timePeriodType` | string | No | Period type (default: `month`) |

**Returns:** HTML with the resolved text; each token span shows its value and state (see Widget text tokens below).

---

### Widget text tokens

InfoCard, TextBlock and Table text is resolved by the API; MCP renders the result (`apps_widget_infoCard`, `apps_widget_textBlock`, `apps_dashboard_render`, and `templates_widgets_preview` for drafts). Stored token syntax in widget template JSON (a config may also name a metric, `[Metric Name]`: lint, save and preview resolve it, and save stores the id). Each resolved value span carries the `periodName` it was read at:

| Token | Meaning |
|-------|---------|
| `[metric-guid]`, `[metric-guid]\|-1\|` | Metric value, optionally offset by widget periods |
| `#trend[metric-guid]` | Metric value with trend direction |
| `[metric-guid]#format(M,2)`, `[metric-guid]\|-1\|#format(k,0)` | Metric value in its own number format, written last: `0`–`6` decimals, `k`/`M`/`B`/`auto` scale, `%` mark, `+` sign, and for a metric on a list unit `text` (its words, the default), `number` or `text and number`, in any order, each once. A trend ignores `+` and reads its direction from the value as shown; a rating's words have no direction, so a trend on one prints them with no arrow and lint warns `TrendOnListUnit`. On every widget type but Table (whose text is not checked), `templates_widgets_lint` and save refuse one they can't read, or one after a reading, label, narrative or list, with `WIDGET_TOKEN_FORMAT_INVALID`; the dashboard header is not checked and prints it as written. The span's `precision` is the precision shown |
| `#reading[metric-guid]` | The metric's range reading (Good, Watch or Bad, or the card's words), drawn as a chip; nothing without a verdict. The span's `reading.icon` is the icon of the range the value lands in; the MCP chip draws no icon |
| `#list[good]`, `#list[watch]`, `#list[bad]` | An info card's own metrics in that reading (InfoCard title, description and footnote only); `reading.icon` is the range icon all of them share |
| `@[period]`, `@[period:-1]` | Period label. In an InfoCard item label whose value adds up several periods (Sum, Average, Min or Max), `@[period]` resolves as the selection's period range, a range span with no `periodName` |
| `{narrative-guid}`, `{narrative-guid}\|-1\|` | Narrative text for the selected org unit (TextBlock title/subtitle/description/footnote, and InfoCard and Table title/description/footnote only; no `#trend`) |
| `{narrative-guid}#period`, `{narrative-guid}#period\|-1\|` | The period the narrative's text was written for (where narrative tokens are allowed). `#period` goes before the offset; after the offset, or straight after a metric or its offset, it is refused (`WIDGET_TOKEN_NARRATIVE_PERIOD_ORDER`, `WIDGET_TOKEN_PERIOD_NOT_NARRATIVE`) |

A narrative token reads at the widget's own interval and periods, as the narrative's shorter- and longer-period settings fill them: a quarterly narrative that inherits shows its quarter's text in a selected month, and `|-1|` counts in the widget's periods. The span's `periodName` names the period its text was written for: the capture period on a shorter interval (`Q2 FY 26` for a month), else the period read; `{narrative-guid}#period` prints the same name, or the period read when there is no text. "Not applicable" means the narrative is excluded for the selected org unit. Other states are "No data", "Restricted", "Unavailable", and "Select a single org unit".

---

### `apps_widget_aiSummary`

Render a dashboard section's AI Summary as HTML cards: the trends, correlations, anomalies and other findings the server generated and checked against the figures, as viewers see them on the dashboard. These are server-computed insights, not your own analysis. The section must hold an AI Summary widget: find its id in the tree `templates_dashboards_get` returns. When AI is off or unavailable for the tenant the server refuses the request before it looks at the section.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `dashboardTemplateId` | string (ID) | Yes | Dashboard template ID |
| `dashboardTemplateNodeId` | string (ID) | Yes | The dashboard section that holds the AI Summary |
| `orgNodeId` | string (ID) | Yes | Organization node ID |
| `startDate` | string | Yes | Start date (ISO format) |
| `endDate` | string | Yes | End date (ISO format) |
| `timePeriodType` | string | No | Period type (default: `month`) |

**Returns:** HTML with the summary's title and its findings. An empty summary prints why: no widgets, no figures, nothing matched the figures, no pattern stands out in the figures, none of the kinds it shows, or more figures than an AI Summary can take with no pattern to send instead (choose fewer periods or a smaller site). A large section with patterns is answered from its strongest patterns.

---

## MCP Apps — Ad-hoc Visualization (1 tool)

### `apps_chart_render`

Render a chart from **raw data** as interactive HTML. No template needed — provide data inline. Use this for ad-hoc visualizations after querying data with `data_computedValues_list` or `data_inputValues_list`. For template-based rendering, use `apps_widget_pieChart`, `apps_widget_xyChart`, `apps_widget_infoCard`, or `apps_widget_table` instead.

> **Convention exception:** Unlike other `apps_` tools, `apps_chart_render` does **not** use `startDate`/`endDate` parameters. Data is provided inline via the `data` parameter.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chartType` | string | Yes | Chart type: `pie`, `donut`, `bar`, `line`, `area`, or `infoCard` |
| `title` | string | Yes | Chart title displayed above the visualization |
| `data` | string (JSON) | Yes | Data as JSON — format depends on `chartType` (see below) |
| `options` | string (JSON) | No | Display options (see options table below) |

**Data format by chart type:**

**Pie / Donut:**
```json
[
  {"label": "Revenue", "value": 100, "color": "#ff0000", "precision": 2, "symbol": "$", "symbolIsPrefix": true},
  {"label": "Costs", "value": 60, "color": "#00ff00", "precision": 2, "symbol": "$", "symbolIsPrefix": true}
]
```

**Bar / Line / Area:**
```json
{
  "labels": ["Jan", "Feb", "Mar"],
  "series": [
    {"name": "Sales", "values": [100, 200, 150], "type": "bar", "color": "#0000ff", "precision": 0, "symbol": "units"},
    {"name": "Target", "values": [120, 120, 120], "type": "line", "color": "#ff0000", "precision": 0, "symbol": "units"}
  ]
}
```

- Each series can have its own `type` (`bar`, `line`, `area`) for mixed charts
- `color` is optional — defaults are provided

**InfoCard:**
```json
{
  "value": "1,234",
  "unit": "kWh",
  "label": "Energy Consumption",
  "comparison": {"value": "+12%", "label": "vs last month"}
}
```

- `unit`, `label`, and `comparison` are optional

**Per-item formatting fields (all chart types):**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `precision` | number | 2 (charts), 0 (infoCard) | Decimal places for display |
| `symbol` | string | — | Unit symbol for tooltips (e.g., `"$"`, `"kWh"`, `"%"`) |
| `symbolIsPrefix` | boolean | `false` | Place symbol before value (`true` for `$`, `€`; `false` for `kWh`, `%`) |

**Options:**

| Key | Type | Description |
|-----|------|-------------|
| `subtitle` | string | Subtitle displayed below the title |
| `legendPosition` | string | `top`, `bottom`, `left`, `right`, or `none` |
| `stacked` | boolean | Stack bar/area series |
| `horizontalBars` | boolean | Horizontal bar orientation |
| `valueAxisLabel` | string | Y-axis label |
| `categoryAxisLabel` | string | X-axis label |
| `rotateCategoryLabels` | boolean | Rotate X-axis labels 45 degrees |

Unknown options keys are silently ignored.

**Returns:** Interactive HTML with Chart.js visualization.

---

## Templates — CRUD (14 tools)

> Template CRUD tools create, update, and delete widget, report, and dashboard templates. For listing/discovery of existing templates, see the [Templates](#templates--discovery-7-tools) section above.
>
> A refused create or save (invalid JSON or ID, a missing name, a name already taken, a failed local check, a template that is not there, or the server rejecting it) comes back as a tool error (`isError: true`), its text prefixed `An error occurred invoking '<tool>':`. `templates_widgets_lint` does the same when it cannot run the lint (invalid input or a failed local check); the issues a lint finds are its normal result, not an error.

### Widget Templates (6 tools)

> Pass a widget template to `templates_widgets_create`, `templates_widgets_save` and `templates_widgets_preview` as the bare template object (`{"name": …, "widgetType": …}`); do not wrap it in `{"widgetTemplate": …}`. Create reads `name` at the root, save sets the `id` at the root, and preview reads `widgetType` at the root and wraps the template itself. MCP's create and save send it bare; preview wraps it itself. The CLI wraps a bare template for you.

#### `templates_widgets_get`

Get a widget template by ID as its full JSON config, for inspection or to change it before `templates_widgets_save`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Widget template ID (from `templates_widgets_list`) |

**Returns:** The widget template JSON (`GET Templates/WidgetTemplates?id=`), or "Widget template not found".

---

#### `templates_widgets_create`

Create a new widget template from JSON config. Checks for name collisions — if a widget with the same name already exists, the call **fails and returns the existing ID** so you can use `templates_widgets_save` instead.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `config` | string (JSON) | Yes | Widget template config (see required fields below) |

**Required fields:**

| Field | Type | Notes |
|-------|------|-------|
| `name` | string | Template name |
| `widgetType` | `{id: int}` | 0=InfoCard, 1=PieChart, 2=XYChart, 3=AISummary, 4=Table, 6=TextBlock, 7=Gauge |
| `dataRangeMode` | `{id: int}` | Data range mode |
| `metricSelectionMode` | `{id: int}` | Metric selection mode |

Optional `discipline` (`{id: "id"}`) files the widget under a discipline in the widget list (the web editor's
"Filed under"); without one it is listed under "No discipline". It doesn't limit the widget's metrics. Save replaces
it, so an update that leaves it out clears it: send back the `discipline` that `templates_widgets_get` returned.

**Additional requirements by widget type:**
- **PieChart** (`widgetType.id: 1`): Also requires `pieChartWidgetTemplateType` with `id`.
  Pie and Donut templates may also use bounded styling fields:
  `styleConfiguration`, `centerNumberFormat`, `dataItems[].presentation`, and
  `dataItems[].numberFormat`. Display fields: `centerMode` (`0` None, `1` Static Text, `2` Metric Value, `3` Total, `5` Percentage),
  `legendValueMode` (`0` Hidden, `1` Value, `2` Percent, `3` Value and Percent), `sliceLabelMode` (`0` Hidden, `1` Label, `2` Value,
  `3` Label and Value, `4` Percent, `5` Label and Percent), `pieShape` (`0` Full Circle, `1` Half Circle), `otherSliceMode`
  (`0` None, `1` Top N, `2` Below Percent) with `otherSliceThreshold` (Top N 2 to 20, Below Percent 1 to 25). Keep visual fields separate from
  `valueSelectionConfig`, which controls filtering/ranking/diagnostics.
- **XYChart** (`widgetType.id: 2`): Also requires `axes`, at least one (`XyAxisRequired`), with unique names (`XyAxisNameDuplicate`). Every data item requires `xyChartWidgetTemplateDataItemType` with `id`, and `xyChartWidgetTemplateAxis` naming one of the chart's `axes` by `id` or `name` (`XySeriesAxisRequired` without one, `UnknownXYAxis` when it matches none); a new axis has no id yet, so match it by name. Optional `chartKind` (with `id`): `0` Series (default), `1` Bridge, `2` Bullet, `3` Scatter. A Scatter draws a point per site from one `role` 6 Across row, one `role` 7 Up row and optionally one `role` 8 Size row (the point's area), each a Line split by site alike (the rank on the Up row only, site filters the same on all three), Across and Up on two axes, with a `timePeriodAggregationMethod`; it refuses roles on another kind (`XyScatterRoleNeedsScatter`), Series and value rows (`XyScatterRowNotAllowed`), a missing Across or Up (`XyScatterNeedsAcrossAndUp`), a second Size (`XyScatterOneSize`), one axis for both (`XyScatterAxesApart`), stacks, a third or 100% axis or smooth or step lines (`XyScatterLayoutNotSupported`), sites not found alike (`XyScatterNeedsSites`), Keep (`XyScatterNoKeep`) and Each period (`XyScatterNeedsPeriodTotal`). An optional `role` 9 Colour row (one only, `XyScatterOneColour`) fills each point with its own range colour. A Scatter by metric attribute (a risk matrix) sets `scatterPointAttributeTypeId` (the type whose values are the points, such as Risk) and `scatterRowAttributeTypeId` (the type each row's metric matches by, such as Rating part), both or neither and different (`XyScatterPointTypesRequired`); its role rows keep one risk's metrics with `metricPartitioningMode` None, no site filters and no rank (`XyScatterPointRowsNoSites`), and the chart draws every risk at the site picked, spreading risks that share a spot side by side. A Bullet draws 1 to 8 rows on one axis, sideways, each against `dataItems[].bulletTargetMetric` or, without one, where its ranges turn good; `bulletTargetMetric` on another kind is refused (`XyBulletTargetNeedsBullet`), as are a ninth row (`XyBulletTooManyRows`), reference-line and value rows (`XyBulletRowNotAllowed`) and stacks, a second axis or lines on the axis (`XyBulletLayoutNotSupported`). `showRangeInTooltip` and `showAxisHoverLabel` (default true; left out keeps the stored choice) hide the range name in tooltips and the axis hover label; `styleConfiguration.rangeColours` (`asSet`, the default, `strong` or `custom`) and `rangeColourMap` (a token or `#RRGGBB` per `positive`, `caution`, `negative`, `informational`, `neutral`) set how columns and markers draw the ranges a series takes from its metric or site (`RangeColoursInvalid`, `RangeColourMapInvalid`); the chart tool leaves the range out of its tooltips when `showRangeInTooltip` is false
- **InfoCard** (`widgetType.id: 0`): Optional `showDataIntervalFilter`, as on a Table: `true` follows the dashboard's interval with `dataInterval` as the default, `false` fixes `dataInterval` (lint error `IntervalFixedNeedsInterval` without one); omitted on create, the card follows exactly when it has no `dataInterval`. Row `dataPeriodStart` and text-token offsets count in the interval the card reads at, unconverted
- **Table** (`widgetType.id: 4`): Also requires `dataGrouping` (`0` None, `1` OrgNode, `2` Discipline, `3` Framework). Rows come from `dataItems` (Static metric selection) or the metric scope filters (Dynamic); optional `additionalDataGrouping` (0–2 Then By levels), `narratives`, `showMetricValue`, `showMetricsInColumns` (needs a grouping, or `showTimePeriodsInRows`), `showTimePeriodsInRows` (one row per period; needs `showMetricsInColumns`), `columnDataGroupingLevels` (grouping levels shown on columns; the layout must keep a row and a column), `metricPropertyColumns`, `metricAttributeTypeIds`, `metricTooltipProperties` and `metricTooltipAttributeTypeIds` (the metric-name tooltip), `showAgainstTarget` (Target, Variance and an inline bar per row against the row's `dataItems[].targetMetric`, else where its ranges turn good; needs one value per row; a `targetMetric` without it is refused, `TableTargetMetricNeedsAgainstTarget`), `showTargetColumn`, `showVarianceColumn`, `showTargetBar` and `showTargetBarMaximum` (which Against target parts show, all `true` by default; at least one of the first three stays on, `TableAgainstTargetNeedsAPart`; left out, an update keeps the stored value), `showQuarterColumn` and `showYearColumn` (the stored quarter and year after the periods; a list of metric values with periods on columns, refused with `showAgainstTarget`), `dataItems[].showShare` (a "% of <site>" column after that metric's value; needs the Total row's shape, a list showing values, `TableShareNeedsTotalRowShape`, and a metric that adds up across sites, `TableShareMetricDoesNotAddUp`: an error when switched on, a warning when a stored one breaks, a lint note on a metric that can't; an update that leaves it out keeps the stored switch on rows matched by `id`), `statusColumn` (`0` None, `1` Dot, `2` RangeIcon: a mark per row from the range its value lands in; needs one value per row and metric values, `TableStatusColumnNeedsOneValuePerRow`, `TableStatusColumnNeedsValues`; a bad source is `TableStatusColumnSourceInvalid`, an unknown id `UnknownTableStatusColumn`) with `statusColumnSource` (`period-offset:0` latest, the default, to `period-offset:-5`, or `period-summary:3:0` / `period-summary:4:0` while that column is on), `rowColumns` (up to 12 columns for each row: `key` lower-case letters, digits and hyphens up to 40, `header` 1 to 80, `kind` `0` Metric or `1` Narrative, `place` `0` BeforeValues or `1` AfterValues, the default, `showAs` `0` Value, the default, `1` Bar or `2` ValueAndBar for a metric column, the bar drawn from each pick's own ranges with a tick where they turn good, `TableRowColumnBarNeedsMetric` on a narrative column; sent without `showAs`, a column keeps its stored choice while its `kind` stays the same) with each row's picks in `dataItems[].rowCells` (`columnKey` and one of `metric` or `narrative`), or a Metric column's `rule` (`matchOnAttributeTypeId`, `pickAttributeTypeId`, `pickAttributeTypeValueId`: each row gets the one metric carrying the pick value and every match-on value of the row's metric, read when the table loads; a row's own pick wins), and `valuesHeader` (up to 80, heads the value column in place of the period's name); both need one value per row and metric values, and `rowColumns` picked metrics unless every column fills by attribute (`TableRowColumnsNeedOneValuePerRow`, `TableRowColumnsNeedValues`, `TableRowColumnsNeedPickedMetrics`, `TableRowColumnKeyInvalid`, `TableRowColumnHeaderRequired`, `TableRowColumnsTooMany`, `TableRowColumnBarNeedsMetric`, `TableRowCellNeedsOnePick`, `TableRowCellUnknownColumn`, `TableRowCellKindMismatch`, `TableValuesHeaderTooLong`, `TableRowColumnRuleNeedsMetricKind`, `TableRowColumnRuleSameType`, `TableRowColumnRuleUnknownAttribute`); left out, an update keeps them while the shape allows them, `[]` and `""` clear them, `styleConfiguration.rangeStyle` (`Fill` default, `Text`, `FillAndText`), `missingValuePlaceholder`, `styleConfiguration` and `showDataIntervalFilter` (true follows the dashboard's interval with `dataInterval` as the default; false fixes `dataInterval` and needs one, `IntervalFixedNeedsInterval`; omitted on create follows exactly when `dataInterval` is null). Order and limit (`valueSelectionConfig`) needs OrgNode in the grouping. An update that leaves out the four layout and tooltip fields or `showDataIntervalFilter` keeps their stored values; one that leaves out `statusColumn` keeps it and its `statusColumnSource`, while sending `statusColumn` without `statusColumnSource` reads the latest period
- **AISummary** (`widgetType.id: 3`): Optional `scope` (with `id`): `0` Peers, `1` Descendants (default), `2` Metrics I pick. Only Metrics I pick takes `dataItems` (`AISummaryDataItemsNotSupported` otherwise); the section scopes read the widgets in their dashboard section and can leave out widget types (`leaveOutWidgetTypes`). Optional `maxInsights` (1 to 8, default 6, `AISummaryMaxInsightsOutOfRange`; the AI writes at most 5 findings, so a higher maximum shows no more), `insightTypes` (at least one when sent, all four when left out, `AISummaryInsightTypesRequired`), `insightOrder` (`0` As written, the default, `1` Severity first) and `subtitle`
- **Gauge** (`widgetType.id: 7`): One metric at one site: `dataItems` holds exactly one row (`GaugeOneMetricOnly`), and a render at more than one org node is refused. `gaugeShape` (with `id`): `0` Half Dial, `1` Arc Dial, `2` Solid. The scale fields work as an XY value axis: `gaugeStartAtZero` (default true), `gaugeMinimum`/`gaugeMaximum` (null = Auto), `gaugeMajorStep`, `gaugeMinorTicksPerStep` (0 to 9), `gaugeLogarithmic`; `gaugeShowRangeName` and `gaugeShowDistance` default true. `dataItems[0].bands` are the gauge's own ranges; null takes the metric's or site's. Style slots: `panel`, `title`, `description`, `value`, `unit`, `rangeName`, `distance`, `footnote`, `stateMessages`, `arc`, `needle`, plus `rangeColours` (`strong`, the default, `asSet`, or `custom` with `rangeColourMap`) and `rangeRoomPercent` (0 to 50, default 10)
- **TextBlock** (`widgetType.id: 6`): Requires at least one non-blank `title`, `subtitle`, `description`, or `footnote` (`TextBlockTextRequired`); omit `dataItems` (metrics and narratives are discovered from text tokens). Optional `showDataIntervalFilter`, as on an InfoCard: `true` follows the dashboard's interval with `dataInterval` as the default, `false` fixes `dataInterval`; omitted on create, the text block follows exactly when it has no `dataInterval`. Token errors use the `WIDGET_TOKEN_*` codes, with the slot as `field` and the token as `params.key`
- **All data items** need `metric` (with `id`) and `metricPartitioningMode` (with `id`)
- **Period total** (`timePeriodAggregationMethod`, InfoCard, PieChart, XYChart, and a matrix or Against target Table): `0` None, `1` Sum, `2` Average, `3` Last Value, `4` Min, `5` Max, or `6` By metric, where each metric adds up by its own time aggregation (Last Value when it has none or is a calculation worked out after aggregation). On an InfoCard, PieChart or Table a row's own method still wins; an XYChart series takes the chart's. Metrics themselves can't take `6`.

Text fields use stored tokens: `[metric-guid]`, `[metric-guid]|-1|`, `#trend[metric-guid]`, `@[period:n]`, `{narrative-guid}`, `{narrative-guid}|-1|` and `{narrative-guid}#period`; a metric may also be named, `[Metric Name]`, and save stores its id. Narrative tokens are allowed only in TextBlock, InfoCard and Table title, description and footnote (and a TextBlock's subtitle), and read at the widget's own interval. See [Widget text tokens](#widget-text-tokens).

**Pie/Donut styling fields:**

| Field | Notes |
|-------|-------|
| `styleConfiguration` | Template-level slots: `panel`, `title`, `description`, `footnote`, `chartArea`, `slices`, `sliceBorders`, `sliceLabels`, `ticks`, `tooltip`, `legend`, `legendMarkers`, `legendLabels`, `legendValues`, `donutCenter`, `otherSlice`, `stateMessages`; plus `palette`, the chart's own colours (up to 12 tokens or hex, in drawn order, before site colours; XY charts take it too; errors `StylePaletteColourRequired`, `StylePaletteTooLong`) |
| `centerNumberFormat` | `{ "precision": 0..6, "magnitude": "None\|Thousands\|Millions\|Billions\|Auto" }`; valid for Metric Value and Total donut centers |
| `dataItems[].presentation` | Source data-item styling slots: `slice`, `sliceBorders`, `sliceLabels`, `tooltip`, `legendMarker`, `legendLabel`, `legendValue`. A slice's fill is `presentation.slice.backgroundColor` (the `slice` slot takes `backgroundColor` and `opacity`); there is no `dataItems[].colour` field |
| `dataItems[].numberFormat` | Same number-format shape as `centerNumberFormat`; applies to slice values, legend values, tooltips, MCP metadata, CLI JSON, and accessible text |
| `valueSelectionConfig` | Filtering, ordering, Top/Bottom ranking, and diagnostics only. Style payloads inside `valueSelectionConfig` are rejected. |

Unsupported style payloads such as raw CSS, HTML, callbacks, unsafe URLs,
arbitrary chart config, generic `style` bags, `styleBag`, and `propertyBag` are
rejected by API/MCP validation.

**Returns:** Success message with the new template ID and name, followed by the template's lint warnings when there are any (see [`templates_widgets_lint`](#templates_widgets_lint)). Warnings never block the save.

---

#### `templates_widgets_save`

Update an existing widget template by ID. Same required fields as `templates_widgets_create`. The `widgetType` must stay the saved template's: a change is refused with the single lint error `WidgetTypeChanged`; create a new template instead.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Template ID to update |
| `config` | string (JSON) | Yes | The whole widget template, as `templates_widgets_get` returns it, with your changes |

If the config contains an `id` field, it must match the `id` parameter or be the empty ID.

The config is the whole template: data items and axes it leaves out are removed. Start from
[`templates_widgets_get`](#templates_widgets_get) and send every data item and axis you want to keep, with their
`id`s. In a config that sends no data item ids at all, a data item pairs with a saved one by metric and name (and, when
the counts match, by metric and then place); once any data item sends an `id`, one without an `id` is added as new. An
axis without an `id` pairs by name. A data item or axis added as new loses its names in other languages.

**Returns:** Success message with the updated template ID and name, then how many saved data items the save removed when it removed any, followed by the template's lint warnings and notes when there are any. Warnings never block the save.

---

#### `templates_widgets_lint`

Check a widget template without saving it. Errors are exactly what saving would reject; warnings and notes never block a save. Each issue carries a code, for example `WidgetTypeChanged` (a saved template's `widgetType` changed; it is then the only issue), `NameRequired`, `NameDuplicate`, `MetricsRequired`, `FrameworkGroupingNeedsMatching`, `OrgNodeAttributeFilterIncomplete` or `UnknownMetrics`. A table saved before these checks that already breaks `MetricsRequired` gets a warning instead, so it still saves; a new break, and any other rule, is an error. An info card reports `DataItemDuplicate` (the same metric twice with the same period, sites and combining; a warning when the saved card already repeats it), `UnknownMetrics` and `MetricNotViewable` on a row, `StyleSlotValueInvalid` and `StyleSlotPropertyUnsupported` (with `path` and `allowed`), the warnings `DataItemLabelDuplicate`, `DataItemWindowSinglePeriod`, `TrendIconWithoutLabel` and `TrendOnListUnit` (a `#trend` on a metric on a list unit, in any widget's text or labels; a value on the list shows its words with no arrow), the table notes `RowTypesExcludeBoundNarratives` (narratives off: save clears the picked narratives and narrative filters) and `NarrativesRequired` (an older "Only these" with nothing picked: save switches narratives off), and the notes `OverrideFieldsCleared` (a filtered card's row keeps only its label, number format and bands) and `TrendRangesGiveNoVerdict` (a `#trend` coloured by direction because its metric's ranges give no verdict; an info card or text block) and `ReadingRangesGiveNoVerdict` (a `#reading` that shows nothing for the same reason). A pie reports `PieChartTypeRequired`, the centre codes (`PieCenterNeedsDonut`, `PieCenterModeReserved`, `PieCenterFieldsNeedMode`, `PieCenterTextRequired`, `PieCenterFieldNotForMode`, `PieCenterMetricRequired`, `PieCenterMetricNotInPie`, `PieCenterShareAlwaysFull`), `PieOtherThresholdInvalid`, `EnumValueInvalid`, `TimePeriodAggregationRequired` (a warning on a pie already saved without a method), `ListUnitPeriodTotalNotAllowed` on any widget but a list table (Sum or Average where only metrics on a list unit would use it: on such a metric's data item, or on the widget when every listed metric without a method of its own is a list metric; a warning on a widget already saved that way), `ListUnitBridgeNotAllowed` on an XY bridge (a metric on a list unit as a bar, a step or a step's `bridgeFromMetric`; a warning on a bridge already saved that way), `UnknownMetrics` and `MetricNotViewable` on a slice or `centerMetricId`, and the notes `PieCenterNumberFormatFolded` and `PieSliceBandsFolded` (what save removes). Each code has one English message, the same on every channel.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `config` | string (JSON) | One of the two | The widget template config, as posted to `templates_widgets_save`. Checked locally first, as save does |
| `templateId` | string (ID) | One of the two | A saved widget template to lint as it is stored |

**Returns:** One line per issue, errors first, then warnings, then notes: `Error   [Code] field: message`, `Warning …`, `Note    …`, then a count line; or "No issues found in the widget template." `POST Templates/WidgetTemplates/Lint` (with `templateId`: `GET Templates/WidgetTemplates?id=` first).

---

#### `templates_widgets_preview`

Render an info card, text block, pie chart, XY chart or gauge widget template without saving it, as HTML, the way the dashboard would show it at the given sites and period, with your data permissions: the same figures, units, labels and band colours as `apps_widget_infoCard` shows once it is saved. A draft row that is not on the saved card yet renders too, and a draft's own bands colour the value. A text block renders its resolved title, subtitle, description and footnote as `apps_widget_textBlock` shows them once saved, so you can check commentary before saving; metric names in its text resolve as save stores them. A pie renders as `apps_widget_pieChart` shows it once saved: its slices (a negative slice is left out of the chart, as the dashboard leaves it out of the ring) and its data warnings (`PieNegativeValuesLeftOut`, `PieManySlices`, `PieNoValues`, `PieMixedUnits`), with its Other slice and half-circle shape. An XY chart renders as `apps_widget_xyChart` shows it once saved: its series on their axes, including axes and series the config adds before they have ids, and the render's notes (`XyNoValues` when no series has a value, `LowContrast` for a series colour that is hard to read on white, `ExcessiveSeriesExpansion` over 40 series). An AI Summary on Metrics I pick (`scope` 2) renders its resolved title, how many metrics it reads, and the insights already generated for those facts. The tool never calls the model, so a draft not generated yet in the widget editor says "Not generated". A generated answer with no insights says "No pattern stands out" when the check dropped nothing, else "Nothing passed the check". A section-scope AI Summary needs a dashboard section and previews in the widget editor. A summary that reads more figures than an AI Summary can take, with no pattern to send instead, says so instead. A gauge renders as `apps_widget_gauge` shows it once saved: its dial, value, range name, distance and off-scale note, at one site (two or more org nodes get the server's 400, "A gauge shows one site"). Only info cards, text blocks, pies, XY charts, AI Summaries and gauges preview here; a table config is refused before the server is asked.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `config` | string (JSON) | Yes | The info card, pie chart, XY chart, AI Summary, text block or gauge config, as posted to `templates_widgets_save` (`widgetType` `{"id":0}`, `{"id":1}`, `{"id":2}`, `{"id":3}`, `{"id":6}` or `{"id":7}`) |
| `orgNodeIds` | string | Yes | Comma-separated org node IDs (from `model_orgNodes_list`) |
| `startDate` | string | Yes | Start of the period (ISO `yyyy-MM-dd`) |
| `endDate` | string | Yes | End of the period (ISO `yyyy-MM-dd`) |
| `timePeriodType` | string | No | `day`, `week`, `month`, `quarter` or `year` (default `month`), the period's type |
| `dataInterval` | string | No | `day`, `week`, `month`, `quarter` or `year`: the dashboard interval. Left out (as `apps_widget_infoCard` sends none), the widget reads at its own interval; a widget that fixes its interval ignores it |
| `compareOrgNodeId` | string (ID) | No | XY bridge only: the site a bar that follows the dashboard's comparison site reads; omit for the bar's own site |

**Returns:** The card, text block, pie, XY chart or gauge as HTML, or the server's refusal: a 403 without Templates.Manage and Reporting.View, a 400 naming each field when the config has an error that stops it rendering (a missing name or period window, or a text block with no text, for example), or a filtered pie whose filters match no metric ("No metrics match this widget's filters."). `POST Templates/WidgetTemplates/Preview`.

---

#### `templates_widgets_delete`

Delete a widget template by ID. Permanently removes the template. Delete is refused while a dashboard template places the widget: the error lists those dashboard templates, so remove the widget from them first.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Template ID to delete |

**Returns:** Confirmation message.

---

### Report Templates (3 tools)

#### `templates_reports_create`

Create a new report template from JSON config. Checks for name collisions — if a report with the same name already exists, the call **fails and returns the existing ID** so you can use `templates_reports_save` instead.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `config` | string (JSON) | Yes | Report template config (see required fields below) |

**Required fields:**

| Field | Type | Notes |
|-------|------|-------|
| `name` | string | Template name |
| `dataGrouping` | `{id: n}` | Data grouping, an integer id: 0 = None, 1 = OrgNode, 2 = Discipline, 3 = Framework |

Optional: `showDataGroupingFilter` (bool) and `allowedDataGroupingLevels` (list of `{id}`, 0=None (no grouping, a flat list), 1=OrgNode, 2=Discipline, 3=Framework; at least two, including the default's levels; viewers group by them in any order; ignored when the flag is false; allowing 0 needs `showTimePeriodsInRows` for `showMetricsInColumns`), `columnDataGroupingLevels` (list of `{id}`, levels of the grouping placed on columns in chain order: 1=OrgNode for a column block per site, 2=Discipline, 3=Framework; empty means every level is on rows; a level outside the grouping is rejected), `expandCalculations` (bool) and `expandCalculationsMaxDepth` (1..20, default 10). Expansion is rejected when `showMetricsInColumns` is true or any level is on columns. `showMetricsInColumns` needs at least one grouping level (`MetricsInColumnsRequiresGrouping`); each row is then one combination of the grouping values, and metrics that do not apply to a row are marked not applicable. `showTimePeriodsInRows` (bool) lists time periods as rows and metrics as columns in the web viewers; it requires `showMetricsInColumns` (`TimePeriodsInRowsRequiresMetricsInColumns`) and also works with no grouping (`dataGrouping` id 0), which makes a period-by-metric sheet for one site.

`measure` (`{id}`: 0 = Value, the default; 1 = Capture completion; 2 = Validation completion) makes the report count expected values that are captured or validated instead of showing values. A completion template needs inputs and narratives only in `includedDataTypes` (not empty, no calculations), no `metricTypes` filter, periods as columns, every grouping level on rows, the physical org structure, and none of `showMetricsInColumns`, `showTimePeriodsInRows`, `expandCalculations`, `showOnlyRowsWithValues`, `showRowsWithValuesFilter`, `showEvidence`, `showChangeRequests`, `allowChangeRequestsToggle` or an org node template setting; `templates_reports_create` refuses a breach with the rule's message (for example "Capture and validation progress show metrics as rows, not columns."). `showQuarterColumn` and `showYearColumn` (optional, false by default) add, after the picked periods, the value stored for each quarter and financial year that holds them; a completion measure or `showTimePeriodsInRows` refuses them. `completionBands` (optional) colours the cells by share done, 0 to 100: bands as a metric's `bands`, with number ends only (no `lowerBoundMetric`/`upperBoundMetric`, `requireComment` or `autoValidate`), for example `[{"backgroundColor":"danger-subtle"},{"lowerBoundValue":50,"backgroundColor":"success-subtle"}]`. None uses the defaults (red below 40, amber from 40, green from 90); `[]` colours nothing. A breach is refused with the rule's message.

`orgNodes`, `disciplines` and `frameworks` are the Limit to lists (no viewer reaches outside them); `defaultOrgNodes`, `defaultDisciplines` and `defaultFrameworks` are the starting picks and must sit inside the matching Limit to list (`DefaultOutsideLimit`). When rows are grouped without Org Node, or viewers can change the grouping, a fixed site filter (`showOrgNodeFilter` false) must resolve to exactly one org node, the single default or else the single Limit to pick (`SingleOrgNodeRequired`); an open one may have at most one default org node (`SingleDefaultOrgNodeRequired`).

`openingPeriod` (optional, `{id}`: 0 = Latest completed period, the default; 1 = Current period; 2 = Viewer picks) sets the period viewers open on. An id outside 0 to 2 is refused ("Opens on must be Latest completed period, Current period or Viewer picks.").

`rowColumns` (optional) adds up to 12 columns for each row beside the values, in the table widget's shape: `[{"key":"target","header":"Target","kind":{"id":0},"place":{"id":0}}]` (kind 0 Metric or 1 Narrative, place 0 before or 1 after the values; a Metric column's optional `showAs` 0 Value, 1 Bar or 2 Value and bar draws the table widget's bar, on one scale across the whole report when the rows can share one (one unit, ends within ten times of each other), else each row on its own scale; a column sent without `showAs` keeps its stored choice). Each listed metric picks its own metric or narrative per column in `spreadsheetTemplateMetrics[].rowCells` (`[{"columnKey":"target","metric":{"id":"<metric id>"}}]`), or a Metric column fills every row by attribute with `rule` (`matchOnAttributeTypeId`, `pickAttributeTypeId`, `pickAttributeTypeValueId`: metric attribute type and value ids): the one metric carrying the pick value and every match-on value of the row's metric. A metric's own pick wins. Cells read the latest picked period at the row's site. `valuesHeader` (up to 80) heads the value column while one period shows. They need metrics on rows, periods on columns, no level on columns and the Value measure, and hand picks need a metric list (a report whose metrics come from filters takes only rule columns); a breach is refused with the rule's message (`ReportRowColumnsNeedMetricRows`, `…NeedPeriodColumns`, `…NeedLevelsOnRows`, `…NeedValues`, `…NeedMetricList`). Each column, rule and pick is checked as on the table widget under the same codes with a `Report` prefix (`ReportRowColumnKeyInvalid`, `ReportRowCellKindMismatch`, `ReportRowColumnRuleUnknownAttribute`, `ReportRowColumnBarNeedsMetric`, …), `ReportRowCellPickUnknown` names a metric or narrative this workspace doesn't have, and a capture template refuses `rowCells` (`RowCellsNeedReportTemplate`). A save that leaves them out keeps the stored ones; `[]` or an empty `valuesHeader` clears them.

`rowOrder` (optional) opens a value report with its sites ordered by one metric's figure instead of by name: `{"metric":{"id":"<metric id>"},"timePeriodOffset":0,"highestFirst":true}`. `timePeriodOffset` counts back from the latest period with figures for that metric (`0`) to `-11`. The metric must be one the report shows (listed, or matched by its filters); Site must be a row level with no Discipline or Framework level above it; progress reports cannot use it. A breach is refused with the rule's message. Leave it out, or send `null`, for name order.

`orgNodeTemplate` (`{id}`, null = physical) is the default org structure; site picks must belong to it (`SiteNotInStructure`). Set `showOrgNodeTemplateFilter: true` to let viewers switch between `orgNodeTemplates` (`[{id}]`; empty = every structure the viewer can access) plus the physical structure when `allowPhysicalStructure` is true (default). The default must be one of them (`DefaultStructureOutsideLimit`). While switchable, `orgNodes` must be empty (`SiteLimitRequiresFixedStructure`), a fixed site filter can't have `defaultOrgNodes` (`FixedSitesRequireFixedStructure`), and rows grouped without Org Node, or a grouping viewers can change, need `showOrgNodeFilter: true` (`SwitchableStructureRequiresOpenSites`). Open-site `defaultOrgNodes` apply to the default structure only; other structures start at their root.

**Returns:** Success message with the new template ID and name, followed by the template's lint warnings when there are any (see [Lint warnings](#report-template-lint-warnings)).

---

#### `templates_reports_save`

Update an existing report template by ID. Same required fields as `templates_reports_create`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Template ID to update |
| `config` | string (JSON) | Yes | Report template config with updated fields |

If the config contains an `id` field, it must match the `id` parameter or be the empty ID.

A save that leaves out `rowOrder` puts the report back in name order, so send the stored value back (from `templates_reports_get`) to keep it.

`nameOnBand` (default `true`) shows the gallery card's name on its colour or image band; `false` keeps it below. A save that leaves it out puts the name on the band, so send `nameOnBand: false` back to keep it below (`templates_reports_get` prints `name below` in its `Card` line).

**Returns:** Success message with the updated template ID and name, followed by the template's lint warnings and notes when there are any.

<a id="report-template-lint-warnings"></a>
**Lint warnings.** After a successful create or save, the tool calls `POST Templates/SpreadsheetReportTemplates/Lint` and appends each warning as `- [Code] field: message` under `Warnings (saved anyway; fix these so the rows show):`, each row-type note under `Cleared because a row type is off:`, and each Limit-to note under `Notes:`. None of them blocks the save. Codes:

| Code | Meaning |
|------|---------|
| `RowTypesExcludeBoundNarratives` | Listed under `Cleared because a row type is off:` — narratives were picked or filtered but Narrative is not in `includedDataTypes`, so `save` cleared them. |
| `RowTypesExcludeBoundCalculations` | Listed under `Cleared because a row type is off:` — calculation metrics were picked but Calculation is not in `includedDataTypes`, so `save` dropped them. |
| `SiteDefaultMissing` | The site filter is open and single-select with several sites in its Limit to and no default, so viewers start with no site. |
| `IntervalNotSet` | `dataInterval` is empty, so the template shows days. |
| `NarrativesOutsideIntervalOrScope` | Bound narratives no longer match `dataInterval`, the Limit to `orgNodes` or the Limit to `disciplines`. |
| `ShowsNoRows` | The report resolves no metrics and no narratives, whatever the cause (row types, Limit to lists, picked lists, filters), so it shows no rows. |
| `DisciplinesBelowLeftOut` | Listed under `Notes:`. Each Limit to discipline covers that discipline only, not the ones below it; the note names each pick with how many disciplines below it are not listed. List them too to show their rows. |
| `FrameworksBelowLeftOut` | Listed under `Notes:`. The same for Limit to `frameworks`. |

If the warning check fails, the result says so and the save still stands. MCP has no capture template create, save, delete or resolve tool, and no report template lint tool: use the CLI `templates capture-templates` and `templates report-templates lint` for those.

---

#### `templates_reports_delete`

Delete a report template by ID. Permanently removes the template. Only report templates are deleted: a capture template's id returns `report template not found`. A report that a dashboard widget opens as its linked report is not deleted: the call returns `Failed to delete report template:` with the API's refusal, which names the dashboard templates that use it.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Template ID to delete |

**Returns:** Confirmation message.

---

### Dashboard Templates (5 tools)

Get, create, save, delete and lint. `templates_dashboards_list` (under Discovery) finds the IDs. There is no MCP tool
to rename a dashboard template; use the CLI (`cap templates dashboard-templates rename`).

#### `templates_dashboards_get`

Get a dashboard template's full structure including all tree items with their IDs. **Required before modifying a dashboard** — the save operation uses full-replacement semantics.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Dashboard template ID |

**Returns:** JSON with complete dashboard structure:

```json
{
  "id": "dash-id",
  "name": "ESG Executive Dashboard",
  "filedUnder": {"id": "...", "name": "Energy", "path": "Environmental->Energy"},
  "icon": "fa-solid fa-chart-line",
  "backgroundColor": "primary",
  "image": {"type": "image/png", "fileName": "board.png", "data": "<base64, 24 KB or less>"},
  "nameOnBand": true,
  "dashboardStyle": {
    "backgroundColor": "surface-canvas",
    "contentWidth": {"id": 3, "name": "Wide"}
  },
  "treeItems": [
    {
      "id": "item-id",
      "path": "Overview",
      "isWidget": false,
      "nodeLayout": {
        "layoutMode": {"id": 2, "name": "Grid"}
      },
      "nodeStyle": {
        "backgroundColor": "surface-muted"
      }
    },
    {
      "id": "item-id",
      "path": "Overview -> Energy Card",
      "isWidget": true,
      "widgetTemplate": {"id": "wt-id", "name": "Energy Card"},
      "widgetType": {"id": 0, "name": "Info Card"},
      "sortOrder": 1,
      "widgetSize": {"id": 1},
      "placementLayout": {
        "widthBehavior": {"id": 0, "name": "WidgetSizeDefault"}
      }
    }
  ]
}
```

---

#### `templates_dashboards_create`

Create a new dashboard template from JSON config. Checks for name collisions — if a dashboard with the same name already exists, the call **fails and returns the existing ID** so you can use `templates_dashboards_save` instead.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `config` | string (JSON) | Yes | Dashboard template config (see required fields below) |

**Required fields:**

| Field | Type | Notes |
|-------|------|-------|
| `name` | string | Dashboard name |
| `treeItems` | array | Array of tab and widget items |
| `dashboardStyle` | object | Optional dashboard canvas style |

**Tree item fields:**

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `path` | string | Yes | Use `->` for nesting (e.g. `"Tab -> Widget"`) |
| `isWidget` | boolean | Yes | `false` for tabs, `true` for widgets |
| `widgetTemplate` | `{id: "id"}` | Widget only | Widget template ID (from `templates_widgets_list`) |
| `widgetType` | `{id: int}` | Widget only | 0=Info Card, 1=Pie Chart, 2=XY Chart, 3=AI Summary, 4=Table, 6=Text Block, 7=Gauge. Id 5 (the retired Narrative placement) is refused; for commentary place a Text Block widget template. The widget template must be of the same type. An AI Summary placement points at an AI Summary widget template; place one per section |
| `sortOrder` | int | No | Display order within tab |
| `widgetSize` | `{id: int}` | No | Widget size |
| `nodeLayout` | object | Structural node only | `layoutMode`, `horizontalAlignment`, `verticalAlignment`, `minHeight`, `headerBehavior`, `spacing`, `responsive`, and `width` (only on a section inside another section) |
| `nodeStyle` | object | Structural node only | `backgroundColor`, `foregroundColor`, `fontFamily`, `fontWeight`, `fontSize`, `titleColor`, `headerBackgroundColor`, `contentBackgroundColor`, `typography`, `borderColor`, `borderWidth`, `borderRadius`, `shadow`, `accentColor`, `accentWidth` |
| `placementLayout` | object | Widget only | Width behavior, alignment, minimum height, spacing, and responsive metadata |
| `callout` | object | Structural node or Text Block placement only | Variant, severity, icon, collapsible state, title/body translations |
| `linkedDashboardTemplate`, `linkedTabId`, `linkedReportTemplate` | object / ID | No, widget only | The dashboard (optionally one of its top-level sections, as its tab) or report a click opens; at most one target |

Dashboard layout metadata uses the same JSON contract as the CLI and API. `dashboardStyle` styles the dashboard canvas/page area. `nodeLayout` and `nodeStyle` apply to structural nodes. Widget placements are layout-only: they carry `placementLayout`, and the widget's look comes from its widget template. There is no `placementStyle` field; a save ignores one. `callout` is valid on structural nodes and Text Block placements only. `accentSide` is not a dashboard field (it belongs to widget template styles); an unknown field is refused (`UnknownField`).

Safe colors are registry colour tokens (theme colour names) and hex `#rgb`, `#rrggbb` or `#rrggbbaa`. `rgb(...)`, `rgba(...)`, `var(...)` and other CSS are refused (`InvalidColor`). Structured lengths are JSON objects with numeric `value` or side values and `unit: {"id": 0, "name": "Px"}` or `unit: {"id": 1, "name": "Rem"}`.

Optional `defaultCompareOrgNode` (`{id}`, a real site) is where XY bridge bars that follow the dashboard's comparison site start (left out, each starts on its own site); `allowCompareChange` (default `true`) gives viewers Compare with, and `false` fixes it and needs `defaultCompareOrgNode` (`DashboardCompareDefaultMissing`). Optional `compareOrgNodes` (list of `{id}`, real sites) limits the sites Compare with offers, empty for every real site the viewer can see; the default must be one of them (`DashboardCompareDefaultOutsideLimit`), a fixed comparison site keeps none, and `compareOrgNodeId` on a single chart is not checked against it. Lint codes a comparison or limit site that is gone or generated by an org node template (`DashboardCompareSiteUnknown`, `DashboardCompareSiteNotPhysical`, `DashboardCompareLimitSiteNotReal`). On an XY widget template's From or To row, `bridgeSite` (`{id}`: 0 Dashboard, the default; 1 Fixed; 2 FollowsDashboard) with `bridgeOrgNode` (`{id}`, a real site) puts the bar at its own site; at most one bar follows. Save refuses a Fixed or following bar without a site (`XyBridgeSiteRequired`), two following bars (`XyBridgeOneFollowingBar`) and a site on a step (`XyBridgeSiteNotOnStep`); a bar at its own site turns off Sites and Periods (`XyBridgeBarsAtOwnSites`); lint codes a bar site that is gone or generated (`XyBridgeSiteUnknown`, `XyBridgeSiteNotPhysical`).

Optional `openingPeriod` (`{id}`: 0 = Latest completed period, the default; 1 = Current period; 2 = Viewer picks) sets the period viewers open on, at the dashboard's `defaultDataInterval` (Year when none). An id outside 0 to 2 is refused.

**Returns:** Success message with the new dashboard ID and name.

---

#### `templates_dashboards_save`

Update an existing dashboard template by ID.

> **WARNING — Full-Replacement Semantics:** The save replaces the **entire tree**. Any items omitted from `treeItems` will be **permanently deleted**. Always follow the get-merge-save workflow:
> 1. Call `templates_dashboards_get` to get the current tree
> 2. Merge your changes into the full tree
> 3. Save the **complete** tree with ALL items (including unchanged ones)
>
> **Never call this without first calling `templates_dashboards_get`.**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Dashboard template ID to update |
| `config` | string (JSON) | Yes | **Complete** dashboard template config — must include ALL tree items |

If the config contains an `id` field, it must match the `id` parameter or be the empty ID. `openingPeriod` is optional as on create; `templates_dashboards_get` returns it, so the get-merge-save flow keeps it. The same goes for `nameOnBand` (default `true`: the gallery card's name on its colour or image band; `false`: below it); a save that leaves it out puts the name on the band.

**Returns:** Success message with the updated dashboard ID and name.

---

#### `templates_dashboards_delete`

Delete a dashboard template by ID, with its sections and widget placements (widget templates stay). The delete is
refused (HTTP 409) while another dashboard's widget links to the template; the refusal lists those dashboards under
`uses`. Remove or change those links with `templates_dashboards_save` first.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string (ID) | Yes | Dashboard template ID to delete |

**Returns:** Confirmation message.

---

#### `templates_dashboards_lint`

Check a dashboard template without saving it. Errors are exactly what saving would reject, each with a code and the path it is on (for example `treeItems[3].nodeStyle.fontSize.value`). Codes include `NameRequired`, `NameNotUnique` (a name another dashboard template has; a saved template keeps its own), `UnsafeText` (header or callout text holding `<`, `>`, `{`, `}`, `;`, `javascript:`, `expression(` or `url(`; ordinary words such as "description" are fine), `OutOfBounds` (for example a font size outside 8–96px or 0.5–6rem), `InvalidColor`, `UnknownField`, `InvalidTarget` (for example a callout on a widget other than a Text Block), `UnsupportedValue`, `MismatchedName` (an enum `name` that does not match its `id`), `FreeTextCss`, `StyleTooLarge` (a style group over 8 KB), `TextTooLong`, `TabsOnlyAtRoot`, `WidthOnlyBelowTopLevel`, `WidgetTemplateRequired`, `WidgetTypeRequired` (also for widget type 5), `UnknownOpeningPeriod`, the link codes `LinkHasTwoTargets`, `LinkedTargetNotFound` and `LinkedTabMissing` (a warning), the viewer filter codes (`HiddenFilterRequiresDefaultOrgNode`, `DefaultStructureOutsideLimit`, `SwitchableStructureRequiresSitesFilter`, `UnsupportedDefaultDataInterval`, and for the `orgNodes` site limit `SiteLimitRequiresFixedStructure` and `DefaultOutsideLimit`) and the checks against the tenant's data (`WidgetTemplateNotFound`, `UnknownOrgStructure`, `UnknownAllowedStructure`, `DefaultOrgNodeOutsideStructure`, `SiteNotInStructure`). Only the JSON is checked locally, so every code comes from the server.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `config` | string (JSON) | One of the two | The dashboard template config, as posted to `templates_dashboards_save` |
| `templateId` | string (ID) | One of the two | A saved dashboard template to lint as it is stored |

**Returns:** One line per issue, errors first, then warnings, then notes: `Error   [Code] field: message`, then a count line; or "No issues found in the dashboard template." `POST Templates/DashboardTemplates/Lint` (with `templateId`: `GET Templates/DashboardTemplates?id=` first).

---

## Status (2 tools)

### `status`

Check Capstone MCP server status including authentication state and configuration.

No parameters.

**Returns:** Server version, API URL and authentication state (signed-in user, or API key mode).

---

### `version`

Return the Capstone MCP server version.

No parameters.

**Returns:** The version string.

---

## System (4 tools)

> Tenant AI settings. Reading them needs the System.View permission and changing them System.Manage. Another tenant's settings also need access to all tenants (Tenants Scope Unrestricted); being a member of that tenant is not enough. These tools never show or set an API key, and never acknowledge DeepSeek's data location; use the tenant's AI settings page or the CLI for those.

### `system_tenantAiConfig_get`

Show a tenant's AI settings: on or off, whose key calls use (the NxGN default, which is the provider, model and key this deployment sets, or the client's own key), provider, model (for Foundry, the deployment name and the Foundry address) and key status. The key itself is never shown, only its last four characters.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tenantId` | string (ID) | No | Tenant ID. Defaults to the current tenant |

**Returns:** The AI settings as text (`GET System/Tenants?Id=`, the tenant's `ai`).

---

### `system_tenantAiConfig_set`

Change a tenant's AI settings: turn AI on or off, choose whose key calls use, the client's provider and the model (for a client's Microsoft Foundry deployment, its address and deployment name). Settings you leave out keep their current values. The NxGN default always uses the provider this deployment sets, so `provider` is ignored for it. When a change needs a client key or the DeepSeek acknowledgement, the tool returns guidance to use the tenant's AI settings page or the CLI.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tenantId` | string (ID) | No | Tenant ID. Defaults to the current tenant |
| `enabled` | boolean | No | Turn AI on (`true`) or off (`false`) |
| `keySource` | string | No | `nxgn` (the NxGN default) or `client` |
| `provider` | string | No | The client's provider: `anthropic`, `deepseek` or `foundry` (the client's own Microsoft Foundry deployment). Changing it removes the stored key |
| `endpoint` | string | No | Foundry only: the client's resource or project address (`https://<resource>.services.ai.azure.com` or `https://<resource>.openai.azure.com`). Another resource needs a new key, which this tool can't set: with AI on the change is refused with guidance, and with AI off the new address is saved and the stored key is removed |
| `model` | string | No | Model ID of the provider in use, or `default` to follow the default. For Foundry, the deployment name |
| `summariseInAllLanguages` | boolean | No | Write narrative AI summaries in every language a narrative has text in (`true`), or the default language only (`false`) |

Pass at least one of `enabled`, `keySource`, `provider`, `endpoint`, `model` or `summariseInAllLanguages`. When Foundry refuses a deployment name or address, the tool returns what to check (the deployment name as Foundry shows it, or an Azure AI address).

**Returns:** The saved settings (`POST System/Tenants`, the tenant as read with its `aiSettings`), or the guidance above.

---

### `system_tenantAiUsage_get`

Show a tenant's AI usage: requests, tokens and failures, grouped by day, feature or model.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tenantId` | string (ID) | No | Tenant ID. Defaults to the current tenant |
| `from` | string | No | First day (ISO `yyyy-MM-dd`) |
| `to` | string | No | Last day (ISO `yyyy-MM-dd`), included |
| `groupBy` | string | No | `day` (default), `feature` or `model` |

**Returns:** Totals, then one line per group (`POST System/Tenants/AiConfiguration/Usage`).

### `system_configuration_history_list`

List configuration changes, newest first: who changed which setup item (metrics, narratives, sites, templates, users,
tenant settings and the other types below), when, how, and the value before and after. Read-only; needs
the Configuration History view permission. It has no filter by person: to list one person's changes, use the Capstone
CLI, `cap system configuration-history list --user <name, email or id>`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `itemType` | string | No | `Input`, `Calculation`, `OrgNode`, `DisciplineNode`, `FrameworkNode`, `SpreadsheetCaptureTemplate`, `SpreadsheetReportTemplate`, `WidgetTemplate`, `DashboardTemplate`, `Narrative`, `AttributeType`, `UnitOfMeasure`, `OrgNodeTemplate`, `NotificationRule`, `NotificationTemplate`, `User`, `Role`, `TenantSettings`, `DataSource`, `ApiKey`, `DataExport` or `Translation` |
| `itemId` | string (ID) | No | Only this item's changes |
| `since` | string | No | First day (ISO `yyyy-MM-dd`, UTC) |
| `until` | string | No | Last day (ISO `yyyy-MM-dd`, UTC), included |
| `limit` | number | No | Rows to return (default 100) |
| `offset` | number | No | Rows to skip (default 0) |

**Returns:** The total, then one line per change: when (UTC), who, type, item (with id), action, field, before, after,
how (`POST System/ConfigurationHistory/GetGridList`). How is `Web`, `ExcelUpload` followed by the file name, `Cli`,
`ApiKey` or `Integration` (`Integration Identity` for changes synced from the sign-in service). The tenant AI provider key and data source and data export connections show
only as `changed`, never their contents; an API key's secret is never recorded.

---

## Workflow (1 tool)

### `analysis_workflow`

Get the recommended workflow for Capstone data analysis and presentation. Returns the step-by-step approach for turning raw data into visual, insight-driven output.

No parameters.

**Returns:** Markdown guide with 6-step workflow: Orient → Dashboard Overview → Pull Data → Find Insights → Visualize Each Insight → Narrate.

**Triggering:** The server's `instructions` field directs Claude to call this tool automatically before analytical tasks. No user action needed.

**Steps covered:**
1. **Orient** — Confirm data availability, identify scope
2. **Dashboard Overview** — Render pre-built dashboards as visual starting point
3. **Pull Detailed Data** — Get numbers at multiple granularities
4. **Identify Findings** — Quantify what, why, what-to-do, and where
5. **Visualize Each Finding** — Create focused charts with `apps_chart_render` (critical step)
6. **Narrate** — Lead with dollar impact, reference charts

---

## Common Parameter Patterns

### Time Period Resolution

Data tools support two ways to specify time periods:

| Approach | Parameters | When to Use |
|----------|-----------|-------------|
| **By name** | `timePeriodNames="Jan 2025,Feb 2025"` | When you know exact period names |
| **By type+count** | `periodType="quarter"`, `periodCount=4` | When you want N most recent periods that have started |

Use `data_timePeriods_list` to discover available period names.

**App tools use a different approach:**

| Approach | Parameters | When to Use |
|----------|-----------|-------------|
| **Date range** | `startDate="2024-10-01"`, `endDate="2025-03-31"` | All app/visualization tools |

### Data Interval

The `dataInterval` parameter controls the time granularity. Be aware of the type difference:

| Tool | Type | Format |
|------|------|--------|
| `data_timePeriods_list` (`periodType`) | string | `day`, `week`, `month`, `quarter`, `year` |
| `data_availability` | string | `day`, `week`, `month`, `quarter`, `year` |
| `data_inputValues_list` | int | Day=0, Week=1, Month=2, Quarter=3, Year=4 |
| `data_computedValues_list` | int | Day=0, Week=1, Month=2, Quarter=3, Year=4 |
| `data_computedValues_query` | int | Day=0, Week=1, Month=2, Quarter=3, Year=4 |

### ID Parameters

All ID parameters expect standard ID format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`

Invalid IDs return an error with a hint to the discovery tool. Comma-separated ID lists are the exception: the data tools skip entries that are not valid IDs and add a `Warning:` line, and `data_availability` drops them (and an invalid `dashboardTemplateId`) without a warning.

---

## See Also

- [SKILL.md](../SKILL.md) — Quick overview and usage patterns
- [Data Model](./data-model.md) — Enum values and aggregation patterns
- [Glossary](./glossary.md) — Term definitions with MCP tools
- [Resources](./resources.md) — Auto-loaded context data
