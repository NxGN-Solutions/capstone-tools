# Capstone MCP Skill

> Teach Claude to use Capstone via MCP tools for data analysis and visualization.

## What is Capstone?

Capstone is a **data management platform** for organizations that need to consolidate, curate, and report on data from multiple sources. While commonly used for ESG (Environmental, Social, Governance) reporting, Capstone is domain-agnostic and supports any integrated reporting use case including operational KPIs, financial planning, and compliance monitoring.

**Key capabilities:**
- **Data consolidation** from SQL databases, accounting systems, REST pushes, Excel and manual entry
- **Data curation** with multi-level validation workflows for assurance
- **Audit assurance** via data locking and change request tracking
- **Flexible modeling** with user-defined KPIs, formulas, targets, budgets, actuals, and scorecards
- **Analytics** through dashboards, widgets, and AI-powered summaries

---

## Concept Glossary

| You Say | Capstone Calls It | MCP Tool | Notes |
|---------|-------------------|----------|-------|
| Location, site, facility, operation | Org Node | `model_orgNodes_list` | Hierarchical tree structure |
| KPI, measure, indicator, value | Metric | `model_metrics_list` | Parent type for Input and Calculation |
| Manual data point, entered value | Input | `model_metrics_list` (metricType: "input") | Captured via data entry |
| Formula-based value, derived metric | Calculation | `model_metrics_list` (metricType: "calculation") | Computed from formulas |
| Category, type, topic | Discipline | `model_disciplines_list` | E.g., Environmental, Social, Governance |
| Reporting standard, disclosure framework | Framework | `model_frameworks_list` | GRI, SASB, CDP, TCFD, etc. |
| Metrics linked to a disclosure, framework mapping | Metric framework link | `model_metricFrameworkNodes_list` | One page of metrics with a linked flag and the total |
| Unit, measurement, UoM | Unit of Measure | Via `model_metrics_list` / `model_metrics_get` | kWh, tonnes CO2e, litres, count |
| Time period, date range, interval | Time Period | `data_timePeriods_list` | Day, Week, Month, Quarter, Year |
| Raw data, submitted value | Input Value | `data_inputValues_list` | Actual captured data points |
| Aggregated result, computed | Computed Value | `data_computedValues_list` | Calculated/rolled-up values |
| Dashboard widget, visualization | Widget | `apps_widget_*` | Info Card, Pie Chart, XY Chart, Table, TextBlock, Gauge |
| Chart configuration, widget setup | Widget Template | `templates_widgets_list` | Defines widget data and display |
| Dashboard layout, page configuration | Dashboard Template | `templates_dashboards_list` | Organizes widgets into sections |
| Data entry form, capture sheet | Capture Template | `templates_captures_list` | Defines data entry structure |
| Report layout, spreadsheet template | Report Template | `templates_reports_list` | Defines report structure |
| Edit request, correction request | Change Request | `data_changeRequests_list` | Read-only list; raise and decide in the CLI or the app |
| Period freeze, lock, close period | Data Lock | Not in MCP v1 | Use CLI for data locks |
| Reminder, alert, scheduled email | Notification rule | Not in MCP | Create, check and follow rules with the CLI: `cap notifications rules list/get/create/save/lint/runs/recipients`. MCP has only `notifications_deliveryLog_summary` (failed emails) |
| Organization, company, client | Tenant | `auth_tenants_list`, `auth_switchTenant` | Isolated data environment |

> **Full glossary:** [reference/glossary.md](reference/glossary.md)

---

## How MCP Works

MCP provides three integration mechanisms:

| Mechanism | How It Works | User Experience |
|-----------|-------------|-----------------|
| **Tools** (71) | You call them directly — invisible to user | User sees results, not tool calls |
| **Resources** (7) | Auto-loaded context about the tenant | You already know the org structure, metrics, etc. |
| **Prompts** (8) | User invokes via slash commands (e.g., `/target-gap-analysis`) | Guided multi-step workflows |

**Tools** are your primary interface. Call them as needed to answer user questions.
**Resources** eliminate discovery calls — check resource data before calling tools.
**Prompts** guide complex analysis workflows when the user invokes them.

---

## Quick Start

### 1. Verify Authentication

Call `auth_whoami` to confirm the user is authenticated and see their tenant context.

### 2. Check Resources

