# Command Quick Reference

> Quick lookup for Capstone CLI commands organized by what you want to do.

---

## Common Flags

These flags work across most commands:

| Flag | Description | Example |
|------|-------------|---------|
| `--json` | Output as JSON (machine-readable) | `cap model metrics list --json` |
| `--limit N` | Limit results to N items | `cap model metrics list --limit 10` |
| `--offset N` | Skip first N results | `cap model metrics list --offset 20` |
| `--file path` | Read input from file | `cap model inputs create --file input.json` |
| `--periods "<names>"` | Comma-separated period names | `cap reporting widgets table <id> --periods "Q1 FY 25"` |

> **Tip:** Use `cap data time-periods list --data-interval <interval>` to discover selectable reporting period names before running reporting commands. Use `cap data time-periods diagnose <yyyy-MM-dd> --data-interval <interval> --json` when a seed `startDate` does not appear to be selectable.

## Naming Conventions

Use the same option names across commands:

| Concept | Option | Notes |
|---------|--------|-------|
| Reporting period interval | `--data-interval <day|week|month|quarter|year>` | Used for input values, computed values, dashboards, and typed widgets |
| One org node | `--org-node <id>` | Used when the API accepts exactly one org node |
| One or more org nodes | `--org-nodes <id>[,<id>]` | Comma-separated tree node IDs |
| Discipline tree filters | `--discipline-nodes <id>[,<id>]` | Use this for discipline node IDs, even when filtering by one node |
| Framework tree filters | `--framework-nodes <id>[,<id>]` | Use this for framework node IDs, even when filtering by one node |
| Capture or report template | `--template <id>` | Command context determines capture vs report template |

---

## Performance Diagnostics

Use the perf wrapper to run a CLI/API workflow while sampling memory from either the child command or a target process such as the running API.

```bash
# Measure the child cap command process itself
cap perf memory-throughput \
  --arguments "masterdata org-nodes download-excel --output /tmp/org.xlsx --json" \
  --rows 130000 \
  --json

# Measure the API process while the CLI drives the route
cap perf memory-throughput \
  --arguments "masterdata org-nodes download-excel --output /tmp/org.xlsx --json" \
  --pid <api-process-id> \
  --rows 130000 \
  --json

# Measure async tree upload end-to-end through the CLI
cap perf memory-throughput \
  --arguments "masterdata disciplines upload-excel \"artifacts/performance/excel/Discipline Structure.xlsx\" --timeout-seconds 2100 --json" \
  --pid <api-process-id> \
  --rows 130000 \
  --json
```

Useful flags:

| Flag | Description |
|------|-------------|
| `--arguments "<cap args>"` | Command arguments passed to the current `cap` executable |
| `--executable <path>` | Override the executable, useful when running from source with `dotnet` |
| `--pid <id>` | Sample a specific process, usually the API process |
| `--process-name <name>` | Sample the largest process with this name when PID is not known |
| `--rows <n>` | Adds `rowsPerSecond` throughput to JSON output |
| `--sample-ms <n>` | Sampling interval, default `250` |

---

## Output Modes

| Mode | When to Use | Format |
|------|-------------|--------|
| **Table** (default) | Human reading, quick checks | Formatted table with columns |
| **JSON** (`--json`) | AI/automation, parsing, piping | Structured JSON object |

**Tip:** Always use `--json` when the output will be processed programmatically.
Set `CAPSTONE_OUTPUT_VERSION=2` to opt into the shared `{ ok, data, error,
warnings, meta }` JSON envelope on commands that use the shared formatter.

---

## Agent Discovery Commands

These commands are embedded in the binary so agents can inspect the CLI without reading repository docs.

```bash
cap schema --json                  # Command names, args, defaults, mutating marker, output models
cap concepts --json                # Compact Capstone domain ontology
cap workflows list --json          # Workflow index for common agent tasks
cap workflows show inspect-model --json
cap meta lookups list --json       # Cross-domain lookup metadata
cap version --json                 # CLI/runtime/install context, plus the server's release and commit
cap update check --json            # Explicit update availability check; no install is performed
```

`cap update check --json` uses `CAPSTONE_CLI_RELEASE_MANIFEST_URL` or `--manifest-url` when provided, otherwise it checks GitHub Releases metadata.

---

## Schema-Derived Command Surface

`cap schema --json` is the authoritative argument-level contract. This table is
a compact prefix map refreshed from schema output during documentation updates so
public users and agents can see the implemented command families without source
access. Use the action-first sections below when choosing a workflow; use this
map when checking whether a command family exists.

| Prefix | Commands |
|--------|----------|
| `auth` | `doctor`, `languages`, `login`, `logout`, `switch-tenant`, `tenants`, `whoami` |
| `auth apikey` | `create`, `list`, `prune`, `rotate`, `delete` |
| `config` | `get`, `list`, `set`, `show`, `unset` |
| `data` | `availability` |
| `data bulk-validation` | `preview`, `validate` |
| `data change-requests` | `create`, `delete`, `get`, `list`, `save`, `validate` |
| `data changes` | `list` |
| `data data-lock` | `lock`, `unlock` |
| `data input-values` | `create`, `download-excel`, `get`, `history`, `list`, `save`, `upload-excel`, `upload-status`, `validate` |
| `data input-values attachments` | `download`, `upload` |
| `data integration` | `log`, `status` |
| `data lookups` | `get` |
| `data my-work` | `list` |
| `data narrative-values` | `get`, `get-by-context`, `get-by-metric-context`, `history`, `list`, `save`, `submit`, `use-ai-version`, `validate` |
| `data recalculation` | `status`, `wait` |
| `data narrative-aggregation` | `status`, `wait`, `log`, `download-excel` |
| `data time-periods` | `diagnose`, `list` |
| `masterdata data-sources` | `create`, `delete`, `download-excel`, `get`, `list`, `save`, `upload-excel` |
| `masterdata discipline-attribute-types` | `create`, `delete`, `download-excel`, `get`, `list`, `save`, `upload-excel` |
| `masterdata disciplines` | `create`, `delete`, `download-excel`, `get`, `list`, `move`, `save`, `upload-excel`, `upload-status` |
| `masterdata framework-attribute-types` | `create`, `delete`, `download-excel`, `get`, `list`, `save`, `upload-excel` |
| `masterdata frameworks` | `create`, `delete`, `download-excel`, `get`, `list`, `move`, `save`, `upload-excel`, `upload-status` |
| `masterdata org-node-attribute-types` | `create`, `delete`, `download-excel`, `get`, `list`, `save`, `upload-excel` |
| `masterdata org-nodes` | `create`, `delete`, `download-excel`, `get`, `list`, `move`, `save`, `upload-excel`, `upload-status` |
| `masterdata units` | `create`, `delete`, `download-excel`, `get`, `list`, `save`, `upload-excel` |
| `meta lookups` | `get`, `list` |
| `model calculation-overrides` | `copy`, `download-excel`, `get`, `list`, `save`, `upload-excel` |
| `model calculations` | `create`, `delete`, `download-excel`, `get`, `get-bulk`, `impact`, `lint`, `list`, `sample`, `save`, `upload-excel`, `upload-status` |
| `model disciplines` | `list` |
| `model formula-validation` | `validate` |
| `model frameworks` | `list` |
| `model input-overrides` | `copy`, `download-excel`, `get`, `list`, `save`, `upload-excel` |
| `model inputs` | `create`, `delete`, `download-excel`, `get`, `get-bulk`, `impact`, `lint`, `list`, `sample`, `save`, `upload-excel`, `upload-status` |
| `model lookups` | `get`, `list` |
| `model metric-attribute-types` | `create`, `delete`, `download-excel`, `get`, `list`, `save`, `upload-excel` |
| `model metric-framework-nodes` | `copy`, `download-excel`, `list`, `save`, `upload-excel` |
| `model metric-org-node-exclusions` | `copy`, `download-excel`, `list`, `save`, `upload-excel` |
| `model metrics` | `delete-eval`, `delete-status`, `explain`, `get`, `graph`, `list` |
| `model narrative-attribute-types` | `create`, `delete`, `download-excel`, `get`, `get-all`, `list`, `lookup`, `save`, `upload-excel` |
| `model narrative-org-node-exclusions` | `copy`, `download-excel`, `list`, `save`, `upload-excel` |
| `model narrative-overrides` | `copy`, `create`, `download-excel`, `get`, `list`, `save`, `upload-excel` |
| `model narratives` | `ai-status`, `create`, `delete`, `delete-preview`, `delete-start`, `delete-status`, `distinct-values`, `download-excel`, `get`, `lint`, `list`, `lookup`, `regenerate-ai`, `save`, `upload-excel`, `upload-status` |
| `model org-nodes` | `list` |
| `notifications delivery-log` | `list`, `download-excel` |
| `notifications rules` | `create`, `delete`, `download-excel`, `get`, `lint`, `list`, `recipients`, `runs`, `save`, `upload-excel` |
| `notifications templates` | `create`, `delete`, `download-excel`, `get`, `lint`, `list`, `save`, `tokens`, `upload-excel` |
| `perf` | `memory-throughput` |
| `reporting computed-values` | `audit`, `download-document`, `download-excel`, `list`, `query` |
| `reporting completion` | `follow-ups` |
| `reporting dashboards` | `download-document`, `get-data`, `get-insights`, `header` |
| `reporting widgets` | `gauge`, `get-data`, `info-card`, `pie-chart`, `table`, `text-block`, `textblock`, `xy-chart` |
| `root` | `concepts`, `schema`, `status`, `version` |
| `security users` | `download-excel`, `get`, `save`, `upload-excel` |
| `system configuration-history` | `list`, `download-excel` |
| `system tenants` | `ai-config get`, `ai-config models`, `ai-config remove-key`, `ai-config set`, `ai-config test`, `ai-config usage`, `bootstrap-local`, `create`, `delete`, `fiscal-config update`, `get`, `list`, `sample`, `save`, `schema` |
| `templates capture-templates` | `create`, `delete`, `download-excel`, `get`, `lint`, `list`, `resolve-content`, `sample`, `save`, `schema`, `upload-excel` |
| `templates dashboard-templates` | `audit`, `create`, `delete`, `download-excel`, `get`, `lint`, `list`, `rename`, `sample`, `save`, `schema`, `upload-excel` |
| `templates lookups` | `get` |
| `templates org-node-templates` | `create`, `delete`, `download-excel`, `get`, `lint`, `list`, `sample`, `save`, `schema`, `upload-excel` |
| `templates report-templates` | `create`, `delete`, `download-excel`, `get`, `lint`, `list`, `resolve-content`, `sample`, `save`, `schema`, `upload-excel` |
| `templates widget-templates` | `create`, `delete`, `download-excel`, `get`, `get-bulk`, `lint`, `list`, `preview`, `resolve-content`, `sample`, `save`, `schema`, `upload-excel` |
| `update` | `check` |
| `workflows` | `list`, `show` |

The three override `list` commands page on the server: `--limit` and `--offset` pick the page and `pagination.total` counts every match. `--org-nodes` and `--discipline-nodes` narrow the list (disciplines match exactly, not their sub-disciplines); with no `--org-nodes`, every org node's overrides are listed, each row with its `orgNode`. Overrides of a metric excluded at an org node are listed too. `copy` without `--ids` copies every override at the source org node.

---

## Discovery Commands

Commands for exploring and querying data.

### List All Items

```bash
cap <domain> <entity> list [--json]
```

