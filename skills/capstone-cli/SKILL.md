# Capstone CLI Skill

> Teach Claude to use Capstone for data management and analysis.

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

| You Say | Capstone Calls It | CLI Domain | Notes |
|---------|-------------------|------------|-------|
| Location, site, facility, operation | Org Node | `masterdata org-nodes` | Hierarchical tree structure |
| KPI, measure, indicator, value | Metric | `model metrics` | Parent type for Input and Calculation |
| Manual data point, entered value | Input | `model inputs` | Captured via data entry forms |
| Formula-based value, derived metric | Calculation | `model calculations` | Computed from formulas |
| Narrative disclosure, text KPI, commentary | Narrative | `model narratives` | Text-based disclosure definition |
| Narrative category, text metadata | Narrative Attribute Type | `model narrative-attribute-types` | Custom attributes for narratives |
| Location-specific narrative rule | Narrative Override | `model narrative-overrides` | Per-org capture and validation flags |
| Not applicable at a site, hide at a location | Exclusion | `model metric-org-node-exclusions`, `model narrative-org-node-exclusions` | Hidden at that org node only; values kept |
| Category, type, topic | Discipline | `masterdata disciplines` | E.g., Environmental, Social, Governance |
| Reporting standard, disclosure framework | Framework | `masterdata frameworks` | GRI, SASB, CDP, TCFD, etc. |
| Unit, measurement, UoM | Unit of Measure | `masterdata units` | kWh, tonnes CO2e, litres, count |
| Time period, date range, interval | Time Period | `data time-periods` | Day, Week, Month, Quarter, Year |
| Raw data, submitted value | Input Value | `data input-values` | Actual captured data points |
| Text response, commentary value | Narrative Value | `data narrative-values` | Save, approve or reject captured text (no draft) |
| Aggregated value, result, computed | Computed Value | `reporting computed-values` | Calculated/rolled-up values |
| Dashboard chart, visualization | Widget | `reporting widgets` | `info-card`, `pie-chart`, `xy-chart`, `table`, `text-block`, `gauge`, `get-data` (AI Summary cards show through `reporting dashboards get-insights`) |
| Chart configuration, widget setup | Widget Template | `templates widget-templates` | Defines widget data and display |
| Dashboard layout, page configuration | Dashboard Template | `templates dashboard-templates` | Organizes widgets into sections |
| Data entry form, capture sheet | Capture Template | `templates capture-templates` | Defines data entry structure |
| Report layout, spreadsheet template | Report Template | `templates report-templates` | Defines report structure |
| Alternate org view, virtual structure | Org Node Template | `templates org-node-templates` | Projects org structure differently |
| External connection, integration | Data Source | `masterdata data-sources` | SQL Server, PostgreSQL, Xero and Sage Payroll imports |
| Edit request, correction request | Change Request | `data change-requests` | Audit-tracked data modifications; recipes `raise-change-request.md` and `review-approvals.md` |
| Locked text correction request | Change Request | `data change-requests` | Governed edits for locked input or narrative values |
| Value history, audit trail, who changed this value | Data Change | `data changes list` | Value changes, locks and validation decisions, with who and how; recipe `review-data-changes.md` |
| Period freeze, lock, close period | Data Lock | `data data-lock` | Prevents changes to locked periods; recipe `close-reporting-period.md` |
| Account, person, login | User | `security users` | Person with roles, data permissions and template access; recipe `manage-users.md` |
| Organization, company, client | Tenant | `auth tenants`, `system tenants` | Isolated data environment |
| Language, translation | Localisation | `auth languages` | Multi-language support |
| Override, exception, location-specific | Metric Override | `model input-overrides`, `model calculation-overrides` | Unit, precision and bands (inputs also the two capture flags) at one org node only; never the formula |
| Custom field, metadata, tag | Attribute Type | `* *-attribute-types` | Custom attributes for entities |
| Metric-to-framework link, standard mapping | Metric Framework Node | `model metric-framework-nodes` | Links metrics to reporting frameworks |

---

## Quick Start

### Platform Support

The CLI works on **Windows, macOS, and Linux**. For shell-specific syntax (environment variables, JSON input, file paths), see the **[Cross-Platform CLI Guide](./reference/platform-guide.md)**.