Resources provide pre-loaded context:
- `capstone://model/metrics` — What metrics exist (names, IDs, disciplines, units, intervals; first 1000)
- `capstone://model/organization` — Org hierarchy (sites, regions)
- `capstone://model/disciplines` — Metric categories
- `capstone://model/frameworks` — Reporting frameworks
- `capstone://data/availability` — Which day periods have data (use `data_availability` for months, quarters, years)
- `capstone://user/context` — Current user and tenant

### 3. Query Data

All data queries need three things: **what** (template/metrics), **where** (org node), **when** (time periods).

```
templates_reports_list  → pick a report template
model_orgNodes_list                → pick org node(s)
data_timePeriods_list              → pick time period(s)
data_computedValues_list           → get the data
```

---

## Asking Questions

Always clarify before executing when the user's request is missing key context:

| Missing | Ask |
|---------|-----|
| Time period | "Which time period? (e.g., Q1 2025, last 6 months, FY 2024)" |
| Location/Org | "Which location or operation? (e.g., all sites, specific facility)" |
| Metric type | "What specifically do you want to measure? (e.g., electricity, water, safety incidents)" |
| Comparison basis | "Compare against what? (another site, last year, target)" |
| Dashboard name | "Which dashboard should I analyze?" |
| Report scope | "For what audience? (board summary, detailed management report, external disclosure)" |

**When the user is vague about metrics:**
```
"You asked about 'emissions.' I found several emission-related metrics:
1. Scope 1 Emissions (direct)
2. Scope 2 Emissions (electricity)
3. Total GHG Emissions

Which would you like to analyze?"
```

**When the user doesn't specify a period:**
Call `data_availability` with the interval you need (for example `dataInterval: "quarter"`) to find the most recent period with data, and confirm: "I'll use the most recent quarter with data (Q4 FY 24). Is that right?" The `capstone://data/availability` resource lists day periods only.

---

## Prompt-First Approach

When the user's request matches a prompt, use it. Prompts encode best-practice workflows.

| User Says | Prompt | Recipe |
|-----------|--------|--------|
| "Are we on track for targets?" | `/target-gap-analysis` | [Recipe](recipes/analysis/target-gap-analysis.md) |
| "Any unusual values?" | `/spot-anomalies` | [Recipe](recipes/analysis/spot-anomalies.md) |
| "Compare Site A vs Site B" | `/compare-operations` | [Recipe](recipes/analysis/compare-operations.md) |
| "How is [metric] trending?" | `/find-trends` | [Recipe](recipes/analysis/find-trends.md) |
| "Explain the [dashboard]" | `/talk-to-dashboard` | [Recipe](recipes/exploration/talk-to-dashboard.md) |
| "What data is missing?" | `/check-completeness` | [Recipe](recipes/exploration/check-completeness.md) |
| "Write a summary of..." | `/generate-narrative` | [Recipe](recipes/reporting/generate-narrative.md) |
| "What's in this tenant?" | `/discover-structure` | [Recipe](recipes/exploration/discover-structure.md) |
| "Analyze our [metric] data" | — (no prompt) | [Recipe](recipes/exploration/talk-to-data.md) |

> **Full prompt reference:** [reference/prompts.md](reference/prompts.md)
> **Detailed recipes:** [recipes/README.md](recipes/README.md)

---

## Tool Categories

