# Glossary

> Standard terms → Capstone terminology mapping with MCP tools.

---

## Data Modeling

### KPI / Metric / Measure / Indicator

**Capstone Term:** Metric

**Definition:** A quantifiable measure that tracks performance. In Capstone, Metric is the parent type for both Input (manual data) and Calculation (formula-derived).

**MCP Tools:**
- `model_metrics_list` — List all metrics (inputs + calculations)
- `model_metrics_get` — Get full details for one metric

**Resource:** `capstone://model/metrics` — Pre-loaded metric hierarchy (check before calling tools).

**Key fields:** `name`, `metricType` (Input/Calculation), `discipline`, `unitOfMeasure`, `dataInterval`.

---

### Location / Site / Facility / Operation

**Capstone Term:** Org Node

**Definition:** A node in the organizational hierarchy representing a physical location, business unit, or reporting entity. Org Nodes form a tree structure for data aggregation.

**MCP Tools:**
- `model_orgNodes_list` — List full hierarchy

**Resource:** `capstone://model/organization` — Pre-loaded org tree.

**Key fields:** `name`, `level`, `treePath` (e.g., "Corporate > Region 1 > Site A").

---

### Category / Topic / Type

**Capstone Term:** Discipline

**Definition:** A hierarchical categorization of metrics (e.g., Environmental, Social, Governance). Disciplines form a tree structure.

**MCP Tools:**
- `model_disciplines_list` — List all disciplines

**Resource:** `capstone://model/disciplines` — Pre-loaded discipline tree.

---

### Reporting Standard / Disclosure Framework

**Capstone Term:** Framework

**Definition:** An external reporting standard that metrics can be mapped to (e.g., GRI, SASB, CDP, TCFD). Frameworks have nodes representing disclosure topics.

**MCP Tools:**
- `model_frameworks_list` — List all frameworks

**Resource:** `capstone://model/frameworks` — Pre-loaded framework tree.

---

### Unit / Measurement / UoM

**Capstone Term:** Unit of Measure

**Definition:** The measurement unit for metric values (e.g., kWh, tonnes CO2e, litres, count).

**MCP Tools:**
- Available via `model_metrics_list` (each metric includes its unit)
- Available via `model_metrics_get` for individual metric detail

---

### Manual Data / Entered Value

**Capstone Term:** Input (Metric)

**Definition:** A metric that captures manually entered or automatically ingested data points. Inputs are the source data for calculations.

**MCP Tools:**
- `model_metrics_list` with `metricType: "input"` — List input metrics only

---

### Formula / Derived Metric / Calculated Value

**Capstone Term:** Calculation (Metric)

**Definition:** A metric whose values are computed from a formula referencing other metrics. Formulas use Excel-like syntax with `[Metric Name]` or `[ID]` references.

**MCP Tools:**
- `model_metrics_list` with `metricType: "calculation"` — List calculations only
- `model_metrics_get` — View formula and calculation settings

**Formula syntax:**
```
[Metric Name]                     Reference another metric by name
IF condition THEN x ELSE y        Conditional logic
SUM([A], [B], [C])                Sum of values
+ - * / ^ %                       Arithmetic operators
```

---

## Data Capture

### Raw Value / Submitted Data / Data Point

**Capstone Term:** Input Value

**Definition:** An actual data entry for an Input metric at a specific Org Node and Time Period. Input Values are stored with validation status and audit trail.

**Business Key:** `metric` + `orgNode` + `timePeriodType` + `startDate`. This combination uniquely identifies an input value. The save tool uses business-key upsert — zero IDs resolve to existing records automatically, making saves idempotent.

**MCP Tools:**
- `data_inputValues_list` — List values for a capture template
- `data_inputValues_save` — Create or update values (batch upsert)

---

### Time Period / Date Range / Interval

**Capstone Term:** Time Period

**Definition:** A time interval for data capture (Day, Week, Month, Quarter, Year). Each metric has a defined data interval.

**MCP Tools:**
- `data_timePeriods_list` — List available periods for a given interval

**Resource:** `capstone://data/availability` — Which day periods have data. For months, quarters or years, call `data_availability` with `dataInterval`.

**Period name formats:**
| Interval | Example Names |
|----------|---------------|
| Day | `2026-01-15` |
| Week | `(W5) Jan 26 2026` |
| Month | `Jan 2026` |
| Quarter | `Q1 FY 25` |
| Year | `FY 25` |

---

### Approval / Validation / Sign-off

**Capstone Term:** Validation Level