| Entity | Command | Notes |
|--------|---------|-------|
| Metrics (all) | `cap model metrics list [--type input\|calculation] [--discipline-nodes <id>] [--search "<name>"]` | Includes inputs + calculations; output includes `friendlyName`; use `--rich` for formulas and aggregation metadata. `--type` (`-t`) takes `input`, `calculation` (or `calc`) or `all`; any other value also lists every metric. The CLI fetches every matching metric, keeps only the editable metric rows, then filters and pages in the CLI: `--search` (`-s`) keeps names containing the text (any case), `--limit` (`-l`, default 50) and `--offset` (`-o`) page the result, and `pagination.total` counts every match. `--fields` (`-f`) keeps only the named fields in `--json` output, e.g. `--fields id,name,metricType` |
| Inputs | `cap model inputs list` | Input metrics only; output includes `friendlyName`; JSON rows carry `discipline` (leaf name) and `disciplinePath` (full path) |
| Calculations | `cap model calculations list` | Calculated metrics only; output includes `friendlyName`; JSON rows carry `discipline` (leaf name) and `disciplinePath` (full path) |
| Narrative Definitions | `cap model narratives list` | Text narrative definitions |
| Narrative Attribute Types | `cap model narrative-attribute-types list` | Custom narrative attributes |
| Narrative Overrides | `cap model narrative-overrides list` | Org-node narrative customizations |
| Narrative Exclusions | `cap model narrative-org-node-exclusions list --org-nodes <id> [--excluded-only]` | Narratives included or excluded at one org node; `--excluded-only` lists only the excluded ones; JSON `counts` and the footer give both totals (`all`, `excluded`) |
| Metric Exclusions | `cap model metric-org-node-exclusions list --org-nodes <id> [--excluded-only]` | Metrics included or excluded at the org node(s); `--excluded-only` (exactly one org node) lists only the excluded ones; JSON `counts` and the footer give both totals (`all`, `excluded`) |
| Metric Attribute Types | `cap model metric-attribute-types list` | Custom metric attributes |
| Metric Framework Nodes | `cap model metric-framework-nodes list [--framework-nodes <id>] [--search "<name>"] [--linked-only]` | One page of metrics with `isSelected` = linked to the framework node(s), or to any framework node when none is given; `--search` matches names on the server; `--metric-type` (`-t`) takes `0` (Input) or `1` (Calculation); `--discipline-nodes` narrows to disciplines; `--limit` (`-l`, default 100) and `--offset` (`-o`) pick the page; `--linked-only` lists only the linked metrics; the footer and `pagination.total` give the real total, and JSON `counts` gives both totals (`all`, `linked`); rows carry `disciplineName` and `disciplinePath` |
| Model Org Nodes | `cap model org-nodes list` | Model exploration alias for org structure |
| Model Disciplines | `cap model disciplines list` | Model exploration alias for discipline tree; lists only disciplines you hold a View or Edit grant on, or all with All Data (View) or All Data (Edit) |
| Model Frameworks | `cap model frameworks list` | Model exploration alias for framework tree |
| Org Nodes | `cap masterdata org-nodes list` | Hierarchical tree |
| Disciplines | `cap masterdata disciplines list` | Metric categories (tree); lists only disciplines you hold a View or Edit grant on, or all with All Data (View) or All Data (Edit). See [Creating And Deleting Disciplines](#creating-and-deleting-disciplines) |
| Frameworks | `cap masterdata frameworks list` | Reporting standards (tree) |
| Units | `cap masterdata units list` | Units of measure |
| Data Sources | `cap masterdata data-sources list` | External integrations |
| Discipline Attribute Types | `cap masterdata discipline-attribute-types list` | Custom discipline attributes |
| Framework Attribute Types | `cap masterdata framework-attribute-types list` | Custom framework attributes |
| OrgNode Attribute Types | `cap masterdata org-node-attribute-types list` | Custom org node attributes |
| Capture Templates | `cap templates capture-templates list` | Data entry forms |
| Report Templates | `cap templates report-templates list` | Report layouts |
| Widget Templates | `cap templates widget-templates list` | Dashboard widget configs |
| Dashboard Templates | `cap templates dashboard-templates list` | Dashboard layouts |
| Org Node Templates | `cap templates org-node-templates list` | Alternate org views |
| Input Values | `cap data input-values list --template <id> --data-interval week --periods "..."` | Requires template + data-interval; `--periods` or `--date-from`/`--date-to` narrow it |
| Narrative Values | `cap data narrative-values list --capture-interval quarter --periods "..." [--org-nodes <ids>] [--discipline-nodes <ids>] [--framework-nodes <ids>]` | Text capture/validation rows; the filters take comma-separated ids |
| Change Requests | `cap data change-requests list --search "<metric, person or CR number>"` | Governed input and narrative edit requests; `--view waiting-on-me --counts` for what waits for you |
| My Work | `cap data my-work list` | Sheets waiting for you in the capture, validation and approval galleries |
| Data Locks | `cap data data-lock lock --data-interval quarter --periods "Q1 FY 25" --org-nodes <id> --discipline-nodes <id> --description "Q1 close"` | Lock/unlock scoped data periods |

> Template `list` commands return every template by default (up to 1000); `--limit` and `--offset` page on the server, and `--search` (widget and dashboard templates) filters names on the server. `--name` keeps only the exact name, ignoring case.

### Get Single Item

```bash
cap <domain> <entity> get <id> [--json]
```

`cap masterdata org-nodes get <id> --json` returns selected attribute values by default. Add `--include-values` only when you need the full available value lists for each attribute type.

Attribute type `get --json` prints `values` as `{ "id", "name" }` objects, the shape `save` takes, so the output can
be edited and saved back. `list --json` prints `values` as one comma-separated text and the objects in
`valueDetails`. Use the value ids for org-node-template attribute filters:

```bash
cap masterdata org-node-attribute-types get <attribute-type-id> --json
cap masterdata org-node-attribute-types list --json
```

The five attribute type `list` commands (org node, discipline, framework, metric, narrative) page and search on the
server: `--search` (`-s`) keeps the types whose name contains the text, `--limit` (`-l`, 1–1000, default 100) and
`--offset` (`-o`) pick the page, and the footer and `pagination.total` count every match. `--search` matches names
only; to find a type by one of its values, list without `--search` and read `values`.

### Listing Tree Nodes

The server sends the whole tree you may see, and the CLI narrows it. That applies to `masterdata org-nodes list`,
`masterdata disciplines list`, `masterdata frameworks list` and the `model org-nodes|disciplines|frameworks list`
aliases.

```bash
cap masterdata org-nodes list --json                          # every org node you may see
cap masterdata org-nodes list --parent <region-id> --json      # that node and everything under it
cap masterdata frameworks list --search "GRI 303" --json       # name, description or path contains the text
cap masterdata disciplines list --limit 50 --offset 50 --json  # second page of 50
```

- `--parent` (`-p`) keeps the node itself and its whole branch. An id that is not in the tree fails with `NOT_FOUND`.
- `--search` (`-s`) is case-insensitive and matches the name, the description or the path. A region's name therefore
  also finds the nodes under it.
- With no `--limit`, every match is returned. `--limit` (`-l`, 1–1000) and `--offset` (`-o`) page the matches.
  `pagination.total` and the footer always count every match.
- `masterdata org-nodes list --template <org-node-template-id>` lists the nodes an org node template projects.
  `--search` and paging work the same way; `--parent` is not supported with `--template`.

Row shape: [Output Formats](./output-formats.md#tree-list-output-hierarchical-entities).

```bash
cap model metric-attribute-types list --search param --limit 20 --offset 20 --json
```

**Example:**
```bash
cap model metrics get <id> --json
```

### Metric Formula Exploration

Use these commands when diagnosing a model or preparing AI analysis over calculations.

```bash
# Find metrics with formula and aggregation metadata
cap model metrics list --search "Sample Metric" --rich --json

# Explain one metric's direct and transitive dependencies/dependents
cap model metrics explain <metric-id> --max-depth 3 --json

# get and explain take an ID or an exact name; --name is for a name that starts
# with a dash or looks like a GUID
cap model metrics get --name "Sample Metric" --json
cap model metrics explain --name "Sample Metric" --json

# Build a graph from one or more roots (IDs or exact names, comma-separated)
cap model metrics graph --roots <metric-id>[,<metric-id>] --direction dependencies --json
cap model metrics graph --roots <metric-id> --direction both --max-depth 2 --json

# --root-name splits on commas and keeps only the last repeat: for a name that
# contains a comma, pass its ID in --roots instead
cap model metrics graph --root-name "Revenue" --json

# The whole formula graph
cap model metrics graph --all --json

# Validate a formula against a named calculation for circular dependency checks
cap model formula-validation validate "Total Revenue" --formula "[Revenue] + [Other Revenue]" --json

# Validate syntax/dependencies without a real calculation name
cap model formula-validation validate --formula "[Revenue] + [Other Revenue]" --json
```

`model metrics get` and rich list output include `friendlyName`, `metricType`,
`formula`, `calculationPhase`, `orgStructureAggregationMethod`, and
`timePeriodAggregationMethod`. Input and calculation `get`/`list` text output
shows a **Friendly Name** field when one is set; JSON payloads include
`friendlyName` for create/save round trips.
Formula validation lists each error under `Errors (N):` by its code (for example
`[FormulaUnknownMetric]`) with its line and column. It checks the formula text
only: an empty formula is valid there, while `calculations lint` and `save`
refuse it as `FormulaRequired`. It can omit the positional calculation name for syntax-only or
dependency validation; the CLI sends an internal collision-resistant sentinel
name so circular-dependency detection does not match a real metric. Formula
graph commands resolve both ID tokens and display-name tokens such as `[Sample
Metric]`.

### Input Impact and Lint

```bash
cap model inputs get <id> [--json]
cap model inputs impact <id> [--json]
cap model inputs lint (--file input.json | --id <id> | --all [--details]) [--json]
```

`lint` checks an input definition without saving it (`--id` lints a saved input as it is stored), with the codes the web editor and Excel upload use: errors are exactly what `save` would reject (exit code 2). Warnings and notes never block a save: a warning is a risk (values deleted or wrong, or a value let through unchecked), a note is worth knowing but harmless (for example a name close to an existing metric's) and prints as a `Note` line. `create` and `save` print the same warnings after saving. `--all` lints every input as it is stored; see [Lint every metric](#lint-every-metric---all).

Input codes worth knowing. `DataIntervalChangeDeletesValues` is a shared metric code that matters most for inputs; the other shared codes, such as `NameNotUnique`, `DataIntervalNotEnabled` and the site override codes, are the same as for calculations:

| Code | Severity | Means |
|---|---|---|
| `DataFeedNameRequired`, `DataFeedNameDuplicate` | error | Every data feed needs a name, unique within the input. |
| `DataFeedDataSourceRequired`, `DataFeedDataSourceUnknown` | error | A feed has no data source, or one that doesn't exist in the tenant. |
| `DataFeedOrgNodeUnknown` | error | A site in a feed's site list doesn't exist. |
| `DataIntervalChangeDeletesValues` | warning | The draft changes the data interval of an input that has values: the save deletes them (see `impact`). |
| `FixedValueSplitAcrossPeriods` | warning | Roll Down with time aggregation Sum or Last value: a yearly fixed value is split across months. Fixed values usually use Average. |
| `BandThresholdSplitAcrossPeriods` | warning | A range edge is a metric captured less often with time aggregation Sum, so each value is compared with a share of it. A limit usually uses Average. |
| `AutoValidateWithoutRequireValidation` | note | An Auto-validate range on an input that doesn't require validation does nothing. |
| `FutureValuesExist` | note | Allow future values is turned off but values for future periods exist; they stay. |

`impact` shows what a saved input holds and what uses it: values by status (locked, approved, pending, future), calculated values, sites with values, the period range, the calculations, limits and unit conversions that use it, and the sites that override it. Run it before changing an input's data interval: that change deletes every one of these values. After such a save, `save` and `create` print what was deleted ("Data interval Month → Quarter deleted … values"; with `--json`, a `notice` field).

`get` includes the input's org-node overrides in full (`input.siteOverrides` with `--json`; a `Site overrides: N` table otherwise), so `get --json` → edit → `save --file` keeps them: a `siteOverrides` list is saved as the full set, and an absent or `null` field leaves the stored overrides as they are. See [Model Building](./model-building.md#org-node-overrides-inputs-and-calculations) for the row shape.

### Calculation Impact and Lint

```bash
cap model calculations get <id> [--json]
cap model calculations impact <id> [--json]
cap model calculations lint (--file calculation.json | --id <id> | --all [--details]) [--json]
```

`lint` checks a calculation without saving it, with the codes the web editor and Excel upload use. The file is the same payload as `save` (or the output of `get --json`); the formula may use metric names or the stored ids. `--id` lints a saved calculation as it is stored. Errors are exactly what `save` would reject (exit code 2): the formula's own errors (`FormulaRequired`, `FormulaSyntax`, `FormulaUnknownMetric`, `FormulaUnknownFunction`, `FormulaFuturePeriod`, `FormulaCircular`, each with its line and column except an empty formula's `FormulaRequired`; a circular formula is placed on the reference that closes the cycle), `CalculationPhaseRequired`, a time and org aggregation when results add up (`TimeAggregationRequired`, `OrgAggregationRequired`), and the shared metric rules (name, unit, discipline, decimals 0 to 6, `DataIntervalNotEnabled`, ranges, site overrides). An Excel upload adds `FormulaUsesRefusedRow`: the formula uses a new row the same upload refused, so this row is refused too. Warnings never block a save:

| Code | Means |
|---|---|
| `PhaseDiffersFromSuggestion` | The formula's shape suggests the other phase, for example a ratio set to add up its results. The message gives the reason. |
| `BeforeOperandBlank` | The calculation adds up its results but uses a calculation worked out again from totals, or one that adds up at another interval: that operand is blank. |
| `BeforeInputLongerThanInterval` | The calculation adds up its results but uses an input captured less often with time aggregation Sum, Last value or None: the input is split, put in the last period or left blank before the formula runs. Average, Min and Max repeat the value, which is what a factor needs, so they don't warn. |
| `BeforeRollDownNotReported` | The calculation adds up its results with org aggregation Roll Down: reports show nothing for it. |
| `BeforeIntervalChangeMayLeaveStaleResults` | The data interval of a calculation that adds up its results is changed. A calculation run already in progress can leave old results behind: set the interval at creation, or check the quarter and year totals after the change. |

With `--json` the result carries `counts`: `references` (each metric the formula uses, with its `metricType`, `dataInterval`, `calculationPhase` and both aggregations), `suggestedPhase`, `suggestionReason` and `suggestionReasonCode`. `create` and `save` lint the draft first and print its warnings and notes after saving (`create --json` carries them as `warnings` and `notes`). When lint finds errors, `create` and `save` (of an input too) don't send the draft: they exit with code 2 and list the errors under `lintErrors`, each with its code and, for a formula, its line and column.

`get` includes the calculation's org-node overrides in full (`calculation.siteOverrides` with `--json`; a `Site overrides: N` table otherwise), so `get --json` → edit → `save --file` keeps them, as for inputs: a `siteOverrides` list is saved as the full set (`[]` deletes them all), and an absent or `null` field leaves the stored overrides as they are.

`impact` lists what uses a saved calculation (calculations, limits and unit conversions): they recalculate after it is saved. An id that is not a calculation is reported as not found (exit code 2).

### Lint every metric (`--all`)

`cap model calculations lint --all` and `cap model inputs lint --all` read every saved calculation (or input) and lint each one as it is stored, then print a summary: how many were linted, each code with how often it occurs and where, and the ones `save` would refuse (`Failing:`). `--details` also prints each report. With `--json` the summary is `{linted, withErrors, withWarnings, codes:[{code, severity, count, names}], failing:[{id, name, codes}], unread, reports}`; `unread` is left out when every one was read and linted, and `reports` comes only with `--details`. The exit code is 2 when any would be refused, and 6 when some could not be read or linted.

Use it as the phase audit: the `PhaseDiffersFromSuggestion` line names every calculation whose phase differs from what its formula suggests. Fixing them is an authoring decision; lint does not change anything.

### Get Multiple Items (Bulk)

```bash
cap templates widget-templates get-bulk -i <id1>,<id2>,<id3> [--json]
cap model inputs get-bulk --ids <id1>,<id2> --json
cap model calculations get-bulk --ids <id1>,<id2> --json
```

> IDs are passed as a **comma- or whitespace-separated list on one `--ids` (alias
> `-i`) flag**. ConsoleAppFramework last-wins on repeated flags, so
> `--ids <id1> --ids <id2>` returns only the last id. Positional arguments
> (`get-bulk <id1> <id2>`) are not accepted.

Retrieves multiple full entities in one CLI invocation. Returns partial results — valid entities are returned alongside errors for invalid or inaccessible IDs. Model `get-bulk` commands return the same editable DTOs as `get`, site overrides included, so automation can hydrate list results before analysis or save-round-tripping without spawning one process per entity.

By default `templates widget-templates get-bulk` returns compact widget summaries.
Add `--full` to return the full editable widget template DTOs — including nested
`valueSelectionConfig` — matching the `get` payload shape, so the output can be
edited and piped back to `save --file`:

```bash
cap templates widget-templates get-bulk -i <id1>,<id2> --full --json
```

**Supported entities:** `templates widget-templates`, `model inputs`, `model calculations`

### Identity For Excel Uploads

The CLI uses one canonical identity contract for Excel upload workflows, the same
one the web app Excel upload uses:

| Entity shape | Match key | Rule |
|--------------|-----------|------|
| Flat entities | Exact full name | Names are unique within the entity type. Leading/trailing whitespace is ignored and matching is case-sensitive. A matching full name updates the existing entity; no match creates a new entity. |
| Tree entities | Exact full path | Paths are unique for tree entities. Leading/trailing whitespace is ignored and matching is case-sensitive. A matching full path updates the existing node; no match creates a new node at that path. |

Do not use fuzzy matching, aliases, partial names, or tree-node short names for
upsert identity. Agents can inspect the `upsertIdentity` section from
`cap schema --json` before planning uploads. Its `surfaces` list has a single
`excel-upload` entry: bulk loading, backup/restore, and bulk edits all go through
`download-excel` / `upload-excel`. Create or update a single item with
`create --file` or `save --file`.

Every upload takes the workbook as a bare path (`-f` and `--file` work too):

```bash
cap masterdata units upload-excel units.xlsx --json
cap masterdata org-nodes upload-excel org-nodes.xlsx --json
cap masterdata disciplines upload-excel disciplines.xlsx --json
cap masterdata frameworks upload-excel frameworks.xlsx --json
cap model inputs upload-excel inputs.xlsx --json
cap model calculations upload-excel calculations.xlsx --json
cap templates widget-templates upload-excel widget-templates.xlsx --json
cap templates dashboard-templates upload-excel dashboard-templates.xlsx --json
```

An upload without `--timeout-seconds` waits as long as the CLI's request timeout (`cap config set timeout`, 30
seconds by default, up to 300). When the server takes longer, the CLI stops with exit code `5` and says how to
raise the timeout. The upload may still have been saved, so check before running it again. `widget-templates upload-excel` waits 300 seconds
(`--timeout-seconds`, greater than zero), because a whole tenant's workbook is checked and saved in one request. It
saves all its templates together or none at all; when it runs out of time, check whether they were saved, and run it
again with a longer `--timeout-seconds` if they were not.

### Moving Tree Nodes

`move` puts org nodes, disciplines or framework nodes, each with everything under it, under a new parent or at the
top level. The nodes move together in one save: if one is refused, none moves. A node listed under another listed
node moves with it.

```bash
cap masterdata org-nodes move --ids <id>,<id> --parent <new-parent-id> --json
cap masterdata disciplines move --ids <id> --top-level --json
cap masterdata frameworks move --ids <id> --parent <new-parent-id>
```

Give exactly one of `--parent` and `--top-level`. A refused move exits non-zero with the reason, for example
`HTTP 422 A tree node cannot be moved under itself or one of its descendants.` or a 409 when the new parent already
has a node with that name. Moving a site recalculates totals and narrative roll-ups for the whole workspace, and
everyone with access to the new parent gets access to the moved sites. Moving a discipline works the same way for
access. Access already given on the moved nodes stays.

### Creating And Deleting Disciplines

Every input, calculation and narrative needs a discipline, so build the discipline tree before the metrics. Create one
discipline per call; `path` is the parent's path and the name joined with `->`:

```bash
cat > water.json <<'EOF'
{
  "name": "Water",
  "description": "Water withdrawal, use and discharge",
  "parent": { "id": "<environmental-discipline-id>" },
  "path": "Environmental->Water"
}
EOF
cap masterdata disciplines create --file water.json --json
```

Leave out `parent` for a top-level discipline (`"path": "Water"`). To change a discipline, edit its `get --json`
output and pass it to `save`: it prints every field `save` takes, `parent` as `{ "id", "name" }` included. Optional fields are `icon`, `backgroundColor` (a
palette colour or a hex such as `#064181`) and `attributeValues` (see below). Names must be unique under their parent.

- **Names can't contain `<`, `>`, `;`, tabs or line breaks.** This holds for every name in Capstone. Workbooks use
  `;` to separate values in one cell, and `->` (refused through its `>`) joins names into a path. `create`, `save` and
  `upload-excel` refuse such a name with "Name can't contain <, >, ;, tabs or line breaks." Write "and" or a comma instead of `;`;
  `|` is allowed. `move` does not check names.

- **A body without an `id` whose `path` already exists updates that discipline**, it does not add a second one. The
  same goes for Excel uploads, which match rows on Path: a changed path adds a new discipline and keeps the old one,
  and an upload never deletes. Rename or move with `save` and `move` instead.
- **Delete** (`cap masterdata disciplines delete <id>`, needs Master Data Delete) removes the discipline and every
  discipline under it. While anything in that branch is still used, the API answers `409`, nothing is deleted, and the
  CLI prints every use under `uses:`: inputs, calculations, narratives, widget, dashboard, capture or report
  templates (including templates filed under it) and notification rules. Move or delete those first.
- **Deleting a discipline removes every user's and API key's data grants on it.** Check who still needs access before
  you delete.

### Deleting A Framework Item

`cap masterdata frameworks delete <id>` deletes the framework item and every item under it. It is refused while
anything uses an item in that branch: a linked input, calculation or narrative, a capture or report template that
lists it or picks it as its default, or a widget template that filters on it. Nothing is deleted or unlinked; the API
answers `409`, and the CLI prints every use under `uses:` (the item, the kind of record, and that record's name).
Remove those uses, then delete again. The command takes one id; an id that does not exist still reports success, as if
it had been deleted. See the [Build a Framework recipe](../recipes/configuration/build-framework.md).

### Clearing A Tree-Node Attribute

Org nodes, disciplines and frameworks keep an attribute value until you clear it:

- **Save or create:** send the attribute with nothing selected. Key the entry by
  `id` or by `attributeTypeId`, the field `get --json` prints. An entry with
  neither is refused before anything is sent.

  ```json
  "attributeValues": [{ "attributeTypeId": "<attribute-type-id>", "selectedValues": [] }]
  ```

- **Attributes you leave out** of `attributeValues` keep their values, so
  `"attributeValues": []` changes nothing.
- **Excel upload:** a blank attribute cell clears that row's value. A workbook
  without the attribute column keeps every value. An invalid value is reported as
  an upload error, and the row keeps its stored value.

An attribute type cannot be deleted, and a save or Excel upload cannot drop one
of its values, while records still use it. The API answers `409` with a summary
that counts the uses per kind, and the CLI prints every use under `uses:` (the
value or type, the kind of record, and that record's name or path). Clear those
first.

### Backup and Restore

Back up and restore a tenant's model configuration (masterdata, model, templates) with the same
Excel download and upload the web app uses. There is no separate CLI export format. Excel files
reference other entities by name, not by id, so a backup restores into the same tenant or into
another one. Captured values use their own capture-template workflow.

```bash
cap workflows show backup-restore --json
```

See [Backup and Restore Recipe](../recipes/data-management/backup-restore.md) for
the download commands and the upload order.

### Discover Time Periods

```bash
cap data time-periods list --data-interval <type> [--json]
cap data time-periods diagnose <yyyy-MM-dd> --data-interval <type> [--org-nodes "<id>[,<id>]"] [--dashboard-template <id>] [--strict-selectable-periods] [--json]
cap data availability [--data-interval <type>] [--org-nodes "<id>[,<id>]"] [--json]
cap data availability --data-interval month --dashboard-template <id> [--org-node-template <id|physical>] [--org-nodes "<id>"] [--json]
```

`data availability` finds the earliest and latest date with data and lists every period of the interval between
them. Its flags:

| Flag | Description | Default |
|------|-------------|---------|
| `--data-interval <type>` | `day`, `week`, `month`, `quarter` or `year` | `month` |
| `--org-nodes "<ids>"` | Comma-separated org node IDs to check | No org node filter |
| `--dashboard-template <id>` | Check only the metrics of this dashboard template | Every metric |
| `--org-node-template <id\|physical>` | Org structure, for a dashboard that lets viewers switch it; omit it for the dashboard's default | Dashboard default |
| `--json` | JSON output | No |

Text output prints the tenant, the scope the metrics were resolved from, the
number of metrics and org nodes checked, the interval, the date range, and a
table of the periods from the first to the last (Name, Start, End, Type). A period between them
is listed even when it holds no data. With no data it prints `No data found for the specified criteria.`
Take the `--periods` values for reporting commands from `time-periods list`.
See [Output Formats](./output-formats.md#computed-values-and-data-availability-output)
for the text and JSON shapes.

| Type | Command |
|------|---------|
| Monthly | `cap data time-periods list --data-interval month` |
| Quarterly | `cap data time-periods list --data-interval quarter` |
| Yearly | `cap data time-periods list --data-interval year` |
| Weekly | `cap data time-periods list --data-interval week` |
| Daily | `cap data time-periods list --data-interval day` |

`time-periods list --json` returns an array of selectable
`TimePeriodTreeNodeDto` items with `name`, `startDate`, `endDate`, and
`timePeriodType`. Text output also prints the selectable range for the tenant.
Use `time-periods diagnose --json` for machine-readable range diagnostics:
`reportingSelectable`, `selectableRange`, `selectablePeriod`,
`nearestSelectablePeriods`, `mismatchReason`, and `seedValidity`. When a date is
outside the selectable range, widen the tenant's range before using that
`startDate` in strict seed loads: periods run from the tenant's First Year to the
end of its Last Year (or, without one, of the fiscal year after the current one),
so lower First Year or raise Last Year (`cap system tenants save`).

### Lookup Enums

```bash
cap meta lookups list --json
cap meta lookups get <name> [--domain model|data|templates|meta] --json
cap <domain> lookups get <name> [--json]
```

| Domain | Available Lookups |
|--------|-------------------|
| `model` | `metric-types`, `time-period-types`, `time-period-aggregation-methods`, `org-structure-aggregation-methods`, `calculation-phases` |
| `templates` | `widget-sizes`, `widget-types`, `data-grouping-types`, `data-range-modes`, `metric-selection-modes`, `metric-partitioning-modes`, `partitioning-rank-modes`, `time-period-aggregation-methods`, `org-node-row-selection-modes`, `org-node-template-types`, `org-node-template-visibility-modes`, `pie-chart-types`, `xy-chart-data-item-types` |
| `data` | `approval-rules`, `change-request-reasons`, `change-request-status-types`, `change-request-validation-levels` |
| `meta` | `color-tokens` |

`time-period-aggregation-methods` differs by domain: `templates` lists a widget's period totals, By metric (6) included; `model` lists a metric's, without it.

`model lookups get time-period-types` and `templates lookups get data-intervals`
return only the current tenant's enabled reporting periods, not every interval.

Use `meta lookups` when building scripts or agents that need one discovery
surface for all enum/reference values. The domain-specific commands remain
available for direct lookup calls.

`cap meta lookups get color-tokens --json` is offline and does not require API
configuration. Use it to discover the shared dashboard/widget color registry,
deprecated legacy tokens, and aliases. Template `schema --json` color fields
list the 22 canonical non-deprecated token names in `values[]`.

Some widget-template enum sets are schema-owned rather than standalone lookup
endpoints. For Pie/Donut center, legend-value, slice-label, shape (`pieShape`) and Other-slice (`otherSliceMode`) modes, read
`cap templates widget-templates schema --widget-type pie --json` and inspect
`.fieldLookups[]` for `widgetTemplate.centerMode`,
`widgetTemplate.legendValueMode`, `widgetTemplate.sliceLabelMode`,
`widgetTemplate.pieShape` and `widgetTemplate.otherSliceMode`.

### Reporting Commands

Computed values, dashboards, and widgets. `--periods` is required for live data, except on `computed-values query` and `computed-values audit`, which can take the last `--period-count` periods of the tenant's calendar instead (those can lie in the future and hold no values; pick named periods from `cap data availability` when you need data). `--data-interval` is the request grain: `day`, `week`, `month`, `quarter` or `year`; dashboards and widgets also take `match-selected` (`computed-values` does not). Period names are resolved preferring that grain, then other types (`month` + `FY 26` works). Omit `--data-interval` on dashboards to use `defaultDataInterval`, else match-selected. Typed widget commands omit `--data-interval` to use a following widget's default interval, else match selected periods. A widget that fixes its interval ignores the request interval; a following widget's interval is only the default.

```bash
# Computed values (via report template filter lens)
cap reporting computed-values list --template <report-template-id> --data-interval day --periods "2026-01-20" [--json]

# Same report on another org structure (an org node template ID, or physical)
cap reporting computed-values list --template <report-template-id> --org-node-template <org-node-template-id> --data-interval month --periods "Jan 2025" --json

# The report narrowed to some of its metrics, as the report's Metrics chip does (also on download-excel and download-document)
cap reporting computed-values list --template <report-template-id> --data-interval month --periods "Jan 2025" --metrics <metric-id>[,<metric-id>] --json

# Framework-grouped report template, optionally narrowed to a framework node
cap reporting computed-values list --template <framework-report-template-id> --framework-nodes <framework-node-id> --data-interval year --periods "FY 26" --json

# Computed values (ad-hoc metric query, no saved report template required).
# With --org-nodes, rows are grouped by org node and the table's Org Node column shows each row's org node path.
cap reporting computed-values query --metrics <metric-id>[,<metric-id>] --data-interval month --period-count 3 --include-metric-details --json

# Computed values audit for post-build verification and CI smoke checks
cap reporting computed-values audit --metrics <metric-id>[,<metric-id>] --data-interval month --periods "Jan 2025" --target-model-version <version> --strict --json

# The report view as PDF or Word
cap reporting computed-values download-document --template <report-template-id> --data-interval month --periods "Oct 2025,Nov 2025" [--org-nodes <id>] [--format pdf|word] [-o report.pdf]
```

`download-document` refuses a report too large to build in time with HTTP 400 and a message saying what to narrow, for example `Failed to download document: HTTP 400 This report prints more than 50,000 rows with its calculations expanded, too many for a PDF. Download it as Word or Excel, or choose fewer sites or filters.` The default limits are 50,000 printed rows or 650,000 cells for PDF, and 150,000 rows or 2,000,000 cells for Word. Printed rows include every expanded calculation child and group heading, so they can far exceed the grid's row count. Choose fewer `--org-nodes`, fewer periods or a coarser interval. `download-excel` builds the same rows and has Word's limits (150,000 rows, 2,000,000 cells) plus Excel's own 16,384 columns; a PDF too large is refused with advice to download Word or Excel instead.

`list`, `download-excel` and `download-document` read through a saved report
template. `query` and `audit` take metric IDs and need no template.

A report template set to show only rows off target (`showOnlyOffTarget`) lists and downloads only the rows with a
value its ranges colour Watch or Bad; `list` then ends with `Showing only rows off target (N all clear not shown).`
(a `warnings` entry with `--json`, where `offTargetApplied` and `offTargetHiddenCount` are also set). With the
template's conditional formatting off it shows every row and says `Off target needs Conditional Formatting; showing
every row.` A scope with more values than the server checks at once is refused with HTTP 400 and the message
`Too many values to check for rows off target (…). Pick fewer sites or periods.`

**`computed-values list`, `download-excel` and `download-document`**

| Flag | Description | Required / default |
|------|-------------|--------------------|
| `--template <id>` | Report template ID (GUID) whose filters determine the metrics, rows and columns | Yes |
| `--data-interval <interval>` | `day`, `week`, `month`, `quarter` or `year` | Yes |
| `--periods "<names>"` | Comma-separated period names; the command refuses to run without it | Yes |
| `--org-nodes "<ids>"` | Comma-separated org node IDs; each is that org node only, not the org nodes below it | No |
| `--org-node-template <id\|physical>` | Org structure to run on: an org node template ID or `physical`. Omit it for the template's default structure | No |
| `--discipline-nodes "<ids>"` | Narrow the report template discipline scope | No |
| `--framework-nodes "<ids>"` | Narrow the report template framework scope; framework-grouped reports render metrics under framework paths | No |
| `--metric-types "<types>"` | `input`, `calculation`, `narrative` (comma-separated): the template's row types to show. A type you leave out is hidden, so `input,calculation` shows no comments and `narrative` shows only comments. Left out, every row type of the template shows | No |
| `--metrics "<ids>"` | Only these metrics of the report: their rows, or their columns when the report shows metrics in columns. IDs the report does not hold are ignored, and narrative rows are left out while it is set. Omit it for every metric | No |
| `--skip <n>` | `list` only. Rows to skip; `--offset` is an alias and wins when both are given | `0` |
| `--take <n>` | `list` only. Rows per page, 1 to 1000; `--limit` is an alias and wins when both are given | `500` |
| `--format pdf\|word` | `download-document` only. Document format | `pdf` |
| `-o, --output <path>` | Downloads only. File to write | `ComputedValues.xlsx` (`download-excel`), `ComputedValues.pdf` or `ComputedValues.docx` (`download-document`), in the current directory |
| `--json` | `list`: the full nested response. Downloads: `{"filePath", "fileSize"}` instead of `Downloaded to <path> (<n> bytes)` | No |

**`computed-values query` and `audit`**

| Flag | Description | Required / default |
|------|-------------|--------------------|
| `--metrics "<ids>"` | Comma-separated metric IDs (GUIDs), at least one | Yes |
| `--data-interval <interval>` | `day`, `week`, `month`, `quarter` or `year` | `month` |
| `--periods "<names>"` | Comma-separated period names. Omit it to take the last `--period-count` periods of the tenant's calendar, which can lie in the future | No |
| `--period-type <interval>` | Interval used to resolve the `--periods` names or the `--period-count` recent periods: `day`, `week`, `month`, `quarter` or `year` | `--data-interval` |
| `--period-count <n>` | How many of the calendar's last periods to take when `--periods` is omitted | `4` |
| `--org-nodes "<ids>"` | Comma-separated org node IDs; each is that org node only. `query` groups the rows by org node whenever it is set; `audit` does when it names more than one | No |
| `--org-node-template <id\|physical>` | Org structure to run on: an org node template ID or `physical`. Omit it for the physical structure | No |
| `--include-metric-details` | Add each metric's formula and aggregation methods (`metricDetails`); fails when a metric cannot be found | No |
| `--target-model-version <n>` | `audit` only. Model version that must be calculated and persisted before the values are trusted | No |
| `--current` | `audit` only. Use the current model version as the target. Not with `--target-model-version` | No |
| `--strict` | `audit` only. Exit `6` when the audit has findings | No |
| `--json` | Full JSON response | No |

Output for `list` and `audit` (text and `--json`) is described in
[Output Formats](./output-formats.md#computed-values-and-data-availability-output).
`query` prints the same value table as `list`, preceded by a Metric Details
table (ID, Name, Type, Formula) with `--include-metric-details`, and ends with
`<n> value(s) found`.

`--org-nodes`, `--discipline-nodes` and `--framework-nodes` are held inside the
template's Limit to lists (`orgNodes`, `disciplines`, `frameworks`), or inside
its default picks when the template fixes that filter. Picks outside are
dropped, and no rows return when none remain. Omit them to use the template's default picks (`defaultOrgNodes`, else
`orgNodes`, and so on). `data input-values list` follows the same rule.
There is no All sites switch: unlike the web viewer's All sites, omitting
`--org-nodes` means the template's default sites. To read every site in the
limit, pass their IDs. The template's `orgNodeAttributeFilters` then apply to
the org nodes sent (see the report template fields below).

When the template places grouping levels on columns, each table row of `list`
takes its org node, discipline and framework from the column's group, and the
table adds a Discipline or Framework column for those levels. With Site on
columns, a **Row Group** column keeps the row's own (innermost) grouping level,
such as its discipline. Cells that do not apply (`isNotApplicable`, shown as
n/a in the web grid) are layout padding and print no row. A narrative row prints
one row per column group it applies in, with the narrative name under Metric.
`data input-values list` prints the same way. `--json` returns the full
response, including `columnGroups` (the column-group tuples that each column's
`groupIndex` points into), per-period `narrativeValue` (no level on columns) or
`narrativeColumns` (one cell per `columnGroups` entry), and `isNotApplicable`
on cells that do not apply. `isFutureClosed: true` marks an empty cell for a
period after today on an input whose `allowFutureValues` is `false`: the web
grid shows it read-only and it never counts as pending.

Both `--json` responses also carry `orgNodes` (org node id → name for the
sites on the page). `data input-values list --json` adds `users`
(user id → display name), `validationLevels` (id → `name`, `rule`) and
`lockOperations` (id → `description`, `byId`, `date`), and on each value cell
`lastChangeById` and `lastChangeDate` (a data feed saves as the empty GUID),
`lastValidation` (`levelId`, `byId`, `date`, `approved`, and
`rejectionReason` on a rejection), `awaiting` (`levelId`, `approved`,
`required`, only while In Progress), `lockOperationId` and
`latestAttachmentDate`. Narrative cells (`narrativeValue`, `narrativeColumns`)
carry the same fields. Each field is left out when the API does not send it.

`--org-node-template` on `list`, `download-excel` and `download-document` must name one of the
report template's allowed org structures; anything else returns no rows. A
template that fixes its org structure (`showOrgNodeTemplateFilter` false)
allows only its default structure. Org node IDs belong to one structure, so
`--org-nodes` must name nodes of the chosen structure; IDs from another
structure are dropped, and no rows return when none remain.

`templates org-node-templates delete` fails with 409 while anything uses the
structure: a report template, dashboard template or table widget template that
opens on it or lets viewers switch to it, or any setup on one of its generated
org nodes (overrides, exclusions, a dashboard default site, a notification
rule). The error lists every use and nothing is deleted. A delete that succeeds
also removes the org nodes the template generated and the values calculated on
them; the physical org nodes are not touched.

`computed-values audit --json` returns `ComputedValueAuditResult` with
`passed`, `summary`, `modelState` (only with `--current` or
`--target-model-version`), `findings`, and `missingMetricIds`. Findings are
`STALE_MODEL_STATE` (the target model version has not settled), `NO_DATA_ROWS`,
`NO_VALUES` (data rows, but every value is null) and `MISSING_METRICS`
(requested metrics missing from the response). Add `--strict` when CI should
receive exit code `6` for audit findings while still getting the JSON body;
without it the audit exits `0` whatever it finds.

```bash
# Widget data (type-specific — returns typed JSON for rendering)
# --data-interval is optional: without it a widget that follows the dashboard reads at its own default interval
# (else the finest period type in --periods), and a widget that fixes its interval always reads at its own.
cap reporting widgets info-card <widget-template-id> --org-nodes <id> --data-interval month --periods "Jan 2025" [--json]
cap reporting widgets pie-chart <widget-template-id> --org-nodes <id> --data-interval month --periods "FY 26" [--json]
# A series on a rating prints each value as its entry, as the row's listValueDisplay says ("Jan 2026: Major (4)").
cap reporting widgets xy-chart <widget-template-id> --org-nodes <id> --data-interval match-selected --periods "FY 26" [--json]
# A bridge bar that follows the dashboard's comparison site reads --compare-with (a site id), as a dashboard's Compare with
# sends it; omitted, it reads the bar's own site. Bars at the dashboard's site or fixed at a site ignore it.
cap reporting widgets xy-chart <widget-template-id> --org-nodes <id> --periods "Nov 2026" --compare-with <site-id> [--json]
cap reporting widgets table <widget-template-id> --org-nodes <id> --data-interval quarter --periods "Q1 FY 25" [--json]
# Table filters and paging: --discipline-nodes and --framework-nodes take comma-separated ids; --take returns one page
# (--skip needs --take); without --take every row is returned.
cap reporting widgets table <widget-template-id> --org-nodes <id> --periods "FY 26" [--discipline-nodes <id>[,<id>]] [--framework-nodes <id>[,<id>]] [--skip 0 --take 50] [--json]
cap reporting widgets text-block <widget-template-id> --org-nodes <id> --data-interval month --periods "Jan 2025" [--json]
# A gauge reads at ONE site: name one org node (the server refuses more with a 400, "A gauge shows one site").
# Text prints the value (marked "off the scale" past a set end), range name, distance to the nearest range edge,
# shape, scale settings and the ranges' arcs; --json returns value, arcs[], edges[], distance, offScale and the scale.
cap reporting widgets gauge <widget-template-id> --org-nodes <id> --periods "Mar 2026" [--json]

# Widget data (legacy CSV compatibility payload, not dashboard Table render JSON)
# A rating (a value picked from a list unit) comes back as its words; a value that is not on the list keeps its number.
# Interval: as for the typed widget commands (optional; a fixed widget reads at its own).
cap reporting widgets get-data <widget-template-id> --org-node <id> --periods "FY 24, FY 25" [--data-interval quarter] [--json]

# Dashboard data — CSV columns are the union of every widget's effective interval/range
cap reporting dashboards get-data <dashboard-template-id> --org-node <id> --periods "FY 26" [--json]
cap reporting dashboards get-data <dashboard-template-id> --org-node <id> --data-interval month --periods "FY 26" [--json]
cap reporting dashboards get-data <dashboard-template-id> --org-node <id> --data-interval match-selected --periods "FY 26" [--json]
# One section only: --layout-node <id>; --scope descendants (default: the section and every section under it) or
# peers (the section and the sections beside it). With no --layout-node, peers reads only the top-level sections.
cap reporting dashboards get-data <dashboard-template-id> --layout-node <layout-node-id> --scope peers --org-node <id> --periods "FY 26" [--json]
cap reporting dashboards get-insights <dashboard-template-id> <layout-node-id> --org-node <id> --periods "FY 26" [--refresh] [--json]
# The layout node must be a section of the dashboard that holds an AI Summary. With AI off for the workspace the
# command is refused before that check. Prints the summary's title (when it has one), then each insight's type,
# severity (Good, Watch, Bad) and text. --json returns {title, subtitle, footnote, styleConfiguration, insights[],
# emptyReason} as the dashboard shows it (styleConfiguration is the AI Summary template's style); a field the summary
# leaves empty is left out. An empty summary prints why (in English; NothingPassed also suggests --refresh), and --json
# carries it as emptyReason {id, name}:
#   NoWidgets      the section's scope holds no widgets to read (no AI request)
#   NoData         no figures for this selection (no AI request)
#   NothingPassed  the AI answered, but none of its statements matched the figures, or its answer could not be read
#   NoPattern      the AI read the figures and found no pattern worth saying; nothing was thrown out
#   NoShownKinds   statements passed, but none of the kinds the summary shows
#   TooManyFigures it reads more figures than one AI request takes and has no pattern to send instead, or a
#                  progress table has more values than it can count (no AI request): choose fewer periods or a
#                  smaller site. A large section with patterns is answered from its strongest patterns.
# An answer is reused for the same figures. --refresh asks the AI again only when the reused answer kept nothing
# (NothingPassed); an answer with insights, or one where no pattern stood out (NoPattern), is returned unchanged,
# without a new AI request.

# Dashboard header resolved for a selection (eyebrow, title, subtitle, badge + token warnings)
cap reporting dashboards header <dashboard-template-id> --org-node <id> --periods "Q1 FY 26, Q2 FY 26" [--data-interval quarter] [--json]

# Dashboard as a PDF, Word or PowerPoint document (charts and AI Summaries print as placeholders: they are drawn in the browser).
# PowerPoint gives each section that holds widgets its own 16:9 slides, after a title slide.
cap reporting dashboards download-document <dashboard-template-id> --org-node <id> --periods "Q2 FY 27" [--data-interval quarter] [--format pdf|word|pptx] [--formatting on|off] [-o dashboard.pdf] [--json]

# Same dashboard on another org structure, when the template lets viewers switch it (an org node template ID, or physical)
cap reporting dashboards get-data <dashboard-template-id> --org-node <id> --org-node-template <org-node-template-id> --periods "FY 26" [--json]

# Dashboard template static audit before live data checks
cap templates dashboard-templates audit <dashboard-template-id> --strict --json
```

> **Note:** Type-specific widget commands (`info-card`, `pie-chart`, `xy-chart`, `table`, `text-block`, `gauge`) use `--org-nodes` (plural); `gauge` takes exactly one. `--data-interval` is the request grain (`day|week|month|quarter|year|match-selected`). Names prefer that grain, then other types. Omit `--data-interval` to match selected periods (a widget that fixes its interval ignores the request interval, and a following widget's interval is only the default; a table or pie that follows the dashboard, `showDataIntervalFilter: true`, reads at `--data-interval` and uses its own interval only when it is omitted). `dashboards get-data` omit `--data-interval` uses the template `defaultDataInterval`, else match-selected. Its CSV is a **union of columns** across widgets — pinned or Static-range widgets can add extra period columns; use typed widget commands to inspect one widget. CSV `widgets get-data` uses `--org-node` (singular) and returns the legacy CSV envelope. Prefer `reporting computed-values` or typed widget commands for automation-safe checks.

`--org-node-template <id|physical>` on `dashboards get-data`, `get-insights`, `header` and `download-document` picks the org structure for a dashboard with `showOrgNodeTemplateFilter: true`. Omit it for the dashboard's default structure. The key must be one of the dashboard's allowed structures (`orgNodeTemplates`, or every structure you can access when that list is empty, plus `physical` when `allowPhysicalStructure` is true), else the API answers 403. A fixed dashboard only accepts its own structure. Pass an `--org-node` of the chosen structure. A node of a structure you have no grant for is refused (403), whatever key you name: on dashboard, widget and header requests alike.

### Dashboard Template Layout Metadata

Dashboard template commands understand the same layout metadata contract across JSON, Excel, audit, schema, and sample surfaces:

```bash
cap templates dashboard-templates schema --json
cap templates dashboard-templates sample --json
cap templates dashboard-templates get <id> --json
cap templates dashboard-templates lint --file dashboard.json      # or --id <id>: what save would refuse, with codes
cap templates dashboard-templates save --file dashboard.json --json
cap templates dashboard-templates audit <id> --strict --json
cap templates dashboard-templates download-excel -o dashboards.xlsx
cap templates dashboard-templates upload-excel -f dashboards.xlsx --json
```

`lint` checks a file or a saved template (`--id`) against the server's rules without saving. Each error prints as `Error   [Code] field: message`, and the command exits 2 when save would refuse it. `create` and `save` lint first and send nothing lint refuses. `audit` reports the same lint codes, plus a `NO_WIDGETS` warning. Codes include `NameRequired`, `NameTooLong` (over 250 characters), `NameNotUnique` (a name another dashboard template has; a saved template keeps its own), `TreeItemsEmpty` (no sections or widgets), `ParentPathMissing` (a widget or section under a section the template does not have; paths match case-sensitively), `InvalidPath` (a Parent Path that disagrees with the Path), `UnsafeText` (header or callout text holding `<`, `>`, `{`, `}`, `;`, `javascript:`, `expression(` or `url(`; words such as "description" are fine), `OutOfBounds`, `WidgetTemplateRequired`, `WidgetTypeRequired` (also for a widget type id outside 0–4, 6, 7), `InvalidTarget` (a group on an item that does not take it, such as a callout on a widget other than a Text Block), `UnknownField`, `InvalidColor`, `UnsupportedValue`, `MismatchedName` (an enum `name` that does not match its `id`), `FreeTextCss` (a CSS string where a structured length belongs), `StyleTooLarge` (a style group over 8 KB), `TextTooLong`, `TabsOnlyAtRoot`, `WidthOnlyBelowTopLevel` (a `nodeLayout.width` on a top-level section), `UnsupportedDefaultDataInterval`, `UnknownOpeningPeriod`, `WidgetTemplateNotFound`, `UnknownOrgStructure`, `UnknownAllowedStructure`, `DefaultOrgNodeOutsideStructure`, the link codes `LinkHasTwoTargets`, `LinkedTargetNotFound` and `LinkedTabMissing` (a warning), and the site limit codes `SiteLimitRequiresFixedStructure`, `DefaultOutsideLimit` and `SiteNotInStructure` (`orgNodes`, the sites viewers may pick). Excel upload runs the same check on each dashboard and skips one with errors, saving the rest. Its errors carry the same codes: a setting's error at the column that holds it, and a whole-dashboard rule, prefixed with the dashboard's name, at the section or widget row it is about (the tree item's Name column) or else at the dashboard's row (the template's Name column). A lint warning comes back as an upload warning with the same prefix and does not block the save.

The JSON contract adds `showDataIntervalFilter` (default `false`) and `defaultDataInterval` (`{ "id": 2, "name": "Month" }`, omit for Match selected periods) at the template root. For the org structure it has `orgNodeTemplate` (`{id}`, null = physical): the default structure. Set `showOrgNodeTemplateFilter: true` to let viewers switch between `orgNodeTemplates` (`[{id}]`; empty = every structure the viewer can access) plus the physical structure when `allowPhysicalStructure` is true (default). The default must be one of them ("The default org structure must be one of the allowed org structures."), and a switchable structure needs `showOrgNodeFilter: true` ("Viewers who can switch the org structure need the Sites filter."). `defaultOrgNode` belongs to the default structure and applies there only. Excel carries the same settings in the "Show Org Node Template Filter", "Org Node Templates" (semicolon-separated names) and "Allow Physical Structure" columns. The template root also has `dashboardStyle` and the following optional groups on `treeItems`:

| JSON group | Applies to | Fields |
|------------|------------|--------|
| `dashboardStyle` | Dashboard page and canvas | `backgroundColor` (paints the whole dashboard page), `foregroundColor`, `fontFamily`, `fontWeight`, `fontSize`, `pagePadding` (blank = standard 20 px frame), `headerPlacement` (`Default` inset or `FullWidth`), `contentPadding`, `contentWidth`, `contentAlignment` |
| `nodeLayout` | Structural nodes (sections) only | `layoutMode`, `horizontalAlignment`, `verticalAlignment`, `minHeight`, `headerBehavior`, `spacing.padding`, `spacing.margin`, `spacing.gap`, `responsive.stackBelow`, `responsive.columns`, `responsive.wrap`, `width` (only on a section inside another section, `WidthOnlyBelowTopLevel`; it puts the section in its parent's row) |
| `nodeStyle` | Structural nodes (sections) only | `backgroundColor`, `foregroundColor`, `fontFamily`, `fontWeight`, `fontSize`, `titleColor`, `headerBackgroundColor`, `contentBackgroundColor`, `typography`, `borderColor`, `borderWidth`, `borderRadius`, `shadow`, `accentColor`, `accentWidth` |
| `placementLayout` | Widget placements only | `widthBehavior`, `horizontalAlignment`, `verticalAlignment`, `minHeight`, `spacing.padding`, `spacing.margin`, `spacing.gap`, `responsive.fullWidthBelow` |
| `callout` | Structural nodes (sections) and Text Block placements only | `variant`, `severity`, `icon`, `collapsible`, `titleTranslations`, `bodyTranslations` |

The dashboard-level `header.style`, `filterRegion.style` and `tabStrip.style` take the `nodeStyle` fields; `header.style`
also takes `badgeForegroundColor`. `header` holds `title`, `eyebrow`, `subtitle`, `badge` (plain text, at most 250
characters each) and `style`. `filterRegion` holds `style`, `position` (Above, Below), `spacing`, `bar`
(`backgroundColor`, `borderColor`, `borderWidth`, `padding`) and `controls` (`backgroundColor`, `foregroundColor`,
`borderColor`). `tabStrip` holds `style`, `hoverBackgroundColor`, `hoverForegroundColor` and `tabBorderRadius`. There is
no `accentSide` on any dashboard part: it belongs to widget template styles only. Any other field is refused
(`UnknownField`).

Widget placement is **layout-only** — the placement wrapper contributes width,
alignment, minimum height, spacing, and responsive behavior. All widget chrome
(background, border, shadow, corner radius, padding, accent) is owned by each
widget's own `styleConfiguration`, managed through `templates widget-templates`.
A placement carries `placementLayout` only: there is no `placementStyle`, and a save ignores one.

Every widget placement needs `widgetTemplate` (`{ "id": "<widget template id>" }`, a template of the same type) and
`widgetType`: 0 Info Card, 1 Pie Chart, 2 XY Chart, 3 AI Summary, 4 Table, 6 Text Block, 7 Gauge. Id 5 (the retired
Narrative placement) is refused; for commentary, place a Text Block widget template.

Allowed enum/token values are:

| Field family | Values |
|--------------|--------|
| Canvas content width | Default, FullWidth, Constrained, Wide |
| Canvas content alignment | Default, Start, Center, Stretch |
| Layout mode | Default, Stack, Grid, Inline, Column (Tabs, id 4, is rejected on sections) |
| Alignment | Default, Start, Center, End, Stretch |
| Minimum height | None, S, M, L |
| Header behavior | Default, Visible, Hidden, Collapsible, CollapsedByDefault |
| Spacing token | None, XS, S, M, L, XL |
| Responsive breakpoint | Never, Sm, Md, Lg |
| Typography | Default, Compact, Standard, Emphasis |
| Font family | Theme, Sans, Serif, Mono, Nunito, Roboto, Poppins, Arial |
| Font weight | Default, Normal, Medium, Semibold, Bold |
| Shadow | Default, None, Sm, Md, Lg |
| Section width (`nodeLayout.width`) | QuarterScreen, ThirdScreen, HalfScreen, TwoThirdScreen, ThreeQuarterScreen |
| Width behavior | WidgetSizeDefault, Auto, Fill |
| Callout variant | None, Info, Success, Warning, Critical, Narrative |
| Callout severity | Default, Low, Medium, High, Critical |

Use safe color values only: registry design tokens from `cap meta lookups get color-tokens`, `#rgb`, `#rrggbb`, or `#rrggbbaa`. Invalid identifiers, `rgb(...)`/`rgba(...)`, `var(...)`, raw CSS, HTML, scripts, callbacks, and URL values are rejected on strict save. Dashboard and widget Excel uploads warn at the cell level and ignore invalid color cells in the JSON and color columns instead of failing the row; the exception is the dashboard's `Card Background Color` and a section's `Background Color`: a changed value that is not a token or hex is refused. Use safe icon tokens containing letters, numbers, underscores, or hyphens.

Structured lengths are JSON objects, not CSS strings. Use a single `value` or side-specific `top`, `right`, `bottom`, and `left` numbers with `unit: { "id": 0, "name": "Px" }` or `unit: { "id": 1, "name": "Rem" }`. Free-text CSS shorthands such as `"1rem 2rem"` are rejected.

A widget placement can open a detail dashboard or report when a reader clicks it. Set at most one target on the
placement's tree item:

| Field | Meaning |
|-------|---------|
| `linkedDashboardTemplate` | `{ "id": "<dashboard template id>" }`. The dashboard the widget opens. |
| `linkedTabId` | Optional. The id of one of that dashboard's top-level sections, which opens as its tab. A section that no longer exists opens the first tab, and lint warns `LinkedTabMissing`. |
| `linkedReportTemplate` | `{ "id": "<report template id>" }`. The report the widget opens. |
| `linkedTargetCanOpen` | Read only. It says whether the caller may open the target. Save ignores it. |

The target opens on the reader's site, periods and interval. Lint refuses a placement with both targets
(`LinkHasTwoTargets`), or with a target that is unknown, deleted, or in another workspace (`LinkedTargetNotFound`).
You can't delete a dashboard or report that a placement links to. The delete answers 409 and lists the linking
dashboards under `uses`. In the Excel workbook the link is in the `Linked Dashboard`, `Linked Tab` and `Linked Report`
columns, by name. One upload can create a dashboard and link to it.

Excel dashboard-template workbooks include `Dashboard Style JSON` on the dashboard row and row-level metadata columns named `nodeLayoutJson`, `nodeStyleJson`, `placementLayoutJson`, and `calloutJson`. These cells contain the same JSON objects used by `save`.

`WidgetSize` remains the default width for widget placements. Use `placementLayout.widthBehavior` only when a placement should Auto-size or Fill its available track. Widget-template internals — including all chrome — are configured through `templates widget-templates`; dashboard placement layout only controls how that widget is sized and positioned within its track.

**Widget command discovery for agents:**

```bash
cap templates widget-templates --help
cap templates widget-templates list --help
cap templates widget-templates get --help
cap templates widget-templates get-bulk --help
cap templates widget-templates schema --help
cap templates widget-templates sample --help
cap templates widget-templates schema --widget-type info --json
cap templates widget-templates sample --widget-type info --json
cap templates widget-templates create --help
cap templates widget-templates save --help
cap templates widget-templates lint --help
cap templates widget-templates preview --help
cap templates widget-templates resolve-content --help
cap templates widget-templates download-excel --help
cap templates widget-templates upload-excel --help
cap templates dashboard-templates upload-excel --help
cap templates dashboard-templates audit --help
cap reporting widgets --help
cap reporting widgets info-card --help
cap reporting widgets pie-chart --help
cap reporting widgets gauge --help
cap reporting widgets table --help
cap reporting widgets text-block --help
cap reporting widgets xy-chart --help
cap reporting widgets get-data --help
```

Use `cap reporting widgets info-card ... --json` when an agent needs resolved
Info Card text, values, trend tokens, warnings, and returned
`styleConfiguration` for dashboard-render parity. When `valueState` is `NoData`,
`value`, `formattedValue`, and `rawValue` are null. `Inaccessible` still returns
`value: "Restricted"`. `NotApplicable` (`5`) also applies to metrics: an Info Card
item whose metric is excluded at the org unit, or a metric token whose metric is
excluded at every selected org unit, has value "n/a" and no warning. Narrative
tokens add two value states: `NotApplicable`
(`5`, "Not applicable": excluded for the selected org unit) and
`AmbiguousOrgNode` (`6`, "Select a single org unit": zero or several
`--org-nodes`). Pass exactly one `--org-nodes` id to resolve narrative text. Use `cap reporting widgets
pie-chart ... --json` when an agent needs the shared pie/donut render contract
with returned `styleConfiguration`, `pieShape`, `centerNumberFormat`, resolved `center`,
`labelDisplay`, `legend`, `dataItems[].presentation`,
`dataItems[].numberFormat`, `dataItems[].legendValue`, and
`dataItems[].sliceLabel` metadata, the shares (`dataItems[].share`, `formattedShare`), the Other slice (`isOther`, `otherMembers`, `otherMemberCount`), plus `dataWarnings` (`PieNegativeValuesLeftOut`,
`PieManySlices`, `PieNoValues`, `PieMixedUnits`: what the data leaves the pie unable to draw
well), `dataItems[].notDrawn` (a negative value the pie leaves out of the ring;
only the legend lists it) and `dataItems[].dataItemIndex` (the position in the
template's `dataItems` of the row the slice came from; none for a filtered
pie's slices). In non-JSON mode, the command prints
`Center: <label>: <value>` when configured and includes `Share`, `Legend` and `Slice
Label` columns; a negative slice's value reads `(not drawn)`, Other's label reads `Other (5 slices)`, and the data
warnings follow the table under `Warnings:` as `- [Code] message`. Use `cap reporting widgets table ... --json` when an agent
needs the shared dashboard table contract with `timePeriodColumns`,
`metricColumns`, `metricNumberFormats`, `gridRows`, `metadataColumns`,
`selectionDiagnostics`, `styleConfiguration`, `warnings`, `totalCount`, and
paging support. Without `--take` it returns every row: the CLI pages through the table 1000 rows at a time
until `totalCount` (the API returns every row to a request without `take`, too; `pageSize` names the table's Rows per page).
With `--take` it returns that page only; `--skip` needs `--take`. In text mode, narrative rows print each period's narrative on
one line (line breaks become spaces), cut to 80 characters; `--json` keeps the
full text with its line breaks. A table with periods as rows
(`showTimePeriodsInRows`) prints one line per row and period, with a `Period`
column before the metric columns, as the dashboard shows it. A column under a
level on columns names its groups first (`Jan 2026 / Site A / Energy`). A table with a status column prints a `Status` column after the row name (the range's label; blank on group, total and unmarked rows and while formatting is off) and `Status reads <period>.` after the table; `--json` carries it in `status` (`periodName`, `shape`, `rows[]` with `rowId`, `label`, `reading`, `colour`, `icon`). Use `cap reporting widgets text-block ... --json` when an agent
needs the shared TextBlock render contract with resolved `titleContent`,
`subtitleContent`, `descriptionContent`, `footnoteContent`, token spans,
`styleConfiguration`, `warnings`, and `diagnostics`. Narrative spans (in
`text-block` and `info-card` output) have `tokenKind: 4` and carry
`sourceNarrativeId`; their `text` is the narrative value's plain text, with
line breaks kept. Narrative warnings (`TEXTBLOCK_TOKEN_NARRATIVE_*`,
`INFOCARD_TOKEN_NARRATIVE_*`) also carry `sourceNarrativeId`, and text mode
appends `narrative: <guid>`. Reading spans (`#reading`) have `tokenKind: 8` and a `reading`
object with `displaySeverity`, `word` and `accessibleLabel`; an info card's list
spans (`#list[good]`, `#list[watch]`, `#list[bad]`) have `tokenKind: 9` and
`items`, every name in the card's order. Use `cap reporting widgets
get-data ... --json` when an agent needs the legacy CSV compatibility envelope
for analysis workflows.

#### Lint a widget template

```bash
cap templates widget-templates lint (--file widget.json | --id <guid>) [--json]
```

`lint` checks a widget template without saving it. Give exactly one of
`--file` (the same payload as `create` and `save`; the CLI wraps a bare
template in `{"widgetTemplate": {...}}` and runs the same local checks `save`
runs first, so a malformed payload is reported the same way) or `--id` (a saved
template, read first and checked as stored). **Errors** are exactly what `save`
would reject; **warnings** and **notes** never block a save. Each issue has a
stable `code`, a `message`, the top-level `field` it belongs to and an editor
`stage` (`template` for the name, description and discipline, then `data`,
`layout`, `look` or `style`); some also carry `params`. The discipline is
optional: it files the widget in the widget list, and an unfiled widget is
listed under "No discipline". Text output prints one line per issue,
errors first, as `Error   [Code] field: message`, then a count line. The exit
code is `2` when there is at least one error and `0` otherwise. `--json` prints
the API result unchanged: `{ "errors": [...], "warnings": [...], "notes": [...] }`.
It needs `Templates.Manage`.

Every type reports `WidgetTypeChanged` (field `widgetType`, stage `template`)
when the config's `widgetType` differs from the saved template's: it is then the
only issue, and `save` refuses it. Create a new template to change the type.

Table templates report, among others, `NameRequired`, `NameDuplicate` (another
template in the tenant has the name), `MetricsRequired` (Static selection with
filters but no metrics listed), `FrameworkGroupingNeedsMatching`,
`OrgNodeAttributeFilterIncomplete` and `UnknownMetrics` (a metric that does not
exist in the tenant), and the notes `RowTypesExcludeBoundNarratives` (narratives
off: `save` clears the picked narratives and narrative filters) and
`NarrativesRequired` (an older "Only these" with nothing picked: `save` switches
narratives off). Info card templates (stages `template`, `data`, `look` and `style`)
report, among others, `DataItemDuplicate` (the same metric twice with the same
period, sites and combining), `UnknownMetrics` and `MetricNotViewable` on a row,
`StyleSlotValueInvalid` and `StyleSlotPropertyUnsupported` (with `path` and
`allowed`), the warnings `DataItemLabelDuplicate`, `DataItemWindowSinglePeriod`
and `TrendIconWithoutLabel`, the warning `TrendOnListUnit` (a `#trend` on a
metric on a list unit, in any widget's text or labels; a value on the list
shows its words with no arrow), and the
notes `OverrideFieldsCleared` and
`TrendRangesGiveNoVerdict` (a `#trend` coloured by direction because its
metric's ranges give no verdict), `ReadingRangesGiveNoVerdict` (a `#reading`
that shows nothing because its metric's ranges give no verdict); see
[Create Widget Template](../recipes/configuration/create-widget-template.md#infocard-lint).
Pie templates (stages `template`, `data`, `layout`, `look` and `style`) report, among
others, `PieChartTypeRequired`, the center codes (`PieCenterNeedsDonut`,
`PieCenterModeReserved`, `PieCenterFieldsNeedMode`, `PieCenterTextRequired`,
`PieCenterFieldNotForMode`, `PieCenterMetricRequired`, `PieCenterMetricNotInPie`,
`PieCenterShareAlwaysFull`), `PieOtherThresholdInvalid`, `EnumValueInvalid`,
`TimePeriodAggregationRequired` (a warning on a pie already saved without a
method), `UnknownMetrics` and `MetricNotViewable` on a slice or `centerMetricId`,
and the notes `PieCenterNumberFormatFolded` and `PieSliceBandsFolded` (what
`save` removes); see
[Create Widget Template](../recipes/configuration/create-widget-template.md#piechart-lint).
XY templates keep their existing codes (`DASHSELECT_*`, `WIDGET_TOKEN_*`,
`XYSTYLE_*`). A metric token in text block or info card text, or in a card's row
label, reports the shared `WIDGET_TOKEN_*` codes (for example
`WIDGET_TOKEN_METRIC_REFERENCE_INVALID`, `_MISSING`, `_INACCESSIBLE`), which
replace the retired `INFOCARD_*` token codes; see
[Create Widget Template](../recipes/configuration/create-widget-template.md#textblock-token-lint).
Raw JSON text may name a metric (`[Diesel Consumption]`) instead of giving its
ID; `lint`, `save` and `preview` resolve the name and `save` stores the ID. Each code has
one English message, the same in the web editor, the CLI, MCP and the Excel
upload. An info card saved with a repeated row gets a `DataItemDuplicate`
warning instead of an error. A table saved
before these checks that already breaks `MetricsRequired`
gets a warning instead, so it still saves; a new break, and any other rule, is
an error. A table that carries `metricTypeFilters` gets the note
`MetricTypesFolded`: tables no longer read metric types, so `save` stores them
as the row types (`includedDataTypes`) the note names and clears them.

`create` and `save` lint the template first. A template with lint errors is not
sent; the CLI exits with code 2 and lists each error with its code under
`lintErrors`. After a successful save they print
each lint warning to stderr as `Warning: [Code] field: message` and each note
as `Note: [Code] field: message`; with `--json`, the result adds `lintWarnings`
and `lintNotes` (issue objects) next to `warnings`, and `lintFailure` when the
check could not run. A server without the Lint
endpoint (an older release) answers 404: the CLI then saves without lint and
says nothing. If the check fails for another reason, the save still succeeds
and the CLI says it could not check. A refused save looks like this:

```text
Error: Failed to save widget template: 1 lint error(s).
  lintErrors:
    - [NameDuplicate] name: Another widget template is already called Site emissions.
```

Without lint (an older server), a save the server rejects lists each field's
messages under `errors` instead.

#### Preview a draft table, info card, text block, pie chart, XY chart or gauge widget template

```bash
cap templates widget-templates preview --file widget.json --org-nodes <guid> --periods "Jan 2026,Feb 2026" [--data-interval day|week|month|quarter|year] [--compare-with <site-id>] [--json]
```

`preview` renders a table widget template without saving it, for the org nodes
and the named periods, with your own data permissions. The options are the same
as `cap reporting widgets table`. `--file` is the same payload as `save` and gets
the same local checks first. `--data-interval` sets the request interval (omit it to match the selected periods; a table that fixes its
interval keeps it, and one that follows reads at `--data-interval`, else at its own default interval). When the
table fixes its interval and `--data-interval` asks for another one, the JSON has `fixedDataInterval`. The preview shows every
row: the CLI pages through the preview 1000 rows at a time until `totalCount` (the Preview API alone returns only the
table's first page, `pageSize` rows, to a request without `take`). Text mode prints the same grid as `cap reporting widgets table`; `--json`
prints the same table render contract. Table, info card, text block, pie chart, XY chart and gauge templates preview
(the CLI reads the type from `widgetType` in the file). The CLI has no AI Summary
preview output; preview an AI Summary in the web editor. A draft wider than the report grid's cell
limit is refused with code `WideGridCellLimit`. It needs `Templates.Manage` and
`Reporting.View`.

An info card previews in one request (a card has no pages) and renders exactly
as `cap reporting widgets info-card` renders it once saved: rows the file adds
render too, and a row's own `bands` colour its value. Text mode prints each
item's label, value and unit; `--json` prints the info card render contract the
server returned (the same shape as `reporting widgets info-card --json`, without
the CLI's `noData` hint). A draft with an error that stops it rendering (no name,
no period window) is refused with HTTP 400, each message under its field.
A card with `countByReading: true` also returns `readingCounts`: `good`, `watch`
and `bad` hold the indexes of the data items whose value falls in that reading's
range, and `notCounted` lists each other item with its `reason` (1 no value,
2 not reported, 3 no access, 4 no range reading).

A text block previews in one request and renders exactly as
`cap reporting widgets text-block` renders it once saved. Metric names in its
text resolve to IDs first, as `save` stores them; a following text block reads at
`--data-interval`. Text mode prints the resolved title, subtitle, description and
footnote and any warnings; `--json` prints the text block render contract, where
each value span carries the `periodName` it was read at (a narrative span, the
period its text was written for). A text block that would
not render (no text at all, no period window) is refused with HTTP 400, each
message under its field.

A gauge previews in one request at the one org node you name (more is refused
with HTTP 400, "A gauge shows one site") and renders exactly as
`cap reporting widgets gauge` renders it once saved: the value, marked
`(off the scale)` when it is past a set minimum or maximum, the range it reads in,
the distance to the nearest range edge, the shape, the scale settings and the
ranges' arcs. `--json` prints the gauge render contract. For the gauge's fields
and style, see
[Configure Gauge Styles](../recipes/configuration/configure-gauge-styles.md).

A pie previews in one request and renders exactly as
`cap reporting widgets pie-chart` renders it once saved. Text mode prints the
center, the slices (a negative one with `(not drawn)`) and the data warnings;
`--json` prints the pie render contract the server returned (the same shape as
`reporting widgets pie-chart --json`, without the CLI's `noData` hint), with
`dataWarnings`, `dataItems[].notDrawn` and `dataItems[].dataItemIndex`. A pie
that fixes its interval ignores `--data-interval`; one that follows reads at it.
A filtered pie whose filters match no metric is refused with HTTP 400 "No
metrics match this widget's filters."

An XY chart previews in one request and renders exactly as
`cap reporting widgets xy-chart` renders it once saved, including axes and series
the file adds before they have ids. Text mode prints the series (with their axis
and type), the axes in drawing order and the render notes; `--json` prints the XY
render contract the server returned (the same shape as `reporting widgets
xy-chart --json`), where each series carries the `dataItemIndex` of the row it
came from. The notes include `LowContrast` for a series colour that is hard to
read on white, `ExcessiveSeriesExpansion` over 40 series, and `XyNoValues` when no
series has a value for the periods at the site. A chart that fixes its interval
ignores `--data-interval`; one that follows reads at it. A scatter prints a table
of points instead: Site (Point when the points are a metric attribute's values),
Across, Up and Size, then Details when a point has more lines (see
[Output Formats](output-formats.md)).

#### Resolve a widget template's content

```bash
cap templates widget-templates resolve-content (--file widget.json | --id <guid>) [--json]
```

`resolve-content` lists the metrics and narratives a table widget template
resolves to, without saving it, the same way `report-templates
resolve-content` does. Give exactly one of `--file` (the same payload as
`save`) or `--id` (a saved template, as stored). Text mode prints
`Metrics (n)` and `Narratives (n)` with one name per line; `--json` prints
`{ "metrics": [{id, name}], "narratives": [{id, name}] }`. Table, info card, pie chart
and gauge templates resolve (a gauge lists its one metric); any other type is
refused with HTTP 400. An info card that picks its metrics lists them; one that
filters metrics lists every metric its filters match, whatever your data
permissions (the card's rows override these by metric id); it lists no
narratives. A pie lists its slice metrics the same way (picked, or matched by
its filters), not its center metric. It needs `Templates.Manage`.

#### Delete a widget template

```bash
cap templates widget-templates delete <guid> [--json]
```

`delete` needs `Templates.Delete`. It is refused while a dashboard template
places the widget template: nothing is deleted, the API answers `409`, and the
CLI prints the error and every dashboard template that places it under `uses:`
(the template, the kind of record, and that dashboard template's name). Remove
those placements, then delete again. An id that does not exist reports that the
template was already absent.

Which dashboards use a widget template is shown only in the web app (the widget
template editor); there is no CLI command for it, and none is planned. From the
CLI, the refused delete's `uses:` list is the way to see them.

**Info Card style discovery for agents:**

```bash
cap templates widget-templates sample --widget-type info --json
cap templates widget-templates schema --widget-type info --json
cap templates widget-templates get <widget-template-id> --json
cap templates widget-templates save --file info-card.json --json
cap reporting widgets info-card <widget-template-id> --org-nodes <id> --data-interval quarter --periods "Q3 FY 25" --json
```

The widget-type variant is `info`; `info-card` is accepted as a readability
alias.

The sample and schema document the `styleConfiguration` slots (`panel`, `title`,
`value`, `unit`, `label`, `description`, `footnote`, `separators`, `trend`, and
`stateMessages`), bounded typography and surface fields, panel-only
`padding`/`gap`/accent fields, per-direction trend `color`/`icon`, and Info Card
data-item `numberFormat`. For worked style patterns, use
[Configure Info Card Styles](../recipes/configuration/configure-info-card-styles.md).

**Pie style discovery for agents:**

```bash
cap templates widget-templates sample --widget-type pie --json
cap templates widget-templates schema --widget-type pie --json
cap templates widget-templates get <widget-template-id> --json
cap templates widget-templates save --file pie-chart.json --json
cap reporting widgets pie-chart <widget-template-id> --org-nodes <id> --data-interval month --periods "Jan 2025" --json
```

The widget-type variant is `pie`; `pie-chart` is accepted as a readability
alias.

For automation, use these JSON roots:

| Command | JSON Root |
|---------|-----------|
| `cap templates widget-templates list --json` | `.data[]` contains compact grid rows. |
| `cap templates widget-templates sample --widget-type pie --json` | `.payload.widgetTemplate` contains the save-ready sample body. |
| `cap templates widget-templates schema --widget-type pie --json` | `.fieldLookups[]` contains enum values, including schema-only Pie center/legend/slice modes. |
| `cap templates widget-templates get <id> --json` | `.widgetTemplate` contains the editable full DTO. |
| `cap templates widget-templates save --file pie-chart.json --json` | Top-level acknowledgement with `success`, `id`, child data-item counts, and `warnings`; run `get` for the full updated DTO. |
| `cap reporting widgets pie-chart <id> ... --json` | Top-level render contract with `id`, `title`, `pieChartWidgetType`, `styleConfiguration`, `center`, `legend`, `labelDisplay`, `dataWarnings`, and `dataItems[]` (with `notDrawn` and `dataItemIndex`). |

The sample and schema document Pie `styleConfiguration` slots (`panel`,
`title`, `description`, `footnote`, `chartArea`, `slices`, `sliceBorders`,
`sliceLabels`, `ticks`, `tooltip`, `legend`, `legendMarkers`, `legendLabels`,
`legendValues`, `donutCenter`, and `stateMessages`), `centerNumberFormat`,
`dataItems[].presentation`, `dataItems[].numberFormat`, and existing
`valueSelectionConfig`. `styleConfiguration` slots are the chart-wide ("all
slices") base; `dataItems[].presentation` overrides them per slice. The cascade
is per-slice presentation → chart-wide slot → theme/palette. `legendMarkers`
accepts `borderColor`/`borderWidth`/`borderRadius`/`opacity` only — a marker's
colour always follows its slice, so there is no chart-wide marker fill. Set
per-slice fill with `dataItems[].presentation.slice.backgroundColor`; legacy
workbook `Colour` values are import-only aliases into that slot. Keep
style/format fields separate from `valueSelectionConfig`; raw CSS, HTML,
JavaScript, callbacks, unsafe URLs, arbitrary chart config, `styleBag`, and
`propertyBag` are rejected. For worked style patterns, use
[Configure Pie Chart Styles](../recipes/configuration/configure-pie-chart-styles.md).

Use `cap reporting widgets xy-chart ... --json` when an agent needs the shared browser-aligned XY render contract with `categoryAxes`, `valueAxes`, `chartSeries[].renderConfig`, `chartSeries[].metricMetadata`, `styleMetadata`, `diagnostics`, `warnings`, and `noData`.

---

## Modification Commands

Commands for creating, updating, and deleting data.

### Create New Item

```bash
cap <domain> <entity> create --file input.json [--json]
# OR
echo '{...}' | cap <domain> <entity> create [--json]
```

**Entities supporting create:**
- `model inputs`, `model calculations`, `model metric-attribute-types`
- `model narratives`, `model narrative-attribute-types`, `model narrative-overrides`
- `masterdata org-nodes`, `masterdata disciplines`, `masterdata frameworks`
- `masterdata org-node-attribute-types`, `masterdata discipline-attribute-types`, `masterdata framework-attribute-types`
- `masterdata units`, `masterdata data-sources`
- `templates capture-templates`, `templates report-templates`
- `templates widget-templates`, `templates dashboard-templates`, `templates org-node-templates`
- `data change-requests`

`data input-values create` takes flags, not a file; see [Input values](#input-values).

A metric attribute type is a name and its list of values; `create` needs at least one value:

```bash
cat <<'EOF' | cap model metric-attribute-types create --json
{ "id": "<empty-id>", "name": "Scope", "values": [{ "name": "Scope 1" }, { "name": "Scope 2" }] }
EOF
```

To change one, send the whole type to `cap model metric-attribute-types save` with its `id` and every value to keep,
each as `{ "id": "<value-id>", "name": "..." }` (`get --json` prints them in that shape, so start from it). A value
without an `id` matches a stored value of the same name, or is added. A stored value left out is removed. Removing a value, or deleting a type, that anything uses (metrics, narratives, templates, widget filters and so on) is refused with the list of the
uses; clear them on the metrics first. Set a type's value on an input or calculation with `attributeValues` (see
[Metric Attributes and Applicability](./model-building.md#metric-attributes-and-applicability)).

For capture and report templates, `showMetricsInColumns: true` requires at
least one grouping level (`dataGrouping` other than None; error code
`MetricsInColumnsRequiresGrouping`, "Metrics as columns needs at least one
grouping."). The CLI validates this before calling the API. Each grid row is
then one combination of the chain's values (for example site and discipline),
and a metric that does not apply to the row (outside its discipline or
framework node, or excluded at its site) comes back with
`isNotApplicable: true` on its cell. Without Org Node in the chain, every row
uses the one selected site. Table widget templates still need an Org Node-only
chain for metrics as columns. A metrics-as-columns page is limited to
2,000,000 cells (rows on the page × metrics × periods) and 80,000 columns:
over that, `reporting computed-values list`, the input-value grid commands
and previews (the widget `preview` command and the web editor) get a 400 with `code: "WideGridCellLimit"` and the
cell and column counts. A `take: 0` column-list request is refused only
when the columns alone are over the cap; a request without `take` is
counted at the 1,000-row paging maximum. Ask for fewer metrics, sites or periods, a coarser interval, or a
smaller `take`; report requests may also send `hiddenMetricIds` to leave
metrics out of the cells (rows and paging stay the same). Template lint warns
above 500,000 cells (`WideGridSlow`). Save rejects a new template, or an edit
that widens one, whose one-year, 100-row worst case is over 2,000,000 cells
or 80,000 columns (`WideGridCellLimit` on `showMetricsInColumns`); an edit
that does not widen an already over-limit template saves with that issue as a
warning. `upload-excel` applies the same rule: a new or widened over-limit
template is not saved and appears as an upload error. Optional Then By levels go in
`additionalDataGrouping`.

`showTimePeriodsInRows: true` lists time periods as rows (under the grouping
levels) and metrics as columns in the web viewers. It requires
`showMetricsInColumns: true` (error code
`TimePeriodsInRowsRequiresMetricsInColumns`, "Periods as rows needs metrics as
columns.") and is allowed with `dataGrouping` None, where the template becomes a
period-by-metric sheet for its one site. Otherwise it only changes the web
layout: the grid API returns the same rows as metrics as columns, one per
grouping combination with every period's cells. On a flat template that is a
single row for the selected site, so `reporting computed-values` returns one
row with a column per metric instead of one row per metric.
`allowMultiOrgNodeSelect` is coerced false when no grouping a viewer can use
has Org Node.

How viewers' pickers tick is set per template. Each setting has an `…Open`
flag: `true` lets the viewer change it, `false` fixes it and shows the viewer
the rule with a lock. Leaving them out keeps the defaults below.

| Field | Values | Default |
|---|---|---|
| `orgNodeCascade`, `orgNodeCascadeOpen` | ticking a site ticks the sites below it | `false`, `true` |
| `orgNodeLevelRule`, `orgNodeLevelRuleOpen` | `{ "id": 0, "name": "Any" }`, `{ "id": 1, "name": "Lowest" }` (only sites with no site under them in the viewer's picker), `{ "id": 2, "name": "One Level" }` (the first tick decides the level; needs `allowMultiOrgNodeSelect`) | Any, `false` |
| `disciplineCascade`, `disciplineCascadeOpen` | ticking a discipline ticks the disciplines below it | `false`, `true` |
| `frameworkCascade`, `frameworkCascadeOpen` | ticking a framework node ticks the nodes below it | `false`, `true` |

These change the pickers only, not the rows a filter returns: cascade decides
which org nodes are sent, and the grid returns exactly those. To cut a report
at one level of the tree, use `orgNodeAttributeFilters` (below). A CLI older than
these fields drops them on `save`, which resets them to the defaults.

To let viewers regroup the grid, set `showDataGroupingFilter: true` and list
the levels they may group by in `allowedDataGroupingLevels`. Viewers build their
own chain from those levels, in any order (one to three levels, each once):

```json
{
  "dataGrouping": { "id": 1, "name": "OrgNode" },
  "additionalDataGrouping": [{ "id": 2, "name": "Discipline" }],
  "showDataGroupingFilter": true,
  "allowedDataGroupingLevels": [{ "id": 1, "name": "OrgNode" }, { "id": 2, "name": "Discipline" }]
}
```

`{ "id": 0, "name": "None" }` lets viewers pick no grouping (a flat list).
The levels need at least two entries, None included (`DataGroupingLevelsRequired`),
and every level of the default grouping, or None for a flat default
(`DefaultDataGroupingOutsideLevels`). While None is allowed,
`showMetricsInColumns` needs `showTimePeriodsInRows`
(`MetricsInColumnsRequiresGrouping`). The API stores the levels in None,
OrgNode, Discipline, Framework order. With `showDataGroupingFilter: false` the levels are ignored and saved
empty. CLI and MCP data reads use the default grouping.
`columnDataGroupingLevels` places levels of the grouping chain on columns
(same `{ "id", "name" }` values, in chain order; empty or missing means every
level is on rows). With Site on columns the grid has a column block per site and
rows carry no site; with Discipline on columns a metric sits under its
discipline's block; with Framework on columns it repeats under each linked
framework node. Save and the CLI reject a level that is not in the grouping
(`ColumnDataGroupingLevelOutsideChain`), a level that is not Org Node,
Discipline or Framework or repeats (`ColumnDataGroupingLevelInvalid`), and a
layout with no rows (`LayoutRequiresRow`, for example every level on columns
while metrics are columns and periods are columns) or no columns
(`LayoutRequiresColumn`). `get` prints the placement as **Column Levels**.
In the template Excel download and upload the placement is the **Column Data
Grouping Levels** column. An upload with an invalid placement is not rejected:
it returns a warning and saves the template with every level on rows.
In grid reads, `inputColumns` / `metricColumns` list the leaf columns; each has
a `key` (the column-group ids, then the metric id, joined with `_`; just the
metric id when no level is on columns), a `groupIndex` and its `groups`. Cells
pair with these columns by position, not by id, because a metric repeats under
each site or framework block. With metrics as rows the columns are group-only:
their `id` is the empty GUID and each metric row has one cell per column.
`metricPropertyColumns` is the list of metric metadata columns next to the
metric name (enum `{ "id", "name" }` values; `8` Unit Symbol prints the row's unit
symbol in `metadataValues.unitSymbol`, or the unit name when the unit has none). Spreadsheet templates default
to Unit of Measure; set `[]` to hide it. `metricAttributeTypeIds` adds one
column per metric attribute type. Grid layout hides those columns when
metrics are shown as columns; Excel download still writes them because Excel
is always metrics-as-rows.
Report templates may set `expandCalculations: true` with
`expandCalculationsMaxDepth` between 1 and 20 (default 10). Expansion is
rejected when `showMetricsInColumns` is true (`ExpandCalculationsRequiresRows`)
and when any grouping level is on columns (`ExpandCalculationsRequiresRowGrouping`);
a template that breaks both gets both codes.
Report templates may also set `showEvidence: true` (default false): the
report's `download-excel` and `download-document` (PDF and Word) output then
add an Evidence column after each value column (`<period> Evidence`, or
`<metric> Evidence` when metrics are columns) with the number of files on
the value and the date the latest was added, for example
`2 files, 7 Oct 2026`. In Excel, values with files carry the same text as a
cell note whatever the setting.

Capture and report templates may set `showChangeRequests` and
`allowChangeRequestsToggle` (both default false). `showChangeRequests: true`
marks grid cells whose value has a pending change request the viewer may see.
`allowChangeRequestsToggle: true` gives viewers a Change Requests switch.
Opening a value names its pending request whatever the setting. Excel and
document downloads do not change. `get` prints both as **Show Change
Requests** and **Allow Change Requests Toggle**, and `save` keeps them. In the
template Excel workbook they are the `Show Change Requests` and
`Allow Change Requests Toggle` columns; a blank cell or a missing column means
false. A capture or validation completion report refuses both
(`MeasureExcludesChangeRequests`, see below).

Capture and report templates may set `listValueDisplay` (`{ "id": 0, "name": "Text" }`, the default; 1 = Number; 2 =
TextAndNumber): how a value on a list unit (Impact, Status) shows in the grid, the value windows and Excel downloads:
Major, 4 or Major (4). A value that is not on the list shows its number. Leaving it out of `save` keeps the stored
choice. `get` prints it as **List Value Display**; in the template Excel workbook it is the optional
`List Value Display` column (Text, Number or TextAndNumber; blank keeps the stored choice, and a new template takes Text).

<a id="report-template-progress"></a>

Report templates may set `measure` (`{ "id": 0 }` Value, the default; `1`
Capture completion; `2` Validation completion). A completion template
counts, per cell, the values of its inputs and narratives that are expected
and due, and how many are captured (or validated) instead of showing values.
Nothing is stored; counts are worked out per request, over the data the
caller may view. Its layout is fixed: inputs and narratives as rows (no
calculations, so `includedDataTypes` must not be empty or include
calculations, and no `metricTypes` filter), periods as columns, every
grouping level on rows, the physical org structure, and none of
`showMetricsInColumns`, `showTimePeriodsInRows`, `expandCalculations`,
`showOnlyRowsWithValues`, `showRowsWithValuesFilter`, `showEvidence`,
`showChangeRequests`, `allowChangeRequestsToggle` or an
org node template setting. `save`, `create` and `upload-excel` refuse a
breach with the rule's message (for example "Capture and validation progress
show metrics as rows, not columns."), exit code 2; `lint` reports each breach
with a `Measure…` code (for example `MeasureRequiresMetricsInRows`). A selection of more than 65,000 values
(item × site × period) is refused with "Too many values to count. Narrow the
sites or the period."

A completion template may set `showWhoIsNext: true`: each row then
names who acts next on its outstanding values (`whoIsNext` on each row and
`next` on each cell, with `users` and `validationLevels` naming the ids), by the
reminder rules: capturers of a blank, the open level's validators, or whoever
saved a rejected value. A Value template refuses it
(`MeasureRequiredForWhoIsNext`). In the template Excel workbook it is the
`Show Who Is Next` column; a missing column means false. Table widget
templates take the same `measure` and `showWhoIsNext` (Excel columns `Measure`
and `Show Who Is Next`); a progress table also refuses `valueSelectionConfig`
(`MeasureExcludesValueSelection`).

A Value report template may set `showQuarterColumn` and `showYearColumn`: after
the picked periods, each quarter and financial year that holds them shows the
value stored at that interval (named as the period picker names them, for
example `Q3 FY 27`, `FY 27`), not a sum of the columns before it. A completion
measure refuses them (`MeasureExcludesSummaryColumns`), and so do periods as rows
(`SummaryColumnsRequirePeriodsInColumns`). An interval the report already runs at
(or a longer one), or one the tenant does not use, is left out.
`templates report-templates get` prints them as `Show Quarter Column` and
`Show Year Column` (`True` or `False`). Excel columns: `Show Quarter Column`
and `Show Year Column`; a missing column means false.

A Value report template may set `rowColumns` (up to 12 columns for each row, the
table widget's shape: `key`, `header`, `kind` Metric or Narrative, `place`
BeforeValues or AfterValues, and on a Metric column an optional `showAs` Value
0, Bar 1 or ValueAndBar 2, drawn as on the table widget with one scale across
the whole report when the rows can share one (one unit, ends within ten times of
each other; otherwise each row on its own scale); a column sent without `showAs`
keeps its stored choice; and an optional `rule` that fills each row by attribute), each
listed metric's picks in
`spreadsheetTemplateMetrics[].rowCells`, and `valuesHeader`. A metric's own pick
wins over the rule; cells read the latest picked period at the row's site. They
need metrics on rows (`ReportRowColumnsNeedMetricRows`), periods on columns
(`ReportRowColumnsNeedPeriodColumns`), no level on columns
(`ReportRowColumnsNeedLevelsOnRows`), the Value measure
(`ReportRowColumnsNeedValues`) and a metric list unless every column fills by
attribute (`ReportRowColumnsNeedMetricList`); `create` and `save` refuse these
before sending. Each column, rule and pick is checked as on the table widget,
under Report codes (`ReportRowColumnsTooMany`, `ReportRowColumnKeyInvalid`,
`ReportRowColumnHeaderRequired`, `ReportValuesHeaderTooLong`,
`ReportRowCellNeedsOnePick`, `ReportRowCellUnknownColumn`,
`ReportRowCellKindMismatch`, `ReportRowColumnRuleNeedsMetricKind`,
`ReportRowColumnRuleSameType`, `ReportRowColumnRuleUnknownAttribute`,
`ReportRowColumnBarNeedsMetric` for a bar on a Narrative column, and
`ReportRowCellPickUnknown` for a metric or narrative this workspace doesn't
have); a capture template refuses `rowCells` (`RowCellsNeedReportTemplate`).
`templates report-templates get` prints `Columns For Each Row`
(for example `Target (metric, before values, by attribute); Note (narrative,
after values); Plan (metric, after values, value and bar)`; a column shown as Value
names no show-as) and `Values Header`. Excel columns: `Row Columns`, `Values
Header` and, per metric, `Row Cells`; a missing column keeps the stored ones.

A completion template may set `completionBands`: bands as a metric's `bands`
(`lowerBoundValue`, `upperBoundValue`, `backgroundColor`, `foregroundColor`)
over the share done, 0 to 100, for example
`[{"backgroundColor":"danger-subtle"},{"lowerBoundValue":50,"backgroundColor":"success-subtle"}]`.
Omitted or null uses the defaults: red (`danger-subtle`) below 40, amber
(`warning-subtle`) from 40 and green (`success-subtle`) from 90; `[]` colours
nothing. The band rules apply, and an end must be a number: a
`lowerBoundMetric` or `upperBoundMetric`, `requireComment` or `autoValidate`
is refused. `save`, `create` and `upload-excel` refuse a breach with the
rule's message, exit code 2; `lint` names its code (for example
`CompletionBandsLimitMetric`). The bands colour the browser, PDF, Word and Excel;
`computed-values list --json` returns them as `completionBands`.

On a completion template, `reporting computed-values list --json` adds
`measure`, `isScopeRestricted` (true when the counts cover only the data the
caller may view), `completion` on each cell and `completionTotal` on each row
(`expected`, `done`, `percent`, `state` when the cell holds one value,
`notDue` when nothing in it is due yet), and `groupCells`: every group row's
figures keyed by its path (levels joined with ` -> `; `""` is the total).
`metricValue` is null. States: 0 Not captured, 1 Captured, 2 Awaiting
validation, 3 In validation, 4 Validated, 5 Rejected. Use `--json`: the table
output shows no completion figures. `download-document` prints the figures
with a Total row and column, and `download-excel` writes the same layout as
one sheet. For a list of values to filter, use a template laid out down to the item. A value counts in the column that holds
its period: a column shorter than the item's interval holds the period's last day (a quarterly input in the
quarter-end month), and a longer one holds the period that starts in it (a week in the month it starts in); a period is
due once its last day is before today's UTC date.
Each of the site, discipline and framework filters has two lists.
`orgNodes`, `disciplines` and `frameworks` (plus the matching
`*AttributeFilters`) are the **Limit to** lists: no viewer reaches data
outside them, whether or not the filter is open. Empty means everything the
viewer can access. Each pick is that node only, not the nodes below it: list
every discipline or framework whose metrics should show. `defaultOrgNodes`, `defaultDisciplines` and
`defaultFrameworks` are the **Default** picks the grid starts on. They must
sit inside the matching Limit to list when it has picks (error code
`DefaultOutsideLimit`). An empty Default starts on the Limit to picks.
A save replaces every list, so a JSON file without the `default*` keys (for
example one exported before these fields existed) clears the template's stored
defaults: export the template first and edit that file to keep them.
`show*Filter: false` fixes the filter on the Default picks (else the Limit to
picks). `show*Filter: true` lets the viewer pick anything inside the Limit to
list; picks outside it are dropped.

Each org node in `orgNodes`, `defaultOrgNodes` or a request is that exact org
node, not its descendants; `DefaultOutsideLimit` compares exact IDs too. Cascade
(`orgNodeCascade`) only decides which IDs the web picker sends.

`orgNodeAttributeFilters` keeps the org nodes whose own attribute values match,
plus their ancestors among the candidates, so the tree still reads from the
top. Values within one attribute type are OR, different types AND; an entry with
`"exclude": true` keeps the org nodes that carry none of its values (see below). On the physical structure an org node does not inherit
its parent's values (org nodes in an org structure carry the values they
inherited when it was built, and also match on their source org node's). The
candidates are the requested org nodes when given, else the template's
`defaultOrgNodes`, else its `orgNodes`, else every org node of the structure
in use that the caller may view; an ancestor outside the candidates is not
added. Ancestor rows carry their full totals, including org nodes the filter
left out. Capture and validation templates apply the same rule. A table
widget's `orgNodeAttributeFilters` differ: matches only, no ancestors.

Every attribute filter entry (site, discipline, framework, metric and narrative)
takes `"exclude": true` ("is not"): a row is left out when it carries one of the
selected values, and rows with no value for that attribute stay in. "Is" and
"is not" entries on different attributes both apply. A framework "is not" entry
drops a metric linked to any framework node with the value; a metric with no
framework link stays. A site "is not" entry runs after your data permissions,
Limit to and default sites, so it only narrows; a tagged site that is the parent
of a kept site still shows, with its own rows. In the Excel workbook an "is not"
cell starts with `not:` (`not: Retired;Closed`).

To stop a report at one level of the tree, set an org node attribute (for
example `Site type` = `Machine`) on every org node at that level, add it to
`orgNodeAttributeFilters`, and leave `orgNodes` and `defaultOrgNodes` empty
(listed sites would become the only candidates). The report shows
those org nodes and their ancestors, and nothing deeper; the ancestors need no
tag. New org nodes at that level appear once they carry the attribute, with no
template change. For viewers who pick sites, set `orgNodeCascade: true` and
`orgNodeCascadeOpen: false`, so picking a branch sends the org nodes below it.

When rows are grouped without Org Node (for example `dataGrouping` Discipline),
or `showDataGroupingFilter` is true (a viewer can always group without Org Node),
a fixed site filter (`showOrgNodeFilter` false) must resolve to exactly one
org node: one `defaultOrgNodes` pick, or one `orgNodes` pick when there is no
default (error code `SingleOrgNodeRequired`). An open site filter may have at
most one `defaultOrgNodes` pick when the default grouping lacks Org Node
(error code `SingleDefaultOrgNodeRequired`). This includes flat templates
(`dataGrouping` None): without a Site level the grid shows one site.

`orgNodeTemplate` (`{ "id": ... }`, null = the physical structure) is the
template's org structure, and site picks in `orgNodes` and `defaultOrgNodes`
must belong to it (error code `SiteNotInStructure`). Report templates can let
viewers switch the org structure:

- `showOrgNodeTemplateFilter`: `true` lets viewers switch; `false` (default)
  fixes the report on `orgNodeTemplate`. Capture templates must leave it
  false (error code `StructureSwitchReportOnly`). Capture templates have no
  org structure: leave `orgNodeTemplate` empty (error code
  `CaptureRequiresCanonicalStructure`).
- `orgNodeTemplates`: the allowed org structures (`[{ "id": ... }]`). Empty
  means every org structure the viewer can access.
- `allowPhysicalStructure`: whether the physical structure is offered when
  switchable (default true).
- `orgNodeTemplate` is then the default structure and must be one of the
  allowed ones (error code `DefaultStructureOutsideLimit`).

Site picks belong to one structure, so while the structure is switchable:
`orgNodes` must be empty (`SiteLimitRequiresFixedStructure`); a fixed site
filter must have no `defaultOrgNodes` (`FixedSitesRequireFixedStructure`);
rows grouped without Org Node, or a grouping viewers can change, need
`showOrgNodeFilter: true` (`SwitchableStructureRequiresOpenSites`). An open site filter's
`defaultOrgNodes` apply to the default structure only; other structures start
at their root. Notifications always use the default structure. Dashboards have
their own org structure switch (see `reporting dashboards` above).

`filedUnder` (optional, `{ "id": "<discipline-id>" }`) files a capture, report
or dashboard template under a discipline in its template list. It doesn't
limit the template's metrics or rows (the Limit to disciplines do that).
`save` replaces it, so omit it or send `null` to leave the template unfiled;
`get --json | save` keeps it. `get` and `list` print it as `Filed Under`, and
the Excel workbooks carry it in a `Filed Under` column (the discipline's path).

`openingPeriod` (optional, `{ "id": 0 }`) is the period a viewer opens a report
or dashboard template on (capture templates don't have it): 0 = Latest completed
period (the default), 1 = Current period (the period of exactly the template's
interval that holds today; none if no period holds today), 2 = Viewer picks (no
default period). Omit it, or send an older payload, for Latest completed. An id
outside 0 to 2 is refused with "Opens on must be Latest completed period,
Current period or Viewer picks." `templates report-templates get` prints it as
`Opens On` (for example `Latest Completed`), `schema` and `sample` include it,
and the report and dashboard Excel workbooks carry it in an `Opens On` column
(`Latest Completed`, `Current`, `Viewer Picks`; blank or a missing column is
Latest Completed, an unknown value is a row error).

`rowOrder` (optional, report templates only) opens a value report with its
sites ordered by one metric's figure instead of by name:
`{ "metric": { "id": "<metric id>" }, "timePeriodOffset": 0, "highestFirst": true }`.
`timePeriodOffset` counts back from the latest period with figures for that
metric (`0`) to `-11`. Only sites move: sites with the same parent go by
figure when none of them has sites below it; any other set of siblings stays in
name order, so branches stay together. Blanks go last; equal figures go by
name. Omit it, or send `null`, for name order; `get --json |
save` keeps it. The save refuses it with `RowOrderExcludesProgress` on a
capture or validation progress report, `RowOrderRequiresSiteRows` when Site is
not a row level or a Discipline or Framework level sits above it,
`RowOrderPeriodOutOfRange` outside 0 to -11, and `RowOrderMetricNotInTemplate`
when the metric is not one the report shows (listed, or matched by its
filters). `save` checks the first three before calling the API. `templates
report-templates get` prints it as `Row Order` (for example
`Idle value, highest first, period offset 0`, or `Name`), and the Excel
workbook carries it in the `Row Order Metric`, `Row Order Period Offset` and
`Row Order Direction` (`Highest first`, `Lowest first`) columns; a blank metric
or missing columns is name order.

`icon`, `backgroundColor` and `image` (optional) are the template's gallery card
look, set as on a site: an icon class (`fa-solid fa-leaf`), a palette colour or
a hex (`success`, `#064181`), and `{ "type", "fileName", "data" }` with the
image as base64. A new image must be a PNG, JPEG, GIF or WebP of 24 KB or less;
a colour or image saved before that rule keeps saving unchanged. An image with
empty `data` but its `fileName` keeps the stored image. `save` replaces the
look, so `get --json | save` keeps it and leaving the fields out clears them.
`get` prints it as `Card` (icon, colour and image file name). The Excel
workbooks carry it in the `Card Icon`, `Card Background Color`, `Card Image
Type`, `Card Image File Name` and `Card Image Data` columns; a workbook without
them clears the look and warns. Sites, disciplines and framework nodes follow
the same image and colour rule, and `get --json` now includes their `image`.

`nameOnBand` (default `true`) puts the template's name on the card's colour or
image band, beside the icon, in white or black, whichever reads better; `false`
keeps the name below the band. A card with no colour and no image has no band,
so the setting changes nothing there. `get --json | save` keeps it, and a save
that leaves it out puts the name back on the band. When a band shows and the
name is below it, `get` adds `name below` to `Card`. The Excel column is
`Card Name On Band` (TRUE or FALSE); a blank cell or a workbook without the
column means TRUE, and the missing column is warned.

#### Get, schema and sample for capture and report templates

```bash
cap templates capture-templates schema [--json]
cap templates capture-templates sample [--json]
cap templates capture-templates get <id> [--json] [--include-bindings] [--include-metrics] [--output-version 2]
cap templates report-templates get <id> [--json] [--include-bindings] [--output-version 2]
```

`schema --json` prints the create contract (field lookups and the wrapper
property); `sample --json` prints a payload you can edit and pass to
`create --file`. Start every new template from them.

`get --json` prints the stored template as `create` and `save` take it,
including `spreadsheetTemplateMetrics` and `spreadsheetTemplateNarratives`.
`--include-bindings`, `--output-version 2` or, for capture templates only,
`--include-metrics` (with `--json`) wrap the same template in an envelope:
`{ "tenant": "...", "captureTemplate": {...}, "detailMode": "bindings" | "metrics", "warnings": [] }`
(`reportTemplate` for report templates, always `"detailMode": "bindings"`). Text output prints the settings, not
the metric list.

Payload fields not described elsewhere on this page:

| Field | Meaning |
|---|---|
| `includedDataTypes` | Row types, `{ "id" }`: Input, Calculation (reports only), Narrative. Empty on update keeps the stored types; a new capture template defaults to Input, a new report to Input and Calculation. Picks and narrative attribute filters of a switched-off type are cleared on save. |
| `metricTypes`, `showMetricTypeFilter` | Report only. A non-empty `metricTypes` is folded into `includedDataTypes` on save and stored empty; `showMetricTypeFilter` still gives viewers a metric type filter. |
| `spreadsheetTemplateMetrics` | The picked metrics, in `sortOrder`. Each may carry `friendlyName` / `translatedFriendlyNames` (the column label override, at most 250 characters, unique per language) and `bands`, and on a report `rowCells` (its picks for the columns for each row). A template with picks ignores the metric, discipline and framework attribute filters and shows no new metric until you add it. |
| `spreadsheetTemplateNarratives` | The picked narratives, in `sortOrder`; `null` keeps the stored ones. |
| `defaultExpandedLevels` | Tree levels open when the grid opens, 0 to 10; `null` opens all. |
| `metricTooltipProperties`, `metricTooltipAttributeTypeIds` | What the metric-name tooltip shows (same values as `metricPropertyColumns` and `metricAttributeTypeIds`); empty shows no tooltip. |
| `showConditionalFormatting`, `allowConditionalFormattingToggle` | Colour cells by the metric's bands, and let viewers switch it; both default to `true`. |
| `includeIntegratedInputs` | Capture: also show inputs fed by a data source; default `false`. |
| `showPendingFilter`, `showOnlyPending` | Capture: offer the "Needs my action" choice on the grid's Rows filter, and open on it. |
| `name` | At most 250 characters. |

There is no CLI or MCP preview for capture and report templates; preview is in
the web editor only. Use `lint` and `resolve-content` instead.

#### Lint a capture or report template

```bash
cap templates capture-templates lint --file template.json [--json]
cat template.json | cap templates report-templates lint [--json]
```

`lint` checks a template JSON (the same payload as `create` and `save`), from
`--file` or stdin, without saving it. There is no `--id`: to lint a saved
template, `get` it to a file first. A template that lists its metrics (`spreadsheetTemplateMetrics`) ignores the metric
attribute filters and the discipline and framework attribute filters, and also the disciplines and
frameworks (limits, defaults and viewer filters) unless they scope narratives that are shown and not
listed; one that lists narratives ignores the narrative attribute filters. `lint`, `save` and preview
clear what is ignored. **Errors** are exactly what `save` would reject; **warnings**
never block a save. Each issue has a stable `code`, a `message`, the top-level
`field` it belongs to (camelCase, empty when not tied to one field) and an
editor `stage` (`template` for the name, description and `filedUnder`, then
`data`, `layout` or `look`). An issue whose
message carries values (a limit, a range, narrative names) also has `params`,
by camelCase name, which `--json` passes through; the text output keeps
printing `message`. The exit code
is `2` when there is at least one error and `0` otherwise. `--json` prints the
API result unchanged: `{ "errors": [...], "warnings": [...], "notes": [...], "counts": {...} }`.
**Notes** (such as the row-type and nodes-below codes below) never block either. `counts` gives how many
`metrics`, `narratives`, `orgNodes`, `disciplines` and `frameworks` the template
resolves to, and `estimatedCells` for a metrics-as-columns template (the worst
case the wide-grid check uses).

| Code | Template | Meaning |
|---|---|---|
| `RowTypesExcludeBoundNarratives` | capture, report | Note: narratives are picked or filtered but Narrative is not in `includedDataTypes`, so `save` clears them. |
| `RowTypesExcludeBoundCalculations` | report | Note: calculation metrics are picked but Calculation is not in `includedDataTypes`, so `save` drops them. |
| `SiteDefaultMissing` | capture, report | The site filter is open and single-select, `orgNodes` limits it to more than one site, and `defaultOrgNodes` is empty: viewers start with no site. |
| `IntervalNotSet` | capture, report | `dataInterval` is not set, so the template shows days. |
| `NarrativesOutsideIntervalOrScope` | capture, report | Bound narratives no longer match `dataInterval`, the Limit to `orgNodes` or the Limit to `disciplines`. |
| `ShowsNoRows` | capture, report | The template resolves no metrics and no narratives, whatever the cause (row types, Limit to lists, picked lists, filters, a capture template's interval), so it shows no rows. The issue's `field` is `disciplines` when the template has Limit to disciplines, else `frameworks`, else the metric or narrative list. |
| `DisciplinesBelowLeftOut` | capture, report | Note: a Limit to discipline has disciplines below it that are not listed, so their metrics and narratives do not show. `params.names` lists each such pick with how many it leaves out, for example `Environmental (25)`. |
| `FrameworksBelowLeftOut` | capture, report | Note: the same for Limit to `frameworks`. |

Other error codes include `SingleOrgNodeRequired`, `SingleDefaultOrgNodeRequired`,
`DefaultOutsideLimit`, `SiteNotInStructure`, `StructureSwitchReportOnly`,
`DefaultStructureOutsideLimit`, `SiteLimitRequiresFixedStructure`,
`FixedSitesRequireFixedStructure`, `SwitchableStructureRequiresOpenSites`,
`MetricsInColumnsRequiresGrouping`, `TimePeriodsInRowsRequiresMetricsInColumns`,
`ExpandCalculationsRequiresRows`, `ExpandCalculationsRequiresRowGrouping`,
`RowOrderMetricNotInTemplate` (report row order on a metric the template does not show), `DuplicateNarratives`, `UnknownNarratives`
(a bound narrative that does not exist in the tenant), `UnknownOrgNodeTemplate`
and `BandMetricReferenceInvalid` (a range compares with its own metric or one
that does not exist). A range whose limit metric's unit has no conversion to the
row metric's unit reports `BandMetricUnitNotConvertible`, and a list metric compared with
a metric not on the same list reports `BandMetricDifferentList`, as input and calculation
lint do; widget templates report both codes the same way. Save refuses exactly
what `lint` reports as an error.

A template range that breaks a range rule reports that rule's own code, the same
code a metric or a widget reports: `BandsTooMany`, `BandFirstHasLowerBound`,
`BandLowerBoundRequired`, `BandLowerBoundNotAscending`, `BandBoundsReversed`,
`BandBoundHasValueAndMetric`, `BandColourNotToken`, `BandColourContrastTooLow`,
`BandRequireCommentNotAllowed` or `BandAutoValidateNotAllowed`, with `metric`,
`band` (the range's number, from 1) and `path` params. These replace the single
`BandsInvalid` code earlier versions reported. Overlapping ranges (`BandOverlap`)
and a gap between ranges (`BandCoverageGap`) are notes: they never block a save
or an Excel upload. Excel row errors and save errors on ranges start with the
code, for example `[BandBoundsReversed] bands[1].lowerBoundValue must be less
than or equal to upperBoundValue.`

#### Resolve what a capture or report template contains

```bash
cap templates capture-templates resolve-content (--file template.json | --id <guid>) [--json]
cap templates report-templates resolve-content (--file template.json | --id <guid>) [--json]
```

`resolve-content` lists the metrics and narratives a template resolves to,
sorted by name: the same list the template editor shows behind "See list", and
exactly as many items as the `counts` that `lint` returns. Give exactly one of
`--file` (a template JSON file, the same payload as `lint`) or `--id` (a saved
template, read first and sent as stored). Each template kind needs the same permission as its `lint` command (`Model.Manage` for capture templates, `Templates.Manage` for report templates). The template's own scope applies (limit picks and
attribute filters); your data permissions and viewer filters do not. A metric
excluded at every site a viewer can pick is not listed; one excluded at only some
of them is. Those sites are the "Limit to" sites (the Default sites, else the
"Limit to" ones, when the site filter is fixed); without picked sites,
exclusions are not applied. Exclusions never cascade to child sites. A list is
empty when the row types exclude it.

Text output is `Metrics (n)` and one name per line, a blank line, then
`Narratives (n)` the same way. `--json` prints the API result unchanged:
`{ "metrics": [{ "id": "...", "name": "..." }], "narratives": [...] }`.

After a successful `create` or `save` of a capture or report template, the CLI
runs `lint` and prints each warning to stderr as
`Warning: [Code] field: message`. With `--json`, the result is one document:
`{ "success": true, "id": "...", "warnings": [...] }`. If the warning check
itself fails, the save still succeeds and the CLI says it could not check; a
server without the Lint endpoint (404) is skipped silently.

`upload-excel` for capture and report templates applies the same rules before
saving. A template that `save` would reject is skipped and reported as an upload
error; the other templates in the file still save. Warnings are reported and the
template saves. Both use row 0 with the template name in front, for example
`Site Monthly: Narratives are selected, but Narratives is not one of the row
types, so they will not show.` The checks use the narratives in the sheet, or
the template's stored narratives when the sheet has no Narrative Name column.

The capture and report template workbooks carry each template's narratives in
a **Narrative** column group (`Narrative Name`, `Narrative Sort Order`), one
narrative per row below the template row, beside the metric rows. Download
writes names in the request language (fallback default), ordered by sort order.
On upload:

- With the `Narrative Name` column, the sheet's rows replace the template's
  narratives; a template with no narrative rows has its narratives removed.
- Without the column (a workbook downloaded before it existed), the stored
  narratives are kept.
- An unknown or ambiguous narrative name, or a GUID, is a row error on that
  cell. That template is not saved; the other templates in the file still
  save. Upload narratives (`model narratives`) before the templates.

#### Capture and report template workbooks

`download-excel` writes one row per template, then one child row per picked metric (and per narrative, see above).
Paths are the only key: no ids are written, and an upload resolves every org node, discipline and framework by its
path (sites within the template's default structure). Tree-node lists are written and read with `;` only, so a comma
inside a name is safe. Data Grouping lists are written with `, `; the other name lists use `;`.

- **Long lists.** A tree-node list (Org Nodes, Disciplines, Frameworks and the three Default lists) stays in one cell
  until it would pass Excel's 32,767-character limit; then that cell is left empty and each path goes on its own
  continuation row (all or nothing per column). Upload accepts both shapes, and a mix. A template's layout can
  change between downloads as its lists grow.
- **Errors.** An upload parses everything first. A template commits only when its whole block has no errors; later
  rows that repeat a rejected template's name are skipped, so no template is saved with part of its metrics. An
  unresolvable path is reported by row, column and path. Rule breaches still return HTTP 200 with `uploadErrors`;
  whole-template issues point at the template's first row and the Name column. The site rules
  (`SingleOrgNodeRequired`, `SingleDefaultOrgNodeRequired`, `DefaultOutsideLimit`) are errors on upload.

| Column | Kind | Notes |
|---|---|---|
| `Data Grouping`, `Data Interval`, `Show Discipline Filter`, `Show Org Node Filter`, `Show Framework Filter`, `Show Data Interval Filter`, `Allow Multi Org Node Select`, `Allow Multi Time Period Select`, `Show Only Rows With Values` | both | As the JSON fields. |
| `Show Rows With Values Filter`, `Show Change Requests`, `Allow Change Requests Toggle` | both | Missing or blank = false, without a warning. |
| `List Value Display` | both | Text, Number or TextAndNumber; missing or blank keeps the stored choice (Text for a new template), without a warning. |
| `Show Metrics In Columns` | both | On a template with no grouping level it imports as false with the warning "'Show Metrics In Columns' needs at least one grouping; using false." |
| `Show Time Periods In Rows` | both | After `Show Metrics In Columns`; missing = false; set without metrics as columns it imports as false with a warning. |
| `Allowed Data Grouping Levels` | both | Listed with `, `, for example `None, OrgNode, Discipline`. |
| `Default Org Nodes`, `Default Disciplines`, `Default Frameworks` | both | Same path format and overflow as the Limit to lists; missing = empty. |
| `Org Node Template`, `Show Org Node Template Filter`, `Org Node Templates`, `Allow Physical Structure` | both | Capture rows must leave the structure blank and the switch false (`StructureSwitchReportOnly`). `Org Node Templates`: names separated by `;`, blank = every structure the viewer can reach. `Allow Physical Structure`: missing = true. |
| `Metric Property Columns`, `Metric Attribute Type Columns` | both | Names separated by `;`; the default is Unit of Measure. |
| `Show Conditional Formatting`, `Allow Conditional Formatting Toggle` | both | Default true. |
| `Show Pending Filter`, `Show Only Pending` | capture | Offer, and open on, the Rows filter's needs-action choice. Default false. |
| `Sort Order` | metric row | Display order. |
| `Name Override` | metric row | The template's label for the metric, per language; blank falls back to the friendly name, then the name. A `Friendly Name` header is read the same way. A workbook without the column keeps stored overrides; over 250 characters is a row error. |
| `Bands` | metric row | Blank uses the metric's bands; `none` turns colouring off for this template. A workbook without the column keeps stored bands. |
| `Expand Calculations` | report | The editor calls it "Break calculations down into their inputs". |
| `Show Evidence` | report | Optional; missing = off. |
| `Measure`, `Completion Bands` | report | `Measure`: Value (default), Capture, Validation. `Completion Bands` in the bands text format; blank or missing = the defaults (`danger-subtle/text-primary; 40:warning-subtle/text-primary; 90:success-subtle/text-primary`); `none` colours nothing. |
| `Metric Types`, `Show Metric Type Filter` | report | `Metric Types` is read from older workbooks and folded into the row types (a list that leaves no metric row type keeps the row types); the template then stores none. `Show Metric Type Filter` gives viewers the metric type filter. |

#### Capture and report template grid reads

These apply to the grid endpoints behind `data input-values list` and `reporting computed-values list`, and to direct
API callers.

- **Interval.** Capture shows only inputs whose own interval is the requested interval; a report shows computed values
  at the requested interval whatever the metric's interval.
- **Sites.** Fixed filter, no picks: the template's default sites. Fixed, with picks: the picks that are also defaults.
  Open, no picks: the defaults. Open, with picks: the picks inside the Limit to list (all of them when the list is
  empty). Nothing left means no data. The web's All sites sends `allOrgNodes: true` with no `orgNodeKeys` (an empty list
  alone means the defaults); it is honoured only while the site filter is open.
- **Rows with values.** `showOnlyRowsWithValues` (default false) is applied on the server before paging and the total;
  zero counts as a value; with metrics as columns a row qualifies when any applicable metric at its site has a value.
  A request may send it (true, false, or null for the template default) only while `showRowsWithValuesFilter` is true.
- **Rows off target.** `showOnlyOffTarget` (default false) keeps only rows with a value its ranges colour Watch or Bad,
  on the server before paging and the total; ranges with no value and values with no ranges keep no row. It applies
  only while the template's conditional formatting is on (otherwise every row shows and `offTargetSuspended` is true).
  A request may send `offTargetOnly` only while `showOffTargetFilter` is true, and `conditionalFormatting: false` while
  `allowConditionalFormattingToggle` is true. Responses carry `offTargetApplied` and `offTargetHiddenCount` (all-clear
  rows left out); `data input-values list` and `reporting computed-values list` print `Showing only rows off target (N
  all clear not shown).` A scope with more values than the server checks at once is refused with HTTP 400, code
  `too_many_values_for_off_target`.
- **Viewer grouping.** A request may carry `dataGroupingChoice` (with `columnDataGroupingLevels`). While the template
  lets viewers regroup, the server uses it (null = the default) and answers 400 for a repeated level, a level outside
  `allowedDataGroupingLevels`, or a flat chain while None is not allowed; otherwise it is ignored. A choice without
  `columnDataGroupingLevels` puts every level on rows.
- **Expand calculations.** Child rows ignore the template's metric type, discipline, framework, attribute and picked
  list filters, but keep the viewer's discipline access and site exclusions. A template stored with expansion and
  metrics as columns loads with expansion off; the report ignores expansion when a viewer moves a level to columns.
- **Value column filter keys:** `timePeriod_{i}_metric_{key}`, or `timePeriod_{i}_group_{key}` with metrics as rows.
- **Metric columns and tooltips.** `metricPropertyColumns` render in enum order. Rows carry `metadataColumns` and
  `metadataValues`, the tooltip `tooltipColumns`; with metrics as columns the `take: 0` metadata response adds
  `metricTooltips` (one per metric, with base unit and precision; Unit Symbol shows the base unit's symbol, or its name when it has none). Aggregation and calculation phase use enum names;
  Formula and Calculation Phase are blank on input rows. `metricTooltipProperties` and
  `metricTooltipAttributeTypeIds` default to `[]` (no tooltip).
- **Wide grids.** The 400 body is `{ "error", "code": "WideGridCellLimit", "cells", "maxCells", "columns", "maxColumns" }`.
  The limits are the API's `WideGrid` options (`WarningCells`, `MaxCells`, `MaxColumns`). The save check's worst case is
  metrics × column groups × the periods in one year at the template's interval (the tenant's finest interval when
  viewers may change it) × 100 rows. The web viewer offers page sizes up to 100 on metrics-as-columns grids.
- **Downloads.** The report Excel download is one sheet: merged column headings, collapsible group headings, band
  colours, a note on each cell with files, and Who is next as the column after the row name (in every format). Excel
  stops at 150,000 rows or 2,000,000 cells by default; operators change the limits with the API's `ReportDocument`
  settings (`PdfMaxRows`, `PdfMaxCells`, `WordMaxRows`, `WordMaxCells`, `ExcelMaxRows`, `ExcelMaxCells`), because a
  download must finish inside the gateway's 100-second timeout.

**Save and lint responses.** A rejected `save` or `create` answers 400 with `errors` keyed by the camelCase field (for
example `orgNodes`), without codes; `lint` gives the codes. Lint `counts` come from the template's own settings only
(the caller's permissions and viewer filters do not apply): capture counts only inputs at the template's interval (and
data-fed inputs only when `includeIntegratedInputs` is true); sites are the picks, else the default structure's nodes
narrowed by the site attribute filters; `narratives` is 0 when Narrative is not a row type; `counts` is `null` when the
row types are not valid for the kind.

#### Get, schema and sample for org node templates

```bash
cap templates org-node-templates schema [--json]
cap templates org-node-templates sample [--json]
cap templates org-node-templates get <id> [--json] [--output-version 2]
```

`get --json` prints a short summary (id, name, description, type and
visibility mode). To read a template in full and change it, use
`get <id> --output-version 2 --json`: it prints
`{ "tenant": "...", "orgNodeTemplate": {...} }` with the whole stored template,
and `save --file`, `create --file` and `lint --file` accept that output as it
is (they unwrap `orgNodeTemplate`).

```bash
cap templates org-node-templates get <id> --output-version 2 --json > template.json
# edit template.json
cap templates org-node-templates lint --file template.json --json
cap templates org-node-templates save --file template.json
```

Payload fields (`sample --json | jq '.payload'` prints a filled example):

| Field | Meaning |
|---|---|
| `name`, `description` | Name at most 250 characters, without `<`, `>`, `;`, tabs or line breaks; unique in the workspace. |
| `orgNodeTemplateType` | `{ "id": 0 }` Rule Based, the only type. Manual (`1`) is refused. |
| `visibilityMode` | `{ "id": 0 }` Full Projected Hierarchy (default): the groups with every org node and its own structure below. `1` Grouping Nodes Only: only the groups; needs at least one grouping. `2` Hierarchy Below Groupings: like 0, but a nested group's org nodes sit below the group they belong to, so a top-level group is not repeated under each value. |
| `orgNodeTemplateGroupings` | `[{ "orgNodeAttributeType": { "id" }, "sortOrder" }]`: the attribute types that build the tree, `sortOrder` 1 at the top. One per attribute type. Org nodes without a value go into an `Unknown` group. Empty gives a flat list of the filtered org nodes. |
| `orgNodeTemplateFilters` | `[{ "id": <attribute type id>, "selectedValues": [{ "id": <value id> }] }]`: an org node must carry one of the values of each listed type (values inherit down the tree). Take value ids from `cap masterdata org-node-attribute-types list --json` (`valueDetails[].id`); names alone are not enough. |
| `translatedNames`, `translatedDescriptions` | Per-language names; `[]` uses `name` and `description` in your language. |

Save rebuilds the template's org nodes at once, in the same transaction, and
matches existing ones by path so their values stay. An org node the rule no
longer produces is removed with the setup made on it.

Lint and save answers:

| Code or status | When |
|---|---|
| `NameNotUnique` | A new template takes a name the workspace already uses. |
| `InvalidFilterValue` | A filter value id is not a value of that attribute type in this workspace. |
| `NameRequired`, `NameTooLong`, `NameHasUnsafeCharacters` | Name missing, over 250 characters, or holding `<`, `>`, `;`, tabs or line breaks. |
| `TemplateTypeRequired`, `RuleBasedOnly` | Type missing or not Rule Based. |
| `VisibilityModeRequired`, `VisibilityModeUnsupported` | Visibility mode without an id, or an id other than 0, 1 or 2. |
| `GroupingRequired` | Grouping Nodes Only without a grouping. |
| `RollDownBlankOnUnanchoredGroups` (warning) | A top-level group has no physical org node of the same name above its org nodes, and the workspace has Roll Down inputs: targets, factors and limits, and the ratios and bands that use them, are blank on those groups. Never blocks a save; `upload-excel` lists it as an upload warning. Fix: group first by an attribute whose one value is set on the root, then use visibility mode 2. |

`create` and `save` lint first and stop on errors. Save called without lint refuses the same errors as a 400 with
the message under its field (`name`, `orgNodeTemplateFilters`). Permissions: `list`, `get`,
`lint` and `download-excel` need `Templates.View`; `create`, `save` and
`upload-excel` need `Templates.Manage`; `delete` needs `Templates.Delete`. You
see only the templates you are granted. There is no CLI preview of an unsaved
template's tree: save it and list its org nodes with
`cap masterdata org-nodes list --template <id> --json`.

### Update Existing Item

```bash
cap <domain> <entity> save --file input.json [--json]
# OR
echo '{...}' | cap <domain> <entity> save [--json]
```

**Note:** Input JSON must include the `id` field for updates. For widget templates using auto-wrap, place the `id` in the inner object (alongside `name`, `widgetType`, etc.) - the CLI preserves it when wrapping.

### Create Widget Template

Widget templates support auto-wrapping - you can provide the inner object without the `widgetTemplate` wrapper:

```bash
# InfoCard (auto-wrapped - recommended)
echo '{
  "name": "Energy Usage Card",
  "title": "Energy Usage",
  "footnote": "#trend[<delta-calculation-metric-id>] since @[period:-1]",
  "widgetType": { "id": 0, "name": "InfoCard" },
  "discipline": { "id": "<discipline-id>" },
  "dataRangeMode": { "id": 1, "name": "Static" },
  "dataInterval": { "id": 2, "name": "Month" },
  "metricSelectionMode": { "id": 0, "name": "Static" },
  "timePeriodAggregationMethod": { "id": 1, "name": "Sum" },
  "styleConfiguration": {
    "panel": { "borderRadius": 8, "borderColor": "border", "borderWidth": 1, "backgroundColor": "surface", "fontFamily": "theme" },
    "title": { "foregroundColor": "text-primary", "fontWeight": "Bold", "fontSize": 14, "borderWidth": 0 },
    "value": { "foregroundColor": "text-primary", "fontWeight": "Bold", "fontSize": 32 },
    "trend": {
      "fontWeight": "Normal",
      "showLabel": false,
      "up": { "color": "success", "icon": "arrow-up" },
      "down": { "color": "danger", "icon": "arrow-down" },
      "flat": { "color": "neutral", "icon": "equals" },
      "unknown": { "color": "neutral", "icon": "none" }
    }
  },
  "dataItems": [
    {
      "metric": { "id": "<metric-id>" },
      "metricPartitioningMode": { "id": 0, "name": "None" },
      "timePeriodAggregationMethod": { "id": 1, "name": "Sum" },
      "partitioningRankMode": { "id": 0, "name": "None" },
      "partitioningRankLimit": null,
      "dataPeriodStart": 0,
      "dataPeriodEnd": 0,
      "sortOrder": 1
    },
    {
      "metric": { "id": "<delta-calculation-metric-id>", "name": "Delta Calculation metric" },
      "name": "Delta",
      "metricPartitioningMode": { "id": 0, "name": "None" },
      "timePeriodAggregationMethod": { "id": 1, "name": "Sum" },
      "partitioningRankMode": { "id": 0, "name": "None" },
      "partitioningRankLimit": null,
      "dataPeriodStart": 0,
      "dataPeriodEnd": 0,
      "sortOrder": 2
    }
  ]
}' | cap templates widget-templates create --json
```

Info Card comparisons use ordinary selected metrics, Calculation metrics, and display-property tokens. Raw API/CLI JSON uses stored GUID-form tokens such as `[metric-guid]`, `[metric-guid]|-1|`, `#trend[metric-guid]`, `{narrative-guid}`, `{narrative-guid}|-1|`, or `{narrative-guid}#period`; the widget editor and Widget Template Excel use metric names (`[Metric Name]`) and narrative names (`{Narrative Name}`) and transpose them to GUIDs internally. Narrative tokens are allowed only in TextBlock, InfoCard and Table title, subtitle (TextBlock), description, and footnote; find narrative ids with `cap model narratives list --json`. Widget Template Excel preserves the same bounded style contract in the `Info Card Style` JSON column; do not add target, benchmark, prior, delta, or delta-percent columns or CLI-only fields.

Info Card style JSON is schema-limited. `fontFamily` must be one of `theme`, `sans`, `serif`, `mono`, `nunito`, `roboto`, `poppins`, or `arial`; `fontSize`, `borderWidth`, and panel `accentWidth` are bounded integers. `accentSide` and `accentWidth` are panel-only fields. A border renders only with positive `borderWidth` plus safe `borderColor`; a panel accent edge renders only with `accentSide`, positive `accentWidth`, and safe `accentColor`.

Trend presentation is configured per Info Card through `styleConfiguration.trend`. Direction keys are `up`, `down`, `flat`, and `unknown`; each direction accepts a registry `color` token or hex value and a bounded `icon` token. Use `icon: "none"` for color-only trends. Do not use raw CSS classes, FontAwesome class names, HTML, scripts, `rgb(...)`, `var(...)`, or `url()` values.

```bash
# PieChart
echo '{
  "name": "Waste Breakdown",
  "widgetType": { "id": 1, "name": "PieChart" },
  "discipline": { "id": "<discipline-id>" },
  "dataRangeMode": { "id": 0, "name": "Dynamic" },
  "dataInterval": { "id": 2, "name": "Month" },
  "metricSelectionMode": { "id": 0, "name": "Static" },
  "showLegend": true,
  "pieChartWidgetTemplateType": { "id": 1, "name": "Donut Chart" },
  "centerMode": { "id": 2, "name": "Metric Value" },
  "centerStaticText": null,
  "centerMetricId": "<total-waste-metric-id>",
  "centerMetricLabel": null,
  "centerNumberFormat": { "precision": 2, "magnitude": "Millions" },
  "legendValueMode": { "id": 1, "name": "Value" },
  "sliceLabelMode": { "id": 3, "name": "Label and Value" },
  "timePeriodAggregationMethod": { "id": 1, "name": "Sum" },
  "styleConfiguration": {
    "panel": { "backgroundColor": "surface", "borderColor": "border", "borderWidth": 1, "borderRadius": 8, "padding": 20 },
    "title": { "foregroundColor": "text-primary", "fontWeight": "Bold", "fontSize": 18 },
    "chartArea": { "backgroundColor": "surface", "padding": 8 },
    "slices": { "opacity": 0.9 },
    "sliceBorders": { "borderColor": "surface", "borderWidth": 2 },
    "ticks": { "borderColor": "border", "borderWidth": 1, "opacity": 0.75 },
    "legendValues": { "foregroundColor": "text-secondary", "fontWeight": "Bold", "fontSize": 13 },
    "donutCenter": { "foregroundColor": "text-primary", "fontWeight": "Bold", "fontSize": 28 },
    "stateMessages": { "foregroundColor": "warning" }
  },
  "dataItems": [
    {
      "metric": { "id": "<metric-id>" },
      "metricPartitioningMode": { "id": 0, "name": "None" },
      "timePeriodAggregationMethod": { "id": 1, "name": "Sum" },
      "partitioningRankMode": { "id": 0, "name": "None" },
      "partitioningRankLimit": null,
      "showInLegend": true,
      "showTooltip": true,
      "sortOrder": 1,
      "presentation": {
        "slice": { "backgroundColor": "#4a90d9" },
        "legendValue": { "fontWeight": "Bold", "foregroundColor": "text-secondary" },
        "tooltip": { "fontSize": 12, "foregroundColor": "text-primary" },
        "sliceLabels": { "fontSize": 12, "foregroundColor": "text-primary" }
      },
      "numberFormat": { "precision": 1, "magnitude": "Thousands" }
    }
  ]
}' | cap templates widget-templates create --json

# XYChart (time series) - axes required, each data item must reference an axis.
# None is intentional here because the chart keeps one point per period.
echo '{
  "name": "Monthly Trend",
  "widgetType": { "id": 2, "name": "XYChart" },
  "discipline": { "id": "<discipline-id>" },
  "dataRangeMode": { "id": 0, "name": "Dynamic" },
  "dataInterval": { "id": 2, "name": "Month" },
  "metricSelectionMode": { "id": 0, "name": "Static" },
  "showLegend": true,
  "invertAxes": false,
  "styleConfiguration": {
    "categoryAxis": { "labelRotation": 45, "labelDensity": "Comfortable" },
    "series": { "strokeWidth": 2 }
  },
  "axes": [{ "name": "Value", "dynamicAxis": false }],
  "timePeriodAggregationMethod": { "id": 0, "name": "None" },
  "dataItems": [
    {
      "metric": { "id": "<metric-id>" },
      "xyChartWidgetTemplateDataItemType": { "id": 2, "name": "Line" },
      "xyChartWidgetTemplateAxis": { "name": "Value", "dynamicAxis": false },
      "presentation": {
        "series": { "color": "#1565C0" }
      },
      "timePeriodAggregationMethod": { "id": 0, "name": "None" },
      "showInLegend": true,
      "showTooltip": true,
      "sortOrder": 1
    }
  ]
}' | cap templates widget-templates create --json

# Table dashboard table with Dynamic Narrative Scope
echo '{
  "name": "Portfolio KPI Matrix",
  "title": "Portfolio KPI Matrix",
  "widgetType": { "id": 4, "name": "Table" },
  "discipline": { "id": "<discipline-id>" },
  "dataRangeMode": { "id": 1, "name": "Static" },
  "dataInterval": { "id": 3, "name": "Quarter" },
  "dataPeriodStart": -3,
  "dataPeriodEnd": 0,
  "metricSelectionMode": { "id": 0, "name": "Static" },
  "timePeriodAggregationMethod": { "id": 1, "name": "Sum" },
  "dataGrouping": { "id": 1, "name": "OrgNode" },
  "orgNodeRowSelectionMode": { "id": 0, "name": "Children" },
  "showOnlyRowsWithValues": true,
  "showMetricValue": true,
  "metricPropertyColumns": [{ "id": 0, "name": "Unit of Measure" }],
  "showMetricsInColumns": false,
  "missingValuePlaceholder": "-",
  "dataItems": [
    {
      "metric": { "id": "<revenue-metric-id>", "name": "Revenue" },
      "metricPartitioningMode": { "id": 0, "name": "None" },
      "timePeriodAggregationMethod": { "id": 1, "name": "Sum" },
      "partitioningRankMode": { "id": 0, "name": "None" },
      "partitioningRankLimit": null,
      "sortOrder": 0,
      "bands": [
        { "backgroundColor": "danger-subtle", "foregroundColor": "text-primary" },
        { "lowerBoundValue": 90, "backgroundColor": "warning-subtle", "foregroundColor": "text-primary" },
        { "lowerBoundValue": 95, "backgroundColor": "success-subtle", "foregroundColor": "text-primary" }
      ]
    }
  ],
  "metricAttributeTypeIds": ["<sector-attribute-type-id>"],
  "includedDataTypes": [{ "id": 0, "name": "Input" }, { "id": 1, "name": "Calculation" }, { "id": 2, "name": "Narrative" }],
  "narrativeDisciplineFilters": [
    { "id": "<discipline-id>", "name": "Finance" }
  ],
  "narrativeFrameworkFilters": [],
  "narrativeMetricAttributeFilters": [],
  "narrativeDisciplineNodeAttributeFilters": [],
  "narrativeFrameworkNodeAttributeFilters": [],
  "narrativeAttributeFilters": [],
  "narratives": [],
  "styleConfiguration": {
    "rowLabelHeader": "Company",
    "zebraStripeColor": "surface",
    "gridHeader": {
      "foregroundColor": "text-primary",
      "fontWeight": "Bold",
      "textTransform": "Uppercase",
      "letterSpacing": 1
    },
    "valueCells": {
      "textAlign": "End"
    }
  }
}' | cap templates widget-templates create --json
```

> **Note:** The CLI auto-wraps JSON in `{"widgetTemplate": {...}}` if the root object has `name` or `widgetType` properties. You can also use the explicit wrapper format if preferred.

### Widget Value Selection

Widget templates can carry advanced `valueSelectionConfig` in JSON create/save
payloads and widget-template Excel import/export. The
same validator runs for API, CLI JSON, and Excel upload, so unsupported matrix
cells and unknown nested fields fail consistently.

Selection runs over every value the widget reads before it orders and limits them. Over 2,000 value cells it warns
(`DASHSELECT_PROJECTION_THRESHOLD_EXCEEDED`); over 10,000 a table renders no rows and warns
(`DASHSELECT_PROJECTION_HARD_LIMIT_EXCEEDED`). Narrow the sites, periods or metrics. A table ranks each site on its
stored value for the latest period picked; it never combines periods.

Use schema and sample commands to inspect the editable shape:

```bash
cap templates widget-templates schema --widget-type info --json
cap templates widget-templates schema --widget-type pie --json
cap templates widget-templates schema --widget-type xy --json
cap templates widget-templates schema --widget-type table --json
cap templates widget-templates schema --widget-type textblock --json
cap templates widget-templates schema --widget-type gauge --json
cap templates widget-templates sample --widget-type pie --json
```

#### Dynamic Metric Selection And Metric-Set Value Selection

`widgetTemplate.metricSelectionMode` controls whether a widget lists explicit
metrics or resolves metrics from scope filters:

| Mode | `metricSelectionMode` | Behavior |
|------|------------------------|----------|
| **Static** | `{ "id": 0, "name": "Static" }` | You list each metric explicitly in `widgetTemplate.dataItems[]`. |
| **Dynamic** | `{ "id": 1, "name": "Dynamic" }` | The metrics are resolved at render time from the metric-scope filters below. A dynamic Table template may keep `dataItems` as overrides of the matching metrics they name (label, `numberFormat`, `bands`); they do not limit or order the metrics. Info Card/Pie dynamic samples omit explicit `dataItems`. |

In Dynamic mode the metric set is scoped by these widget-level filter arrays.
Every array is optional; an **empty array selects all** along that axis, and you
add `{ "id", "name" }` entries to narrow it:

| Filter field | Narrows the set by |
|--------------|--------------------|
| `metricTypeFilters` | Metric type: `{ "id": 0, "name": "Input" }` and/or `{ "id": 1, "name": "Calculation" }` |
| `metricDisciplineFilters` | Discipline node(s) |
| `metricFrameworkFilters` | Framework node(s) |
| `metricAttributeFilters` | Metric attribute value(s); `"exclude": true` makes an entry "is not" (untagged metrics stay; an "is not" entry alone is not the filter a Dynamic widget needs) |
| `disciplineAttributeFilters` | Legacy name-based discipline attribute filter(s), "is" only; the editor converts them to `disciplineNodeAttributeFilters` on save |
| `frameworkAttributeFilters` | Legacy name-based framework attribute filter(s), "is" only; the editor converts them to `frameworkNodeAttributeFilters` on save |
| `disciplineNodeAttributeFilters` | Discipline attribute value(s); `"exclude": true` makes an entry "is not" (an "is not" entry alone is not the filter a Dynamic widget needs) |
| `frameworkNodeAttributeFilters` | Framework attribute value(s); `"exclude": true` makes an entry "is not" (drops a metric linked to any framework node with the value; metrics with no framework link stay; an "is not" entry alone is not the filter a Dynamic widget needs) |

For Table templates in Dynamic metric mode, author at least one non-empty
metric-scope filter family: `metricDisciplineFilters`,
`metricFrameworkFilters`, `metricAttributeFilters`, `disciplineAttributeFilters`,
or `frameworkAttributeFilters`. A table ignores `metricTypeFilters`: its row
types (`includedDataTypes`) say which metric types it shows, and `save` folds
any metric types it is sent into them. Empty arrays still mean "all" for an authored
axis once Dynamic mode has a non-empty filter family.

A Table template has one period window in every `dataRangeMode`: with Static,
set the widget-level `dataPeriodStart` and `dataPeriodEnd` (lint error
`PeriodWindowRequired` when missing); with SelectedYear (id 2) the window is the
periods of the viewer's year up to their last selected period, and no offsets are
set. A table refuses SelectedYearToLatestData (id 3) with
`DataRangeModeNotSupported`. Table `dataItems[]` take no window.

To sort and Top/Bottom-rank either a dynamically-resolved Info Card/Pie metric
set or an explicit static chart/card metric set, attach a **widget-level**
`valueSelectionConfig` with `ownerScope: "WidgetDynamicMetricSet"` (see the
example further below). In Static mode, keep explicit `dataItems[]`; the engine
treats the candidates as a static metric set and updates the render order from
the selected values. This is distinct from partitioned per-data-item selection,
which uses `ownerScope: "DataItem"` on `dataItems[].valueSelectionConfig`. Do not
combine widget-level static metric-set selection with data-item-level selection
on the same static chart/card.

**Dynamic metric-set value selection** is limited to Info Card and Pie Chart.
XY Chart has no dynamic metric discovery (use explicit static XY data items). The
one exception is a scatter by metric attribute: each row names one sample metric,
and the chart finds the metric with the same `scatterRowAttributeTypeId` value for
every value of `scatterPointAttributeTypeId`.
Table widgets do support Dynamic metric selection through Metric Scope
(discipline/framework filters and attribute filters), but
Table ranking/filtering uses the separate `TableRows` owner scope over resolved
rows, not `WidgetDynamicMetricSet`. Run
`cap templates widget-templates schema --widget-type table --json` to inspect
the Table metric, narrative, custom-column, and style fields.

Supported owner scopes:

| Scope | JSON location | Supported widgets |
|-------|---------------|-------------------|
| `DataItem` | `widgetTemplate.dataItems[].valueSelectionConfig` | Info Card, Pie Chart, XY Chart partitioned data items |
| `WidgetDynamicMetricSet` | `widgetTemplate.valueSelectionConfig` | Static Info Card, Pie Chart, and XY metric sets; Dynamic Info Card and Pie Chart metric sets |
| `TableRows` | `widgetTemplate.valueSelectionConfig` | Table row filtering, ordering, and Top/Bottom rank |

XY Chart does not support Dynamic mode metric-set discovery; create explicit
static XY data items, then use widget-level `WidgetDynamicMetricSet` selection
to order or Top/Bottom-rank that configured set.

All enum values in `valueSelectionConfig` are serialized as **bare strings**
(e.g. `"rankMode": "Top"`), not `{ "id", "name" }` objects. The config object
rejects unknown members, so misspelled or stale fields fail validation.

**Config fields:**

| Field | Type / values | Rule |
|-------|---------------|------|
| `ownerScope` | `DataItem`, `WidgetDynamicMetricSet`, `TableRows` | Must match the JSON location (see table above) |
| `valueSelector` | object (see selector kinds below) | Required |
| `orderMode` | `None`, `ValueAscending`, `ValueDescending` | |
| `rankMode` | `None`, `Top`, `Bottom` | |
| `rankLimit` | integer `1`..`1000` (MaxPageSize) | Required when `rankMode` is `Top`/`Bottom`; must be omitted otherwise |
| `nullPlacement` | `Last`, `DefaultLast` | Only `Last`/`DefaultLast` are authorable; authoring `First` is rejected |
| `tableRowScope` | `All`, `LeafOrgNodes` | Optional, TableRows only. `LeafOrgNodes` filters OrgNode + metrics-as-columns tables to leaf row candidates before predicates, order, and Top/Bottom rank |
| `predicates` | array, max 5 | Filters applied before ranking (see below) |
| `diagnosticsLabel` | string (optional) | Free-text label echoed in selection diagnostics output |
| `boundsWarningMode` | `Default`, `Warn`, `Suppress` (optional) | Controls advisory warnings when the projected element count is large |

**Selector kinds** (`valueSelector.selectorKind`):

| Scope | Supported `selectorKind` | Required selector fields |
|-------|--------------------------|--------------------------|
| `DataItem`, `WidgetDynamicMetricSet` | `AggregatedRange` | `aggregationMethod` (`Sum`/`Average`/`LastValue`/`Min`/`Max`), `fallbackWhenMissing` (`None`/`TreatAsNull`/`Reject`) |
| `TableRows` | `TableMetricAggregate`, `TableRowAggregate` | `aggregationMethod`, `fallbackWhenMissing`; `TableMetricAggregate` also takes `tableColumnKey` (e.g. `"metric:<metric-guid-n>"`). `TableRowAggregate` must not carry `tableColumnKey`. |

**How a table ranks.** A table row ranks, and is filtered, on the value stored for its metric at its site for the
viewer's period: the latest period the viewer picks (with fixed periods, the period they run up to), at that period's
own type, whatever interval the columns show. A table with quarter columns and FY 26 picked ranks on each site's FY 26
value. A table that fixes a coarser interval (`showDataIntervalFilter: false`) ranks on that interval's period holding
the picked one: a yearly table with Mar 2026 picked ranks on the year holding March. The table never adds up or averages its columns to rank, so `aggregationMethod` is still required but a table
does not read it. A site with no stored value for that period ranks last; ties keep the site path order. Narrative
rows never take a rank slot: each kept site's narratives follow it. With sites on columns a row has no site, so it has
no value to rank or filter on: rank needs OrgNode on rows (`ValueSelectionNeedsSiteGrouping`).

**Predicates** (`predicates[]`, max 5, applied before ranking):

| Field | Type / values | Rule |
|-------|---------------|------|
| `predicateType` | `Value`, `Null` | |
| `operator` | Value: `GT`, `GTE`, `LT`, `LTE`, `EQ`, `NE`, `Between`. Null: `IsNull`, `IsNotNull` | Operator set depends on `predicateType` |
| `operandKind` | `Number`, `Metric` (Value predicates only) | Defaults to `Number` |
| `lowerValue` | number | `Number` operand: required for all Value operators |
| `upperValue` | number | `Number` operand: required only for `Between` |
| `metricId` / `metricStableKey` | GUID / stable key | `Metric` operand: exactly one required; cannot use `Between`; cannot carry numeric values |
| `tolerance` | number ≥ 0 (optional) | Negative tolerance is rejected |

`Null` predicates carry no operand fields (no `operandKind`, `lowerValue`,
`upperValue`, `metricId`, or `metricStableKey`). `Metric` operand predicates are
not supported in dynamic metric-set selection (`WidgetDynamicMetricSet`); use
`Number` operands there.

In the widget-templates Excel workbook's **Value Selection Config** cell, name each
metric with `metricName` (its plain name), so the workbook works in any tenant.
`metricId` and `metricStableKey` are refused there; JSON `save` is unchanged. A
workbook from before this rule still uploads a ranked table: its `metricStableKey`
gives way to the metric its `tableColumnKey` names.

Example dynamic Pie Top 5 (with a Number-operand filter):

```json
{
  "name": "Top Inputs | Pie",
  "widgetType": { "id": 1, "name": "Pie Chart" },
  "metricSelectionMode": { "id": 1, "name": "Dynamic" },
  "valueSelectionConfig": {
    "ownerScope": "WidgetDynamicMetricSet",
    "valueSelector": {
      "selectorKind": "AggregatedRange",
      "aggregationMethod": "Sum",
      "fallbackWhenMissing": "TreatAsNull"
    },
    "orderMode": "ValueDescending",
    "rankMode": "Top",
    "rankLimit": 5,
    "nullPlacement": "Last",
    "tableRowScope": "LeafOrgNodes",
    "predicates": [
      {
        "predicateType": "Value",
        "operator": "GTE",
        "operandKind": "Number",
        "lowerValue": 0
      }
    ],
    "diagnosticsLabel": "Top 5 inputs by sum",
    "boundsWarningMode": "Warn"
  }
}
```

Example Table row selection (Top 5 rows by a metric column, with a Metric-operand filter):

```json
{
  "name": "Top Sites | Table",
  "widgetType": { "id": 4, "name": "Table" },
  "valueSelectionConfig": {
    "ownerScope": "TableRows",
    "valueSelector": {
      "selectorKind": "TableMetricAggregate",
      "aggregationMethod": "Sum",
      "tableColumnKey": "metric:<metric-guid-n>",
      "fallbackWhenMissing": "TreatAsNull"
    },
    "orderMode": "ValueDescending",
    "rankMode": "Top",
    "rankLimit": 5,
    "nullPlacement": "Last",
    "predicates": [
      {
        "predicateType": "Value",
        "operator": "GT",
        "operandKind": "Metric",
        "metricStableKey": "<threshold-metric-guid-n>"
      }
    ]
  }
}
```

> `tableColumnKey` uses the stored `metric:<guid>` form where `<guid>` is the
> metric ID without dashes (the `N` GUID format). The save-ready `table` sample
> uses `{ "predicateType": "Null", "operator": "IsNotNull" }`. Comparing a
> column with itself filters most rows.

Partitioned data items (Children/Descendants) support per-data-item selection at
`widgetTemplate.dataItems[].valueSelectionConfig` with `ownerScope: "DataItem"`;
it is rejected on unpartitioned items. Run
`cap templates widget-templates sample --widget-type info --json` for a
ready-to-edit example that carries the widget-level static metric-set
`valueSelectionConfig` instead.

Excel stores `valueSelectionConfig` as a single JSON-in-cell column. A blank cell
means no value-selection config, and upload rejects stale/removed fields such as
`changeFilter`, `moversMode`, and `includeOnlyChanged`, as well as removed
change-typed predicate types (`AbsoluteChange`, `PercentChange`, `SignChange`).

Pie and donut templates use the same shared WidgetTemplate API and CLI command surface as the existing widget types. Manage them with `cap templates widget-templates list|get|get-bulk|create|save|delete|download-excel|upload-excel`, and render live data with `cap reporting widgets pie-chart ...`.

**Pie/donut display fields:**

| JSON field | Excel column | Values / default | Rule |
|------------|--------------|------------------|------|
| `pieChartWidgetTemplateType` | `Pie Chart Type` | `0` Pie Chart, `1` Donut Chart | Required for pie widgets (`PieChartTypeRequired`) |
| `centerMode` | `Center Mode` | `0` None, `1` Static Text, `2` Metric Value; default `None` | Donut Chart only (`PieCenterNeedsDonut`) |
| `centerStaticText` | `Center Static Text` | Free text | Required when `centerMode.id` is `1`; disallowed for Metric Value |
| `centerMetricId` | `Center Metric` (by name) | Metric GUID in JSON; `""` or `null` is not picked | Required when `centerMode.id` is `2`; disallowed for Static Text |
| `centerMetricLabel` | `Center Metric Label` | Optional text | Optional override for Metric Value centers; if blank, render uses metric friendly name, then metric name |
| `legendValueMode` | `Legend Value Mode` | `0` Hidden, `1` Value; default `Value` | Stored enum behind the UI's **Show Legend Value** checkbox; controls numeric values in visible legend rows, not row visibility |
| `sliceLabelMode` | `Slice Label Mode` | `0` Hidden, `1` Label, `2` Value, `3` Label and Value; default `Hidden` | Controls labels rendered on slices, separate from tooltips and legend rows |

Widget-template Excel download/upload includes the display columns above. On upload, `Center Metric` names the center metric (an exact-name lookup). Legacy workbooks that omit the new columns continue to import with defaults.

The dashboard editor presents `centerMetricId` through the searchable metric grid picker. The CLI and Excel contracts still use the explicit metric ID/name fields so imports remain stable and diffable.

Table templates use the same shared WidgetTemplate API and CLI command surface as the existing widget types. Manage them with `cap templates widget-templates list|get|get-bulk|create|save|delete|download-excel|upload-excel`, and set the widget type to `{ "id": 4, "name": "Table" }` in JSON or the corresponding Table widget type in Excel. Table data comes from selected Input or Calculation metrics, their ComputedValues, and optional dynamic or static narrative rows; do not encode hidden widget-only calculations in the template.

TextBlock templates use the same shared WidgetTemplate API, CLI command surface, and widget-template Excel download/upload workflow. Manage them with `cap templates widget-templates list|get|get-bulk|create|save|delete|download-excel|upload-excel`, set the widget type to `{ "id": 6, "name": "TextBlock" }`, and render live data with `cap reporting widgets text-block ...`. TextBlock discovers metrics and narratives from explicit tokens in `title`, `subtitle`, `description`, and `footnote` (for example `"description": "{<narrative-id>}|-1|"`); do not create hidden `dataItems[]` rows for those references. Excel roundtrips `Subtitle` and `Text Block Style` columns alongside the existing title/description/footnote fields.

Gauge templates use the same shared WidgetTemplate API and CLI command surface. Set the widget type to `{ "id": 7, "name": "Gauge" }`; `cap templates widget-templates sample --widget-type gauge --json` emits a save-ready one. A gauge shows one metric (`dataItems` holds one row, `GaugeOneMetricOnly` otherwise) at one site. `gaugeShape` is Half Dial (0), Arc Dial (1) or Solid (2). The scale fields (`gaugeStartAtZero`, `gaugeMinimum`, `gaugeMaximum`, `gaugeMajorStep`, `gaugeMinorTicksPerStep`, `gaugeLogarithmic`) mean what an XY chart's value-axis fields mean; `gaugeShowRangeName` and `gaugeShowDistance` default to true. The style's `rangeColours` (`strong`, `asSet`, or `custom` with `rangeColourMap`) and `rangeRoomPercent` (0 to 50, default 10) set how inherited ranges are drawn and the room past an open outer range. Render live data with `cap reporting widgets gauge ...`; see [Configure Gauge Styles](../recipes/configuration/configure-gauge-styles.md).

AI Summary templates use the same shared WidgetTemplate API and CLI command surface. Set the widget type to `{ "id": 3, "name": "AISummary" }`; `cap templates widget-templates sample --widget-type ai-summary --json` emits a save-ready one. `scope` is `Peers` (0, its section and the sections beside it; alone in its own section it covers the other sections on its tab), `Descendants` (1, its section and below) or `PickedMetrics` (2, the metrics in `dataItems`, each with the same `metricPartitioningMode`: `None`, `Children` or `Descendants`). A section scope keeps no `dataItems`. `leaveOutWidgetTypes` drops widget types from a section scope; `maxInsights` is 1 to 8 (`AISummaryMaxInsightsOutOfRange`; the AI writes at most 5 findings, so a higher maximum shows no more); `insightTypes` needs at least one kind (`AISummaryInsightTypesRequired`); `insightOrder` is `AsWritten` or `SeverityFirst`. A dashboard placement points at the template like any other widget. Excel roundtrips the AI Summary columns (Scope, Leave Out, Max Insights, Insight Types, Order, AI Summary Style).

**Widget Types:**
| ID | Name | Use Case |
|----|------|----------|
| 0 | InfoCard | Single KPI value |
| 1 | PieChart | Part-to-whole breakdown |
| 2 | XYChart | Time series / trends |
| 3 | AISummary | Checked AI insights about a section's widgets or picked metrics |
| 4 | Table | Dashboard grid/table render |
| 6 | TextBlock | Metric-aware dashboard text |
| 7 | Gauge | One metric at one site on a dial of its ranges |

**Table validation highlights:**
| Area | Rule |
|------|------|
| `dataGrouping` | Required; primary row grouping. `additionalDataGrouping` holds optional Then By levels (0–2). OrgNode anywhere in the chain requires `orgNodeRowSelectionMode`. Framework anywhere requires Dynamic metric selection. |
| Layout | `showMetricsInColumns` needs a grouping, or `showTimePeriodsInRows` (`MetricsInColumnsRequiresGrouping`). `showTimePeriodsInRows` needs `showMetricsInColumns` (`TimePeriodsInRowsRequiresMetricsInColumns`). `columnDataGroupingLevels` must be chain levels and leave a row and a column (`ColumnDataGroupingLevelOutsideChain`, `LayoutRequiresRow`, `LayoutRequiresColumn`). `showTotalRow` outside an OrgNode-only, metrics-as-columns layout is a warning (`TotalRowNeedsSiteOnly`). `valueSelectionConfig` (order and limit) needs OrgNode on rows: in the chain and not in `columnDataGroupingLevels` (`ValueSelectionNeedsSiteGrouping`; a warning on tables saved before the rule). `showDataIntervalFilter: false` (the table fixes its interval) needs a `dataInterval` (`IntervalFixedNeedsInterval`). `pageSize` (Rows per page) is 1 to 1000, default 50 (`PageSizeOutOfRange`). `heightMode` is `0` Fixed or `1` FitRows (`UnknownHeightMode`); `maxHeightPx` is 200 to 2000, default 600, checked only for Fixed (`MaxHeightOutOfRange`). `defaultExpandedLevels` (Open levels) is 0 to 10, default 10, every group open (`DefaultExpandedLevelsOutOfRange`). Left out, an update keeps the stored value; the CLI drops a JSON `null`, so send the default value (`50`, `0`, `600` and `10`) to reset one. |
| Matrix | `layout` `{ "id": 1 }` lays the table out by two metric attributes: `matrixRowAttributeTypeId` and `matrixColumnAttributeTypeId`, required and different (`TableMatrixRowAttributeRequired`, `TableMatrixColumnAttributeRequired`, `TableMatrixAttributesMustDiffer`, `TableMatrixAttributeNotMetricType`). `timePeriodAggregationMethod` adds up the periods (Sum 1, Average 2, LastValue 3, Min 4, Max 5; `None` is `TableMatrixPeriodTotalNone`). List settings on a matrix are refused per field (`TableMatrixSettingNotAllowed`). With conditional formatting on, a matrix hides the rows and columns with no Watch or Bad value and names them; off, it shows every value. `cap reporting widgets table` prints a matrix with the widget's own formatting setting and names what it hides. A `layout` other than 0 List or 1 Matrix is `UnknownTableLayout`. When two or more metrics land in one cell, the first by name shows and the render warns `TABLE_MATRIX_CELL_SHARED`. |
| Tooltips | `metricTooltipProperties` and `metricTooltipAttributeTypeIds` choose the metric-name tooltip, with the same rules as `metricPropertyColumns` and `metricAttributeTypeIds`. |
| Metric selection | Metrics are listed or filtered, never both. Static tables use explicit `dataItems[]` and ignore the metric filters, which `save` clears (a Static table with filters and no `dataItems[]` saves as Dynamic); picked narratives likewise ignore the narrative scope. Dynamic tables use discipline, framework, metric-attribute, discipline-attribute, and framework-attribute filters and clear explicit data items on save. Metric types come from the row types (`includedDataTypes`). |
| Org-node scope | `orgNodeAttributeFilters`: Applied after Children/Descendants: keeps only the sites that carry one of the chosen values for every filtered attribute type (OR within a type). An entry with `"exclude": true` keeps the sites that carry none of its values instead. Each site is checked on its own values, plus those of the site it references in an org structure. On the physical structure a site does not inherit its parent's values; sites in an org structure carry the values they inherited when the structure was built. Parent sites are not added back. With no match the table returns its columns and no rows. The total row, when shown, ignores the filter: it is the dashboard site's own figure (on a progress table, the whole scope's). This is not the deferred `OrgNodeAttribute` grouping mode. Widget site rows and report site rows differ. A table widget starts from the one site the dashboard shows and lists its children or all its descendants (`orgNodeRowSelectionMode`); its `orgNodeAttributeFilters` then keep only the matching sites, as a flat list. A report template starts from the sites the viewer picks (several allowed); its site attribute filter keeps the matching sites plus their parent sites. Both check each site's own attribute values. |
| Against target | `showAgainstTarget` adds Target, Variance and a bar per row against the row's `dataItems[].targetMetric`, else where its ranges turn good (bullet chart rules; one shared scale only for one unit within 10×, decided by the rows with something to draw, across the whole table). Needs one value per row and metric values; refused otherwise (`TableAgainstTargetNeedsOneValuePerRow`, `TableAgainstTargetNeedsValues`); a `targetMetric` without it is refused (`TableTargetMetricNeedsAgainstTarget`). `showTargetColumn`, `showVarianceColumn`, `showTargetBar` and `showTargetBarMaximum` (all `true` by default) pick the parts; at least one of the first three stays on (`TableAgainstTargetNeedsAPart`). `reporting widgets table` adds the Target, Variance and Reading columns the table shows and, with the bar maximum on, a `Scale: shared, 0 – 4` or `Scale: own per row` line. |
| Share of site | `dataItems[].showShare` adds a column after that metric's value with each row's share of the dashboard site's own figure (the figure the Total row shows), per period: `4.0%`, the Total row `100.0%`. Shares are rounded on their own, so a column may total 99.9% or 100.1%. Needs one row per site, metrics in columns and metric values (`TableShareNeedsTotalRowShape`), and a metric that adds up across sites: Sum over sites, or a calculation worked out after aggregation that is a plain sum of such parts, with no Min or Max period total (`TableShareMetricDoesNotAddUp`; a table saved before its metric changed keeps saving with a warning, and its share shows blank). A blank row or site figure, or a site figure of zero, shows the missing-value placeholder. Left out of an update, it keeps the stored value. Excel column `Table Show Share Of Site` (Yes or No; blank is No). |
| Status column | `statusColumn` (`0` None, `1` Dot, `2` RangeIcon) adds a mark per data row before its name, from the range the row's value lands in, read by range colour alone; `statusColumnSource` picks the value: `period-offset:0` (the latest period, also when null) to `period-offset:-5`, or `period-summary:3:0` / `period-summary:4:0` while the quarter or year column is on; a column the view doesn't show reads the latest period. Needs one value per row and metric values (`TableStatusColumnNeedsOneValuePerRow`, `TableStatusColumnNeedsValues`); refused on a matrix (`TableMatrixSettingNotAllowed`); a bad source is `TableStatusColumnSourceInvalid`; an id other than 0–2 is `UnknownTableStatusColumn`. An update that leaves out `statusColumn` keeps both stored values; one that sends `statusColumn` without `statusColumnSource` reads the latest period. |
| Columns for each row | `rowColumns` (up to 12, `TableRowColumnsTooMany`) adds columns where each data row picks its own metric or narrative: `[{ "key": "daily-target", "header": "Daily Target", "kind": { "id": 0 }, "place": { "id": 0 } }]`. `key` is lower-case letters, digits and hyphens, up to 40, unique (`TableRowColumnKeyInvalid`); `header` 1 to 80 characters (`TableRowColumnHeaderRequired`); `kind` `0` Metric (default) or `1` Narrative; `place` `0` BeforeValues or `1` AfterValues (default, after Against target); `showAs` `0` Value (default), `1` Bar or `2` ValueAndBar, for a metric column only (`TableRowColumnBarNeedsMetric`): the bar is drawn from each pick's own ranges, with a tick where they turn good, on one scale for the column when its rows share a unit and are alike in size, else each row on its own; a row without a value shows `missingValuePlaceholder` and no bar. A column sent without `showAs` keeps its stored choice while its `kind` stays the same. Each row's picks go in `dataItems[].rowCells`: `[{ "columnKey": "daily-target", "metric": { "id": "<guid>" } }]` or `{ "columnKey": "daily-comments", "narrative": { "id": "<guid>" } }`, exactly one pick per cell and each column once (`TableRowCellNeedsOnePick`), naming a column (`TableRowCellUnknownColumn`) of the pick's kind (`TableRowCellKindMismatch`). A cell reads the latest period the table shows: a metric at the row's site in its own unit and coloured by its own ranges, a narrative as its text where the viewer may read it; a cell with no pick shows `missingValuePlaceholder`. `valuesHeader` (up to 80, `TableValuesHeaderTooLong`) heads the value column in place of the period's name while the table shows one period. A Metric column can fill by attribute instead of by hand: `"rule": { "matchOnAttributeTypeId": "<guid>", "pickAttributeTypeId": "<guid>", "pickAttributeTypeValueId": "<guid>" }` (metric attribute types) fills each row with the one metric that carries the pick value and every match-on value the row's metric carries, read when the table loads, so a metric tagged later appears without editing the table; a row's own pick wins, and a row with no match or more than one shows `missingValuePlaceholder`. A rule fills Metric columns only (`TableRowColumnRuleNeedsMetricKind`), picks a value of another type than it matches on (`TableRowColumnRuleSameType`) and names this workspace's metric attribute types and a value of the pick type (`TableRowColumnRuleUnknownAttribute`); deleting an attribute type or value a rule names is refused. Both need one value per row and metric values (`TableRowColumnsNeedOneValuePerRow`, `TableRowColumnsNeedValues`), and `rowColumns` picked metrics unless every column fills by attribute (`TableRowColumnsNeedPickedMetrics`); refused on a matrix. Left out, an update keeps the stored columns, picks and header while the shape allows them and clears them when it no longer does; `[]` and `""` clear them. `widget-templates sample --widget-type table` carries two rows with four columns. `reporting widgets table` prints the columns in place (see output formats). |
| Range style | `styleConfiguration.rangeStyle`: `Fill` (the default; null reads as Fill), `Text` (no fill; the value takes its range's reading colour, green, amber or red, and a range with no reading its strong colour; a colour too pale to read keeps the normal text colour) or `FillAndText` (a pale fill with the reading colour on it; a strong or hand-picked fill keeps its own text colour). Off with conditional formatting. |
| Quarter and year columns | `showQuarterColumn` and `showYearColumn` add, after the periods, the value stored for each quarter and financial year that holds them. A list of metric values with periods on columns; refused with `showAgainstTarget` (`TableSummaryColumnsExcludeAgainstTarget`), without metric values (`TableSummaryColumnsNeedValues`), on a matrix, a progress table, or periods as rows. A table at that interval or a longer one leaves the column out with the warning `TABLE_SUMMARY_COLUMNS_OMITTED`. Excel columns `Table Show Quarter Column` and `Table Show Year Column`. |
| Custom columns | `showMetricValue`, `metricPropertyColumns` (`MetricProperty` EnumDTO list), and `metricAttributeTypeIds` control visible helper/value columns. When `showMetricValue` is false, at least one of `metricPropertyColumns` or `metricAttributeTypeIds` must be non-empty. |
| Row types | Row types (`includedDataTypes`) are the switches for Input, Calculation and Narrative. A type that is off shows none, whatever its filters, and `save` clears its picked items and its own filters (lint note `RowTypesExcludeBoundNarratives` or `RowTypesExcludeBoundCalculations`). Empty or left out means the default on create (a table or report: Input and Calculation; a capture template: Input) and the stored row types on update; it never means every type. |
| Narrative Scope | With no narratives picked: `narrativeDisciplineFilters`, `narrativeFrameworkFilters`, `narrativeMetricAttributeFilters`, `narrativeDisciplineNodeAttributeFilters`, `narrativeFrameworkNodeAttributeFilters`, and `narrativeAttributeFilters`. Empty discipline or framework filters mean the table's scope: the dashboard's disciplines and frameworks, limited to `metricFrameworkFilters`, with `metricDisciplineFilters` standing in when the dashboard picks no discipline. Set ones keep only the nodes inside that scope (a node or one of its children); none inside shows no narratives. The metric filters reach narratives only through that scope. |
| Picked narratives | `narratives[]` contains `{ narrative: { id, name }, sortOrder }` entries; any picked means exactly those, and `save` clears the narrative scope. `narrativeSelectionMode` and `narrativeScopeConfigured` are retired (an older file's Static with nothing picked saves with narratives off). |
| Org-node template | Do not author `orgNodeTemplateId` on new Table widgets; the table runs on the org structure the dashboard is showing. |
| Style | `styleConfiguration` uses the bounded Table style contract for slots, `rowLabelHeader`, `zebraStripeColor`, `rangeIcon` (how range icons look: `colorBy` Value\|Reading, `weight` Solid\|Outline, `size` Small\|Regular\|Large), column overrides, row overrides, conditional formatting, and categorical color tags. |
| Deferred columns/grouping | Arbitrary static-text columns, org-node-attribute display columns, expression columns, and `OrgNodeAttribute` row grouping are not current authoring fields. |
| Render budget | The platform applies table render budgets server-side; budget values are not designer JSON inputs. |
| `--help` | Available on `cap templates widget-templates --help`, `cap reporting widgets --help`, and each widget subcommand |

See [Create Widget Template Recipe](../recipes/configuration/create-widget-template.md) for detailed examples.

### Metric Framework Links

`cap model metric-framework-nodes` links metrics to framework items (a GRI disclosure, a CDP question). Find the links
with `list` (see [List All Items](#list-all-items)); change them with `save`, `copy` or an Excel upload.

```bash
# Link or unlink (from stdin, or --file <path>)
cat <<'EOF' | cap model metric-framework-nodes save --json
{
  "metricFrameworkNodes": [
    { "metricId": "<metric-id>", "frameworkNodeId": "<framework-node-id>", "isSelected": true },
    { "metricId": "<other-metric-id>", "frameworkNodeId": "<framework-node-id>", "isSelected": false }
  ]
}
EOF

# Add a source item's metrics to one or more framework items
cap model metric-framework-nodes copy <source-framework-node-id> <destination-id>[,<destination-id>] --json
```

- `save`: `"isSelected": true` adds the link (or keeps it), `false` removes it. Links not in the list are left alone.
- `copy` takes the source framework item ID, then a comma-separated list of destination IDs (at least one). It only
  adds: every metric linked to the source is linked to each destination, and each destination keeps the links it
  already had. To remove a link, `save` it with `"isSelected": false`.

A metric's own `frameworkNodes` field in the input or calculation payload is the other route: see
[Metric Attributes and Applicability](./model-building.md#metric-attributes-and-applicability). The
[Map Metrics to Frameworks recipe](../recipes/configuration/map-metrics-to-frameworks.md) walks through both.

### Delete Item

```bash
cap <domain> <entity> delete <id> [--json]
```

**Example:**
```bash
cap model inputs delete <id>
```

**Units in use are kept.** `cap masterdata units delete <id>` is refused while any input, calculation, site
override or other unit's conversion still uses the unit; the error lists them. Change or remove those first. The
unit's own conversions are deleted with it.

**Unit kinds.** `cap masterdata units list` shows each unit's kind (Conversion or List), and `get` shows a list unit's entries; `get --json` carries `kind` and `entries`, so its output saves back unchanged. A save without `kind` or `entries` keeps them. See [List units](model-building.md#list-units).

**Delete several inputs or calculations at once.** `cap model inputs delete` and `cap model calculations delete` also take `--ids` (`-i`): comma- or whitespace-separated GUIDs on one flag. A positional `<id>` is added to the list; duplicates are ignored, and an all-zero GUID counts as invalid. Repeated `--ids` flags last-win, so put every ID on one flag.

```bash
cap model calculations delete --ids <id1>,<id2>,<id3> --json
cap model inputs delete --ids "$(cat input-ids.txt)" --json     # one ID per line works too
```

- All IDs go into one delete operation: one preview, one start, one wait, and one model change. Calculations that use each other can be deleted together; one-at-a-time deletes are blocked unless the dependent is deleted first.
- The API takes at most 5000 IDs per delete and rejects more with `ExplicitIdsLimitExceeded`. A single `--ids` value is also limited by the shell: about 3,000 IDs on Linux and about 800 on Windows. Split longer lists into several commands.
- An ID that is not a GUID, or is all zeros, fails with exit code `2` before anything is sent.
- IDs that do not exist or are the wrong metric type (an input ID passed to `calculations delete`) are rejected by the preview; nothing is started for them. Calculations or inputs still used outside the set are kept, not deleted: a formula, band or unit conversion, a widget, capture or report template, a dashboard, or a narrative. Nothing is removed from those records. The text output prints `Kept, still in use:` with every use as `<record>: <kind>: <name>`; remove those uses first, then delete again.
- Exit codes: `0` when every ID was deleted; `6` (partial result) when some were deleted and others were rejected or blocked; `2` when nothing was deleted; `4` when the operation failed; `5` on timeout. In `--json` output, `success` is `true` when at least one ID was deleted, so a partial delete has `success: true` and exit code `6`.
- `--json` returns `entityIds` (the distinct IDs sent), `entityId` (only for a single ID), `operationId`, `status`, the `deletedCount`, `blockedCount`, `rejectedCount` and `warningCount` counts, and `resultSummary` with the first 10 reasons per group, plus `inUse` (every use of the kept records, as `item`, `kind`, `name`) and `inUseSummary`. The API reports counts and reasons, not a per-ID outcome list.
- While it waits, the command renews a `cap auth login` session's access token before each status check. If renewal needs a new login, it exits `3` with the login error and the `delete-status` command to run afterwards; a network or rate-limit failure during renewal is retried at the next check.
- The operation keeps running on the server after `--timeout-seconds` (default 600). Check it with:

```bash
cap model metrics delete-status <operation-id> [--json]
```

`delete-status` reports the operation's state only: exit `4` when it failed, otherwise `0`, including while it is still running or when some IDs were blocked. Read `status` and the counts to tell a full delete from a partial one.

**Metrics and narratives in use are kept.** A delete never removes a metric (input or calculation) or a narrative from the records that use it.
- A metric is kept while a calculation formula, another metric's band, an org-node override's band, a unit conversion factor, a widget or spreadsheet template (data item, row, band, pie centre or `[metric-guid]` text token), a dashboard header token or a narrative's metric link uses it.
- A narrative is kept while a table widget, a spreadsheet capture template, a `{narrative-guid}` text token, a dashboard header token or a narrative placed on a dashboard uses it.
- The delete preview lists the kept records and every use (API: `keptCount`, `deletableCount`, `inUse` and `inUseSummary` on the preview response; UI: a "kept" panel with "See every use" in the delete dialog). The delete removes only the others.
- The delete checks again just before it removes anything, so a use added after the preview keeps that record too. A kept record keeps its values.

**Delete every matching metric (`delete-eval`).** `cap model metrics delete-eval` previews, and on request runs, a delete of *every* metric of one type that matches a scope. It previews by default and deletes nothing:

```bash
# Preview: how many inputs in this discipline would go, and which are kept
cap model metrics delete-eval --type input --discipline-nodes <id> --json

# Run it: all three flags are required, and the preview count must be <= --max-targets
cap model metrics delete-eval --type input --discipline-nodes <id> --start --confirm-delete --max-targets 25 --json
```

| Flag | Default | Meaning |
|------|---------|---------|
| `--type` | `input` | `input` or `calculation` |
| `--grouping` | `none` | Grid grouping the selection uses: `none`, `discipline`, `org-node`, `framework` |
| `--org-nodes`, `--discipline-nodes`, `--framework-nodes` | none | Comma-separated IDs that narrow the scope. With none, the scope is **every metric of that type** |
| `--start` | off | Start the delete after the preview |
| `--confirm-delete` | off | Required with `--start` |
| `--max-targets` | `0` | Required with `--start`: a positive limit; the delete is refused when the preview counts more targets |
| `--timeout-seconds` | `600` | How long to wait for the operation to finish; it keeps running on the server after that (check with `delete-status`) |

`--start` without `--confirm-delete`, without a positive `--max-targets`, with more targets than `--max-targets`, or with a preview of zero targets is refused before anything is deleted. Metrics in use are kept, as above.

### Tenants

```bash
cap system tenants schema [--json]
cap system tenants sample [--json]
cap system tenants list [--json]
cap system tenants get <tenant-id-or-exact-name> [--json]
cap system tenants create [--file tenant.json] [--json]
cap system tenants save [--file tenant.json] [--json]
cap system tenants delete <tenant-id-or-exact-name> [--yes] [--json]
cap system tenants fiscal-config update [--first-month 1-12] [--first-day 0-6] [--tenant-id <id>] [--json]
```

`list` needs only a sign-in, `get` needs System View, `create` and `save` need System Manage, and `delete` needs
System Delete. The
step-by-step guide is [Create and Configure a Tenant](../recipes/configuration/create-tenant.md).

- `list` shows the tenants you belong to (the ones `cap auth switch-tenant` can open).
- `get --json` prints `{"tenant": {...}}`: the name, fiscal settings, reporting periods, both level lists, the members
  (`users`, with `isSelected` and their roles), `slug`, `provisioningMode`, `autoLinkPolicy`, `domainAllowlist`,
  `defaultRoleTemplate` and, when you may see them, the AI settings (`ai`).
- `create` and `save` read a JSON file (or standard input). They accept the `get --json` output as it is, or the bare
  tenant object. `save` needs the tenant's `id`; `create` ignores any `id`.
- `create` refuses a name that already belongs to a tenant, including one you are not a member of and names that
  differ only in case, spaces or punctuation: `A tenant called '<name>' already exists. Open it to change it, or pick another
  name.` Nothing changes. To change a tenant you belong to, use `get` and `save`.
- Start a new tenant from `sample --json` (its `payload`). A file copied from another tenant's `get` carries that
  tenant's members: clear `users` before `create`. `create` sends no `id` or `slug`, so a copy with a new `name` becomes a
  new tenant; one that keeps the original name is refused (previous point).
- `schema --json` lists the required and optional fields. Required: `name`, `firstMonth`, `firstDay`, `firstYear`,
  `timePeriodTypes`, `validationLevels`, `changeRequestLevels`, `users`. Optional: `id`, `lastYear`, `slug`,
  `provisioningMode`, `autoLinkPolicy`, `domainAllowlist`, `defaultRoleTemplate`, `aiSettings`.

| Field | Values |
|-------|--------|
| `firstMonth` | `{ "id": 1 }` (January) to `{ "id": 12 }` |
| `firstDay` | `{ "id": 0 }` (Sunday) to `{ "id": 6 }` (Saturday) |
| `timePeriodTypes` | At least one of `{ "id": 0 }` Day, `1` Week, `2` Month, `3` Quarter, `4` Year (`cap model lookups get time-period-types`) |
| `validationLevels`, `changeRequestLevels` | Ordered by `sortOrder`; each has a `name` and an `approvalRule`: `{ "id": 0 }` First Wins or `{ "id": 1 }` Consensus (`cap data lookups get approval-rules`) |
| `provisioningMode` | `{ "id": 0 }` Manual (default), `1` Auto, `2` Approval |
| `autoLinkPolicy` | `{ "id": 0 }` None (default), `1` By email, `2` Always |
| `defaultRoleTemplate` | The roles people get when they join under Auto |
| `aiSettings` | Leave out to keep AI as it is; use the `ai-config` commands below to change it |

What a save does:

- **Members are replaced.** On `save`, the users with `isSelected: true` become the tenant's members, with their
  `roles`; everyone else is removed. Saving the tenant you are signed in to keeps you while you are in the list (`get`
  always lists you); saving another tenant adds you only when you tick yourself. Edit the list `get` printed rather than writing a new one. On `create`, you become the first member.
- **Removing a reporting period deletes its values.** Input values captured at a period you leave out of
  `timePeriodTypes` are deleted permanently.
- **Calculations restart only for calendar changes:** a new first month, first day, first or last year, or reporting
  periods. A rename, a member change or an AI change does not.
- **Without change-request levels** nobody can approve a change request: submitted requests wait until a level is
  added.
- The JSON output (`--json`) of `create` and `save` is `{ "success": true, "id": "<tenant-id>", "warnings": [] }`.

`delete` permanently removes the tenant and all its data. It asks for confirmation unless `--yes` is given (required
when input is redirected); declining prints `Aborted.` and exits `0`. It refuses the tenant you are signed in to:
switch to another tenant first (`cap auth switch-tenant <id>`), or it fails with exit code `2`. There is no preview,
force option or background operation.

`fiscal-config update` changes the fiscal first month and/or first day of the week of the current tenant (or
`--tenant-id`) and keeps everything else. Changing these after data is captured leaves stored values at their old
period starts. `--confirm` is accepted and ignored, with a warning.

### Tenant AI configuration

```bash
cap system tenants ai-config get        [--tenant-id <id>] [--json]
cap system tenants ai-config set        [--tenant-id <id>] [--ai on|off] [--key-source nxgn|client]
                                        [--provider anthropic|deepseek|foundry] [--endpoint <url>]
                                        [--model <id>|<deployment>|default]
                                        [--api-key-stdin] [--acknowledge-data-location]
                                        [--all-languages on|off] [--json]
cap system tenants ai-config test       [--tenant-id <id>] [--provider anthropic|deepseek|foundry]
                                        [--endpoint <url>] [--model <id>|<deployment>]
                                        [--api-key-stdin] [--json]
cap system tenants ai-config remove-key [--tenant-id <id>] [--json]
cap system tenants ai-config models     [--provider anthropic|deepseek|foundry] [--json]
cap system tenants ai-config usage      [--tenant-id <id>] [--from yyyy-MM-dd] [--to yyyy-MM-dd]
                                        [--group-by feature|model|day] [--json]
```

- `--tenant-id` defaults to the current tenant. Changing settings needs System Manage; another tenant also needs Tenants Scope Unrestricted.
- `set` changes only the options given. `--model default` follows the provider's default model. `set` and `remove-key` save the tenant (`POST System/Tenants`) with only its AI settings changed, as the tenant page does.
- The client's key is never an option value: `--api-key-stdin` reads it from standard input, or a hidden prompt on a terminal. It is tested before it is stored and never printed; `get` shows only its last four characters.
- `--provider foundry` is the client's own Microsoft Foundry deployment: `--endpoint` is its resource or project address
  (`https://<resource>.services.ai.azure.com` or `https://<resource>.openai.azure.com`; only the resource is kept) and
  `--model` its deployment name. Another address needs a new key. `models --provider foundry` has no list. `get` shows
  the stored address as `Foundry address`.
- `--acknowledge-data-location` records that the tenant accepts DeepSeek's data location (People's Republic of China) and prints the notice to stderr first.
- `--all-languages on` also writes narrative AI summaries in every language a narrative has text in; `off` (the default) writes the default language only.
- `test` without a key tests the key in use; it exits 1 when the test fails. For Foundry, `test` without a key keeps the stored address (another `--endpoint` is refused with `ai_endpoint_changed`), and `test` with a key needs a valid Azure AI `--endpoint` and a `--model` (else `ai_endpoint_invalid`). Key tests are limited to 10 a minute per person.
- `remove-key` forgets the stored client key and leaves AI as it is. It is refused while AI uses the client's key: turn AI off or switch to `--key-source nxgn` first. Revoke the key at the provider too.

`reporting dashboards get-insights` reports `ai_disabled` (409), `ai_unavailable` (409, not retryable), `ai_busy` (503, retryable) `ai_request_invalid` (422, the provider rejected the request; not retryable) and `ai_content_blocked` (422, the provider's content policy blocked it; retryable). `ai_unavailable` and `ai_busy` carry a reason only for callers who can manage the tenant's AI settings. See [Configure a Tenant's AI](../recipes/configuration/configure-ai.md).

### Bootstrap local tenant

```bash
cap system tenants bootstrap-local <name> (--from-aspire | --api-url <url>) [--config-dir <dir>] [--env-file <path>]
    [--key-name-prefix CLI-E2E] [--force-new] [--json]
```

For local development stacks: uses your current login, creates or reuses the tenant, mints an API key for it (named
with `--key-name-prefix`) and writes an isolated config folder and an env file (default
`.capstone-bootstrap/capstone.env`) that sets `CAPSTONE_API_KEY`. `--from-aspire` finds the API URL of the running
local stack; `--api-url` names it instead.

Reuses an exact tenant name from your tenant list when present, and leaves that tenant's configuration unchanged. A
name that belongs to a tenant outside your list, or differs only in case, spaces or punctuation from an existing tenant's, is
refused like `create`. When the reused tenant lacks any of the Day, Week, Month, Quarter or Year periods, the command warns and names the missing ones. A new tenant gets all five. `--force-new` appends `yyyyMMddHHmmss` and **creates a new Identity organisation** entitled to the current user. There is no teardown: leftover names such as `residual-h2 20260824122327` stay on the Identity picker until you `cap system tenants delete` them (switch off that tenant first). Prefer reuse for shared users such as testera. No in-repo test should pass `--force-new` against a shared human Identity user.

### Input values

```bash
cap data input-values list --template <capture-template-id> --data-interval <day|week|month|quarter|year> \
    [--periods "<name>,<name>" | --date-from <yyyy-MM-dd> --date-to <yyyy-MM-dd>] \
    [--org-nodes <id>,...] [--discipline-nodes <id>,...] [--framework-nodes <id>,...] \
    [--skip <n>] [--take <n>] [--json]
cap data input-values get <id> [--minimal] [--json]
cap data input-values create --org-node <id> --input <metric-id> --period-type <day|week|month|quarter|year> \
    --start-date <yyyy-MM-dd> [--minimal] [--json]
cap data input-values save [--file values.json] [--chunk-index <n> --chunk-count <n>] [--json]
cap data input-values download-excel --template <id> --data-interval <type> \
    [--periods "..." | --date-from <yyyy-MM-dd> --date-to <yyyy-MM-dd>] \
    [--org-nodes ...] [--discipline-nodes ...] [--framework-nodes ...] [--output <file.xlsx>] [--json]
cap data input-values upload-excel <file.xlsx> [--timeout-seconds 600] [--json]
cap data input-values upload-status <upload-id> [--json]
```

- `list` reads the capture template's grid. `--periods` (period names from `data time-periods list`) and `--date-from`/`--date-to` (every period of the interval that overlaps the range; give both) are optional and cannot be combined. Paging is by grid row: `--skip` (default 0) and `--take` (default 500, at most 1000); `--offset` and `--limit` are aliases. `--json` returns the full grid response; its rows are under `rows`.
- `get --minimal` leaves out the validation workflow and change history.
- A value on a list unit (Impact, Status) shows as its entry text and number, such as `Major (4)`, in `list` and `get`. `get --json` adds `valueText` with the same words; `list --json` carries `listUnits` (metric id → the unit's entries). `reporting computed-values list` shows list values the same way. A number that is no longer an entry shows as the number.
- `download-excel` writes list values as the template's List values setting says; `upload-excel` takes the text, the number or `Text (n)`, and skips text that is not on the list with a warning naming the entries.
- `create` is get-or-create for one cell: it returns the stored value, or a blank one (empty `id`) that is not stored until you `save` it.
- `save` reads a JSON array, or `{"inputValues": [...]}`, from `--file` or stdin. `timePeriodType` may be left out: the CLI fills it from the metric's data interval. On a list unit, `"value"` may be the entry's name instead of its number, in any case, in your language or the tenant's default (`"Major"`, or `"Major (4)"`); a name not on the list is refused, naming the entries (`'Huge' is not an entry of Impact. Pick one of: Minor (1), Major (4).`), and nothing in the request saves. A name on an input that takes numbers is refused (`'Major' is not a number; this input takes a number.`); a number written as text (`"12.5"`) saves as that number. `--chunk-index`/`--chunk-count` (one-based) only label a chunk of a large seed load in the `--json` result.
- `attachments` on a `save` item: leave it out (or `null`) to keep the value's files. A list replaces them: an item
  with only an `id` keeps that file, a new item carries `fileName` and base64 `data` (`contentType` optional), and `[]`
  removes every file. New files follow the web limits (50 MB each and per save, 10 per value). To copy files between
  tenants without touching the values, use `attachments download` / `upload` (see [Copy attachments between tenants](#copy-attachments-between-tenants)).
- `download-excel` takes the same filters as `list` and writes `InputValues.xlsx` to the current directory unless `--output` names a file.
- `upload-excel` is all-or-nothing (one error and nothing is saved, exit `4`); the exceptions and the error output are in [Bulk import](../recipes/data-management/bulk-import.md).

### Input value history

```bash
cap data input-values history --metric <id> --org-node <id> --data-interval month --start-date 2026-01-01 [--json]
```

Returns the capture-cell audit log, including after the value has been cleared. In `--json`, each change carries
`previousValue` and `newValue` when the number moved (an insert, update or delete); an approval or rejection line
carries the decided value as `newValue`. To see changes across many values
(a site, a person, a week), use [`cap data changes list`](#data-changes).

### Save input values with comments

```bash
cap data input-values save --file values.json [--json]
```

Each item may carry `"comments"`. A value saved in a band marked `requireComment` without a comment is still saved; the command prints a `Comment required: ...` warning for it (also in the JSON `warnings`). Re-save the value with `"comments"` to explain it. Omitting `comments` keeps the stored comment; `""` clears it.

To clear a captured value, save its business key with `"value": null`; there is no separate delete command. A stored comment outlives the value: the first null save keeps the record with its comment, and a second one (or `"comments": ""` with the first) deletes it. A `"value": null` item with `"comments"` saves a comment without a value. See [Clear a Value](./model-building.md#clear-a-value).
An input excluded at an org node cannot be captured there (rule `OrgNodeExcluded`). If any item targets such an (input, org node) pair, the save fails with 400 and nothing in the request is saved; the error reads `'<input>' at '<org node>' for <period>: The input is excluded at this org node and cannot be captured there.`, with the period named as in the workbook headers (`2026-03-01`, `(W10) Mar 2 2026`, `Mar 2026`, `Q3 FY 26`, `FY 26`) This applies to clearing too: an item with an empty `value` at an excluded org node is rejected. The exclusion names that org node only, so its child org nodes still capture. `data input-values upload-excel` reports a row with a number at an excluded org node as a row error (`'<input>' is excluded at '<org node>' and cannot be captured there.`), and an upload with any row error saves nothing. Blank cells at an excluded org node are ignored.

An input whose `allowFutureValues` is `false` takes values up to the current period of its interval: today for a daily input, the current week, month, fiscal quarter or fiscal year otherwise (rule `FuturePeriodNotAllowed`). If any item sets a new or changed number for a period that starts after today (UTC), the save fails with 400 and nothing in the request is saved; the error reads `'<input>' at '<org node>' for <period>: Future values are off for this input, so a period after today cannot take a value.` Clearing a future value, restating its stored number, and saving a comment on it still work. Past periods are never checked. `data input-values upload-excel` reports it with the same wording, and saves nothing.

### Copy attachments between tenants

```bash
cap data input-values attachments download --template <id> --data-interval <day|week|month|quarter|year> \
    --periods "<names>" [--org-nodes <id>[,<id>]] --output <dir> [--overwrite] [--json]
cap data input-values attachments upload <dir> [--template <id>] [--dry-run] [--timeout-seconds 600] [--json]
```

Copies the evidence files on input and narrative values from one tenant to another, in the same environment or another one, through a local folder.

`download` reads the capture template's grid for one data interval and writes every file to `<dir>/files/<attachment id>/<file name>`, with a `manifest.json` that keys each file by cell type, input or narrative name (the name, not the friendly name), org node path and period start, under the manifest's one data interval. A folder that is not empty is refused unless `--overwrite` is given. Only cells the grid shows are covered: run it once per data interval, and note that files on values at excluded org nodes, on cells the template does not apply to, and on cells outside your view scope are not downloaded. A file you may not view (403) or that has gone (404) is reported and skipped.

`upload` acts on the active tenant. It finds the capture template with the manifest's template name (or `--template`), the periods by start date, and each value by cell type, name, org node path, interval and period start. It reads the template's grid for the org nodes named in the manifest, so files reach every site, not only the first. A template without an org node level shows one site at a time: its download holds that one site, and its upload matches only the first site of a manifest that names several. Each file is added to its value without changing the value: its number, unit, comment, status, approvals and other files stay as they are, and no recalculation or capture notification is triggered. The value's history gets "Attachment added: <file name>" under you. Every file ends with one outcome:

| Outcome | Meaning |
|---------|---------|
| `added` | the file was added (`would-add` with `--dry-run`) |
| `already-present` | the value already has a file with the same name and size; re-running a copy adds nothing twice |
| `no-target-value` | no value with that key exists in the target (the values are copied first, with `download-excel` / `upload-excel`), or the name or org node path is shared by several items in the target (message `ambiguous: N … named '…' in this tenant`); no file is added to one of them by guess |
| `locked` | the value or its period is locked: found from the grid before sending (also with `--dry-run`), or answered 409 |
| `forbidden` | you may not capture that value (403) |
| `invalid` | empty file, more than 50 MiB, a disallowed extension, a name over 250 characters, or more than 10 files on the value |
| `failed` | any other error; the API message is kept |

Exit code `0` when every file is `added` or `already-present`, `6` when some are not. `--dry-run` checks and matches everything and sends nothing. `--timeout-seconds` applies to the file uploads only. Files are added through `POST DataManagement/InputValues/Attachments` and `POST DataManagement/NarrativeValues/Attachments` (multipart: the value id and one file), which need Data Capture Manage and capture rights on the value.

`data input-values list` and `data narrative-values list` show each cell's file count in an `Attachments` column (`attachmentCount` with `--json`). `reporting computed-values list --json` carries `attachmentCount` and `latestAttachmentDate` (UTC) on each value cell and narrative cell with files; a longer period sums the files of the captured values it contains, and cells the viewer may not see carry none. `data input-values get --json` leaves out attachment fields that are null; a file's content is never in the response.

### Validate Data

```bash
cap data input-values validate <id> --result <approve|reject> [--comments "..."] [--json]
cap data input-values validate --ids <id>[,<id>] --result <approve|reject> [--comments "..."] [--json]
cap data change-requests validate <number-or-id> --result <approve|reject> [--comments "..."] [--json]
cap data narrative-values validate <id> --result <approve|reject> [--comments "..."] [--json]
```

| Result | Description |
|--------|-------------|
| approve | Approve the value (moves to next validation level or complete) |
| reject | Reject the value. A reject needs `--comments` explaining the reason; the CLI and the API refuse it without one, for `input-values`, `narrative-values` and `change-requests` alike |

An approval is recorded even when the value stays `Validation In Progress`, for example on a Consensus level that still needs another approver. Each item in `results` then carries `awaitingLevelName`, the level the value still waits for, and `repeatedOwnDecision`, which is `true` when the approval only repeated your own earlier one and so counted nothing new. The single-value text output says the same: `Input value <id> validation status: Validation In Progress. Waiting for the Manager level.` The `--ids` table adds `Awaiting Level` and `Repeat` columns.

`change-requests validate` is described in [Change Requests](#change-requests) below.

### Change Requests

A change request proposes new input or narrative values (usually on locked periods) that approvers decide value by
value. The last level's approval writes the value, also into a locked period. Recipes:
[Raise a Change Request](../recipes/data-management/raise-change-request.md) and
[Review Approvals](../recipes/data-management/review-approvals.md).

```bash
cap data change-requests list [--view waiting-on-me|raised-by-me|rejected|all] [--counts] [--status <s>[,<s>]]
                              [--reason <r>[,<r>]] [--number <n>] [--search "<text>"] [--org-nodes <id>[,<id>]]
                              [--data-interval <interval> --periods "<name>[,<name>]"] [--skip <n>] [--take <n>] [--json]
cap data change-requests get <number-or-id> [--json]
cap data change-requests create --file <request.json> [--json]
cap data change-requests save --file <request.json> [--json]
cap data change-requests delete <number-or-id> [--json]
cap data change-requests validate <number-or-id> --result <approve|reject> [--comments "..."] [--json]
cap data lookups get change-request-reasons | change-request-status-types | change-request-validation-levels
```

**Who can do what.** Raising (`create`, `save`) needs Data Capture Manage or Data Validation Manage, plus capture
permission on every input and narrative at the request's org node. `validate` needs Data Validation Manage and a
Change Request Approval grant for the value's org node, discipline and level (a parent org node or discipline counts);
a user with unrestricted change request approval holds every level. `delete` is for the creator or a Data
Administration Manage holder. You may approve your own request.

**Numbers and ids.** `list` shows the request number (`#`); `get`, `validate` and `delete` take that number
(`CR-0009`, `CR-9` or `9`, any case) or the request id:

```bash
cap data change-requests get CR-0009
```

A number is looked up among the requests you may see, which needs Data Capture View or Data Validation View; an id is
used as given. An unknown number, or an argument that is neither a number nor an id, reports `Change request not found`; without
either View permission the lookup fails with `Failed to find change request <number>`.

`create` and `save` print the number and the id (`Created change request CR-0009 with ID: <id>`; with `--json`,
`{"success": true, "id": …, "number": 9}`).

#### List

- `--view` picks a tab: `waiting-on-me` (values waiting at a level you hold that you have not decided; oldest first),
  `raised-by-me`, `rejected` or `all` (newest first). Without `--view` the list shows every request you may see, as
  `all` does but in no set order; use `--view all` for newest first.
- `--counts` adds one line before the table, from the first page only:
  `Waiting on me: 1 requests (2 values) · Raised by me: 3`.
- `--status` takes `draft`, `validation-required`, `validation-in-progress`, `approved`, `rejected` and
  `partly-approved`, comma-separated. It works without `--view` or with `--view all`; another view refuses it:
  `Error: --status works with --view all only; 'raised-by-me' already chooses which requests to show. Drop --status or use --view all.`
- `--reason` takes `late-capture`, `error-in-capture`, `audit` and `other`.
- `--search <text>` finds requests by CR number (`157` or `CR-0157`), or by text matched, case-insensitively and in
  part, against input and narrative names and friendly names and the name of the person who raised the request.
  All-digit text is always a CR number, and a number search replaces `--number`.
- `--periods` needs `--data-interval`, to match the period names; it is not an interval filter. Without `--periods`
  the list covers every period and interval.
- Each row shows the number, status, reason, org node, interval and dates, `Items` (the inputs and narratives),
  `Requested By`, `Raised`, `Waiting On` (each level holding pending values, with how many, for example
  `Validator (2)`), `Clashes` (the numbers of other pending requests on the same value; `hidden` means a clashing
  request outside your access) and `Last Rejection` (level, decider, date and comment, with the item first when the
  request holds several values).
- With `--json`: `rows`, `totalCount`, `view` and, with `--counts`, `counts` (`waitingOnMeRequests`,
  `waitingOnMeValues`, `raisedByMe`). Each row carries `id`, `changeRequestNumber`, `requestedByName`, `raisedAt`,
  `itemNames`, `valueCount`, `levels`, `clashWith`, `hiddenClash` and `lastRejection`; a field with no value (`note`,
  `single`, `lastRejection`) is left out, while empty lists such as `levels: []` stay.

#### Get

`get` prints the request's fields, including `Requested By` (who raised it), then one row per value: item, period,
`Was` (the stored value the request replaces), `Value` (the requested value), `Status`, `Waiting On` (the level a
pending value waits on) and `Last Decision`:

```text
Item                             | Period   | Was    | Value  | Status   | Waiting On | Last Decision
---------------------------------+----------+--------+--------+----------+------------+---------------------------------------------------------
Hours worked (employees)         | Aug 2026 | -      | 150000 | Rejected | -          | Rejected · Manager · Tester A · 2026-12-03: wrong period
Near misses reported (employees) | Aug 2026 | -      | 700    | Rejected | -          | Rejected · Manager · Tester A · 2026-12-03: wrong period
```

`Was` is shown while the request is open (Draft or waiting for a decision); it is `-` when the period had no value,
and on a decided request, whose values may already have been written. A narrative shows `(text)` under `Value`, and under `Was` when it had text
before. An input on a list unit shows the entry with its number, `Severe (4)`; with `--json` the values stay numbers and
`listUnits` names each list input's entries. With `--json`, the request carries everything the app's request window uses; the fields are listed in
[Output Formats](output-formats.md).

#### The request file

`create` and `save` read one request as JSON. Take the ids from `cap data lookups get` and the period from
`cap data time-periods list --data-interval <interval> --json`:

| Field | Value |
|-------|-------|
| `id` | on `create`, a new id for each new request (for example from `uuidgen`), so running the same file again updates it instead of raising a second request; left out, the server gives one and every run raises a new request. The request's id on `save` |
| `changeRequestNumber` | `0` for a new request; the number is given on the first save and never changes. A copied number points at the request it belongs to: `create` updates that request while it is a draft and refuses the file once it has moved on |
| `orgNode` | `{ "id": "<org node id>" }`: a site of the organization, not of an org node template |
| `changeRequestStatus` | `{ "id": 0 }` Draft, or `{ "id": 1 }` to submit for validation. No other status can be saved |
| `timePeriodType` | `{ "id": <interval> }`: 0 Day, 1 Week, 2 Month, 3 Quarter, 4 Year |
| `timePeriods` | the periods the request covers: `name`, `timePeriodType`, `startDate`, `endDate` |
| `changeRequestReason` | `{ "id": <reason> }`: 0 Late Capture, 1 Error in Capture, 2 Audit, 3 Other |
| `otherReason` | required when the reason is Other |
| `note` | optional, up to 2,000 characters, for the approvers |
| `statusChanges` | `[]` for a new request (see below) |
| `inputs` | `[{ "input": { "id": "<input id>" }, "values": [{ "timePeriod": {…}, "value": <number> }] }]`. For an input on a list unit the value is an entry number; any other is refused, naming the input, the period and the entries (`Incident Severity, Sep 2025: 7 is not an entry of Incident severity. Pick one of: Minor (1), Severe (4).`) |
| `narratives` | `[]`, or one item per narrative: `{"narrative": {"id": "<narrative-id>"}, "values": [{"timePeriod": {…}, "translations": [{"languageId": "<language-id>", "content": "<new text>"}]}]}` |

The status numbers, also used in `validationStatus`: 0 Draft, 1 Validation Required, 2 Rejected, 3 Approved,
4 Validation In Progress, 5 Partly Approved.

- A submitted request needs at least one value: `Add at least one value before submitting the change request.`
- Any value can be requested, locked or not. The app offers a change request only on a locked value.
- `attachments` on an input or a narrative value: leave it out (or `null`) to keep the files, or send a list to
  replace them.
- **Status changes.** `statusChanges` may hold only Draft and Validation Required entries, and an entry left out of
  it is deleted from the request's history. Send `[]` on a new request, and send back what `get --json` returned when
  you submit a draft with `save`.

#### Create, submit and retry

- `create` sends the `id` in the file. Running it again with the same file, or retrying it after a timeout, updates
  that request and prints the same number while it is a draft. `create` first reads the request the file points at
  (by its `id`, else its `changeRequestNumber`) and refuses the file once that request has moved on. A submitted
  request is not changed (`Error: CR-0009 has already been submitted and is not changed; nothing was saved.`): after a
  timeout, that means the first attempt went through. A decided one would be reopened
  (`Error: CR-0009 is already Rejected; give a new request a new id and number 0.`).
  That read needs Data Capture View or Data Validation View; without it, `create` goes ahead and only the API's own
  rules apply. A new request needs a new `id` and `changeRequestNumber` 0, also in another tenant (there the same id
  is refused as already in use).
- To submit a draft, save it with `"changeRequestStatus": { "id": 1 }`. Saving it again changes nothing while it is
  Validation Required; once a level has decided a value, the save is refused.
- A submitted request cannot go back to Draft. A rejected request saved back as `get` returned it is refused
  (`A change request can only be saved as a draft or submitted for validation.`), because its `statusChanges` hold
  decisions. Saving it with those entries removed and `changeRequestStatus` 0 reopens it as a Draft and
  deletes its history and earlier decisions. Raise a new request with the corrected values instead, so the rejection stays on record.
- Only the person who raised a request, or a Data Administration Manage holder, can change it
  (`HTTP 403 Only the person who created this change request, or a data administrator, can change it.`).

#### Validate

`validate` decides each pending value of the request on its own: the values you can decide now, at the highest open
level you hold, are approved or rejected, and the rest are skipped. A reject needs `--comments`
(`Error: A comment is required to reject. Pass --comments.`). The output sums up what the decision did:

```text
Change request <id>: approved 2, moved on 0, rejected 0, skipped 0.
```

A higher level may decide a value that still waits at a lower level: the decision closes the lower levels. So an
approver who holds only a higher level can `validate` a request that their `waiting-on-me` list does not show yet;
that list shows a value only once it reaches their level.

| Count | Meaning |
|-------|---------|
| approved | passed the last level: the value is written, also into a locked period |
| moved on | approved at your level; the value now waits at the next level |
| recorded | approved at a Consensus level that still needs other approvers; the summary adds `recorded <n> (waiting on more approvals)` |
| rejected | rejected; nothing is written |
| skipped | not decided, with the reason: `clash`, `no permission`, `already decided`, `not pending` or `not found` |

- With `--json`, `decisions.items` carries each value's `outcome`, `valueStatus` and `awaitingLevelName`, and
  `decisions.summary` the counts.
- When nothing could be decided, the command fails with the reason:

| Message | When |
|---------|------|
| `This change request has not been submitted for approval.` | The request is still a draft |
| `This change request has already been <status>.` | It is already approved, partly approved or rejected |
| `Another change request is waiting on the same values. …` | Approving, and every value you could decide clashes |
| `You have already validated this change request at all levels you are authorized for.` | You decided it at every level you hold |
| `HTTP 403 You do not have permission to approve the values in this change request. …` | You hold no open level for its values |
| `This change request has no values waiting for a decision.` | Nothing in it is pending |

- **Clash.** Only one value can be applied per cell. While another request has a value waiting on the same input or
  narrative, org node and period, an approve skips it (the command fails, as above, when every value clashes). Reject
  the other request first, then approve.
- The CLI decides a whole request. Deciding single values, or a scope across requests in one action, is done in the
  app (Edit Change Request and the Change Request Approval sheet).
- A request whose values were decided both ways ends as `Partly Approved`.
- After the last approval, `data input-values get` shows `Status : Approved through CR-0009`
  (`approvedByChangeRequestNumber` with `--json`), and `data input-values history` lists the change under the
  requester with `(change request <n>)`, then `Approved through change request <n>` under the approver. A later
  capture edit sends the value back to validation as usual.

#### Delete

`delete` removes a draft or a request with no approved value. It is refused once any value is approved
(`HTTP 400 An approved change request cannot be deleted.`), for an Approved or Partly Approved request alike. Only
the creator or a Data Administration Manage holder may delete
(`HTTP 403 Only the person who created a change request, or a data administrator, can delete it.`). To withdraw a submitted request before any value is
approved, delete it.

### Bulk Validation

Use `preview` and `validate` to approve or reject every input and narrative value in a
validation template's scope in one action, with one shared comment. Run
`preview` first. It counts what would be decided and what would be skipped,
without writing anything.

```bash
cap data bulk-validation preview \
  --template <spreadsheet-template-id> \
  --data-interval month \
  --periods "Jan 2026,Jun 2026" \
  --org-nodes <org-node-id>[,<org-node-id>] \
  --discipline-nodes <discipline-id> \
  --json

cap data bulk-validation validate \
  --template <spreadsheet-template-id> \
  --data-interval month \
  --periods "Jan 2026,Jun 2026" \
  --org-nodes <org-node-id> \
  --result approve \
  --comments "H1 sign-off" \
  --json
```

- **Scope:** the template bounds the scope.
  - Org node and discipline IDs are used exactly as given. Child nodes are not added.
  - If you leave one of the two flags out, every org node (or discipline) in the template is included.
  - You must pass at least one of `--org-nodes` and `--discipline-nodes`.
- **Interval:** `--data-interval` is an exact filter. A monthly scope never touches quarterly or annual values.
- **Who can run it:** Data Validation Manage or Data Capture Manage, but only values you hold a data validation
  grant (or the unrestricted validation scope) for are scanned and decided. Each value is decided at the highest
  level you hold for its org node and discipline that you haven't decided yet, else your highest level; with the
  unrestricted scope, at the level you already decided at, else the highest.
- **Overwrites:** an earlier decision you made at the level you decide at is replaced. With the unrestricted
  validation scope, any earlier decision of yours on an input value is replaced.
- **Values not waiting for you:** values another validator already decided, values waiting at another level and
  auto-approved values are not skipped. Your decision is recorded at your level: on a First Wins level where someone
  already decided, the first decision stands, and a level someone rejected keeps the value Rejected. Where your level
  has no decision yet (it counted as done because a higher level approved, or the value was auto-approved), your
  decision counts: a reject makes an approved value Rejected. Each counts as `succeeded`. Narrow the scope to decide
  only what waits for you.
- **Rejects:** `--result reject` needs `--comments` with the reason. The capturer sees it, and the CLI and the API refuse a reject without one.
- **Skipped values:** `noPermission` counts values whose input or narrative doesn't apply at that org node, and
  narratives on an org node and a discipline you each validate, but not as that pair. `notRequired` counts values that
  don't require validation. Data without a data validation grant isn't scanned or counted.
- **One org node without a site level:** when the template's grouping has no site level, the validation grid shows
  one org node, and the run decides that org node only.
- **Locked values:** these are still validated.
- **Files:** `preview` counts the values to be decided that carry supporting files (`withAttachments` in `--json`, the `With files` column in the table). A bulk decision opens none of them, so review those values first.
- **Comments:** up to 1,000 characters (a single-value `validate` allows 2,000).
- **Limit:** one run decides at most 20,000 values. `preview` reports when a scope is over the limit, and `validate`
  over the limit fails with `ScopeTooLarge` and the count, writing nothing.
- **One save:** the run is saved in one transaction; an error saves nothing. `failed` counts values deleted, made not
  applicable, or no longer yours to decide between the run's check and its save; the rest are saved.
- **Results:** `validate` prints the four counts per kind. It does not send cell ids, and `--json` includes an empty `results` list on each kind.
- **Not available from the CLI:** the app's All sites option and grouping choice.

See the [bulk validation recipe](../recipes/data-management/bulk-validate-data.md).

### Narrative Workflow

`cap model narratives get <id> --json` includes the narrative's data feeds
(`narrativeDataFeeds`) and the narrative its AI summary reads
(`summarisedNarrative`). Imported narrative text shows "Data feed" as the author
in `history`, and text an AI summary wrote shows "AI" (`changedByAi`).

```bash
cap model narratives lookup --capture-interval quarter --org-nodes <id> --discipline-nodes <id> --json
cap data narrative-values save --file narrative-value.json --json
cap data narrative-values submit <value-id> --json
cap data narrative-values validate <value-id> --result approve --comments "Approved" --json
cap data narrative-values get-by-context --narrative <id> --org-node <id> --period-type quarter --start-date 2026-01-01 --json
cap data narrative-values history <value-id> --json
cap data narrative-values use-ai-version <value-id> --json
```

There is no draft: `save` stores captured text, and rejected text goes back through a corrected `save`, not `submit`.
`attachments` on a narrative value works as on an input value: leave it out to keep the files, a list replaces them.
Status rules and the full walkthrough: [Capture Narrative Text](../recipes/data-management/capture-narrative-text.md).

On a summary narrative, `get` shows `isAiGenerated` (the AI wrote the text and
nobody has approved it yet) and `aiNewVersion` (the AI's newer text by language,
kept because a person changed the value). `use-ai-version` replaces the text
with that version in every language, as your capture save; it is refused when
there is no new version or the period is locked. `list` shows both in its `AI`
column.

To clear a narrative value, save its business key with `"text": ""`. Leaving
`text` out keeps the stored text. A value with no text, comment or file left is
deleted and listed in `deletedNarrativeValueIds`. See
[Clear a Narrative Value](./model-building.md#clear-a-narrative-value).

A locked narrative value is changed through a change request, as a locked input is: the request file's
`narratives` list takes the new text next to `inputs`. See [Change Requests](#change-requests).

Narrative names must be unique per tenant per language (trimmed,
case-insensitive, including auto-created translation stubs) and cannot contain
`{` or `}`, because widget text references narratives as `{Narrative Name}`.
A database unique index enforces the name rule, so concurrent saves of the
same name also fail cleanly. `model narratives create`/`save` return 400 with
field errors for a name another narrative has (`NameNotUnique`), a missing
field, braces, a discipline, framework node, attribute value or site the
workspace doesn't have, a friendly name over 250 characters, a name, friendly name,
reference, feed or prompt name with `<`, `>`, `;`, a tab or a line break, a data feed rule,
an AI prompt or AI summary rule, or an unusable metric link (`name`,
`friendlyName`, `reference`, `discipline`, `frameworkNodes`, `attributeValues`,
`captureInterval`, `orgRollUpMethod`, `finerPeriodMethod`,
`coarserPeriodMethod`, `orgNodeExclusions`, `siteOverrides`,
`narrativeDataFeeds`, `narrativeAiPrompts`, `summarisedNarrative`,
`metricIds`). A 409
means another save got there first: `NarrativeNameConflict` (it took the name)
or `NarrativeConcurrentSave` (it changed the same narrative; save again).
`model narratives upload-excel` fails with the named conflict.
A save with an id edits that narrative, or creates it when no narrative has
the id, so a new narrative named like another is refused; only a request
without an id (`create`, Excel rows) updates the narrative of that name.
Saving a narrative with a different capture interval deletes its values at
every other interval, locked and approved values included.

A `save` file must carry `orgRollUpMethod` (Across Sites), `finerPeriodMethod`
(Finer Periods) and `coarserPeriodMethod` (Coarser Periods); `create` fills the
ones left out with None, Inherit and Latest. `list` and `get` show them, and
`distinct-values` takes `org-roll-up-method`, `finer-period-method` and
`coarser-period-method` next to `reference`, `capture-interval`,
`require-data-capture` and `require-validation`. See
[Create Narrative Definition](./model-building.md#across-sites-finer-periods-and-coarser-periods).

```bash
cap model narratives lint (--file narrative.json | --id <id> | --all [--details]) [--json]
```

`lint` checks a narrative without saving it, with the codes the web editor
uses: errors are exactly what `save` would reject (exit code 2). The file is
the same payload as `save` (or the output of `get --json`); `--id` lints a saved
narrative as it is stored. Warnings never block a save:
`CaptureIntervalChangeDeletesValues` says how many values (locked and approved
counted) a capture interval change deletes. `create` and `save` lint first and
print the same warnings. `--all` lints every narrative as it is stored; see
[Lint every metric](#lint-every-metric---all) for the summary.

Narrative JSON input uses the Capstone narrative request
contracts. Use `--file <path>` or pipe JSON on stdin; use `--json` so automation
receives full IDs and contract-shaped response envelopes.

**Metric exclusions.** `model metric-org-node-exclusions` hides an input or
calculation at one org node. It never deletes values, and the engine still
calculates them. An exclusion applies to its own node only, not to child sites.

| Command | Options |
|---------|---------|
| `list` | `--org-nodes` (one or more), `--discipline-nodes`, `--metric-type`, `--grouping`, `--excluded-only` (exactly one org node), `--limit`, `--offset`, `--json` |
| `save` | `--file` or stdin: `{"metricOrgNodeExclusions":[{"metricId","orgNodeId","isSelected"}]}`. `isSelected: true` means the metric applies at the node (the exclusion is removed); `false` adds it. Pairs left out are unchanged. An id the workspace doesn't have is rejected |
| `copy <source> <destinations>` | Gives each destination the source node's state for **every** input and calculation: excluded at the source is excluded there, included at the source is included there. Destinations not in the workspace are skipped |
| `download-excel` | `--output` |
| `upload-excel <file>` | Adds the listed exclusions; never removes one. Prints rejected rows |

**Narrative exclusions.** `model narrative-org-node-exclusions` hides a
narrative at one org node. It never deletes values: they stay stored and
return if the exclusion is removed. An exclusion applies to its own node only,
not to child sites.

| Command | Options |
|---------|---------|
| `list` | `--org-nodes` (exactly one, required), `--discipline-nodes`, `--grouping none\|discipline`, `--limit`, `--offset`, `--json`. Columns: ID, Name, Discipline, Included, Excluded |
| `save` | `--file` or stdin: `{"narrativeOrgNodeExclusions":[{"narrativeId","orgNodeId","isSelected"}]}`. `isSelected: true` means the narrative applies at the node (no exclusion) |
| `copy <source> <destinations>` | Gives each destination exactly the source node's exclusions: exclusions the source lacks are removed there |
| `download-excel` | `--output` |
| `upload-excel <file>` | Prints rejected rows |

### Data Locks

```bash
cap data data-lock lock \
  --data-interval quarter \
  --periods "Q1 FY 25" \
  --org-nodes <org-node-id> \
  --discipline-nodes <discipline-id> \
  --description "Close Q1 narrative capture" \
  --json

cap data data-lock unlock \
  --data-interval quarter \
  --periods "Q1 FY 25" \
  --org-nodes <org-node-id> \
  --discipline-nodes <discipline-id> \
  --description "Reopen Q1 narrative capture" \
  --json
```

Use `--periods "<start>,<end>"` for a continuous range, or use
`--start-period` and `--end-period`; both ends use `--data-interval`.

- `--description` is required; it shows on every locked value and in its history.
- Pass at least one `--org-nodes` or `--discipline-nodes` id. A side you leave
  out means every site or every discipline.
- An id includes everything under it at the time of the lock; a site added
  under it later is not covered.
- Only sites of the main org structure can be locked; a site from an org node
  template is refused with "Data locks apply to the canonical org structure;
  an org node is not part of it."
- A lock covers input and narrative values, empty cells included, in every
  period that lies **wholly** in the range, at every interval: a year lock
  closes its quarters and months, but a month or quarter lock does not close
  the quarter or year that starts with it. A week that runs across either end
  of the range stays open. An unlock follows the same rule.
- The newest lock or unlock over a value decides. `data input-values list`
  and `data narrative-values list` show `isLocked`. `input-values list --json`
  also gives each cell's `lockOperationId` and the `lockOperations` lookup
  (the lock's description, who and when). Each value's `history` lists its
  locks and unlocks. There is no command that lists lock operations.
- Requires the data administration permission (Data Administrator role).

Walkthrough: [Close a Reporting Period](../recipes/data-management/close-reporting-period.md).

### Notification Templates

```bash
cap notifications templates list [--limit N] [--offset N] [--json]
cap notifications templates get <id> [--json]
cap notifications templates create [-f|--file template.json] [--json]
cap notifications templates save [-f|--file template.json] [--json]
cap notifications templates delete <id> [--json]
cap notifications templates download-excel [-o|--output <file>] [--json]
cap notifications templates upload-excel <file.xlsx> [--json]
cap notifications templates tokens [-t|--type <type>] [-e|--event <event>] [--json]
cap notifications templates lint (-f|--file template.json | -i|--id <guid>) [--json]
```

`create` and `save` read the template JSON from `--file` or stdin; `create`
clears the `id`, so every run makes a new template. `download-excel` writes
`NotificationTemplates.xlsx` by default. `upload-excel` matches rows by name:
an existing name updates that template and a new name creates one. A
workbook with no Written for column keeps each template's stored value; a new
name without the column is created as its type's digest.

Every template is **Written for** one thing: one event, that event's summary
(sent by an event rule set to send as a summary), or its notification type's
digest, which scheduled rules send. The values are:

| Notification type | Written for |
|-------------------|-------------|
| `DataCapture` | Pending capture digest, Input Value Captured, Input value captured summary, Data Lock Applied, Data lock applied summary |
| `Validation` | Pending validation digest, Validation Completed, Validation completed summary |
| `ChangeRequest` | Pending change requests digest, Change Request Validated, Change request decided summary, Change Request Awaiting Decision, Change request awaiting decision summary |
| `DataFeedChanges` | Data feed changes digest |
| `AiProvider` | AI Key Failing, AI Key Recovered (no digest) |

In JSON a digest has a null `eventType`; an event or summary template names
its event, for example `"eventType": {"id": 3, "name": "Input Value Captured"}`.
The ids are 1 Change Request Awaiting Decision, 2 Change Request Validated,
3 Input Value Captured, 4 Validation Completed, 5 Data Lock Applied, 6 AI Key
Failing, 7 AI Key Recovered, and the summaries 8 Input Value Captured Summary,
9 Validation Completed Summary, 10 Change Request Validated Summary, 11 Data
Lock Applied Summary and 12 Change Request Awaiting Decision Summary.

`list` shows the columns ID, Name, Type, **Written for**, **Used by** (`Not
used`, `1 rule` or `N rules`) and **Available to rules** (`yes`/`no`). Each
`--json` row carries `writtenFor` and `ruleCount`. `get` shows the same
fields, with the names of the rules under Used by. `get --json` carries
`rules` (`[{id, name}]`); `save` ignores it, so `get --json` output still
saves as is. `isActive` is **Available to rules**: it only decides whether
the rule picker offers the template, and rules that already use it keep
sending. Templates have no default any more: `isDefault` is gone from `get`
and `list`.

While any rule uses a template, what it is written for (its
`notificationType` and `eventType`) cannot change. `save` refuses it with the
code `ContentInUse` and names the rules. Point the rules at another template
first, or create a new template.

`delete` is refused while any rule sends the template: nothing is deleted, the
API answers `409`, and the CLI prints each rule under `uses:`. Point those
rules at another template, then delete again. A deleted built-in template
comes back the next time the API starts; to stop offering it, set `isActive`
to `false` instead.

#### List the tokens

`tokens` lists each Written for value with a one-line hint and the tokens
every send of it fills: `{{Token}}`, a description, and `yes` under Body only
for a token that holds HTML (the digest tables and `{{ActionLink}}`), which
the subject cannot use. Filter with `-t`/`--type` (`DataCapture`,
`Validation`, `ChangeRequest`, `DataFeedChanges`, `AiProvider`) and
`-e`/`--event` (`InputValueCaptured`, `DataLockApplied`, `ValidationCompleted`,
`ChangeRequestValidated`, `ChangeRequestAwaitingDecision`, `AiKeyFailing`,
`AiKeyRecovered`, or a summary: `InputValueCapturedSummary`,
`ValidationCompletedSummary`, `ChangeRequestValidatedSummary`,
`DataLockAppliedSummary`, `ChangeRequestAwaitingDecisionSummary`). A type alone
returns its digest, its events and their summaries; there is no digest-only filter. `--json`
prints the API result: `{ "contents": [{ notificationType, eventType,
writtenFor, hint, tokens: [{ key, group, description, sample, bodyOnly }] }] }`.
`group` is `RecipientAndWorkspace`, `ThisDigest`, `ThisEvent` or
`TablesAndLinks`. It needs `MasterData.View`.

Only tokens filled on every send are listed. A few more are accepted but not
listed, because they can be empty or are kept for older templates:
`{{ValidationResult}}`, `{{InputValueId}}` and `{{InputValueIds}}` on
Validation Completed, `{{ValidationResult}}` on Change Request Validated,
and `{{ActionUrl}}` and `{{ActionLink}}` on the Data feed
changes digest (empty for a recipient with no capture template that shows the
changes). A template that uses them saves and sends. `{{ScopeSummary}}` and
`{{NarrativeValueCount}}` on Validation Completed are filled only for a bulk
decision or a capturer's rejected values, so a single approval would fail;
`save` refuses them.

#### Lint a notification template

`lint` checks a template without saving it. Give exactly one of `--file`
(the same payload as `save`, or the output of `get --json`) or `--id` (a
saved template, read and checked as stored). **Errors** are exactly what
`save` would refuse; **warnings** never block a save. Each issue has a
`code`, a `message`, a `field` (`name`, `subject`, `body`, `eventType`,
`notificationType` or `translations`) and a `stage`, the editor section that
shows that field: `definition` for `name`, `description`, `notificationType`,
`eventType` and `isActive`, and `message` for `subject`, `body` and
`translations`. A token issue carries its position in `params`. Text output prints one line per issue as
`Error   [Code] field: message`, then a count line. The exit code is `2` when
there is at least one error and `0` otherwise. `--json` prints the API result
unchanged: `{ "errors": [...], "warnings": [...], "notes": [...] }`. It needs
`MasterData.Manage`.

| Code | Meaning |
|------|---------|
| `UnknownToken` | `{{X}}` is not a token; the message suggests the closest one when it can |
| `TokenNotFilled` | The token is real, but this Written for value does not fill it |
| `TokenNotAlwaysFilled` | `{{ScopeSummary}}` or `{{NarrativeValueCount}}` on Validation Completed |
| `HtmlTokenInSubject` | A body-only token in the subject |
| `DigestTableOnEvent` | A digest table in an event template |
| `WrongDigestTable` | Another digest's table |
| `ContentNotForType` | The event is not one this notification type offers |
| `AiNeedsEvent` | An AI Provider template without an event |
| `ContentInUse` | `notificationType` or `eventType` changed while rules use the template |
| `Required`, `TooLong` | Name, subject, body, notification type or language empty, or name, subject or body longer than 250, 500 or 8000 characters |
| `NameHasUnsafeCharacters` | The name contains `<`, `>`, `;`, a tab or a line break |
| `DuplicateName` | Another template has the name |

A token issue is an error only when the draft changes that text or what the
template is written for. Text that is the same as stored gets a warning, so a
mistake stored in another language never blocks a fix. So `lint --id`
reports stored token problems as warnings, and exits `0` unless a field is
missing or too long, or the name is taken.

`create` and `save` do not lint first; the server runs the same checks on
save. A refused save answers HTTP 400 with the field-keyed body
`{ "errors": { "eventType": ["..."], "body": ["..."] } }`, and the CLI lists
each field's messages under `errors`. The Excel upload runs the same
checks per row: errors leave the row out, warnings are reported.

The web editor's live preview renders a draft with sample values. The CLI
has no preview command.

### Notification Rules

```bash
cap notifications rules list [-l|--limit N] [-o|--offset N] [--json]
cap notifications rules get <id> [--json]
cap notifications rules create [-f|--file rule.json] [--json]
cap notifications rules save [-f|--file rule.json] [--json]
cap notifications rules lint (-f|--file rule.json | -i|--id <guid>) [--json]
cap notifications rules delete <id> [--json]
cap notifications rules download-excel [-o|--output NotificationRules.xlsx] [--json]
cap notifications rules upload-excel rules.xlsx [--json]
cap notifications rules runs <id> [-l|--limit N] [-o|--offset N] [--json]
cap notifications rules recipients <id> [--json]
```

A notification rule sends one notification template: on a schedule
(**Scheduled**), or when something happens (**Event Driven**). It names who
can get it by its org node and discipline, and the template's notification
type decides which of those people. Recipe:
[Set Up a Notification Rule](../recipes/configuration/set-up-notification-rule.md).

| Command | What it does | Needs |
|---------|--------------|-------|
| `list` | ID, Name, Trigger, Send (event rules only), Active, Schedule and Next Fire (UTC). `--json` rows are flat: `triggerType`, `priority` and `timePeriodType` are names, with `schedule` in words, `templateName`, `orgNodeName`, `disciplineNodeName`, `lastEvaluationResult` and `lastSkipReason` (a code) | `MasterData.View` |
| `get` | Every field of one rule. `--json` returns `{ tenant, notificationRule }`; the options are `{id, name}` objects | `MasterData.View` |
| `create` | Makes a new rule from JSON on stdin or `--file`. Any `id` in the input is ignored. Prints `Created notification rule with ID: <id>` (`--json`: `{ success, id }`) | `MasterData.Manage` |
| `save` | Updates the rule with the input's `id`; an input without one is refused before it is sent | `MasterData.Manage` |
| `lint` | Checks a rule without saving it (below) | `MasterData.View` |
| `delete` | Deletes the rule. Nothing blocks it; the delivery log keeps its sends (with no rule name) | `MasterData.Delete` |
| `download-excel` | Every rule in a workbook (below) | `MasterData.View` |
| `upload-excel` | Creates and updates rules from a workbook (below) | `MasterData.Manage` |
| `runs` | Each time the rule was evaluated (below) | `MasterData.View` |
| `recipients` | Who the rule reaches (below) | `MasterData.View`; names and emails need `MasterData.Manage` |

`create`, `save` and `lint --file` accept a bare rule object or the output of
`get --json` as is (the `notificationRule` wrapper is unwrapped). Edit the fields inside
`notificationRule`, or take it out first with `jq '.notificationRule'`: a field set beside the wrapper is ignored. `create`
and `save` do not lint first: the server runs the same checks as `lint` and
refuses the save with every issue at once, as `field: message` lines.

#### Rule JSON

| Field | Value |
|-------|-------|
| `name` | Required, at most 250 characters, no `<`, `>`, `;`, tabs or line breaks, and not another rule's name (ignoring case) |
| `description` | Optional |
| `triggerType` | `{"id": 1}` Scheduled or `{"id": 2}` Event Driven. Id 3 (Both) is retired and refused |
| `template` | `{"id": "<template id>"}` from `cap notifications templates list --json`. A Scheduled rule needs a digest template (null `eventType`); an Event Driven rule needs one written for its event, or for that event's summary when it sends a summary |
| `priority` | **Send**: `{"id": 0}` Each time or `{"id": 1}` Summary. Required on every rule; a Scheduled rule is always saved as Each time. Only an Event Driven rule's Send matters: each time mails every event within about a minute, a summary mails each recipient the events since the previous send, on the rule's schedule |
| `channel` | `{"id": 1}` Email. Slack (2), Teams (3), WhatsApp (4) and In-App (5) save, but they are not delivered: every send fails in the delivery log with `Channel ... is not yet implemented` |
| `cronExpression` | A schedule as cron: 5 fields (minute hour day-of-month month day-of-week, `1` = Monday), for example `"0 8 * * 1"` for Mondays at 08:00. A 6- or 7-field Quartz expression is also accepted |
| `timePeriodType`, `periodEndOffsetDays`, `fireTime` | A schedule from period ends instead of cron: `{"id": 2}` Month, `{"id": 3}` Quarter or `{"id": 4}` Year (quarters and years follow the tenant's fiscal year), signed days from the period's last day (-31 to 31, no repeats, for example `[-3, 0]`), and the local time `"HH:mm"` |
| `timeZoneId` | The schedule's time zone, for example `"Africa/Johannesburg"`. Required with a schedule |
| `orgNode`, `disciplineNode` | `{"id": "<id>"}`, both optional. Left out, the rule covers the whole workspace. A scheduled reminder checks only its own site and discipline, not the ones below them. An event rule covers its site and the sites below it, but only its own discipline. A Data Feed Changes rule covers the sites and disciplines below its own. AI key rules take neither |
| `isActive` | `true` to send. **Left out, it saves as `false`** (inactive, a `RuleInactive` warning); in Excel a blank Is Active means yes |
| `notifyReplacedValueSavers` | Data Feed Changes rules: also mail the person whose captured value a feed replaced. Left out, `true` |
| `translations` | The rule's name in other languages, `[{ languageId, name, description }]`. `name` and `description` at the root are your own language's. A save replaces the whole list, so a rule saved without it loses its other-language names; save from `get --json` to keep them |

A schedule is either `cronExpression` or the three period-end fields, never
both. A Scheduled rule and an Event Driven rule that sends a summary need a
schedule; an Event Driven rule that sends each time has none. A Data Feed
Changes rule and a summary must send at least every 120 days.

Every reference is read by its `id`; a `name` is only there for people
reading the file. `template`, `orgNode` and `disciplineNode` are looked up by
id only, so a name without an id is not found (`TemplateNotFound` for a
template). An option object without an `id` reads as id 0: a `priority`
then saves as Each time, and a `triggerType` or `channel` is refused as
`Required`.

Scheduled reminder (Data Capture digest), sent three days before and on each
month end at 09:00:

```json
{
  "name": "Month-end capture reminder",
  "description": "Reminds capturers three days before month end and on the day.",
  "triggerType": { "id": 1, "name": "Scheduled" },
  "timePeriodType": { "id": 2, "name": "Month" },
  "periodEndOffsetDays": [-3, 0],
  "fireTime": "09:00",
  "timeZoneId": "Africa/Johannesburg",
  "template": { "id": "<id of the Data Capture Reminder template>", "name": "Data Capture Reminder" },
  "channel": { "id": 1, "name": "Email" },
  "priority": { "id": 0, "name": "Each time" },
  "isActive": true
}
```

- `triggerType` 1 with a digest template (`Data Capture Reminder` has a null
  `eventType`). Each send mails each person in scope with pending capture work
  one email listing the capture templates to open.
- `timePeriodType`, `periodEndOffsetDays` and `fireTime` are the schedule, so
  there is no `cronExpression`. A reminder after period end (a positive
  offset) still chases the period that just ended.
- `priority` is required although a Scheduled rule always sends each time.
- No `orgNode` or `disciplineNode`: the whole workspace.

Event rule that sends a weekly summary of captured values for one site:

```json
{
  "name": "Weekly captured values, Plant A",
  "triggerType": { "id": 2, "name": "Event Driven" },
  "priority": { "id": 1, "name": "Summary" },
  "cronExpression": "0 8 * * 1",
  "timeZoneId": "Africa/Johannesburg",
  "template": { "id": "<id of the Input Value Captured Summary template>", "name": "Input Value Captured Summary" },
  "channel": { "id": 1, "name": "Email" },
  "orgNode": { "id": "<org node id of Plant A>" },
  "isActive": true
}
```

- `triggerType` 2 with `priority` 1 (Summary) needs a template written for
  the event's summary; with `priority` 0 it would need the `Input Value
  Captured` template and no schedule.
- `cronExpression` and `timeZoneId` set when the summary goes: Mondays at
  08:00. Events are kept 120 days, so sends may be at most 120 days apart.
- `orgNode`: values captured at Plant A and the sites below it.

Replace the placeholders with real ids (the recipe shows how), then run
`lint` on the file: it exits `0` when `create` would accept it.

#### Lint a notification rule

`lint` checks a rule without saving it, as the web rule editor does. Give
exactly one of `--file` (the same payload as `save`, or the output of
`get --json`) or `--id` (a saved rule, read and checked as stored).
**Errors** are exactly what `save` and `upload-excel` refuse; **warnings**
(`RuleInactive`, `TemplateUnavailable`) never block a save. Each issue has a
`code`, a `message`, a `field` and the editor section it belongs to as
`stage` (`definition`, `when`, `message` or `recipients`). Text output
prints one line per issue as `Error   [Code] field: message`, then a count
line. The exit code is `2` when there is at least one error and `0`
otherwise. `--json` prints the API result unchanged, with the next five
sends under `counts.nextRuns` (`[{ fireAtUtc, periodName }]`; `periodName` is null except
for period-end rules). The next sends are empty for an event rule that sends each time, and
while the When section has an error; a summary rule lists its next sends. It needs `MasterData.View`.

| Code | Meaning |
|------|---------|
| `Required`, `TooLong`, `DuplicateName` | A name, trigger type, template, channel or Send (`priority`) is missing, a name is longer than 250 characters, or another rule has the name |
| `NameHasUnsafeCharacters` | The name, or another language's name (on `translations`), contains `<`, `>`, `;`, a tab or a line break |
| `TriggerBothRetired` | Trigger type Both is retired; use Scheduled |
| `TemplateNotFound` | The template does not exist |
| `TemplateNeedsEvent`, `TemplateNeedsSummary`, `TemplateNeedsDigest` | An Event Driven rule that sends each time needs an event template, one that sends a summary needs that event's summary template; a Scheduled rule needs a digest |
| `SummaryNotOffered` | Send = Summary on an AI key event, which always sends each time (reported on `priority`) |
| `SummaryGap` | A summary must send at least every 120 days, the time events are kept |
| `DataFeedChangesNeedsSchedule` | A Data Feed Changes rule must be Scheduled |
| `AiEventScoped` | An AI key rule cannot have an org node or discipline (reported on `orgNode`, or on `disciplineNode` when only a discipline is set) |
| `ScheduleRequired`, `ScheduleCronAndOffsets` | A scheduled rule or a summary needs a `cronExpression` or period-end offsets, not both |
| `CronInvalid`, `CronNeverRuns` | The CRON expression does not parse, or never runs again |
| `OffsetsNeedSchedule`, `OffsetOutOfRange`, `OffsetRepeated` | Offsets only on a scheduled rule or a summary, between -31 and 31 days, no repeats |
| `PeriodTypeRequired`, `FireTimeRequired`, `FireTimeNeedsOffsets` | Offsets need Month, Quarter or Year and a `fireTime` (`HH:mm`); a `fireTime` without offsets is refused |
| `TimeZoneRequired`, `TimeZoneInvalid` | A scheduled rule or a summary needs a valid `timeZoneId` |
| `DataFeedChangesGap` | A Data Feed Changes rule must send at least every 120 days |
| `OffsetFormat` | `upload-excel` only: a Period End Offsets cell is not whole days separated by commas (for example `-5, -3, 0`) |

#### Download and upload rules in Excel

`download-excel` writes every rule to `NotificationRules.xlsx` (or `-o`),
one row per rule, names in your language. `upload-excel` takes the file with
`-f`. The columns:

| Column | Value |
|--------|-------|
| Name | The rule's name in your language; required |
| Description | Optional |
| Trigger Type | `Scheduled` or `Event Driven` |
| Cron Expression | As `cronExpression` |
| Time Zone | As `timeZoneId` |
| Period Type | `Month`, `Quarter` or `Year` |
| Period End Offsets | Whole days separated by commas, for example `-3, 0` |
| Fire Time | `HH:mm`, or a time typed into the cell |
| Template Name | The template's name in your language; the template must exist first |
| Channel | `Email` |
| Send | `Each time` or `Summary`; blank is Each time |
| Is Active | `Yes` or `No`; blank is Yes |
| Tell People Whose Value Was Replaced | `Yes` or `No` (Data Feed Changes rules) |
| Discipline | Full path; blank for none |
| Org Node | Full path; blank for none |

Upload matches each row to a rule **by name**: a row whose Name is exactly an
existing rule's name in your language (the match is case-sensitive) updates
that rule, and a row with a new name creates one. A name that differs from
an existing rule's only in case is refused with `DuplicateName`. The rule's names in other
languages are kept. When two rows have the same name (ignoring case), the first
saves and the later one is refused with `DuplicateName`. Each row is checked as `lint` checks a rule: a row
with errors is reported on its column and left out, and the other rows save.
A workbook without the Period Type, Period End Offsets, Fire Time,
Discipline, Org Node or Tell People Whose Value Was Replaced columns keeps
those stored values (a row with a Cron Expression replaces the stored
offsets and fire time); where the column is there, a blank Discipline or Org
Node cell clears it.

#### A rule's runs

```bash
cap notifications rules runs <rule-id> [--limit N] [--offset N] [--json]
```

Lists each time the rule was evaluated, newest first, as the web rule editor's
run history shows it: `id`, `evaluatedAt` (UTC), `evaluationSource`
(`{"id": 1, "name": "Scheduled"}` or `{"id": 2, "name": "Event Driven"}`),
`result` (`{id, name}`: 1 Dispatched, 2 Skipped, 3 Error), `skipReason` (a
code, see below), `evaluationKey` (the period or event the run was about),
`recipientCount` and `dispatchedCount`. The text output shows the names and
the skip reason code. For a scheduled reminder, `recipientCount` is the people
with pending work they can act on (when nobody has any, the run is Skipped
with `EMPTY_TABLE_RENDERINGS` and the count is everyone in scope: for Data
Capture everyone the rule reaches, for Validation and Change Request only the
people at the validation levels open at the time), and
`dispatchedCount` is the emails queued, leaving out anyone this rule already
emailed for the same send. A run keeps counts only: it does not record who
was left out or why. To see who a run emailed, read the delivery log for the
rule around the run's time. `--json`
returns `{ tenant, ruleId, data: [...], pagination }`. It needs
`MasterData.View`.

The CLI prints the skip reason as a code; the web rule editor's Runs list
and the rule list show the label:

| Code | Label in the web app | Raised by |
|------|----------------------|-----------|
| `NO_INPUTS_REQUIRE_CAPTURE` | No inputs require data capture | Data Capture reminder |
| `ALL_DATA_CAPTURED` | All data already captured | Data Capture reminder |
| `PERIOD_BEFORE_MODEL_START` | Period before model start date | Data Capture reminder |
| `PERIOD_AFTER_MODEL_END` | Period after the model's last year | Data Capture reminder |
| `NO_METRICS_REQUIRE_VALIDATION` | No metrics require validation | Validation reminder |
| `NO_PENDING_VALIDATION_DATA` | No pending validation data | Validation reminder |
| `NO_INPUTS_IN_SCOPE` | No inputs in scope | Change Request reminder |
| `NO_PENDING_CHANGE_REQUESTS` | No pending change requests | Change Request reminder |
| `CIRCUIT_BREAKER_TRIPPED` | Circuit breaker tripped | Scheduler: the rule failed too many times in a row |
| `NO_PENDING_VALIDATION_LEVELS` | No pending validation levels | Scheduler |
| `NO_RECIPIENTS` | No recipients matched | Any rule: nobody is granted on the rule's site and discipline |
| `EMPTY_TABLE_RENDERINGS` | Empty table renderings | Scheduler: nobody in scope has pending work they can act on |
| `DIGEST_TABLE_SCHEDULED_ONLY` | Message has a table only a scheduled rule can fill | Event rule that sends each time |
| `ALL_ITEMS_SKIPPED` | All items skipped | Any rule: nothing was left to send, for example everyone already had this send or no event fell in the rule's scope |
| `TEMPLATE_NOT_FOUND` | Template not found | Sending |
| `TEMPLATE_NO_TRANSLATIONS` | Message template has no text | Sending |
| `NO_EVALUATOR_REGISTERED` | No evaluator registered | Error |
| `NULL_TEMPLATE` | Template not found | Error when the rule's template is missing; Sending (a skipped run) when it went missing just before the send |
| `EVALUATION_EXCEPTION` | Evaluation error | Error |
| `PUBLISH_PARTIAL_FAILURE` | Some mails could not be queued | Error |
| `EVENT_TOO_OLD` | Event older than 24 hours, not sent | Event rule that sends each time |
| `EVENT_UNREADABLE` | Event could not be read | Event rule |
| `NO_ROWS_FOR_RECIPIENT` | No recipient may see any of these events | Event rule |

#### Who a rule reaches

```bash
cap notifications rules recipients <rule-id> [--json]
```

Reads the saved rule, then lists everyone its template's notification type,
org node and discipline reach, as the rule editor's recipient preview does.
Each person has `userId`, `name`, `email`, `timeZoneId` and `access`, which
says why they are included: an "Authorize all" scope such as `All data`,
`All capture` or `All validation` (with ` (role)` when it comes through a
role), or `Granted: <org node>, <discipline>, <level>` for the data
permission that covers the rule's org node and discipline. An AI Provider rule
is about the tenant itself, so it reaches the tenant's administrators (System
Manage) instead. This is who **can** receive the rule, not who a run emails:

- A scheduled Data Capture or Validation reminder mails only the people among
  them who have pending work they can act on.
- A Validation reminder also looks only at the validation levels that are open
  at the time, so the list can be longer than any one run's.
- An inactive rule mails nobody. The text output then says
  `Rule: <name> (inactive: it sends nothing)`, and the JSON has `isActive`.
- A "change request awaiting decision" rule (each time or as a summary) mails
  each change request only to the people who can decide its waiting values:
  the holders of their approval level for their site and discipline, never the
  requester or the person who acted. Approvers granted only on a site below
  the rule's site are told too, so they are not in the list. The text output
  prints this note above the list, and the JSON has `ownersOnly: true`
  (`false` for every other rule). When nobody is granted on the rule's own
  site and discipline, it prints the note and
  `Nobody is granted on this rule's own site and discipline.` instead of
  `The rule reaches nobody.`, because approvers on sites below are still mailed.

With `MasterData.View` you get only the count. Names and emails need
`MasterData.Manage`; without it the text output prints
`The rule reaches N people. Names and emails need MasterData.Manage.` and the
JSON has `count` with an empty `recipients`. `--json` returns
`{ tenant, ruleId, ruleName, isActive, count, ownersOnly, recipients: [...] }`.

### Notification Delivery Log

```bash
cap notifications delivery-log list [-r|--rule <guid>] [--since yyyy-MM-dd] [--until yyyy-MM-dd]
    [--status <status>] [--type <type>] [--recipient <text>] [--limit N] [--offset N] [--json]
```

Lists every notification the tenant has sent or tried to send, newest first, as
the web Delivery Log shows it: `id`, `createdAt` and `sentAt` (UTC), `ruleId` and
`ruleName` (null for a deleted rule), `recipientName`, `recipientEmail`,
`subject`, `status` (Pending, Processing, Sent or Failed), `notificationType`
(for example `Data Capture`) and `errorMessage`. A failed send is not retried,
and the log is never cleaned up; an email whose template still had an unfilled
`{{token}}` is recorded as Failed without being sent.

- `--rule` is filtered by the server.
- `--since` and `--until` are UTC dates, both inclusive.
- `--status` and `--type` match the whole value, ignoring case. `--status`
  must be Pending, Processing, Sent or Failed, and `--since` cannot be after
  `--until`; either mistake exits with code `2`.
- `--recipient` matches part of the name or email.

Those filters run in the CLI over every page of the log (stopping at the first
page older than `--since`), and `--limit`, `--offset` and `pagination.total`
then count the matches. Give `--since` or `--rule` to keep a large log quick.

It needs `MasterData.View`. Recipient names, emails and error messages need
`MasterData.Manage`; without it they are empty, the text output shows
`(hidden)` and `--recipient` matches nothing. The text output then ends with
`Recipients are hidden: names, emails and errors need MasterData.Manage.`, also
when no row matched. `--json` returns
`{ tenant, data: [...], pagination }`.

#### Download the delivery log

```bash
cap notifications delivery-log download-excel [-r|--rule <guid>] [--since yyyy-MM-dd] [--until yyyy-MM-dd]
    [--status <status>] [--type <type>] [--recipient <text>] [-o|--output <file>] [--json]
```

Writes every send the options match to an Excel file (default
`DeliveryLog.xlsx`), newest first, as the web Delivery Log's Download button
does. The options mean the same as for `list`, but the server applies them, so
the file holds every matching send, not one page. Columns: Created At, Sent At,
Rule ("Deleted rule" for one that no longer exists), Notification Type, Subject,
Status, Name, Email and Error. The two times are in your own time zone, which
their headers name; without one saved they are in UTC.

- `--type` takes the words the log shows (for example `"Data Capture"`); an
  unknown type exits with code `2`.
- Without `MasterData.Manage` the file has no Name, Email or Error columns, and
  `--recipient` is refused.
- Above 100,000 matching sends nothing is written: the command prints
  `That is more than 100,000 sends. Narrow the dates or filters, then download again.`
  and exits non-zero.
- `--json` prints `{ filePath, fileSize }`.

To check a scheduled rule's send without the browser:

```bash
cap notifications rules get <rule-id> --json          # isActive, nextFireAt, lastFiredAt, lastEvaluationResult
cap notifications rules lint --id <rule-id> --json    # what is wrong with it, and its next five sends
cap notifications rules runs <rule-id> --limit 5      # people with pending work vs emails queued, skip reason
cap notifications delivery-log list --rule <rule-id> --since 2026-11-14 --json   # who it emailed
cap notifications rules recipients <rule-id>          # who is granted on its site and discipline
cap security users get someone@example.com            # one person's grants and "Authorize all" scopes
cap security users save --file user.json --dry-run     # what saving an edited get --json file would change
```

### Users

```bash
cap security users get <user-id-or-email> [--json]
cap security users save [--file <path>] [--dry-run] [--json]
cap security users download-excel [-o <path>] [--json]
cap security users upload-excel <path> [--json]
```

Users are people in the current tenant. The sign-in service (Identity) owns each person, their tenants and their roles;
Capstone adds data permissions and template access. The CLI reads users, saves one person from the file `get --json`
writes, and loads users in bulk from Excel. It has no remove: use the web app (**Security → Users**). Step by step:
[Manage users](../recipes/configuration/manage-users.md).

`get` shows one user in the current tenant as the web user editor does: roles, the
capture, report, dashboard and org node templates selected for them, the
number of their own data permissions in this tenant, and the nine **Authorize all** scopes. Each scope
has its `code` (for example `nxgn.capstone.templates.capture.unrestricted`),
whether the user holds it (`isSelected`, the table's **Granted** column), whether that comes through a role
(`isInheritedFromRole`, **Through Role**) and, with `--json` only, whether the user also holds it as their own grant
(`isDirect`, kept when the role is removed). An email is looked up with one call to the users list,
ignoring case; like the web users list, that call needs Identity to be
reachable. `--json` returns `{ tenant, tenantId, user }`, with the full user including
`dataPermissions`. That output is the file `save` takes. It needs `Security.View`.

`save` saves one existing person from that file (`--file`, `-f`; without it, from standard input), through the same
save as the web user editor. It needs `Security.View` and `Security.Manage`: it reads the person before and after the
save. Edit the file, then run `save --dry-run` before saving: it reads the person as they are now and lists every
change the file makes, by org node and discipline path and level name. It saves nothing. The list covers data
permissions added and removed, **Authorize all** boxes on and off, roles and templates added and removed, and profile
fields (email, names, language, time zone, default tenant). `save` without `--dry-run` prints the same list, saves,
reads the person back and lists anything not stored as sent. A file that changes nothing is not saved.

- **What the file holds.** The ids in the file belong to the tenant it came from (`tenantId`). `save` refuses a file
  from another tenant, a file without `tenantId` (written by an older CLI: run `get` again), a file that is not `get`
  output, and a person no longer in this tenant. To add a person, use `upload-excel` or the web app.
- **Data permissions.** Each entry in `dataPermissions` is one org node × discipline × `permissionType`, with
  `dataValidationLevelId` or `changeRequestValidationLevelId` where the type takes one. Add or remove entries; the
  `id` of a new entry can be left out. There is no size limit, unlike a workbook cell. An entry is matched on all five
  parts, so changing only its level lists one removal and one addition; duplicate entries count once.
- **Authorize all.** Set a box's `isSelected` to `true` or `false`. `isDirect` is read-only. A box whose
  `isInheritedFromRole` is `true` comes from a role and is left to the role; when the person also holds it directly,
  `save` leaves that direct grant in place too.
- **Everything else** in the file is saved as written: roles, the templates marked `isSelected`, names, language,
  time zone and default tenant. A person without a default tenant cannot be saved until one is set.
- **Names in the list.** Paths and level names come from the org node, discipline and level lists. An entry you may
  not read there, or a whole list you may not read, shows ids instead.
- **Not stored as sent** (exit `6`): a grant beyond what you may hand out (same limits as `upload-excel`, below), a
  template no longer in the tenant, an **Authorize all** box you untick while a wider grant the person holds covers
  it, a box you untick while a role in the same file gives it, or a change someone made in between. The wider grants
  are set outside the nine boxes: all data covers View, Edit, Validation and Change request validation, all templates
  covers the four template boxes. A grant beyond what you may hand out is also kept when you remove it from the file,
  and comes back as removed under `notStored`.

| Exit code | Meaning |
| --- | --- |
| `0` | Dry run listed, nothing to save, or saved with everything stored as sent |
| `6` | Saved, but something was not stored as sent; `notStored` in `--json` lists it |
| `2` | Refused before saving: the file, the tenant or the person |

A refusal from the server keeps its usual exit code, and nothing is saved. When the save succeeds but reading the
person back fails, the message says "Saved, but failed to read the user back" and the exit code is that error's:
run `get` to check the person.

`--json` returns `{ tenant, tenantId, userId, email, dryRun, saved, changes, notStored }`; `notStored` appears only
after a save. `changes` and `notStored` hold `dataPermissionsAdded`, `dataPermissionsRemoved` (each with its ids beside
`orgNode`, `discipline` and the level names), `scopesOn`, `scopesOff` (box codes), `rolesAdded`, `rolesRemoved`
(`{ id, name }`), `templatesAdded`, `templatesRemoved` (`{ kind, id, name }`, `kind` one of `Capture`, `Report`,
`Dashboard`, `OrgNode`) and `fields` (`{ field, from, to }`: `email`, `firstName`, `surname`, `defaultLanguage`,
`timeZoneId`, `defaultTenant`).

`download-excel` writes every user in the current tenant to `users.xlsx` (or `-o <path>`). It needs `Security.View`.

`upload-excel` creates or updates users from that workbook. It needs `Security.Manage`. A new email creates the person in
Identity. Each row is saved in Identity first, then in Capstone; a row Identity refuses is reported and not saved.
Users not in the workbook are not changed. The default tenant of every row becomes the current tenant.

| Column | Rule |
| --- | --- |
| `Email` | Required. Identifies the user; a duplicate email in one workbook is a row error |
| `First Name`, `Surname`, `Time Zone` | Taken from the row as is: an empty cell or a missing column clears them |
| `Default Language` | Required. A language code, as `cap auth languages` lists |
| `Roles` | Required. Role names separated by `;`. They replace the user's roles; roles you may not assign are kept. A blank cell removes every role, and a user with no role cannot sign in to this tenant |
| `Spreadsheet Capture Templates`, `Spreadsheet Report Templates`, `Dashboard Templates`, `Org Node Templates` | Template names separated by `;`. A missing column keeps the user's templates of that kind; an empty cell removes them |
| `View Grants`, `Edit Grants` | `Org node path \| Discipline path` entries separated by `;`. An entry is that one pair; ` (and below)` after a path adds every node below it |
| `Data Validation Grants`, `Change Request Grants` | `Org node path \| Discipline path \| Level` entries separated by `;`, with ` (and below)` as above |
| `Data Owner Grants` | `Org node path \| Discipline path` entries. A workbook without this column keeps existing Data Owner marks |
| `View Permissions` and the other `... Permissions` columns | Headers of workbooks downloaded before the rename. Read only when the matching `... Grants` column is missing; every entry means the pair and everything below it |
| `View Org Node Paths` and the other `... Paths` and `... Level` columns | Older format. Ignored while the matching `... Grants` column is present; the download writes both |

A missing required column rejects the whole file. To keep a kind of data permission as it is, leave its columns as
downloaded. When a `View`, `Edit`, `Data Validation` or `Change Request Grants` column is left out, the upload
rebuilds that kind from the older columns, pairing every listed org node with every listed discipline, which can grant
more than before. The **Authorize all** scopes cannot be set from Excel; a user keeps the ones they have. Set them
with `save`.

You can grant only what you may hand out yourself. You can grant:

- Templates you can open, or any template of a kind your own **Authorize all** covers.
- Data cells inside your own data scope.
- Roles whose permissions you hold. With `Security.Manage` you can also grant any role that has at least one
  permission, all of them current permissions, and no system-level permission.

Any other row error skips that row. A grant beyond your limits is different: it is dropped and reported as a row error
("One or more grants were outside your authority and were removed."), but the rest of the row is still saved. Access
the user already has outside your reach is kept, yet reported the same way, so leave out the rows of people whose
access is wider than yours.

| Exit code | Meaning |
| --- | --- |
| `0` | Every row saved, no errors |
| `6` | At least one row saved, with row errors (the table, or `uploadErrors` in `--json`, lists row, column and message). A row with only a grant warning was saved |
| `2` | Nothing saved |

### Data Sources

```bash
cap masterdata data-sources list [--search <text>] [--limit <n>] [--offset <n>] [--json]
cap masterdata data-sources get <id> [--json]
cap masterdata data-sources create [--file <path>] [--json]
cap masterdata data-sources save [--file <path>] [--json]
cap masterdata data-sources delete <id> [--json]
cap masterdata data-sources download-excel [-o <path>] [--json]
cap masterdata data-sources upload-excel <path> [--json]
```

`list` returns `id`, `name` and `dataSourceTypeName` for every source: `--search`, `--limit` and `--offset` are
accepted but not applied yet. `get --json` returns
`{ tenant, id, name, description, dataSourceType: { id, name }, connectionDetails, hasConnectionDetails, schedule }`,
the shape `save` takes (`hasConnectionDetails` is ignored on save). The text output shows a Schedule line
(`fixed interval` when there is none).
`create` and `save` read `{ id, name, description, dataSourceType: { "id": <n> }, connectionDetails, schedule }` from
stdin or `--file`; the type goes as its id:

| Id | Type | Imported? |
|----|------|-----------|
| 0 | Manual | No, captured by people |
| 1 | SQLServer | Every 15 minutes |
| 2 | Xero | Every 2 hours; connect in the web app |
| 3 | REST | No feed runs |
| 4 | MQTT | No; MQTT is an export target |
| 5 | PostgreSQL | Every 20 minutes |
| 6 | Sage | No feed runs |
| 7 | SagePayroll | Every 2 hours |

`schedule` (SQL Server and PostgreSQL only; other types drop it) reads the source at set times instead of on the
interval above: `{ cronExpression, timeZoneId }`, or `{ periodEndOffsetDays: [..], fireTime: "HH:mm",
timePeriodType: { id }, timeZoneId }` for days from the end of each month (2), quarter (3) or year (4). The checks and
messages are the notification rule's; a save without `schedule` removes a stored one. The workbook has the same
columns as the rule sheet (Cron Expression, Time Zone, Period Type, Period End Offsets, Fire Time); a workbook without
them keeps the stored schedules, and blank cells clear one.
A save without a type, or with an id not in the table, is refused (`Data source type is required`, `Data source type
does not exist`). A save matches an existing source by id, then by name, and replaces its name, description, type and
connection details; a Xero source keeps its stored connection, which only the web app's Xero sign-in sets. A source
that narrative feeds read must stay SQL Server or PostgreSQL. `delete` is refused while an input or narrative has a
feed on the source, and the error lists them. `get` and `download-excel` include the connection details, credentials
included, only for a caller with `MasterData.Manage`. Anyone else gets `connectionDetails` empty, with
`hasConnectionDetails` saying whether one is stored (the table shows `hidden`), and a workbook without the
Connection Details column. `upload-excel` refuses a workbook without that column, so such a file never clears stored
connections. List, get and download need `MasterData.View`; create, save and upload `MasterData.Manage`; delete
`MasterData.Delete`. Recipe: [Set Up Data Source](../recipes/configuration/set-up-data-source.md).

---

## Excel Commands

Commands for bulk import/export via Excel files.

### Download to Excel

```bash
cap <domain> <entity> download-excel -o file.xlsx
```

> **Note:** Every `download-excel` takes `-o` as the short flag for `--output`. If omitted, downloads to `{Entity}.xlsx` in current directory.

**Entities supporting Excel download:**
- `model inputs`, `model calculations`
- `model metric-attribute-types`, `model metric-framework-nodes`
- `model metric-org-node-exclusions`, `model narrative-org-node-exclusions`
- `model input-overrides`, `model calculation-overrides`, `model narrative-overrides`
- `masterdata units`, `masterdata data-sources`
- `masterdata disciplines`, `masterdata frameworks`, `masterdata org-nodes`
- `masterdata discipline-attribute-types`, `masterdata framework-attribute-types`, `masterdata org-node-attribute-types`
- `templates capture-templates`, `templates report-templates`
- `templates widget-templates`, `templates dashboard-templates`, `templates org-node-templates`
- `notifications rules`
- `data input-values` (requires `--template <id>`)
- `reporting computed-values` (requires `--template`, `--data-interval`, `--periods`)

### Upload from Excel

```bash
cap <domain> <entity> upload-excel <file.xlsx> [--json]
```

Every upload command takes the file as a bare path, before or after its options. `-f <file>`, `--file <file>` and `--file=<file>` work as well.

A workbook can be up to 100 MB. A larger file is refused before it is sent, with `File exceeds the maximum upload size (100 MB): <file>` and exit code `2`.

Seven upload commands use the async upload pipeline: `data input-values`, `model inputs`, `model calculations`, `model narratives`, `masterdata org-nodes`, `masterdata disciplines`, and `masterdata frameworks`. The command sends the file, receives an upload id, and polls the upload's status until `Succeeded` or `Failed`.

```bash
cap masterdata org-nodes upload-excel "artifacts/performance/excel/Org Structure.xlsx" \
  --timeout-seconds 3000 \
  --json
```

The default timeout is `3000` seconds (50 minutes) for the tree-node uploads and `600` seconds (10 minutes) for the others. Use `--timeout-seconds <n>` for larger files. In JSON mode the final status payload includes `uploadId`, `status`, `fileName`, `fileSizeBytes`, `totalRows`, `processedRows`, `createdDate`, `updatedDate` (last activity, when the server reports it), `completedDate`, and `errors`. Each error has `rowIndex`, `columnIndex`, `errorMessage`, `severity` (`Warning` for a warning) and, when a coded rule raised it, the lint `code` (for example `UnitOfMeasureUnknown` or `FormulaUnknownMetric`); the text table shows it in a `Code` column. `rowIndex` and `columnIndex` are 0-based; the text table shows the Excel row number and column letter instead (cell D5 is row `5`, column `D` in the table, `rowIndex` 4 and `columnIndex` 3 in JSON).

**Sign-in while polling.** A `cap auth login` session's access token is renewed before each status check, so a long upload does not fail on an expired token. If renewal needs a new login, the command exits `3` with the login error and names the upload id and its `upload-status` command; the upload keeps running on the server. A network or rate-limit failure during renewal is retried at the next check. `model narratives delete` renews the same way while it waits.

**Timeout and resume.** If the upload does not finish within the timeout, the command exits `5` and prints the upload id. The upload keeps running on the server. Check it later with the same entity's `upload-status` command, which the timeout message names:

```bash
cap model inputs upload-status <upload-id> [--json]
```

`upload-status` reads the status once and does not poll. In JSON mode it prints the same status payload as `upload-excel`.

| Upload status | Exit code |
|---|---|
| `Succeeded` with no errors (warnings allowed) | `0` |
| `Succeeded` with row errors | `6` |
| `Failed` | `4` |
| `Pending` or `Processing` (text output shows rows processed, how long ago the upload was created, and how long ago a `Processing` upload last made progress, or `not yet picked up` for a `Pending` upload) | `0` |
| Unknown upload id, or a finished upload that has been purged (by default 30 days after it completed; uploads still `Pending` or `Processing` are never purged) | `2` |

An upload that stays `Pending` because its processing message was lost is re-sent by the server about every 5 minutes, so it does not need re-uploading; a `Processing` upload that shows no progress for 30 minutes is re-sent the same way, until 2 hours after processing started, when it is marked `Failed` so it can be re-uploaded (or split into smaller files). Use the same entity that ran the upload: an input upload id is not found under `model calculations upload-status`. The three tree-node entities share one upload store, so any of them can read a tree-node upload id.

Non-async Excel upload commands return `ExcelUploadResult` in JSON mode:
`items`, row counts such as `savedRows`/`newRows`/`updatedRows`, `isValid`, and
`uploadErrors` with 0-based `rowIndex` and `columnIndex` (the text table shows
the Excel row number and column letter), and `errorMessage`. Keep these
row/cell diagnostics for spreadsheet workflows; for a single item kept as JSON,
use `create --file` or `save --file`.

**Entities supporting Excel upload:**
- `model inputs`, `model calculations`
- `model metric-attribute-types`, `model metric-framework-nodes`
- `model metric-org-node-exclusions`, `model narrative-org-node-exclusions`
- `masterdata units`, `masterdata data-sources`
- `masterdata disciplines`, `masterdata frameworks`, `masterdata org-nodes`
- `masterdata discipline-attribute-types`, `masterdata framework-attribute-types`, `masterdata org-node-attribute-types`
- `templates capture-templates`, `templates report-templates`
- `templates widget-templates`, `templates dashboard-templates`, `templates org-node-templates`
- `data input-values`

`model metric-org-node-exclusions` workbooks contain only `Org Node Path` and
`Metric` columns. Each data row means that the named metric is excluded from the
resolved org-node path. Upload is upsert-only: rows present in the workbook
create or keep exclusions, and rows omitted from the workbook do not delete or
include existing exclusions.

`model metric-framework-nodes` workbooks have two columns, `Metric` (the metric's name) and `Framework Path` (the
framework item's full path). Download writes every link in the workspace. Upload only adds: each row links that
metric to that framework item, and deleting a row from the workbook does not remove the link (use `save` with
`"isSelected": false`). A row repeated in the same workbook, or an unknown metric or path, is an error for that row;
the valid rows still save.

`model narrative-org-node-exclusions` workbooks have one sheet, "Narrative Org
Node Exclusions", with only `Org Node Path` and `Narrative` columns. Each row
excludes the named narrative at that one org node. Upload is upsert-only, the
same as metrics. Unknown or ambiguous paths, GUID-like values and unknown
narratives are rejected per row; valid rows still save.

---

## Narrative Roll-up Status (HB-652)

Rolled-up narrative text (parent sites, longer periods, summary narratives) is worked out in the background after a
narrative changes. These commands read whether it has caught up, the way `data recalculation` does for calculations.
They never wait on calculations, and `data recalculation wait` never waits on narratives.

```bash
cap data narrative-aggregation status --json        # narrativeVersion, caughtUpTo, waiting, failed, stuck, settled
cap data narrative-aggregation wait --json          # wait for the current narrative version (default target)
cap data narrative-aggregation wait 124 --timeout-seconds 120 --stall-seconds 60 --json
cap data narrative-aggregation log --failed --json  # failed roll-ups, newest attempt first
cap data narrative-aggregation log --narrative "Water" --limit 20
cap data narrative-aggregation download-excel --failed -o failed-rollups.xlsx  # every failed roll-up, as a workbook
```

- `wait` is settled when `caughtUpTo >= target`. A summary narrative fed by a change carries the same number, so the
  wait ends only once the summaries are stored too.
- `wait` exits 5 (Timeout) on its timeout, or as `stalled` when `caughtUpTo` does not move for `--stall-seconds`. A
  stalled wait names the next step: open System > Narrative Aggregation Log and press Retry waiting.
- `wait` renews a `cap auth login` session's access token before each check, as `data recalculation wait` does, and
  stops with exit 3 when renewal needs a new login.
- `log` pages, filters and sorts on the server; `--failed` and `--narrative` are server filters. A failure that repeats
  is one row with its attempts.
- Status needs any page's view permission (the header shows it to everyone, HB-678); the log and its download need
  System view; Retry waiting (web only) needs System manage.

#### Download the narrative aggregation log

```bash
cap data narrative-aggregation download-excel [--failed] [--narrative <text>] [-o|--output <file>] [--json]
```

Writes every roll-up the options match to an Excel file (default `NarrativeAggregationLog.xlsx`), newest attempt
first, as the web Narrative Aggregation Log's Download button does. The options mean the same as for `log`, but the
file holds every matching roll-up, not one page. Columns: When (UTC), Narrative, Why, Values, Duration (s), Message,
Result, Attempts and Version. A failure's message names where it stopped, never the error text.

- `-o` here is `--output`; on `log` it is `--offset`.
- Above 100,000 matching roll-ups nothing is written: the error reads
  `Failed to download Excel: HTTP 422 That is more than 100,000 roll-ups. Narrow the dates or filters, then download again.`
  (an error object with `--json`) and the command exits with code `2`.
- `--json` prints `{ filePath, fileSize }`.

---

## Integration Status

Whether the workspace's imports and exports run on time: the status the web header shows and the runs System >
Integration Log lists. A data source set up from the CLI can be checked from the CLI.

```bash
cap data integration status                          # each watched source: name, type, state, last run, overdue at, next read, interval
cap data integration status --json                   # tenant, watched, failed, overdue, lastRunAt, sources[]
cap data integration log --failed                    # failed runs, newest attempt first
cap data integration log --source "Plant Historian" --limit 20
cap data integration log --failed --json             # tenant, data, pagination
```

- `status` watches every SQL Server, PostgreSQL, Xero and Sage Payroll data source with at least one input or narrative
  feed (a source with both is listed once per kind), and every data export whose schedule still runs.
- Each source's `state` is `Ok`, `Failed`, `Overdue` or `NotRunYet`. A data source is overdue when any of its feeds is:
  a feed on the import interval after twice the interval without a read, a scheduled feed (its own schedule or its
  source's) one hour after a time it missed; a scheduled export one hour after its scheduled time passed without a
  run. `nextReadAt` is when a data source is next read; `intervalMinutes` is left out when every feed is scheduled
  (the table shows "schedule"). When a scheduled feed decides the overdue time, `dueRead` gives its `feedName`, its
  `scheduledAt` time and its `lastReadAt`: once overdue, the read it missed. A newest run
  that failed reads as `Failed`, not `Overdue`. `status` never shows error text: read it with `log --failed`.
- `log` lists runs from the last 30 days (and each source's newest run, however old), newest attempt first, as the web Integration Log shows them. Filters and
  paging run on the server: `--failed` keeps failed runs, `--source` keeps sources whose name contains the text,
  `--limit` / `-l` (1–1000, default 100) and `--offset` / `-o` page. A failure that repeats is one row with its attempts.
- Status needs any page's view permission (the header shows it to everyone); the log needs System view.

---

## Configuration History

Who changed which setup item (inputs, calculations, narratives, sites, disciplines, framework nodes, templates, users,
tenant settings and the other `--type` values), when, how, and the value before and after, as System > Configuration History shows it. Read-only.
Step by step: [Find Who Changed a Setup Item](../recipes/exploration/find-who-changed-setup.md).

```bash
cap system configuration-history list --json                        # newest first
cap system configuration-history list --type Input --since 2026-11-01
cap system configuration-history list --item <input-id> --json      # one item's changes
cap system configuration-history list --user someone@example.com --until 2026-11-30
```

- `--type` is one of `Input`, `Calculation`, `OrgNode`, `DisciplineNode`, `FrameworkNode`, `SpreadsheetCaptureTemplate`,
  `SpreadsheetReportTemplate`, `WidgetTemplate`, `DashboardTemplate`, `Narrative`, `AttributeType`, `UnitOfMeasure`,
  `OrgNodeTemplate`, `NotificationRule`, `NotificationTemplate`, `User`, `Role`, `TenantSettings`, `DataSource`,
  `ApiKey`, `DataExport`, `Translation`. A `Translation` change is shared by every tenant and appears in each one's history.
  Site overrides, excluded sites and applicability are rows on their `Input`, `Calculation` or `Narrative`. The tenant AI
  key and data source and data export connections show only as `changed`.
- `--user` takes the name the history shows, the user's email, or their id. A name two people share asks for the email or id. `--since` and `--until` are UTC days, both included.
- Each row is one changed field, or one row for a whole item created or deleted. `How` is `Web`, `ExcelUpload` (with
  the file name), `Cli`, `ApiKey` or `Integration` (`Integration Identity` for changes synced from Identity).
- Filters and paging run on the server. Needs the Configuration History view permission (the Auditor role has it).

#### Download the configuration history

```bash
cap system configuration-history download-excel [-t|--type <type>] [-i|--item <guid>] [-u|--user <name|email|guid>]
    [--since yyyy-MM-dd] [--until yyyy-MM-dd] [-o|--output <file>] [--json]
```

Writes every change the options match to an Excel file (default `ConfigurationHistory.xlsx`), newest first, as the web
Configuration History's Download button does. The options mean the same as for `list`, but there is no `--limit` or
`--offset`: the server applies the filters, so the file holds every matching change, not one page. Columns: When (UTC),
Changed by, Item, Type, Action, Field, Before, After, How and File. Type and How use the words the web page shows (for
example `Site`, `Excel upload`), and an upload's file name is in File.

- A wrong `--type`, a bad date, `--since` after `--until`, or a `--user` name or email the history doesn't know exits
  with code `2` before anything is downloaded. A `--user` id is not checked.
- Above 100,000 matching changes nothing is written: the command prints
  `Error: Failed to download Excel: HTTP 422 That is more than 100,000 changes. Narrow the dates or filters, then download again.`
  and exits with code `2`.
- `--json` prints `{ filePath, fileSize }`.
- The download must finish inside the CLI's request timeout (30 seconds unless changed). For a very large history,
  raise it first with `cap config set timeout 120`.

```bash
cap system configuration-history download-excel --type Input --since 2026-11-01
cap system configuration-history download-excel --user someone@example.com -o audit.xlsx --json
```

---

## Data changes

Who added, changed, cleared, submitted, locked or unlocked which input or narrative value, when, how, and the value
before and after; and who approved or rejected it, at which level and why. As Data Management > Data Change Log shows
it. Read-only. Step by step: [Review Data Changes](../recipes/reporting/review-data-changes.md).

```bash
cap data changes list                                               # changes of the last 30 days, newest first
cap data changes list --site <site-id> --since 2026-11-30 --until 2026-12-06
cap data changes list --metric <input-id> --how ExcelUpload --json
cap data changes list --user someone@example.com --change Cleared
cap data changes list --view validation --decision Rejected --level <level-id>
cap data changes list --view rejected --since 2026-01-01 --limit 500 --offset 500 --json
```

| Option | Default | Meaning |
|--------|---------|---------|
| `--view` | `changes` | `changes` (value changes and data locks), `validation` (every approval and rejection) or `rejected` |
| `--metric`, `-m` | | An input's or narrative's id |
| `--site`, `-s` | | A site's id; also lists the data locks that cover it |
| `--user`, `-u` | | The name the log shows, the user's email, or their id; `System` for automatic changes |
| `--how` | | `changes` view: `CaptureSheet`, `ExcelUpload`, `Cli`, `ApiKey`, `Import`, `ChangeRequest`, `DataLocks`, `AiSummary`, `SetupChange` or `Unknown` |
| `--change` | | `changes` view: `Added`, `Updated`, `Cleared`, `Submitted`, `Locked` or `Unlocked` |
| `--decision` | | `validation` and `rejected` views: `Approved`, `Rejected` or `AutoValidated` |
| `--level` | | `validation` and `rejected` views: a validation level's id (`validationLevels` in `cap system tenants get <tenant> --json`) |
| `--since` | 30 days ago | First UTC day, `yyyy-MM-dd` |
| `--until` | | Last UTC day, `yyyy-MM-dd`, included |
| `--limit`, `-l` / `--offset`, `-o` | `100` / `0` | One page per call; `--limit` takes up to 1000 |
| `--json` | | `{ tenant, data, pagination }`; descriptions and comments whole, narrative texts as a 200-character preview |

- Names in `--how`, `--change` and `--decision` ignore case. A filter for another view, or an unknown name, is refused
  (exit `2`) rather than ignored.
- `--user` looks people up among those with rows in the `--since`/`--until` dates. A name two people share asks for
  the email or id.
- The table shows When (UTC), Metric, Site, Period, How (with the upload's file name, the import's data source, or
  `Change request N`), Change (or the decision), Before -> After (the numbers, each a list input's entry and number
  such as `Moderate (2) -> Major (3)`; a narrative's text, a decision's comment, or a lock's description), Unit, Who
  and Status after (with the level it waits for). A number no longer on its list shows as the number.
- In `--json`, `beforeText` and `afterText` hold a narrative's text, or a list input's entry names for
  `previousValue` and `newValue` from today's list (null for a number that is no entry).
- In `--json`, `kind` is a number: `0` input, `1` narrative, `2` data lock. `how`, `change`, `decision`, `decidedVia`
  and `statusAfter` are `{ id, name }`; `statusAfter.name` is the status as the capture grid shows it
  (`Validation Required`). A metric that no longer exists is `Deleted metric`. `olderLine` is `true` on a line
  recorded before the log kept how a change arrived; its level, numbers and status after were not recorded.
- You see the rows for the metrics and sites your data access lets you see. Needs the Data Capture or Data Validation
  view permission. Setup changes are in [Configuration History](#configuration-history).

---

## People to Follow Up

Who is late with data capture or validation across the workspace, most late values first: the list the home page's
People to follow up section shows. Late means a value not captured or not validated for a month that ended within the last 12 months,
counted as the progress reports count (a locked late value still counts; a value counts for each person who must act).

```bash
cap reporting completion follow-ups                 # top 10: person, to capture, to validate per level, rejected, sites, late since
cap reporting completion follow-ups --limit 50
cap reporting completion follow-ups --json          # everyone: available, windowStart, windowEnd, people[]
```

- "Nobody assigned" is late work no capturer or validator can act on (no grant at that site).
- Needs Data Validation manage; a caller without it is refused. Only holders of All Data (View), or unrestricted data
  access, get the list; any other validation manager gets `available: false` (the home page then hides the section).
- The list always covers the whole workspace over the last 12 closed months; it takes no period or site.

---

## Recalculation

Calculated values are worked out by the calculation service after every model or input change. These commands read
whether calculations have caught up with the model in the active workspace. Anyone who can open a page in the web app
may run them.

```bash
cap data recalculation status --json                            # modelVersion, calculationVersion, isCalculated, isPersisted, settled
cap data recalculation status --target-model-version 1234 --json # judge settlement against a version a save returned
cap data recalculation wait 1234 --json                         # wait for that version
cap data recalculation wait --current --json                    # wait for the current model version (same as `wait current` or `wait latest`)
cap data recalculation wait 1234 --timeout-seconds 600 --poll-interval-seconds 5 --stall-seconds 120 --json
```

- Settled (`settled: true`) means the calculated version has reached the target, the calculation succeeded and every
  result is stored. Save and upload responses that change the model carry `recommendedRecalculationWaitCommand` with
  the version to wait for.
- The target is a positive model version, `current` or `latest` (any case), or `--current`: give exactly one. A
  target lower than the current model version still waits, with a warning that it is stale.
- Defaults: `--timeout-seconds 120`, `--poll-interval-seconds 2`, `--stall-seconds 300`. Negative values are
  rejected, and the poll interval must be above 0 when the timeout is. `--timeout-seconds 0` checks once.
- `status` exits 0 whether or not it is settled: read `settled`.
- `wait` exits 0 when settled and 5 (Timeout) when not settled by the timeout. A failed calculation never settles, so
  `wait` runs until the timeout; `messages` in the JSON lists each failing metric and its message.
- `wait` also stops early with exit 5 and `stalled: true` when results stop being stored. The rules and what to do
  are in [Recalculation Settlement](model-building.md#recalculation-settlement).
- These commands never wait on narrative roll-ups; use `data narrative-aggregation wait` for those.
- A long `wait` outlives the access token it started with. When you are signed in with `cap auth login`, it renews
  the token before each check. If renewal needs a new login, `wait` stops with exit 3 and "Authentication expired:
  Please log in again. Run 'cap auth login' to re-authenticate." A network or rate-limit failure during renewal is
  retried at the next check. An API key never expires mid-wait.

---

## My Work and Change Request Views

What waits for the signed-in person: the numbers the home page and the galleries' My work tab show.

```bash
cap data my-work list                               # capture, validation and approval: totals, then sheets busiest first
cap data my-work list --gallery validation          # one gallery: capture, validation or approval
cap data my-work list --json                        # tenant, galleries[]: gallery, totals, sheets[]
cap data change-requests list --view waiting-on-me --counts
cap data change-requests list --view raised-by-me --counts --json   # rows, view and counts
```

- Capture counts values to capture plus rejected values to fix; validation the values waiting for your level; approval
  the change request values you can decide now. Only your own sites, disciplines and levels count.
- A sheet holding the gallery's whole total (a catch-all sheet) is listed after the others, as on the home page.
- The change request views and `--counts` are described in [Change Requests](#change-requests).
- `cap data recalculation status`, `cap data narrative-aggregation status` and `cap data integration status` work for
  anyone who can open a page.

---

## Status & Configuration Commands

```bash
cap status                          # Show current context (auth, tenant, config)
cap version --json                  # Show CLI version, runtime, install path, API endpoint, tenant, server release + commit
cap update check --json             # Check latest CLI release; does not install updates
cap config get [key]                # View one or all configuration settings
cap config list                     # List every configuration setting (`config show` is the same)
cap config set <key> <value>        # Set configuration value
cap config unset <key>              # Reset setting to default
```

When an API URL is set, `cap version` also asks that server which build it runs; no sign-in is needed (a signed-in
CLI sends its credentials as usual). The text output adds `Server Release` and `Server Commit`; `--json` adds
`"server": { "release": "0.4.129", "commit": "99a75992e" }`. The release alone cannot tell two builds apart (it changes
only when a release is cut), the commit can. When the server cannot say, the text output shows `Server: unknown
(<reason>)`, `--json` leaves `server` out and `serverError` gives the reason, and the command still exits 0:

| `serverError` | Meaning |
|---|---|
| "…does not report its version before sign-in (older release)…" | The server predates version reporting. Sign in and run it again: it then shows the release, without a commit. |
| "The server did not answer within 5 seconds." | The server is slow or the network is down. |
| "Connection refused …" or another connection message | Nothing answered at that URL. |
| "HTTP 404 …", "HTTP 502 …", or "CAPSTONE_API_URL returned a web page…" | Something answered, but not a Capstone API at that URL. |
| "The '…' scheme is not supported." or another URL message | The API URL is malformed; it needs `http://` or `https://`. |
| "…server version response…" | The server answered in a shape the CLI cannot read. |

With no API URL set, `cap version` shows the CLI facts only.

---

## Authentication Commands

```bash
cap auth login                      # Identity OIDC login (PKCE, opens browser)
cap auth login --no-browser         # Print the authorize URL; keep the CLI running until callback
cap auth login --device             # Device-code flow (SSH / no loopback)
cap auth login --with-api-key       # API key auth (reads CAPSTONE_API_KEY env var)
cap auth login --with-api-key --persist  # Persist the key locally after validation
cap auth logout                     # Revoke Identity refresh token and clear local credentials
cap auth whoami                     # Show current user/tenant
cap auth doctor                     # Diagnose sign-in state and print the commands that fix it
cap auth tenants                    # List accessible tenants
cap auth switch-tenant <id>         # Change active tenant
```

**API Key Authentication (CI/automation):**
```bash
export CAPSTONE_API_KEY=your-api-key
cap auth login --with-api-key
```

Optional env vars: `CAPSTONE_IDENTITY_URL` (login-only issuer override), `CAPSTONE_CALLBACK_PORT` (pin PKCE loopback), `CAPSTONE_PKCE_TIMEOUT_SECONDS` (loopback wait, 30–1800, default 900), `CAPSTONE_CONFIG_DIR`. SSH sessions should use `--device`, not `--no-browser`. `--no-browser` keeps a loopback listener for 15 minutes by default — complete Microsoft SSO (SSO-only users: do not use the Identity password form) before it expires. If the listener dies, Chrome shows connection refused; re-run login instead of reusing the URL. Identity's own login session is separate from this wait.

Tenant switch or first-login that saves a tenant but Identity requires a new login (`RequiresReauth`) exits `6` (`PartialResult`). Auth-required failures exit `3`.

While `CAPSTONE_API_KEY` is set, the CLI uses the key even when an OAuth session is stored. `auth login --with-api-key`
switches the saved login to the key (stored only with `--persist`); run `auth login` to return to OAuth. A key is fixed to the tenant
it was created in, so `auth switch-tenant` is refused and `auth tenants` lists only that tenant.

### auth apikey

```bash
cap auth apikey create --description <text> --role <role-id> [--role <role-id> ...] [--expires <days>] [--grants-file <path>] [--json]
cap auth apikey list [--json]
cap auth apikey rotate <api-key-id> [--force] [--json]
cap auth apikey delete <api-key-id> [--force] [--json]
cap auth apikey prune [--expired] [--name-prefix <text>] [--older-than-days <n>] [--force] [--dry-run] [--json]
```

API keys sign a client in to one tenant without a person. The sign-in service (Identity) issues the secret; a key is
never edited, only rotated or deleted. Step by step: [Manage API Keys](../recipes/configuration/manage-api-keys.md).

| Command | Option | Rule |
| --- | --- | --- |
| `create` | `--description`, `-d` | Required, at most 500 characters |
| `create` | `--role` | Required, a role id, repeatable. The CLI has no role list: read ids from `cap security users get <email> --json` (`user.roles`). Every role's permissions must be ones you hold |
| `create` | `--expires`, `-e` | Days until expiry, 1–365, default 90 |
| `create` | `--grants-file` | JSON with `dataPermissions`, `scopePermissions`, `spreadsheetCaptureTemplates`, `spreadsheetReportTemplates`, `dashboardTemplates`, `orgNodeTemplates` (shape in the recipe). Data and template grants are used only with `ApiKeys.Manage`; otherwise the key copies your own. `scopePermissions` apply either way, capped at what you hold |
| `rotate`, `delete` | `--force`, `-f` | Skip the confirmation prompt |
| `prune` | `--expired`, `--name-prefix`, `--older-than-days` | At least one is required; a key must match every filter given. `--name-prefix` matches the description's start, ignoring case |
| `prune` | `--force` | Delete the matches. Without it (or with `--dry-run`) prune only lists them |

- **Secret:** `create` and `rotate` print the one-time secret as the only line on standard output, and the details on
  standard error. `--json` never contains the secret (`"secretRedacted": true`), so use the plain form when you need it.
- **Rotate** issues a new key id with the same roles and grants; the old secret stops working at once.
- **Permissions** are fixed at create, never above your own, and shrink when the owner loses a permission. A key cannot
  hold Data Owner data permissions or All Data (Owner).
- **Who may do what:**
  - `list` shows every key in the tenant and needs `ApiKeys.View`.
  - `create` needs `ApiKeys.Create`.
  - `rotate` needs `ApiKeys.Create` for your own keys and `ApiKeys.Manage` for anyone's.
  - `delete` needs `ApiKeys.View` for your own keys and `ApiKeys.Delete` for anyone's.
  - A key you may not act on is reported as not found.
- **Ids:** `list --json` returns each key's `id`; the table has no id column.
- **Exit codes:** `prune` exits `6` when some matches failed to delete and others succeeded.

---

## Command Status Summary

The schema-derived command surface above is the exact implemented command list.
This table is a high-level availability summary only.

| Domain | Commands | Status |
|--------|----------|--------|
| `root` | schema, concepts, status, version | ✅ Available |
| `workflows` | list, show | ✅ Available |
| `update` | check | ✅ Available |
| `config` | set, get, list, show, unset | ✅ Available |
| `auth` | Login, logout, tenant selection, current-user context, API key management, available language list | ✅ Available |
| `meta` | cross-domain lookups | ✅ Available |
| `model` | metrics, inputs, calculations, narratives, model tree aliases, lookups, input and calculation sample payloads | ✅ Available |
| `model` | metric/narrative attribute types, framework nodes, org-node exclusions, input/calculation/narrative overrides, formula validation | ✅ Available |
| `masterdata` | org-nodes, disciplines, frameworks, units, data-sources | ✅ Available |
| `masterdata` | Excel commands for above entities | ✅ Available |
| `masterdata` | discipline-attribute-types, framework-attribute-types, org-node-attribute-types | ✅ Available |
| `masterdata` | data-exports | Not in the CLI: use the web app (Master data → Data exports) or its Excel upload |
| `templates` | All CRUD + Excel, schema/sample helpers, dashboard audit/rename | ✅ Available |
| `data` | availability, lookups, time-periods, recalculation, narrative-aggregation, integration, input-values, narrative-values, change-requests, changes, data-lock, bulk-validation | ✅ Available |
| `reporting` | computed-values, dashboards, widgets | ✅ Available |
| `notifications` | notification templates (CRUD + Excel, tokens, lint), notification rules (CRUD + Excel, lint, runs, recipients), delivery log | ✅ Available |
| `perf` | memory-throughput diagnostics | ✅ Available |
| `security` | users get and single-user save, Excel download and upload | ✅ Available |
| `security` | single-user remove, roles, version | Not in the CLI: use the web app (Security → Users) |
| `system` | tenant CRUD, schema/sample, tenant fiscal config, local bootstrap; language list via `auth languages` | ✅ Available |
| `system` | translations (languages come from the sign-in service; list them with `auth languages`) | ⏳ Planned |

---

## Error Codes

| Code | Meaning | Resolution |
|------|---------|------------|
| `AUTH_REQUIRED` | Not logged in | Run `cap auth login` |
| `TOKEN_EXPIRED` | Session expired | Re-run command (auto-refresh) or `cap auth login` |
| `NOT_FOUND` | ID doesn't exist | Verify ID with `list` command |
| `VALIDATION_ERROR` | Invalid input | Check JSON structure matches DTO |
| `FORBIDDEN` | No permission | Check user roles/data permissions |

---

## See Also

- [SKILL.md](../SKILL.md) — Vocabulary translation and domain overview
- [Template Selection Guide](./template-selection.md) — Choose capture/report/widget/dashboard flows quickly
- [Glossary](./glossary.md) — Term definitions and mappings
- [Output Formats](./output-formats.md) — Table vs JSON output examples
- [Recipes](../recipes/README.md) — Step-by-step workflows