| Category | Tools | Purpose |
|----------|-------|---------|
| **Auth** (6) | `auth_login`, `auth_logout`, `auth_whoami`, `auth_tenants_list`, `auth_switchTenant`, `auth_languages_list` | Identity OIDC (PKCE) + API key + tenant switching |
| **Model** (12) | `model_metrics_list`, `model_metrics_get`, `model_orgNodes_list`, `model_frameworks_list`, `model_metricFrameworkNodes_list`, `model_disciplines_list`, `model_inputOverrides_list`, `model_inputOverrides_get`, `model_calculationOverrides_list`, `model_calculationOverrides_get`, `model_inputs_lint`, `model_calculations_lint` | Read model structure and org-node overrides; check an input or calculation before saving it |
| **Data** (12) | `data_timePeriods_list`, `data_availability`, `data_inputValues_list`, `data_inputValues_save`, `data_computedValues_list`, `data_computedValues_query`, `data_narrative_aggregation_status`, `data_integration_status`, `data_recalculation_status`, `data_myWork`, `data_changeRequests_list`, `data_changes_list` | Query and save data; whether calculations and rolled-up narrative text have caught up; what waits for me; change requests; who changed or decided which values |
| **Reporting** (3) | `reporting_dashboards_getData`, `reporting_widgets_getData`, `reporting_completion_followUps` | Dashboard/widget data as CSV; who is late with capture or validation |
| **Templates** (7) | `templates_dashboards_list`, `templates_widgets_list`, `templates_reports_list`, `templates_captures_list`, `templates_reports_get`, `templates_reports_resolve_content`, `templates_captures_get` | Discover and inspect templates |
| **Template CRUD** (14) | `templates_widgets_get/create/save/delete/lint/preview`, `templates_reports_create/save/delete`, `templates_dashboards_get/create/save/delete/lint` | Create, update, and delete widget/report/dashboard templates |
| **Apps** (9) | `apps_dashboard_render`, `apps_widget_infoCard`, `apps_widget_pieChart`, `apps_widget_xyChart`, `apps_widget_table`, `apps_widget_gauge`, `apps_widget_textBlock`, `apps_widget_aiSummary`, `apps_chart_render` | Visual widgets rendered in conversation |
| **Notifications** (1) | `notifications_deliveryLog_summary` | Sends and failed notifications in the last days |
| **Status** (2) | `status`, `version` | Server status, auth check and version |
| **System** (4) | `system_tenantAiConfig_get`, `system_tenantAiConfig_set`, `system_tenantAiUsage_get`, `system_configuration_history_list` | Tenant AI settings and usage; who changed the setup |
| **Workflow** (1) | `analysis_workflow` | Recommended analysis workflow |

> **Full tool reference:** [reference/tools.md](reference/tools.md)

---

## Tool Selection Guide

> Also available as a resource: `capstone://guide/tool-selection`

When deciding which tool to use, follow this decision tree:

| User Wants | Best Tool | Why |
|------------|-----------|-----|
| **Monthly/quarterly/yearly summary** | `data_computedValues_list` (dataInterval=2/3/4) | Flexible aggregation control |
| **Weekly trends** | `data_computedValues_list` (dataInterval=1) | Flexible aggregation control |
| **Daily detail / anomaly detection** | `data_computedValues_list` (dataInterval=0) | Flexible aggregation control |
| **Cross-site comparison** | `data_computedValues_list` (per-site orgNodeIds) | Flexible aggregation control |
| **SEE a dashboard** | `apps_dashboard_render` | Visual HTML rendering |
| **SEE a single widget** | `apps_widget_pieChart` / `apps_widget_xyChart` / `apps_widget_infoCard` / `apps_widget_table` / `apps_widget_gauge` / `apps_widget_textBlock` | Visual HTML rendering |
| **Full dashboard CSV export** | `reporting_dashboards_getData` | Fixed widgets stay at their interval; `dataInterval` sets following widgets' interval |
| **Check one widget's values** | `reporting_widgets_getData` | Fixed widgets stay at their interval; `dataInterval` sets following widgets' interval |
| **Data quality / validation** | `data_inputValues_list` | One status per row (most urgent, or Locked) and a Files count; no value ids |
| **Edit/enter data** | `data_inputValues_save` | Update by id, or create/overwrite by metric + org node + period; cannot clear a value |
| **AI insights** | `apps_widget_aiSummary` | Pre-generated server insights |
| **Check a calculation before creating it with the CLI** | `model_calculations_lint` | Same errors as save, warnings and a suggested phase; saves nothing; needs permission to manage the model |

**Key difference:** `reporting_dashboards_getData` and `reporting_widgets_getData` honour the widget's interval choice: a widget that fixes its interval ignores the request interval; a following widget's interval is only the default. Pass `dataInterval` (0=day … 4=year) to set the interval for following widgets; omit it to use their default, else to match the selected periods. For ad-hoc metric analysis that is not bound to a widget template, use `data_computedValues_list` with `dataInterval`.

**~80% of data questions** should route to `data_computedValues_list` — it's the primary analysis tool.

---

## MCP Apps

MCP Apps render interactive visualizations directly in the conversation. Use them when users want to **see** data, not just read numbers.