**Definition:** Multi-level approval workflow for data quality assurance. Each input value and narrative value
progresses through the tenant's validation levels before being "approved." MCP tools read statuses only; approving
or rejecting, one value or in bulk, is done in the app or the CLI. `data_changes_list` with `view` `validation`
lists who approved or rejected which values, when and why.

**Validation Status Values:**

| ID | Name | Description |
|----|------|-------------|
| 0 | Validation Required | Captured or changed; waits for validation |
| 1 | Rejected | Rejected during validation; the capturer must fix it |
| 2 | Approved | Completed every required validation level |
| 3 | Validation In Progress | Moving through the validation levels |

`data_inputValues_list` shows a row's most urgent status: Rejected, then Validation Required, then Validation In Progress, then Approved. A row with any locked value shows Locked.

---

### Edit Request / Correction Request

**Capstone Term:** Change Request

**Definition:** An audit-tracked request to modify locked or validated data. Change Requests require approval and maintain complete history.

**MCP Tools:** `data_changeRequests_list` lists requests and what waits for you, read-only. Raising and deciding change requests happen in the CLI or the app.

---

### Value History / Audit Trail / Who Changed This Value

**Capstone Term:** Data Change

**Definition:** One row of the Data Change Log: an input or narrative value added, updated, cleared or submitted, a
data lock or unlock, or a validation decision (approved, rejected or auto-validated). Each row says when, who, how
(capture sheet, Excel upload, CLI, API key, import, change request, data locks, AI summary or a setup change), the
value before and after, and the value's validation status after. Rows are never edited. Setup changes (a metric's
formula, a template) are configuration history, not data changes.

**Decided via:** how a validation decision was made: Capture sheet (one value in the grid), Bulk validation, Change
request, or Auto-validation (the system approved it when the value was saved); Unknown for an
older decision that does not say.

**MCP Tools:** `data_changes_list` lists data changes (`view` `changes`) or decisions (`validation`, `rejected`),
read-only. The CLI equivalent is `cap data changes list`.

---

### Period Freeze / Lock / Close Period

**Capstone Term:** Data Lock

**Definition:** Prevents modifications to data within a specified time period and org scope. Used for audit assurance.

**MCP Tools:** Locking and unlocking are not in MCP — use the CLI. `data_changes_list` with `how` `DataLocks` lists
who locked or unlocked what, and when.

---

## Reporting & Analytics

### Aggregated Value / Result / Computed

**Capstone Term:** Computed Value

**Definition:** The calculated or aggregated value of a metric at a specific Org Node and Time Period. Includes both formula calculations and hierarchical rollups. Computed values are read-only.

**MCP Tools:**
- `data_computedValues_list` — Query values through a report template's filter lens
- `reporting_dashboards_getData` — Get all widget data for a dashboard as CSV

**Important:** `data_computedValues_list` needs a `templateId` (report template) or an inline `templateJson`; the template's row types (inputs, calculations, narratives), its picked metrics or, without picks, its discipline and framework filters determine which metrics appear in the output. `data_computedValues_query` needs neither: pass metric IDs.

---

### Chart / Visualization

**Capstone Term:** Widget

**Definition:** A visual representation of data. Six data widget types exist, plus the AI Summary (`apps_widget_aiSummary`):

| Type | Best For | MCP Tool |
|------|----------|----------|
| InfoCard | Single KPI value with comparison | `apps_widget_infoCard` |
| PieChart | Part-to-whole breakdown | `apps_widget_pieChart` |
| XYChart | Time series, trends, multi-metric comparison | `apps_widget_xyChart` |
| Table | Tabular metric rows and formatted values | `apps_widget_table` |
| Gauge | One KPI at one site against its ranges, on a dial | `apps_widget_gauge` |
| TextBlock | Commentary with resolved metric and narrative tokens | `apps_widget_textBlock` |

**MCP Apps:** Use `apps_widget_*` tools to render interactive visualizations directly in the conversation.

---

### Dashboard / Report Page

**Capstone Term:** Dashboard

**Definition:** A collection of widgets arranged in sections for data visualization. Dashboards are configured via Dashboard Templates.

**MCP Tools:**
- `apps_dashboard_render` — Render full interactive dashboard in conversation
- `reporting_dashboards_getData` — Get all widget data as CSV for analysis
- `apps_widget_aiSummary` — AI-generated dashboard insights

---

### Rollup / Aggregation

**Capstone Term:** Aggregation Method

**Definition:** How metric values combine across time or org hierarchy. Each metric has both an Org Structure and Time Period aggregation method.