### CLI Invocation

| Context | Command |
|---------|---------|
| Pre-built binary (on PATH) | `cap <command>` |
| Pre-built binary (local, macOS/Linux) | `./cap <command>` |
| Pre-built binary (local, Windows) | `.\cap.exe <command>` |

### Connect First (Auth-First On-Ramp)

**Before any discovery or data command, establish a connection.** Empty results
almost always trace back to auth/tenant, not missing data — so do this first:

```bash
cap config set api-url <URL>   # 1. Point at the Capstone server (ask the user for the URL)
cap auth login                 # 2. Identity OIDC login (opens browser; --device for SSH; --no-browser prints a URL and must keep the process running until callback)
cap auth whoami                # 3. Confirm who you are and the current tenant
```

If anything looks wrong, run `cap status` and `cap auth doctor` (see
[Error Handling](#error-handling)).

### Verify Connection

```
cap auth whoami
```

Shows how you are signed in and your current tenant. With OAuth it reads your saved login only
(email, username, tenant, token expiry) and makes no API call; with an API key it asks the API for the key's tenant.
List the tenants you can switch to with `cap auth tenants`.

### Automation Error Contract

Use `--json` for machine-readable workflows and branch on exit codes, not
free-text stderr. Run `cap schema --json` for the live contract.

| Exit | Meaning |
|------|---------|
| `0` | Success |
| `1` | Local CLI failure or user cancellation |
| `2` | Validation/client-actionable failure, including not found and non-retriable API 4xx |
| `3` | Authentication or tenant failure |
| `4` | Server/API/network/rate-limit/malformed-response failure |
| `5` | Timeout |
| `6` | Partial result |

### Discover What's Available

**Model structure:**
```bash
cap model metrics list --json          # Inputs + calculations, first 50 (--limit up to 1000, --offset)
cap model inputs list --json           # Input metrics only
cap model calculations list --json     # Calculated metrics only
cap model narratives list --json       # Text narrative definitions
cap model narrative-attribute-types list --json
```

**Master data:**
```bash
cap masterdata org-nodes list --json      # Organizational hierarchy
cap masterdata disciplines list --json    # Metric categories
cap masterdata frameworks list --json     # Reporting standards
cap masterdata units list --json          # Units of measure
```

**Time periods:**
```bash
cap data time-periods list --data-interval month --json   # Monthly periods
cap data time-periods list --data-interval quarter --json # Quarterly periods
cap data time-periods list --data-interval year --json    # Annual periods
```

**Canonical option names:**

| Concept | Use |
|---------|-----|
| Reporting period interval | `--data-interval <day|week|month|quarter|year>` |
| One org node | `--org-node <id>` |
| One or more org nodes | `--org-nodes <id>[,<id>]` |
| Discipline tree filters | `--discipline-nodes <id>[,<id>]` |
| Framework tree filters | `--framework-nodes <id>[,<id>]` |
| Capture/report template | `--template <id>` |

### Get Actual Data

```bash
# Input values (capture template + data-interval; narrow with --periods or --date-from/--date-to)
cap data input-values list --template <id> --data-interval quarter --periods "Q1 FY 25" --json
cap data input-values list --template <id> --data-interval month --date-from 2025-01-01 --date-to 2025-03-31 --json

# Computed values
cap reporting computed-values list \
  --template <report-template-id> \
  --data-interval quarter \
  --periods "Q1 FY 25" \
  --json

# Widget data
cap reporting widgets info-card <widget-template-id> \
  --org-nodes <org-node-id> \
  --data-interval quarter \
  --periods "Q1 FY 25" \
  --json

cap reporting widgets table <widget-template-id> \
  --org-nodes <org-node-id> \
  --data-interval quarter \
  --periods "Q1 FY 25" \
  --json
```

---

## Before You Change the Model

Read the Modelling Rules and Engine Evaluation Order in [reference/model-building.md](./reference/model-building.md#modelling-rules) before you create or change inputs and calculations. The essentials:

- The engine aggregates inputs over time, then evaluates Before Aggregations calculations at each org node for their own data interval only, then rolls everything up and evaluates After Aggregations calculations at every node and interval. A formula never mixes intervals.
- Set a Before Aggregations calculation's data interval to the cadence of its inputs. Ratios, percentages, target achievement and period-over-period changes are After Aggregations.
- Changing an input's data interval deletes all its captured values, locked and approved included, and the values calculated from them. Run `cap model inputs impact <id>` first.
- Org nodes are reporting units: the whole model is evaluated at each one. Measurement points (stations, boreholes, meters) are metrics on their org node, never org nodes.
- Fixed values (targets, limits, factors, rates) are inputs with Average time aggregation and Roll Down, captured at the root. Their data interval is the interval at which the value changes, Year by default.
- Use `DIV(n, d, null)` so a period without data stays blank instead of zero.
- After a change, wait for settlement and check one value at month, quarter and year against a manual recount. Wrong numbers almost always come from the model, not the engine.

---

## Recipe-First Approach

For standard tasks, use recipes. They encode best practices and reduce errors.

**See:** [recipes/README.md](./recipes/README.md) for the recipe index. To build a capture or report template, follow
[create-capture-or-report-template.md](./recipes/configuration/create-capture-or-report-template.md): sample, lint,
resolve-content, create, then verify the data. To build another org structure from attribute filters and groupings, follow
[create-org-node-template.md](./recipes/configuration/create-org-node-template.md).

**Dashboard styling:** follow the [Dashboard Design System](./reference/dashboard-design-system.md). Never add accents to the header, tabs, sections, cards, text blocks or other widgets unless the user asks for accents on that kind of element. Set the dashboard's look through its header, tab strip and section fields (accents there are `accentColor` and `accentWidth`); `accentSide` belongs to widget templates only.

### When to Use Recipes vs Commands

| User Request | Approach |
|--------------|----------|
| "Analyze our emissions data..." | Recipe: talk-to-your-data |
| "Compare Site A vs Site B..." | Recipe: compare-operations |
| "What's trending with..." | Recipe: find-trends |
| "Create a metric for..." | Recipe: create-metric |
| "Add a narrative / commentary for..." | Recipe: create-narrative |
| "Set up GRI 2024", "add a new reporting standard" | Recipe: build-framework |
| "Add a new site under...", "move Operation 3 to..." | Recipe: build-org-structure |
| "Use gallons at Site B", "doesn't apply at our offices" | Recipe: set-site-overrides-and-exclusions |
| "Enter this month's data..." | Recipe: enter-data |
| "Write the commentary for March...", "approve the narrative" | Recipe: capture-narrative-text |
| "Approve this month's data in one go" | Recipe: bulk-validate-data |
| "Lock last quarter", "close the period" | Recipe: close-reporting-period |
| "Style/customize an Info Card..." | Recipe: configure-info-card-styles (no accents unless the user asks for them) |
| "Show a KPI against its ranges on a dial..." | Recipe: configure-gauge-styles (one metric, one site) |
| "List all metrics" | Direct: `cap model metrics list` |
| "Show org structure" | Direct: `cap masterdata org-nodes list` |
| "What periods are available?" | Direct: `cap data time-periods list --data-interval month` |

---

## Asking Questions

Always clarify before executing when user request is missing:

| Missing | Ask |
|---------|-----|
| Time period | "Which time period? (e.g., Q1 2025, last 6 months, FY 2024)" |
| Location/Org | "Which location or operation? (e.g., all sites, specific facility)" |
| Metric type | "What specifically do you want to measure? (e.g., electricity, water, safety incidents)" |
| Comparison basis | "Compare against what? (another site, last year, target)" |

---

## CLI Domains Overview

Use this section for routing. For full implemented command inventory and
status, run `cap schema --json` or read [reference/commands.md](./reference/commands.md).

| Domain | Use For | High-Value Commands |
|--------|---------|---------------------|
| `status`, `config`, `auth` | Context, login, tenants, API keys | `status`, `auth whoami`, `auth tenants`, `auth switch-tenant`, `auth apikey *` |
| `model` | Metric, input, calculation, narrative definitions | `metrics list/get`, `inputs *`, `calculations *`, `narratives *`, `*-overrides *`, `formula-validation validate` |
| `masterdata` | Org nodes, disciplines, frameworks, units, data sources | `org-nodes *`, `disciplines *`, `frameworks *`, `units *`, `data-sources *` |
| `templates` | Capture/report/widget/dashboard configuration | `capture-templates *`, `report-templates *`, `widget-templates *`, `dashboard-templates *`, `lookups get` |
| `data` | Captured values, narratives, change requests, locks | `time-periods list`, `availability`, `input-values *`, `narrative-values *`, `change-requests *`, `changes list`, `data-lock lock|unlock` |
| `reporting` | Computed values and dashboard/widget output | `computed-values list/query/audit/download-excel/download-document`, `widgets info-card/pie-chart/xy-chart/table/gauge/text-block/get-data`, `dashboards get-data/get-insights/header/download-document` |
| `security`, `system` | User access (one person, or in bulk from Excel) and tenant administration | `security users get/save/download-excel/upload-excel`, `system configuration-history list/download-excel`, `system tenants *`, `system tenants fiscal-config update`, `system tenants ai-config get/set/test/remove-key/models/usage` |
| `notifications` | Notification template and rule administration, and what a rule sent | `notifications templates create/get/list/save/delete/download-excel/upload-excel/tokens/lint`, `notifications rules create/get/list/save/delete/download-excel/upload-excel/lint/runs/recipients`, `notifications delivery-log list/download-excel` |

Most reporting commands require `--data-interval` and `--periods`; `computed-values query` and `audit` default to
`--data-interval month` and the last 4 periods of the tenant's calendar (`--period-count`; these can be future periods with no values), and widget commands do not need `--data-interval` (a
widget that fixes its interval reads at its own; a following widget's interval is only the default). Type-specific
widget commands use `--org-nodes` (plural). `widgets get-data` is the legacy CSV
compatibility path with singular `--org-node`; prefer `computed-values` or typed
widget commands for automation-safe checks.

For widget styling work, start with
`cap templates widget-templates schema --widget-type <info|pie|xy|table> --json`
and `cap templates widget-templates sample --widget-type <type> --json`. Widget
samples put the editable body under `.payload.widgetTemplate`; `get` responses
put it under `.widgetTemplate`; `save` returns an acknowledgement object, not the
full updated template. Pie/Donut enum values for center, legend-value,
slice-label, shape and Other-slice modes are in `schema.fieldLookups`, and
`cap reporting widgets pie-chart ... --json` returns a top-level render contract
with `styleConfiguration`, `pieShape`, `center`, `legend`, `labelDisplay`, and
`dataItems[]` (each with its `formattedShare`; `isOther` marks the Other slice).

---

## Command Patterns

### Standard CRUD Pattern

Most entities follow this pattern:

```bash
cap <domain> <entity> list [--json]           # List all
cap <domain> <entity> get <id> [--json]       # Get one by ID
cap <domain> <entity> create --file input.json  # Create new
cap <domain> <entity> save --file input.json    # Update existing
cap <domain> <entity> delete <id>             # Delete by ID
cap model inputs|calculations delete --ids <id>,<id>  # Delete several in one operation
cap model inputs|calculations lint --file input.json  # What save would reject, without saving (exit 2)
cap model inputs|calculations impact <id>             # Values held and what uses it; run before an interval change
```

### Excel Import/Export Pattern

```bash
cap <domain> <entity> download-excel --output file.xlsx
cap <domain> <entity> upload-excel file.xlsx
```

### Import And Upsert Identity

Excel upload uses one identity contract, the same one the web app uses:

| Entity shape | Match key |
|--------------|-----------|
| Flat entities | Exact full name only after trimming leading/trailing whitespace; case-sensitive |
| Tree entities | Exact full path only after trimming leading/trailing whitespace; case-sensitive |

Names are unique for flat entities; paths are unique for tree entities. Do not
use fuzzy matching, aliases, partial names, or tree-node short names when
planning imports. Read `cap schema --json` and use the `upsertIdentity` section
when an agent needs to confirm the current contract. `upsertIdentity.surfaces`
has one entry, `excel-upload`: bulk loading, backup/restore, and bulk edits all
go through `download-excel` / `upload-excel` with row/cell diagnostics. Create or
update a single item with `create --file` or `save --file`.

Every upload takes the workbook as a bare path (`-f` and `--file` work too):

```bash
cap model inputs upload-excel inputs.xlsx --json
cap model calculations upload-excel calculations.xlsx --json
cap masterdata org-nodes upload-excel org-nodes.xlsx --json
cap masterdata units upload-excel units.xlsx --json
cap templates widget-templates upload-excel widget-templates.xlsx --json
cap templates dashboard-templates upload-excel dashboard-templates.xlsx --json
```

For backup and restore, use the same Excel `download-excel` / `upload-excel`
commands the web app uses; there is no separate CLI export format. Excel files
reference entities by name, so a backup restores into any tenant. Ask the CLI
for the upload order:

```bash
cap workflows show backup-restore --json
```

See `recipes/data-management/backup-restore.md`.

### Capture Template Preflight Checklist

Use this before recommending or using a capture template in workflows.

1. Confirm period names for the intended interval:
```bash
cap data time-periods list --data-interval <day|week|month|quarter|year> --json
```
2. Pull a representative slice through the capture template:
```bash
cap data input-values list \
  --template <capture-template-id> \
  --data-interval <interval> \
  --periods "<period-name>" \
  --json > /tmp/capture-check.json
```
3. Validate capture surface area (row count):
```bash
jq '[.rows[] | select(.isDataRow==true)] | length' /tmp/capture-check.json
```
4. Validate metric scope (no unintended rows):
```bash
jq -r '[.rows[] | select(.isDataRow==true) | .name] | unique' /tmp/capture-check.json
```
5. If rows are noisy, tighten template filters in this order:
- constrain `Org Nodes`
- constrain `Disciplines`
- pin explicit `Metrics`
- keep `DataInterval` fixed for the use case

### Output Modes

| Flag | Output | Use Case |
|------|--------|----------|
| (none) | Table | Human-readable display |
| `--json` | JSON | AI/automation, parsing |

---

## Error Handling

### Auth & Tenant — Check This FIRST

**All commands return empty / no rows → verify auth & tenant before anything
else.** Run `cap status` and `cap auth doctor`, then confirm identity and tenant
with `cap auth whoami`. An empty result with exit code `0` can mean you are in
the wrong tenant, that an ambient `CAPSTONE_API_KEY` is shadowing your OAuth
login (it resolves to the empty bootstrap tenant), or that you lack
permissions — not just that data is missing.

```bash
cap status          # auth status, tenant, API endpoint at a glance
cap auth doctor     # diagnose authentication state + print recovery commands
cap auth whoami     # confirm username and current tenant (cap auth tenants lists the others)
```

`cap auth doctor` is the auth-recovery entry point; follow the recovery
commands it prints (typically `cap auth login` and/or `cap auth switch-tenant`).

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| Empty results / no rows (exit `0`) | Wrong tenant, ambient `CAPSTONE_API_KEY` shadowing OAuth, or no permission | Run `cap status`, `cap auth doctor`, `cap auth whoami` **before** assuming missing data |
| `AUTH_REQUIRED` | Not logged in | Run `cap auth login` (diagnose with `cap auth doctor`) |
| `NOT_FOUND` | Invalid ID | Verify ID with `list` command |
| `VALIDATION_ERROR` | Invalid input data | Check JSON structure matches DTO |
| `FORBIDDEN` | No permission | Check user roles and data permissions |

### Validation Errors

Validation errors return details about what failed:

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

## See Also

- [Recipes](./recipes/README.md) - Step-by-step workflows
- [Commands Reference](./reference/commands.md) - Quick command lookup
- [Template Selection Guide](./reference/template-selection.md) - Decide capture vs report vs widget vs dashboard workflows
- [Widget Time Aggregation](./reference/widget-time-aggregation.md) - Choose widget-level and data-item time aggregation methods
- [Glossary](./reference/glossary.md) - Detailed term mapping
- [Output Formats](./reference/output-formats.md) - Table vs JSON output examples