| Tool | Renders | When to Use |
|------|---------|-------------|
| `apps_dashboard_render` | Full dashboard with all widgets; an empty AI Summary says why, as `apps_widget_aiSummary` does | "Show me the ESG dashboard" |
| `apps_widget_infoCard` | Single KPI card | "What's our emissions number?" |
| `apps_widget_pieChart` | Pie/donut chart with styled render metadata, shares and Other | "Show the energy breakdown" |
| `apps_widget_xyChart` | Bar/line/column chart | "Show the emissions trend" |
| `apps_widget_table` | Table widget | "Show the metric table" |
| `apps_widget_gauge` | One KPI at one site on a dial of its ranges | "Where is our water intensity against target?" |
| `apps_widget_textBlock` | Dashboard text with resolved metric and narrative tokens | "Show the commentary block" |
| `apps_widget_aiSummary` | AI-generated summary card; an empty card says why (no widgets, no figures, nothing matched the figures, none of the kinds it shows, or too many figures for one request) | "Summarize the dashboard insights" |

**When to use Apps vs raw data:**
- Use `apps_widget_*` when the user wants a **visual** answer
- Use `data_computedValues_list` when you need to **analyze** or **compare** numbers
- Use both when you want to show a chart AND provide analysis
- Styled Pie/Donut widgets expose server-resolved style, source, presentation,
  number-format, legend/slice-label, warning, and selection-diagnostics
  metadata in the rendered HTML; see `reference/tools.md#apps_widget_piechart`.
  A pie can also show each slice's share, group small slices into one Other
  slice (its tooltip lists the members), and draw a half circle.

---

## Query Patterns

### Discovery → Retrieval → Analysis

```
1. DISCOVER: What metrics/templates/org nodes exist?
   → model_metrics_list, templates.*.list, model_orgNodes_list

2. RETRIEVE: Get the actual data
   → data_computedValues_list, reporting_dashboards_getData

3. ANALYZE: Interpret and present
   → Calculate gaps, trends, anomalies, comparisons

4. VISUALIZE (optional): Render widgets
   → apps_widget_*, apps_dashboard_render
```

### Common Query Parameters

| Parameter | Source | Used By |
|-----------|--------|---------|
| `orgNodeId` | `model_orgNodes_list` | Most data and reporting tools |
| `timePeriodNames` | `data_timePeriods_list` | Data queries (comma-separated period names) |
| `periodType` + `periodCount` | — | Alternative to timePeriodNames (e.g., "quarter" + 4) |
| `dataInterval` | Enum: Day(0), Week(1), Month(2), Quarter(3), Year(4); `data_availability` takes the word (`day` … `year`) | All data/reporting tools |
| `dashboardTemplateId` | `templates_dashboards_list` | Dashboard tools |
| `widgetTemplateId` | `templates_widgets_list` | Widget tools |
| `templateId` | `templates_reports_list` | Computed value and input value queries |

> **Note:** Data tools use `timePeriodNames` or `periodType+periodCount` for period selection. App tools use `startDate`/`endDate` (ISO format). See [tools reference](reference/tools.md) for details.

> **Full data model reference:** [reference/data-model.md](reference/data-model.md)

---

## Analysis Techniques

When analyzing retrieved data, use these techniques based on the user's question:

| Question Type | Technique | Example |
|---------------|-----------|---------|
| "How much?" | Sum values for period | Total emissions: 2,450 tonnes |
| "Compared to?" | Calculate percentage difference | Down 8% from Q4 |
| "Trending?" | Linear regression on time series | Decreasing at -2.5% per month |
| "Highest/lowest?" | Sort and identify extremes | Site C has highest water use |
| "On track?" | Actual vs target, gap % | 7.5% under budget — On Track |
| "Normal?" | Mean + standard deviation from history | Value is 3.2 std dev above mean |
| "Why?" | Compare to historical baseline, identify outliers | Spike coincides with new equipment |
| "What's missing?" | A progress report's counts (`/check-completeness`) | 83 of 585 expected values captured (14%) |

---

## Error Handling

| Error | Cause | Recovery |
|-------|-------|----------|
| Authentication required | Not logged in | Call `auth_login` |
| Tenant selection required | Multiple tenants, none selected | Call `auth_tenants_list` then `auth_switchTenant` |
| Not found | Invalid ID | Verify with list tools |
| Validation error | Invalid parameters | Check parameter types and required fields |
| Too many requests (the answer contains `Too many requests. Try again in a minute.`, usually after a `Failed to …:` prefix) | The request limit for your user or API key is used up for this minute | Wait a minute, then retry; don't retry in a loop |
| Server error | API issue | Suggest retry; check if API is running |