**Org Structure Aggregation:**

| ID | Name | Use When |
|----|------|----------|
| 0 | Sum | Values add up (consumption, cost, throughput) |
| 1 | Average | Values average across children (rates, scores, %) |
| 2 | Count | Count of non-null child values, plus one when the node has its own value |
| 3 | None | Node-specific, doesn't roll up |
| 4 | Roll Up | Uses first non-null child value |
| 5 | Roll Down | Cascades parent value to children (assumptions, targets) |
| 6 | Min | Lowest of the node and its children (lowest pH, worst %) |
| 7 | Max | Highest of the node and its children (peaks) |

**Time Period Aggregation:**

| ID | Name | Use When |
|----|------|----------|
| 0 | None | Each period shown separately (time series) |
| 1 | Sum | Values sum across periods (cumulative metrics) |
| 2 | Average | Values average across periods (rates, scores) |
| 3 | Last Value | Most recent period only (snapshots) |
| 4 | Min | Minimum value across periods |
| 5 | Max | Maximum value across periods |

Narrative text rolls up separately, by each narrative's Across Sites, Finer Periods and Coarser Periods settings, in
the background; `data_narrative_aggregation_status` shows whether it has caught up.

**Common Patterns:**

| Metric Type | Org Agg | Time Agg | Example |
|-------------|---------|----------|---------|
| Throughput/Volume | Sum | Sum | Electricity kWh across sites and months |
| Cost/Revenue | Sum | Sum | Financial totals |
| Rates/Scores (%) | Average | Average | OEE, safety scores |
| Assumptions | Roll Down | Average | Budget assumptions cascade down |
| Targets | Roll Down | Average | Annual targets inherited |
| Per-unit ratios | None | None | Recomputed from aggregated inputs |
| Headcount/Balance | Sum or None | Last Value | Point-in-time snapshots |

> **Interpretation:** When analyzing data, check the aggregation method to understand what a value means at different org levels. A "Sum" metric at a parent node is the total of all children. An "Average" metric is the mean across children.

---

## Configuration

### Data Entry Form / Capture Sheet

**Capstone Term:** Capture Template (Spreadsheet Template)

**Definition:** Defines the structure of a data entry form — which metrics, org nodes, and time periods appear for data capture. Required for querying input values.

**MCP Tools:**
- `templates_captures_list` — List capture templates
- `templates_captures_get` — Get template configuration

---

### Report Layout / Spreadsheet Report

**Capstone Term:** Report Template (Spreadsheet Template)

**Definition:** Defines which metrics appear in computed value queries. Acts as a filter lens — its row types, picked metrics and discipline and framework filters determine which metrics are visible.

**MCP Tools:**
- `templates_reports_list` — List report templates
- `templates_reports_get` — Get template configuration

> **Important:** A template without a picked list of metrics shows new metrics automatically when they match its row types and filters. A template that picks its metrics shows only those: add new metrics to it explicitly. Check with `templates_reports_resolve_content`.

---

### Chart Configuration / Widget Setup

**Capstone Term:** Widget Template

**Definition:** Defines a widget's data source, visualization type, time range, and display properties.

**Widget Types:**

| ID | Name | Use Case |
|----|------|----------|
| 0 | InfoCard | Single KPI value with optional comparison |
| 1 | PieChart | Part-to-whole relationships, breakdowns |
| 2 | XYChart | Time series, trends, multi-metric comparison |
| 3 | AISummary | Generated findings for a dashboard section or picked metrics |
| 4 | Table | Tabular metric rows and formatted values |
| 6 | TextBlock | Title, subtitle, description and footnote text with tokens |
| 7 | Gauge | One metric at one site on a dial of its ranges |

**MCP Tools:**
- `templates_widgets_list` — List widget templates
- `templates_widgets_get` — Get a widget template's JSON config
- `templates_widgets_create`, `templates_widgets_save`, `templates_widgets_delete` — Create, update and delete widget templates
- `templates_widgets_lint`, `templates_widgets_preview` — Check or render a widget template without saving it

---

### Dashboard Layout / Page Configuration

**Capstone Term:** Dashboard Template

**Definition:** Defines the layout of a dashboard — sections, widget placement, and navigation structure.

**MCP Tools:**
- `templates_dashboards_list` — List dashboard templates

---

### Alternate Org View / Virtual Structure

**Capstone Term:** Org Node Template

**Definition:** A template that projects the org hierarchy differently for specific reporting needs without duplicating data.

**MCP Tools:** Not available in MCP v1 — use the CLI for org node template operations.

---