**Validation errors return details:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": {
      "Name": ["Name is required"],
      "UnitOfMeasureId": ["Invalid unit of measure"]
    }
  }
}
```

---

## MCP v1 Availability

| Feature | Available | Notes |
|---------|-----------|-------|
| Authentication (login, logout, whoami, tenants) | Yes | Identity PKCE + API key; tenant switch honors RequiresReauth |
| Model read (Metrics, Org Nodes, Disciplines, Frameworks) | Yes | Read-only |
| Data read (Time Periods, Availability, Input Values, Computed Values) | Yes | Full query support |
| Data write (Input Values save) | Yes | Update by id or write by cell; invalid items skipped, the rest saved |
| Approve or reject input values, attached files | No | Web app or CLI (`cap data input-values validate`, `attachments`) |
| Data change log (who changed, locked, approved or rejected values) | Yes | `data_changes_list`, read-only |
| Narrative roll-up status | Yes | `data_narrative_aggregation_status`; the log is web and CLI only; Retry waiting is web only |
| Integration status | Yes | `data_integration_status`: which data sources and exports failed or are overdue; the log is web and CLI only |
| Reporting (Dashboard data, Widget data) | Yes | CSV + visualization |
| People to follow up | Yes | `reporting_completion_followUps`: who is late with capture or validation |
| My work, change requests | Yes | `data_myWork` (sheets waiting for me per gallery), `data_changeRequests_list` (views and their counts) |
| Workspace health | Yes | `data_recalculation_status`, `data_narrative_aggregation_status`, `data_integration_status` (imports and exports), `notifications_deliveryLog_summary` (failed emails) |
| MCP Apps (Dashboard render, Widget charts, AI Summary) | Yes | Interactive HTML in conversation |
| Templates (List + Get for widget, dashboard, capture and report templates) | Yes | Create, save and delete widget, report and dashboard templates; lint widget and dashboard templates; preview widget templates |
| Resources (7 auto-loaded contexts) | Yes | Cached model + data availability |
| Prompts (8 guided workflows) | Yes | Slash command invocation |
| Excel import/export | No | Use the web app or CLI |
| Change requests | List only (`data_changeRequests_list`) | Raise and decide in the CLI or the app |
| Data locks | No | Use CLI; `data_changes_list` with `how` `DataLocks` lists who locked or unlocked what |
| Notification rules and notification templates | No | Use CLI: `cap notifications rules ...`, `cap notifications templates ...`. Only the delivery log summary is in MCP (`notifications_deliveryLog_summary`) |
| Metric/entity creation | No | Use CLI |
| User/role management | No | Use CLI |
| Attribute types | No | Use CLI |
| Metric overrides | List and get | `model_inputOverrides_list/get`, `model_calculationOverrides_list/get`. Save, copy, and Excel stay on the CLI |

---

## Feature-to-Tool Mapping

| Feature | MCP Tools |
|---------|-----------|
| Metrics | `model_metrics_list`, `model_metrics_get` |
| Org nodes | `model_orgNodes_list` |
| Disciplines | `model_disciplines_list` |
| Frameworks | `model_frameworks_list` |
| Time periods | `data_timePeriods_list` |
| Data management | `data_inputValues_list`, `data_inputValues_save` |
| Reporting | `data_computedValues_list`, `reporting.dashboards.*` |
| Dashboards | `apps_dashboard_render`, `apps_widget_*` |
| Widget templates | `templates_widgets_list` |
| Dashboard templates | `templates_dashboards_list` |
| Spreadsheet templates | `templates_reports_list`, `templates_captures_list` |

---

## See Also

- [CLI Skill](../capstone-cli/SKILL.md) — CLI interface (for Claude Code with Bash access)
- [Recipes](./recipes/README.md) — Step-by-step workflow guides
- [Tool Reference](./reference/tools.md) — All 71 tools with parameters and response formats
- [Glossary](./reference/glossary.md) — Detailed term definitions with MCP tools
- [Data Model](./reference/data-model.md) — Enums, aggregation, query patterns
- [Setup Guide](./setup.md) — Claude Desktop configuration (human-facing)