### Override / Exception / Location-Specific

**Capstone Term:** Metric Override

**Definition:** A per-org-node change to an input or calculation, without changing the global definition: unit of measure, precision and colour bands, and for inputs require validation and require data capture. Never the formula. An override applies to its own org node only; the org nodes below it use the metric's settings.

**MCP Tools:** `model_inputOverrides_list`, `model_inputOverrides_get`, `model_calculationOverrides_list`, `model_calculationOverrides_get` (read only). Narrative overrides and org-node exclusions have no MCP tools; use the CLI to read or change them.

---

## Administration

### Organization / Company / Client

**Capstone Term:** Tenant

**Definition:** An isolated data environment for a single organization. All data is partitioned by tenant.

**MCP Tools:**
- `auth_tenants_list` — List accessible tenants
- `auth_switchTenant` — Change active tenant

**Resource:** `capstone://user/context` — Current tenant context.

---

### Account / Person / Login

**Capstone Term:** User

**Definition:** A person who signs in to the tenant, with roles, data permissions and template access.

**MCP Tools:**
- `auth_whoami` — Current user identity, tenant, roles and counts of directly granted templates

---

### Permission Set / Access Level

**Capstone Term:** Role

**Definition:** A named set of feature permissions. Users are assigned roles that control what actions they can perform.

**MCP Tools:** Not available in MCP v1 — use `auth_whoami` to see current user's roles.

---

### Data Permission / Access Matrix

**Capstone Term:** Data Permission

**Definition:** Controls which Org Node and Discipline pairs a user can view, edit, validate or approve. A grant is always for an org node and a discipline together; it combines with Roles, which decide which screens and commands a user can use.

A grant covers its own org node and discipline pair only: a pair below it needs its own grant. Ticking a node in the grants screen or an entry marked ` (and below)` in the user workbook saves a grant for every pair below it. A site or discipline added or moved under a node later takes that parent's grants, and the nodes above it keep theirs.

The kinds are View, Edit, Data Validation, Change Request Approval and **Data Owner**. Data Owner grants no access: it marks who receives Data Feed Changes notifications (a scheduled mail of the values data feeds changed or cleared), and the user still needs View or higher. The scope permission **All Data (Owner)** marks a user as Data Owner everywhere; Data Scope Unrestricted does not include it.

**MCP Tools:** None. MCP can neither read nor change data permissions; every MCP tool that returns data is already filtered to the signed-in user's permissions.

Each Edit, Data Validation or Change Request Approval grant on an org node and discipline includes View there. Four "Authorize all" scopes grant one kind on every org node and discipline at once: All Data (View), All Data (Edit), All Data Validation Levels and All Change Request Validation Levels (Data Scope Unrestricted holds all four). Only All Data (View) and All Data (Edit) open every value for viewing. All Data (Owner) is a fifth box that only marks the user as Data Owner everywhere.

---

### External Connection / Integration

**Capstone Term:** Data Source

**Definition:** Connection for importing data from external systems: SQL Server and PostgreSQL databases, Xero and Sage Payroll. REST and Sage sources can be saved but import nothing.

**MCP Tools:** Not available in MCP v1 — use the CLI for data source operations.

---

### Warehouse Export / Outbound Feed

**Capstone Term:** Data Export

**Definition:** A scheduled export of one tenant's values to a SQL Server or PostgreSQL data warehouse, or of the day's
values to an MQTT broker.

**MCP Tools:** No data-export tools, and none in the CLI either. Exports are set up in the web app. To see who changed
an export and when, use `system_configuration_history_list` with `itemType` `DataExport`.

---

### Custom Field / Metadata / Tag

**Capstone Term:** Attribute Type

**Definition:** Custom attributes that extend entities with additional metadata. Each entity type (metric, discipline, framework, org node) has its own attribute types.

**MCP Tools:** Not available in MCP v1 — use the CLI for attribute type operations.

---

### Metric-to-Framework Link / Standard Mapping

**Capstone Term:** Metric Framework Node

**Definition:** Links metrics to reporting framework disclosure topics. Used to map internal metrics to external reporting requirements (GRI, SASB, etc.).

**MCP Tools:** Not available in MCP v1 — use the CLI for metric framework node operations.

---

## See Also

- [SKILL.md](../SKILL.md) — Quick vocabulary reference
- [Tools Reference](./tools.md) — Full tool documentation
- [Data Model](./data-model.md) — Enum tables and query patterns
- [CLI Glossary](../../capstone-cli/reference/glossary.md) — CLI-specific glossary with CLI commands
