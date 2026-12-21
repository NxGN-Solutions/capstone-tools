# Model Building Quick Reference

> Lookup tables, payload templates, and patterns for creating metrics via CLI.
> This reference eliminates the need for repeated `model lookups get` calls.

---

## Enum Lookup Tables

### Data Interval (Time Period Types)

| ID | Name | Description |
|----|------|-------------|
| 0 | Day | Daily data capture |
| 1 | Week | Weekly data capture |
| 2 | Month | Monthly data capture (most common) |
| 3 | Quarter | Quarterly data capture |
| 4 | Year | Annual data capture |

### Org Structure Aggregation Methods

| ID | Name | Description |
|----|------|-------------|
| 0 | Sum | The node's own value plus its children's values (consumption, cost, throughput) |
| 1 | Average | Average of the node's own value and its direct children's values (rates, scores, percentages) |
| 2 | Count | Number of direct children with a value, plus one if the node has its own value |
| 3 | None | Node-specific, doesn't roll up |
| 4 | Roll Up | A child's value when any child has one (which child is not guaranteed when several do), else the node's own value |
| 5 | Roll Down | The node's own value, else the nearest ancestor's value (assumptions, targets) |
| 6 | Min | The lowest of the node's own value and its children's values (lowest pH, worst compliance %) |
| 7 | Max | The highest of the node's own value and its children's values (peak dust, noise or concentration) |

Org aggregation runs level by level, from the lowest nodes up, on each child's already rolled-up value, and blank
values are skipped. So above the first level, Count counts children that have data (regions with data, not sites), and
Average is an average of averages, not weighted by the number of sites.

### Time Period Aggregation Methods

| ID | Name | Description |
|----|------|-------------|
| 0 | None | Each period shown separately (time series) |
| 1 | Sum | Values sum across periods (cumulative metrics) |
| 2 | Average | Values average across periods (rates, scores) |
| 3 | Last Value | Most recent period only (snapshots) |
| 4 | Min | Minimum value across periods |
| 5 | Max | Maximum value across periods |

For widget templates, set this on the widget when a Dynamic widget collapses a selected range into one displayed value. Only a gauge, and a matrix or Against target table, keep a method of their own on data items: Save folds data-item methods into the widget's on info cards (when the rows differ) and pies, and clears them on XY charts and other tables. Use None only for deliberate time-series output or explicit single-period offsets. See [Widget Time Period Aggregation](./widget-time-aggregation.md).

### Calculation Phases

| ID | Name | Description |
|----|------|-------------|
| 0 | Before Aggregations | Compute at each node for the calculation's own data interval, then aggregate. Use for conversions, emissions from activity data, per-reading counts |
| 1 | After Aggregations | Compute after rollup. Use for ratios of aggregated totals, company-wide rates |

### Metric Types

| ID | Name |
|----|------|
| 0 | Input |
| 1 | Calculation |

### Validation Status (Input Values)

| ID | Name |
|----|------|
| 0 | Validation Required |
| 1 | Rejected |
| 2 | Approved |
| 3 | Validation In Progress |

### Narrative Across Sites (`orgRollUpMethod`)

| ID | Name | Description |
|----|------|-------------|
| 0 | None | A site shows only its own text (default) |
| 1 | Roll Down | A site without text shows the text of the nearest site above it that has text |
| 2 | Compile | A parent shows its own text, then the text of every site below it, each under its path |

### Narrative Finer Periods (`finerPeriodMethod`)

| ID | Name | Description |
|----|------|-------------|
| 0 | None | A period shorter than the capture interval shows no text |
| 1 | Inherit | A shorter period shows the text of the capture period it falls in (default) |

### Narrative Coarser Periods (`coarserPeriodMethod`)

| ID | Name | Description |
|----|------|-------------|
| 0 | None | A period longer than the capture interval shows no text |
| 1 | Latest | A longer period shows its latest capture period with text (default) |
| 2 | Compile | A longer period lists each capture period's text under the period's name |

### Symbol Position (Units of Measure)

| ID | Name | Description |
|----|------|-------------|
| 0 | Suffix | Symbol after value (e.g., `100 %`, `50 kg`, `5 l`) |
| 1 | Prefix | Symbol before value (e.g., `$100`, `R250`, `€500`) |

> **Convention (British English):** Currency symbols are **Prefix**, all other units are **Suffix**.

### Widget Types

| ID | Name | Description |
|----|------|-------------|
| 0 | Info Card | Single KPI value with optional comparison |
| 1 | Pie Chart | Part-to-whole breakdown (Pie or Donut) |
| 2 | XY Chart | Time series, comparisons (Column/Line/Area, vertical or horizontal) |
| 3 | AI Summary | AI-generated insights from sibling/descendant widgets |
| 4 | Table | Metric-backed dashboard table/grid |
| 6 | TextBlock | Metric-aware dashboard text with title, subtitle, description, and footnote |
| 7 | Gauge | One metric at one site on a dial of its ranges (Half Dial, Arc Dial or Solid) |

### Widget Sizes

| ID | Name | Description |
|----|------|-------------|
| 0 | 25% | Quarter width (4 across) |
| 1 | 33% | Third width (3 across) |
| 2 | 50% | Half width (2 across) |
| 3 | 66% | Two-thirds width |
| 4 | 75% | Three-quarters width |
| 5 | 100% | Full width |

**Recommended defaults:** InfoCards at 50%, daily XY Charts at 100%, site-comparison XY Charts at 50%, PieCharts at 33%, TextBlocks at 100% for narrative/status text, Tables at 100% for dense grids, AI Summary at 100%. See [Build Dashboard](../recipes/configuration/build-dashboard.md#widget-sizing-guidelines) for rationale.

### AI Summary Scope

An AI Summary widget template's `scope`:

| ID | Name | Description |
|----|------|-------------|
| 0 | Peers | Analyzes the widgets in its section and in the sections beside it (same parent), without the sections under those. Alone in its own "Insights" section it covers the other sections on its tab |
| 1 | Descendants | Analyzes all widgets in its section and every section under it |
| 2 | PickedMetrics | Analyzes the metrics in the template's `dataItems`, wherever it is placed |

### Pie Chart Types

| ID | Name |
|----|------|
| 0 | Pie |
| 1 | Donut |

### XY Chart Data Item Types

| ID | Name |
|----|------|
| 0 | Column |
| 2 | Line |
| 3 | Area |

Bar (1) is still accepted on input, but Save stores it as Column and sets the chart's `invertAxes` (drawn horizontally),
so the lookup doesn't list it. For a horizontal chart set `invertAxes: true` with Column series.

**Best practice:** On XY charts with daily intervals, set `styleConfiguration.categoryAxis.labelRotation` (degrees, -90 to 90, for example `45`) to prevent date label overlap. Monthly/quarterly charts can leave it unset.

### Metric Partitioning Modes

| ID | Name | Description |
|----|------|-------------|
| 0 | None | Single series for the selected org node |
| 1 | Children | One series per immediate child org node |
| 2 | Descendants | One series per descendant org node |

### Table Widget Enums

| Field | Values | Description |
|-------|--------|-------------|
| `dataGrouping` | `0 None`, `1 OrgNode`, `2 Discipline`, `3 Framework` | Controls rendered table row grouping. `Framework` requires Dynamic metric selection. |
| `orgNodeRowSelectionMode` | `0 Children`, `1 Descendants` | Applies when the grouping chain contains OrgNode. |
| `includedDataTypes` | `0 Input`, `1 Calculation`, `2 Narrative` | The row types: a type that is off shows none and `save` clears its picks and filters. Empty or left out = Input and Calculation on create, the stored ones on update. |

Table metric scope uses `metricDisciplineFilters`, `metricFrameworkFilters`, `metricAttributeFilters`, `disciplineNodeAttributeFilters`, and `frameworkNodeAttributeFilters` when `metricSelectionMode` is Dynamic. A `metricAttributeFilters` entry with `"exclude": true` is "is not": untagged metrics stay in, so a retired-status attribute drops old metrics while new ones still appear. `disciplineNodeAttributeFilters` and `frameworkNodeAttributeFilters` entries take `exclude` the same way; an "is not" entry alone is not the filter a Dynamic widget needs. The legacy name-based `disciplineAttributeFilters` and `frameworkAttributeFilters` are still read, "is" only. Static Table templates use explicit `dataItems[]` and ignore every filter; a table takes its metric types from `includedDataTypes` and ignores `metricTypeFilters`.

Table custom columns are controlled with `showMetricValue`, `metricPropertyColumns` (`MetricProperty` EnumDTO list; widget default `[]`), and `metricAttributeTypeIds`. With no `narratives[]` picked, narratives use their own filters: `narrativeDisciplineFilters`, `narrativeFrameworkFilters`, `narrativeMetricAttributeFilters`, `narrativeDisciplineNodeAttributeFilters`, `narrativeFrameworkNodeAttributeFilters`, and `narrativeAttributeFilters` (empty disciplines or frameworks = the table's scope: the dashboard's, limited to `metricFrameworkFilters`, with `metricDisciplineFilters` when the dashboard picks no discipline; set ones with no node inside that scope, counting children of a scope node, show no narratives).

Table `styleConfiguration` uses bounded table style slots (`panel`, `header`, `title`, `description`, `gridHeader`, `rowLabels`, `metadataCells`, `valueCells`, `totalCells`, `missingValueCells`, `emptyState`, `errorState`, `footnote`, `paginator`) plus `rowLabelHeader`, `zebraStripeColor`, `rangeIcon` (`colorBy` Value/Reading, `weight` Solid/Outline, `size` Small/Regular/Large, as on an Info Card), `columnOverrides[]`, `rowOverrides[]`, and `categoricalColorTags[]`. Metric colour bands live on the metric (`bands`) or a static `dataItems[].bands[]` override, not on table style.

Do not author `orgNodeTemplateId` for new Table widgets; it is a legacy compatibility field. Arbitrary `columns[]`, expression columns, and `OrgNodeAttribute` row grouping are deferred beyond the current Table authoring contract.

---

## Common Aggregation Patterns

| Metric Type | Org Agg | Time Agg | Rationale |
|-------------|---------|----------|-----------|
| **Throughput/Volume** | Sum (0) | Sum (1) | Units add up across locations and time |
| **Cost/Revenue ($)** | Sum (0) | Sum (1) | Financial totals are additive |
| **OEE/Rates (%)** | Average (1) | Average (2) | Rates should average, not sum |
| **Assumptions** | Roll Down (5) | Average (2) | Interval at which the value changes (default Year), set once at the root, cascades to children |
| **Targets** | Roll Down (5) | Average (2) | Interval at which the target changes (default Year), set at the root, inherited by children |
| **Per-unit ratios** | Average (1) | Not used | An After Aggregations calculation, recomputed at each level and interval from aggregated inputs; the org method is used only when a widget combines several selected sites, such as a centre value or an XY chart across sites (see [Calculation Phases](#calculation-phases)) |
| **Headcount/Balance** | Sum (0) or None (3) | Last Value (3) | Point-in-time snapshots: Sum when the company total is the sum of the sites, None when a total makes no sense |

Every row but the ratio row is for inputs and Before Aggregations calculations, which need both methods.

---

## Aggregation Execution Semantics

### Org and Time Composition

Metric aggregation has two independent dimensions:

- **Org structure aggregation** flows up the org-node hierarchy from child nodes to parent nodes.
- **Time period aggregation** combines values across the selected reporting periods for the requested data interval.

When both are involved, report reads compose them for the requested view. For example, a company-level quarterly report for a monthly Sum/Sum metric rolls site values up through the org tree and combines the selected months into the quarter result.

### Cross-Interval Time Behavior

The calculation engine materializes values at every tenant-enabled interval.
The metric's time-period aggregation method controls both collapsing finer
source periods into a coarser period and expanding a coarser source period into
contained finer periods:

| Time method | Finer source -> coarser target | Coarser source -> finer target |
|-------------|---------------------------------|--------------------------------|
| None | Native interval only | No value |
| Sum | Add source values | Divide the source value evenly across contained target periods |
| Average | Average source values | Repeat the source value unchanged in each contained target period |
| Last Value | Use the most recent source value | Put the value in the final contained target period; earlier periods are zero |
| Min | Use the minimum source value | Repeat the source value unchanged |
| Max | Use the maximum source value | Repeat the source value unchanged |

Use `Average` for an assumption or rate captured at a coarser interval but
applicable unchanged throughout that interval. Use `Sum` for a coarser-period
total that should be apportioned evenly. For example, a ZAR/hour rate captured
once per year uses `dataInterval = Year` and
`timePeriodAggregationMethod = Average`, making the same hourly rate available
to monthly calculations without duplicate input capture.

### Engine Evaluation Order

The calculation engine runs two passes over every interval enabled on the tenant:

**Pass 1: Before Aggregations**

1. Input values are brought to the interval being processed with each input's time period aggregation method: finer periods collapse, coarser periods expand (see the table above).
2. Roll Down inputs are copied down the org tree. No other input is rolled up yet: each org node sees only its own captured values.
3. Each Before Aggregations calculation is evaluated at every org node, but **only for periods of its own data interval**. A Month calculation is evaluated for months only.

**Pass 2: After Aggregations**

4. Inputs and Before Aggregations results are brought to each interval with their own time period aggregation method, and rolled up the org tree with their own org structure aggregation method. A Before Aggregations result is collapsed or expanded from its data interval.
5. Each After Aggregations calculation is evaluated at every org node, for every period of every enabled interval.

What this means for formulas:

- A formula is evaluated at one interval at a time. Every reference in it, and every period offset such as `|-1|`, resolves at that same interval. A formula cannot compare a quarter value with a month value. At a month evaluation a quarterly input has already been expanded to months: repeated for Average, divided by three for Sum.
- **A Before Aggregations calculation's data interval decides where it is evaluated.** Set it to the cadence of the values the formula reads. A Month calculation over quarterly readings (Average time aggregation) sees each reading repeated in all three months, so a count or Sum over it is tripled at quarter and year. Readings with Sum time aggregation are divided by three instead.
- **An After Aggregations calculation is evaluated at every interval**, so its data interval is only the default display interval.
- Before Aggregations calculations can reference inputs and other Before Aggregations calculations **with the same data interval**. Other calculation references are not rejected on save, but they evaluate as blank.
- **Below its data interval, a Before Aggregations result is only an expansion.** A quarterly count (Sum) shows a third of the quarter in each month; a yearly Last Value result shows in the last month and quarter of the year only, and zero before that. Keep a Before Aggregations calculation at a coarser interval only when its cadence requires it (for example counts over quarterly readings), and put the interval in its name (`… | Quarter | Total Number`) so widget authors know it isn't interval-agnostic.
- **Rolling windows: use `|MONTHS(-12)+1:0|`, not `|-11:0|`.** A numeric offset counts periods of the evaluated interval, so `|-11:0|` is 12 quarters at quarter. `MONTHS(n)` converts months to periods but rounds down to whole periods (`MONTHS(-11)` is 4 quarters back, giving 15 months). `MONTHS(-12)+1` starts exactly 12 months back at month (`-11`), quarter (`-3`) and year (`0`), so an After Aggregations rolling 12-month rate such as `DIV(SUM([TRI]|MONTHS(-12)+1:0|) * [Basis], SUM([Hours]|MONTHS(-12)+1:0|), null)` is right at every interval.
- **Sums or ratios of fixed values (provisions, balances, rates) belong After Aggregations.** Average inputs captured yearly repeat at every quarter and month, so an After Aggregations `SUM()` over them is correct at every interval. As a Before Aggregations Year calculation with Last Value it would read zero for most quarters and months.

### Choosing a Calculation Phase

| Phase | Use When |
|-------|----------|
| Before Aggregations | The value must be computed at each org node and period before roll-up, then summed or averaged: conversions with a factor, emissions from activity data, per-reading flags and counts. |
| After Aggregations | The value is a ratio, percentage, intensity, target achievement or period-over-period change. These must be recomputed from aggregated operands at every node and interval. |

For ratios such as emissions intensity or cost per unit, use After Aggregations, so the ratio is recomputed from aggregated numerator and denominator values. A Before Aggregations ratio or change is wrong above its own interval and node: its quarter value is the sum or average of monthly ratios, not the quarter's ratio.

Interval and aggregations by phase:

| | Before Aggregations (adds up its results) | After Aggregations (worked out again from totals) |
|---|---|---|
| Data interval | Where the formula runs: the cadence of its inputs | Only the default display interval: it runs at every enabled interval |
| Time aggregation | Required. Sum for amounts | Not used by the engine; kept as stored |
| Org aggregation | Required. Sum for amounts, Max or Min for the highest or lowest site (peaks). Roll Down hides it from reports | Not used to work it out, but a widget that combines several selected sites (a centre value, an XY chart across sites) uses it. Set Average for a ratio or rate, Sum for an amount, Max or Min for a peak; avoid None, Roll Up and Roll Down |
| May use | Inputs, and Before Aggregations calculations with the same interval (anything else is blank) | Anything |

A new calculation that adds up its results usually takes Sum and Sum. Check a calculation before saving it with `cap model calculations lint --file calculation.json` (or `--id <id>`): it reports the formula's errors with their line and column, refuses a missing phase or a missing aggregation when results add up, and warns when the phase differs from what the formula suggests (`PhaseDiffersFromSuggestion`), when an operand is blank (`BeforeOperandBlank`), when an input captured less often is split, put in the last period or blank first (`BeforeInputLongerThanInterval`; a repeated Average, Min or Max factor doesn't warn), or when Roll Down hides the results (`BeforeRollDownNotReported`). `cap model calculations lint --all` lists every calculation whose phase differs from its suggestion. See [Calculation Impact and Lint](./commands.md#calculation-impact-and-lint).

## Modelling Rules

Wrong numbers almost always come from interval, phase, aggregation or formula design, not from the engine. Work through the evaluation order above before suspecting a defect.

Each rule below is how the product works today. Design a model, dashboard or change so it holds; where a request
seems to need one broken, look for the configuration that already does it.

### A calculation reads its own org node

A calculation runs at each org node on that org node's own values. A formula can't name another org node, so it can't
divide one site's figure by another's or by its parent's. The one flow between org nodes is the org structure
aggregation (Roll Up, Roll Down and the others), which happens before After Aggregations formulas run.

- For a site's share of the dashboard site, switch on the table widget's share of site on that metric
  (`dataItems[].showShare`). The widget works it out, so downloads and the CLI show it too.
- For a value against a target at the same site, use a calculation (see [Targets](#targets)).

### Calculations are period-agnostic

Write every calculation so it gives the right answer at whatever interval it is read: sums of inputs, ratios of sums
(`DIV([A], [B], null)`), comparisons against the same period last year. Never build a "daily" calculation, and never a
model whose logic depends on day-level rows. Make a calculation period-specific only when no agnostic form exists: say
why in its description and put the interval in its name (see [Engine Evaluation Order](#engine-evaluation-order)).

- Per-row arithmetic that cannot survive aggregation (a rate checked against a daily floor, a status multiplied
  by a rate) belongs in the **load pipeline**. Load its result as an input at the interval the workspace reports on, not
  as a Before Aggregations calculation over daily rows.
- Pick the workspace's intervals from the reporting need, not the source data's grain. The engine calculates every
  period of every workspace year, so a Day interval multiplies calculation cost by about 30 against Month, whether or
  not daily data is loaded. Org node templates multiply it again: each template adds its own tree of org nodes, and the engine calculates
  every metric there too.

### Referring to entities: names and tree paths, not IDs

Refer to disciplines, org nodes, units, data sources and metrics by **name** and, for tree entities, by **tree path**
(`Finance->Cost Assumptions`, `Region North->Mine A`). IDs belong to one workspace: they change whenever a model is
rebuilt or loaded into another workspace, while names and paths are stable. Never record a workspace's IDs in docs or
recipes; resolve an ID at run time from the name or path when a command needs one. Files moved between workspaces are
matched by those names and paths, and `cap security users save` refuses a file taken from another workspace.

- **Metric names** are unique across a workspace's inputs and calculations: save refuses a name another input or
  calculation already has (`NameNotUnique`).
- **Org node and discipline names** need only be unique under their parent, so use the tree path.

### Org nodes are reporting units, not measurement points

The engine evaluates and aggregates every metric at every org node for every enabled period. Exclusions don't change that.
- Add an org node only where the model, or most of it, is reported, such as an operation or a site with its own reporting.
- Monitoring stations, boreholes, sample points, meters and equipment that report only a few metrics stay **metrics on their org node**, for example `Input | Monitoring | Air Quality | Air Station A10 | PM10 | µg/m³`.
- Roll them up with calculations: site average, maximum, exceedance counts and compliance.
- Never propose turning such points into org nodes.

To make dashboards work at any org node, name the measurement metrics consistently across org nodes, using the same parameter names and units. Put the limits on inputs valued per org node with Roll Down, so the same calculation and widget serve every node.

### Disciplines decide who sees what

Every input, calculation and narrative belongs to one discipline, and every data grant is given on a site and a
discipline together. A grant covers its own discipline only, but ticking a discipline in the grants screen gives every
discipline below it, and a discipline added or moved under it later takes its grants. Roles decide which actions a
person may take on the data their grants open. Design the tree around access as well as reporting:

- Put disciplines that different teams own under different parents, so each team's grant is one node.
- Keep the depth to three or four levels. Assign each metric to the most specific discipline that fits; any level is
  allowed.
- Figures and narrative text follow the same rule: each needs a grant on its exact site and discipline.
- A discipline moved under another gets the access given on its new parent, and access already given on it stays.
  Deleting one removes every grant on it, and is refused while any input,
  calculation, narrative, template or notification rule still uses it.
- Notification rules are scoped by one org node and one discipline, but not as grants are: a scheduled reminder
  checks only its own site and discipline, not the ones below them. Make one rule per audience and cadence (for
  example a month-end capture reminder per site), or leave the scope out to cover the whole workspace
  ([Set Up a Notification Rule](../recipes/configuration/set-up-notification-rule.md)).
- Create the tree before the metrics ([Creating And Deleting Disciplines](commands.md#creating-and-deleting-disciplines)).

### Intervals

- An input's data interval is its capture cadence. **Changing an input's data interval deletes all of its captured values**, for every period and including locked values. Run `cap model inputs impact <id>` first to see how many values and which calculations are affected (`cap model inputs lint --file` warns with the same counts), and export the values (`cap data input-values download-excel`) to reload them after the change. The save then reports what it deleted: `save` and `create` print "Data interval Month → Quarter deleted … values" (`--json`: a `notice` field), and an Excel upload lists the same line in its result. Never toggle an interval to inspect data.
- Changing a narrative's capture interval likewise deletes every value not at the new interval, locked and approved
  ones too.
- Set a Before Aggregations calculation's data interval to the cadence of its inputs **when you create it** (`cap model calculations lint` warns with `BeforeInputLongerThanInterval` when an input with Sum, Last value or None is captured less often). If you change it later, wait for settlement and re-check the values at month, quarter and year. If they don't match a recount, delete the calculation and create it again with the right interval.

### Workspace periods

- An input or Before Aggregations calculation uses one of the workspace's enabled reporting periods: a save with
  another is refused (`DataIntervalNotEnabled`). An input left on a period the workspace no longer enables warns
  until you change it; an After Aggregations calculation on such a period gets a note.
- Choose the reporting periods when the workspace is created. Removing one later permanently deletes the input values
  captured at it.

### Fiscal year start

Set the workspace's fiscal year start (first month and first day of the week) before data is captured. Changing it
later leaves year, quarter and week values at their old dates, where they can drop out of reports.

### Fixed values: targets, limits, factors, exchange rates

Model a value that holds unchanged for a period as an input with:

| Setting | Value | Why |
|---------|-------|-----|
| Data interval | The interval at which the value changes. Default to Year: the fewest values to capture | One value per period of change. A value that changes monthly (an exchange rate) or quarterly uses that interval |
| Time period aggregation | Average (2) | Repeated unchanged in every finer period, and averaged over coarser ones |
| Org structure aggregation | Roll Down (5) | Captured once at the root and inherited by every node |

Capture it at the root org node. An org node that needs a different value captures its own, and Roll Down fills only the nodes without one. Set `allowFutureValues: true` when values are entered ahead of their period (next year's target, limit, rate or assumption); with it off, a value for a period after today is refused. Do not use Sum, which would divide the value across the finer periods, or Last Value, which puts it in the last finer period and 0 in the others.

### Missing data stays blank

- Use `DIV(numerator, denominator, null)` for ratios and percentages so a period with no data shows nothing. `IF [D] <> 0 THEN [N] / [D] ELSE 0` and `DIV(n, d)` turn a missing or zero denominator into a real-looking zero.
- `SUM` skips blank arguments, and is blank (not 0) when every argument is blank: `SUM([A], [B])` with only `[B]` entered gives `[B]`, and `SUM([A]|-2:0|)` adds the months that have a value. Don't wrap its arguments in `COALESCE(…, 0)` to protect it.
- Use `COALESCE([Optional], 0)` only where a missing value genuinely means zero, such as an optional discharge line in a water balance.
- If the first `DIV` argument starts with a period-selected reference, wrap it in parentheses: `DIV(([A]|0| - [A]|-1|) * 100, [A]|-1|, null)`.

### Counting readings against a limit

- **Limits:** model them as fixed values (above) and colour each reading with a band bound to the limit metric (`lowerBoundMetric`). That needs no per-station calculation.
- **Count of exceedances** (Before Aggregations, Sum, data interval = the readings' cadence): `SUM([R1] * 0 + (IF [R1] > [Limit] THEN 1 ELSE 0), [R2] * 0 + (IF [R2] > [Limit] THEN 1 ELSE 0), ...)`. The `[R] * 0 +` term makes a station with no reading contribute nothing rather than 0.
- **Results tested** (same settings): `SUM([R1] * 0 + 1, [R2] * 0 + 1, ...)`.
- **Compliance %** (After Aggregations): `(1 - DIV(SUM([Count A], [Count B]), SUM([Tested A], [Tested B]), null)) * 100`.

At month, a quarterly count shows thirds (one exceedance in a quarter reads 0.33 per month). That is the expected Sum expansion.

### Targets

- **Target:** an input, set up as a fixed value (above) with `allowFutureValues = true`, so targets for future periods can be entered (see [Input settings](#input-settings)).
- **Achievement % calculation** (After Aggregations), where 100 means on target in both directions:
  - Higher is better: `DIV([Actual] * 100, [Target], null)`.
  - Lower is better: `DIV([Target] * 100, [Actual], null)`.
- **Colouring the actual:** add a band on the actual bound to the target metric (`lowerBoundMetric`).

### Statistical control limits

The input value window's Trend tab (and `GET DataManagement/InputValues/Trend`) colours an input's last 24 periods by its bands. Capstone computes no statistics. For control limits, add calculations and bound the input's bands to them. A band bound may be any metric except the input itself, including a calculation built from that input.
- **Upper and lower limit:** `AVG([DF10]|-24:-1|) + 2 * STDEV([DF10]|-24:-1|)` and the same with `-`.
- **Prior periods only (`|-24:-1|`):** the limits then exist for a period before it is captured, and a saved value can't move its own limits.
- **Bands:** `warning-subtle; [DF10 −2 SD (24 m)]:- auto; [DF10 +2 SD (24 m)]:warning-subtle; [Limit: Dust Fallout]:danger-subtle !comment`. These bands also colour capture, ask for comments and auto-validate.
- **Missing history:** if any bound has no value for a period, none of that period's bands apply, so the permit limit's colour and comment requirement also drop out (for example, while an input has fewer than two earlier values). Give each limit a fallback with `??`, such as `… ?? [Limit: Dust Fallout]` on the upper limit.
- **Crossing bounds:** when a moving bound passes a fixed one, the higher band wins.

### Forecasts

`FORECAST`, `HOLT` and `HOLTWINTERS` return a one-step-ahead forecast at each interval from the previous periods of that interval.
- `HOLT` and `HOLTWINTERS` follow the trend. A partly captured latest period drives them sharply down, even below zero.
- Use `FORECAST` (level only) until recent periods are complete.
- `HOLTWINTERS` needs at least two full seasons of history, for example 24 months for `period = 12`.

### Exclusions are for reporting only

Org-node exclusions hide a metric in capture and reports. The engine still calculates and aggregates every metric for every node and enabled period, so the value space has no gaps and totals above an excluded org node still include it. Never use an exclusion to change what a calculation adds up.

Narrative exclusions (`model narrative-org-node-exclusions`) hide the narrative at that one org node and never delete its values. Unlike metric totals, a Roll Down or Compile roll-up leaves the excluded org node out: it shows no text there, passes none of its own down, and a parent's compiled text does not list it.

### Overrides and exclusions apply where they are set

A metric or narrative override, and an org-node exclusion, applies only to the org node it is set on. Org nodes below it use the definition, not the parent's override or exclusion. Set each one on every org node that needs it.

### One discipline pick for figures and narratives

A template's disciplines and a viewer's discipline pick narrow metrics and narratives together. To show a narrative beside figures, its discipline must be in the pick.

### Colours come from settings

A widget's own colours win over a site's colour: the series' own colour, then the chart-wide colour, then the chart's colour list. A series split by site takes its site's colour only where the widget sets none, and a built-in colour comes last. Colours that show how a value is doing come from bands: a widget row's own ranges win, then a site override's
bands, then the metric's.

### Unit conversions

- **Multiply only:** a conversion multiplies by a factor and has no offset. For units with a different zero (°C and °F, gauge and absolute pressure), add a calculation such as `[Temp °C] * 1.8 + 32`.
- **Both directions:** define every conversion in both directions, as two conversions on the two units.
- **Fixed factor:** use one for physical units.
- **Factor metric:** use one for rates that change over time, such as exchange rates.
  - Capture the rate monthly at the root (Roll Down, Average).
  - Reference an After Aggregations calculation such as `DIV(1, [ZAR per USD], null)` for the inverse direction.
- **Saving in an override unit:** a value saved with `"unitOfMeasure"` set to the org-node override unit is converted to the metric unit only when a conversion exists **from the metric unit to the override unit**. Without it the save is rejected (`InvalidUnitOfMeasureConversion`).
- **Values captured before a conversion existed:** values saved without a unit (or in the metric unit) are stored as typed. If they were really amounts in the override unit, re-save them with `"unitOfMeasure"` set to the override unit once the conversion exists, so they are stored in the metric unit.
- **Different dimensions:** don't use a unit conversion between them (mass and volume, for example). Use a calculation with the density instead.

### List units

Use a list unit when each period's value is a choice, not an amount (a risk rating, a status, a maturity level). Values store the entry's number, and screens and outputs show its text.

```json
{
  "name": "Impact",
  "symbolPosition": { "id": 0, "name": "Suffix" },
  "kind": { "id": 1, "name": "List" },
  "entries": [
    { "number": 1, "name": "Minor" },
    { "number": 4, "name": "Major" },
    { "name": "Severe" }
  ],
  "conversions": []
}
```

- **Shape:** `kind` is `{ "id": 0, "name": "Conversion" }` (the default) or `{ "id": 1, "name": "List" }`. A list unit has no `symbol`, no `conversions` and at least one entry; no unit may convert to a list unit.
- **Entries** are the full list, in the order capturers pick from. Each needs a `name` (its text in the request language), unique within the unit. Keep the `id` and `number` from `get --json`; an entry without a `number` gets the next one after the highest.
- **Leave out to keep:** a save without `kind` keeps the kind, and without `entries` keeps the entries.
- **Refused while used:** changing the kind while an input, calculation, site override or other unit's conversion uses the unit, and removing or renumbering an entry whose number a stored value holds. The error lists what uses it. Renaming and reordering are always allowed.
- **Excel:** `download-excel` adds a Kind column and a List Entries sheet (Unit, Number, Text). On upload, a unit the sheet names gets exactly those entries; without the sheet, entries are kept.
- **Saving values:** `cap data input-values save` takes an entry's name as `"value"` (`"Major"`), or its number; a name not on the list is refused, naming the entries.
- **Aggregation:** a metric on a list unit takes time aggregation None, Last Value, Min or Max, and org None, Roll Up, Roll Down, Min or Max. Widgets follow it: they never sum or average its periods (see [Widget Time Period Aggregation](./widget-time-aggregation.md)).

### Verify

After `cap data recalculation wait` reports `settled`, check one value at month, quarter and year against a manual recount from the inputs, for example with `cap reporting computed-values query`. Collapse and expand must match the aggregation rules above.

### Dense Matrix and Build Order

Report output depends on the template, metric set, org scope, time periods, and available input values. For repeatable tenant builds, treat the required data as a metric x org-node x period matrix:

1. Create org nodes, disciplines/frameworks, units, inputs, calculations, and templates.
2. Resolve selectable periods with `cap data time-periods list --data-interval <type> --json`; use the returned `startDate` values when saving input values.
3. Load leaf input values for every metric, org node, and period needed by the report or by formulas the report depends on.
4. Wait for recalculation settlement before verifying report output.

Sparse data can be valid, but it should be intentional. If a parent report row is missing or empty, first check whether the leaf cells and formula dependencies exist for the selected period names.

### Recalculation Settlement

Model changes and input-value saves can update model state asynchronously. JSON mutation responses that include `modelVersion` also include a `recommendedRecalculationWaitCommand` when the CLI can derive one.

Use these commands before reading reports:

```bash
cap data recalculation status --json
cap data recalculation wait <target-model-version> --json
```

`settled = true` means the calculation version has reached the target model version, calculation succeeded, and results were persisted. Report reads before settlement can show stale or missing computed values.

`wait` also watches `pendingMessageCount`, the number of computed-value messages still waiting to be written. When the calculation for the target has finished but that count stays unchanged for `--stall-seconds` (default `300`; `0` turns the check off), `wait` stops with exit code `5`, `stalled = true`, and a warning. All tenants share one write-back queue, so the count can also stand still while another tenant's write-back drains. The API logs an error when that count stops moving. A single batch can sit still for longer than the log threshold, so check the API logs first. Restarting the API is safe: values not yet written stay on the queue and are delivered again. `writeBackReported` is `false` while the calculation's write-back summary is outstanding; if it stays `false` for `--stall-seconds` after the target was calculated, `wait` also stops as stalled, because the API cannot tell whether the values were written. Check the calculation service logs, then restart the calculation service: on start it reloads every workspace and recalculates it. It is `null` when the tenant's last calculation predates write-back tracking, or when nothing has been calculated yet. See [Recalculation](commands.md#recalculation) for every option. Servers that report neither field never report a stall; `wait` then runs until `--timeout-seconds`.

### Reporting Fetch Surfaces

Use report-template surfaces to verify saved report shape and parent rollups:

```bash
cap reporting computed-values list \
  --template <report-template-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --json

cap reporting computed-values download-excel \
  --template <report-template-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --output report.xlsx \
  --json
```

`reporting computed-values query` is an inline direct metric query. It is useful for targeted diagnostics, but it is not the full report-template/export lens and should not be used as the only proof that a saved report template renders correctly.

Use `cap reporting computed-values audit --metrics <metric-id> --data-interval <type> --periods <period> --include-metric-details --strict --json` to diagnose stale model state, missing metric details, no rows, or all-null values.

---

## Payload Templates

### Create Narrative Definition

Narratives are text disclosures, not numeric metrics. Use `model narratives` for
the definition and `data narrative-values` for captured text. For the guided
workflow (look up ids, lint, create, add a feed or an AI summary, verify), see the
[Create Narrative recipe](../recipes/configuration/create-narrative.md); to write, approve and clear text, see the
[Capture Narrative Text recipe](../recipes/data-management/capture-narrative-text.md).

```json
{
  "id": "<empty-id>",
  "name": "<narrative name>",
  "description": "<description>",
  "reference": "<optional-reference>",
  "discipline": {
    "id": "<discipline-id>"
  },
  "captureInterval": {
    "id": 3,
    "name": "Quarter"
  },
  "requireValidation": true,
  "requireDataCapture": true,
  "orgRollUpMethod": { "id": 0, "name": "None" },
  "finerPeriodMethod": { "id": 1, "name": "Inherit" },
  "coarserPeriodMethod": { "id": 1, "name": "Latest" },
  "frameworkNodes": []
}
```

**Command:**
```bash
cat <<'EOF' | cap model narratives create --json
{ ... payload ... }
EOF
```

#### Across sites, finer periods and coarser periods

Three settings decide which text a site and a period show in reports. The web
app calls them Across sites, Finer periods and Coarser periods; the ids are in
the [enum tables](#narrative-across-sites-orgrollupmethod) above.

- `orgRollUpMethod` (Across sites): None = a site shows only its own text;
  Roll Down = a site without text shows the text of the nearest site above it
  that has text; Compile = a parent shows its own text, then the text of every
  site below it, each under its path.
- `finerPeriodMethod` (Finer periods): Inherit = a period shorter than the
  capture interval shows the text of the capture period it falls in; None = it
  shows no text.
- `coarserPeriodMethod` (Coarser periods): Latest = a period longer than the
  capture interval shows its latest capture period with text; Compile = it
  lists each capture period's text under the period's name; None = it shows no
  text.
- A widget's `{narrative-id}#period` token names the period a narrative's text
  was written for: on a shorter interval, the capture period it falls in.

All three are required in a hand-written `save` file: a save without one is
refused with, for example, `Across Sites is required: None, Roll Down or
Compile.` The server reads the `id`; `name` is for the reader. `create` fills
the ones you leave out with the defaults None, Inherit and Latest, and
`get --json` returns all three, so piping that output back into `save --file`
keeps them. A CLI version from before these settings drops them on that round
trip and its saves are refused, so update the CLI.

Worked example, a narrative captured monthly:

```json
"captureInterval": { "id": 2, "name": "Month" },
"orgRollUpMethod": { "id": 1, "name": "Roll Down" },
"finerPeriodMethod": { "id": 1, "name": "Inherit" },
"coarserPeriodMethod": { "id": 2, "name": "Compile" }
```

- Down to days and weeks: a day or week shows the text of the month it falls
  in.
- Up to quarters and years: a quarter or a year lists the text of each of its
  months under the month's name. With Latest it would show only its latest
  month that has text.
- Across sites: a site with no text shows the text of the nearest site above it
  that has text.

`cap model narratives list` and `get` show the three settings, and
`cap model narratives distinct-values` takes `org-roll-up-method`,
`finer-period-method` and `coarser-period-method`.

#### Narrative data feeds

To import narrative text from a database, add `narrativeDataFeeds` to the
payload. Each feed needs a SQL Server or PostgreSQL data source and a query
that returns `OrgNodeId`, `TimePeriod` and `Text`, one row per site and period:

```json
"narrativeDataFeeds": [
  {
    "name": "Incident notes",
    "description": "Monthly incident summary",
    "dataSource": { "id": "<postgres-datasource-id>" },
    "dataSourceInstruction": "SELECT c.OrgNodeId, c.TimePeriod, string_agg(i.notes, E'\\n') AS Text FROM context c LEFT JOIN incident_summary i ON i.site_code = c.OrgNodeName AND i.reported_at >= c.StartInclusive AND i.reported_at < c.EndExclusive GROUP BY c.OrgNodeId, c.TimePeriod",
    "orgNodeOverrides": [{ "id": "<site-id>" }]
  }
]
```

- `orgNodeOverrides` lists the sites the feed writes; leave it empty for every
  site.
- A narrative has at most one feed per data source, feeds' sites must not
  overlap, and a feed for every site must be the only feed. A save that breaks
  a rule is refused with an error on `narrativeDataFeeds`.
- Leave `narrativeDataFeeds` out of a save to keep the stored feeds; send `[]`
  to remove them all.
- A feed reads on its data source's schedule. To read one feed at other times,
  give it its own `schedule`, the same object a data source takes (see
  [Data Sources](commands.md#data-sources)), for example
  `"schedule": { "cronExpression": "0 6 * * *", "timeZoneId": "Africa/Johannesburg" }`.
  A feed sent without `schedule` goes back to its source's schedule. A schedule
  that can't be saved is refused with `DataFeedScheduleInvalid`, naming the feed.
  `get` shows each feed's schedule, or "same as data source".
- Imported text is written in the default language. A `NULL` `Text` leaves a
  value alone, an empty `Text` clears it, and two rows for one cell are both
  skipped.
- Capture templates hide a fed narrative unless they include integrated items.

#### Summary narratives (AI summaries)

An AI summary writes its own narrative. Set `summarisedNarrative` on a narrative
to the narrative the AI reads; the AI then writes this narrative's values as the
author "AI", marked "Generated by AI":

```json
"summarisedNarrative": { "id": "<key-messages-narrative-id>" }
```

- At each site where this narrative is captured, for each of its periods, the
  AI reads the site's own text of the narrative it summarises, plus this
  narrative's value at each site directly below (where this narrative is
  excluded below, that site's own text instead). Rejected text is left out.
  One source is copied without an AI call; none clears the value.
- The values are ordinary narrative values: capture, submit, validate, lock,
  change requests and `history` work as for any narrative. The AI writes only a
  value it wrote last that nobody validated, outside locked periods. Otherwise
  it keeps its text as a new version (`aiNewVersion` on
  `data narrative-values get --json`), which
  `cap data narrative-values use-ai-version <value-id>` takes.
- `isAiGenerated` stays true until a person approves the value (or, without
  validation, saves it).
- Lint refuses a narrative that summarises itself or a loop, a summary captured
  more often than the narrative it reads, a summary with data feeds, and a new
  summary while AI is off for the workspace. A narrative a summary reads can't
  move to a longer capture interval than that summary, and can't be deleted unless the summary is deleted with it.
  AI prompts without a summarised narrative are refused.
- `get --json` includes `summarisedNarrative`, so piping it back into
  `save --file` keeps it. A save file without it, or with `null`, removes it.

#### Narrative AI prompts

On a summary narrative, add `narrativeAiPrompts` to say what the AI should
focus on:

```json
"narrativeAiPrompts": [
  { "name": "Board tone", "prompt": "Summarise for the board. Lead with risks, then progress against targets." },
  { "name": "Operations detail", "description": "Site managers", "prompt": "Keep site names and figures.",
    "orgNodes": [{ "id": "<site-id>" }] }
]
```

- A prompt without `orgNodes` is used at every site without a prompt of its
  own; one with `orgNodes` is used at exactly those sites (never the sites
  below them). At most one prompt has no sites, a site is in one prompt only,
  names are unique and a prompt is at most 4,000 characters. A save that breaks
  a rule is refused with an error on `narrativeAiPrompts`.
- Leave `narrativeAiPrompts` out of a save to keep the stored prompts; send
  `[]` to remove them all.
- Every AI-written text carries "Generated by AI" in widget and report output
  until a person approves it.

Check and redo the summaries:

```bash
cap model narratives ai-status <narrative-id>     # current, waiting, failed, paused reason
cap model narratives regenerate-ai <narrative-id> # write every summary again (refused while AI is off)
```

A failed summary (the AI refused the request) keeps its last text and is tried
again when its text changes, or on `regenerate-ai`. `Paused` names why nothing
is written: `disabled` (AI is off), or the workspace AI's failing reason (such as
`key_rejected`) for those who can manage AI; others see `unavailable`.

#### Friendly name and site overrides

`friendlyName` is what readers see in capture, validation and report grids,
change requests and notification emails; `name` stays the unique key (widget
text and the workbook use it). A blank friendly name falls back to the name.
`get --json` returns it, so piping that output back into `save --file` keeps it; a
save file without `friendlyName` clears it.

`siteOverrides` changes capture or validation at single sites. Each override
applies only to its own site, never to the sites below it:

```json
"siteOverrides": [
  { "orgNode": { "id": "<site-id>" }, "requireDataCapture": false, "requireValidation": true }
]
```

- One override per site; a second one for the same site is refused with an
  error on `siteOverrides`.
- The list is the whole set: a stored override whose site is not listed is
  removed. Send `[]` to remove them all.
- Leave `siteOverrides` out of a save (or send `null`) to keep the stored
  overrides. For bulk edits use `cap model narrative-overrides`.
- `cap model narratives get <id> --json` includes the stored set as
  `narrative.siteOverrides`, so piping it to `save --file` keeps them.
- `orgNodeExclusions` follows the same rule: left out (or `null`) keeps the
  stored exclusions, a list is the whole set, and `[]` removes them all.

Use `cap model narratives lookup --capture-interval quarter --org-nodes <id>
--discipline-nodes <id> --json` before capture workflows. Lock and governed edit
workflows use `cap data data-lock lock|unlock` and
the unified `cap data change-requests` surface.

### Create Input

Start from the sample: `cap model inputs sample --json | jq .payload > input.json` prints a create payload with the
required fields set. Replace the discipline and unit ids it lists under `placeholders`, then check it with
`cap model inputs lint --file input.json` before `create --file input.json`. The full set of fields:

```json
{
  "id": "<empty-id>",
  "name": "<metric name>",
  "friendlyName": "<optional business label>",
  "reference": "<optional code of your own>",
  "description": "<description>",
  "discipline": {
    "id": "<discipline-id>"
  },
  "frameworkNodes": [ { "id": "<framework-node-id>" } ],
  "orgNodeExclusions": [ { "id": "<org-node-id>" } ],
  "unitOfMeasure": {
    "id": "<unit-id>"
  },
  "dataInterval": {
    "id": 2,
    "name": "Month"
  },
  "precision": 2,
  "bands": [
    { "backgroundColor": "danger-subtle", "foregroundColor": "text-primary" },
    { "lowerBoundValue": 90, "backgroundColor": "warning-subtle", "foregroundColor": "text-primary" },
    { "lowerBoundValue": 95, "backgroundColor": "success-subtle", "foregroundColor": "text-primary" }
  ],
  "orgStructureAggregationMethod": {
    "id": 0,
    "name": "Sum"
  },
  "timePeriodAggregationMethod": {
    "id": 1,
    "name": "Sum"
  },
  "allowFutureValues": false,
  "requireValidation": false,
  "requireDataCapture": false,
  "inputDataFeeds": [
    {
      "id": "<empty-id>",
      "name": "Manual Capture",
      "dataSource": {
        "id": "<manual-capture-datasource-id>"
      },
      "dataSourceInstruction": "",
      "orgNodeOverrides": []
    }
  ],
  "attributeValues": []
}
```

`reference`, `friendlyName`, `frameworkNodes` and `orgNodeExclusions` are optional. `frameworkNodes` and
`orgNodeExclusions` follow the same rule as `siteOverrides`: left out (or `null`) keeps the stored list, a list is the
whole set, and `[]` removes them all. An excluded site neither captures nor reports the input; its stored values are
kept.

#### Input settings

| Field | What it decides |
|---|---|
| `requireValidation` | `true`: a captured value starts as `ValidationRequired` and waits for the tenant's validation levels (an `autoValidate` band can approve it). `false`: it is stored `Approved`. Calculations use every value, whatever its status. |
| `requireDataCapture` | `true`: each site and period without a value counts as pending work and as expected in capture and validation progress. It does not block a save with gaps. `false`: the input can still be captured, but gaps are not chased. |
| `allowFutureValues` | May a value be saved for a period after today. Turn it on for budgets, plans, targets and forecasts; leave it off for data captured as it happens. Off, the current period of the input's interval (today, this week, month, fiscal quarter or fiscal year) still takes values and past periods are never checked; a new number for a later period is refused (`FuturePeriodNotAllowed`). Turning it off keeps values already stored for future periods (lint note `FutureValuesExist`); they can still be cleared. Renamed from `allowForecastedData`: create, save and lint refuse a file or request that still sends the old name (`AllowForecastedDataRenamed`), so an old file or an older CLI cannot save the setting off by accident. Chart data metadata and `cap model inputs get` (column **Allow Future**) use the new name too. |

A site override can set `requireValidation` and `requireDataCapture` per site (see [Org-Node Overrides](#org-node-overrides-inputs-and-calculations)).

Changing `dataInterval` on a saved input deletes every value captured for it, locked and approved included, and the
values calculated from them. Run `cap model inputs impact <id>` first; lint warns with
`DataIntervalChangeDeletesValues`, and the save prints what was deleted.

#### Data feeds for inputs

For values typed in by capturers, give the input a feed on the tenant's Manual data source:

```bash
cap masterdata data-sources list --json
```

Pick the source whose `dataSourceTypeName` is `Manual` (usually named "Manual Capture") and put its `id` in `dataSource`.
`orgNodeOverrides` narrows the sites a feed writes; empty means every site.

A save sends the **whole** `inputDataFeeds` list: a feed left out is removed, and a removed integration feed stops
collecting. Never save a payload holding only the feed you changed. Edit feeds by round trip:
`cap model inputs get <id> --json` → edit `input.inputDataFeeds` → `cap model inputs save --file`.

A feed on a SQL Server or PostgreSQL source reads on that source's schedule. To read one feed at other times, give it
its own `schedule`, the same object a data source takes (see [Data Sources](commands.md#data-sources)). A feed saved
without `schedule` goes back to its source's schedule, so keep the field when you round-trip. Other source types drop
it. A schedule that can't be saved is refused with `DataFeedScheduleInvalid`, naming the feed. `get` shows each feed's
schedule, or "same as data source".

#### Ranges (bands)

```json
"bands": [
  { "backgroundColor": "danger-subtle", "foregroundColor": "text-primary" },
  { "lowerBoundValue": 90, "backgroundColor": "success-subtle", "foregroundColor": "text-primary", "autoValidate": true, "name": "On plan" }
]
```

`bands` is optional. Omit the field (or send `null`) to leave stored bands unchanged on update. Send `[]` to clear them. A ladder list has an unbounded first band and later bands use exactly one of `lowerBoundValue` or `lowerBoundMetric`. An interval list may bound every row, including the first, with optional `upperBoundValue` / `upperBoundMetric`; list the in-spec interval first and leave outermost tails unbounded. Colours are registry tokens only. On an input, or an input's org-node override, `"requireComment": true` on a band asks for a comment when a value is captured in it; calculations and calculation overrides reject it. A `lowerBoundMetric`/`upperBoundMetric` must be another metric, may use any data interval, and may use another unit when a conversion exists in either direction: the bound is that metric's computed value for the same org node and period.

On an input, a band may also set `"autoValidate": true` (default `false`). When the input requires validation and a saved value lands in that band, the value is stored `Approved` instead of `ValidationRequired`, and the change history records an Approve entry by System naming the band and its limits. If a limit cannot be resolved (for example a referenced metric has no value for that org node and period yet), the value needs validation as usual. The check runs only when a value is saved; editing bands later does not re-evaluate stored values. `autoValidate` is for input bands and input overrides: calculation saves, calculation overrides and template band overrides reject it. In the Excel Bands column, a trailing ` auto` on an entry sets it.

Any band (on an input, a calculation, an org-node override, a spreadsheet-template row or a widget data item) may also set `"icon"`, shown before the value wherever the band's colours show: Info Card and Table widget values, spreadsheet report cells, and the data labels of XY column and bar series when they are set to show always (line and area labels show no icon). The icon is one of `circle-check`, `square-info`, `triangle-exclamation`, `octagon-xmark`, `flag` or `star`; any other value is rejected with `BandIconNotSupported`. Omit it (or send `null`) for no icon. A band may carry an icon and no colours. Icons follow conditional formatting, so a viewer who turns formatting off sees neither the colours nor the icons. In the Excel Bands column, ` icon=<id>` comes right after the colours and before ` auto` and ` !comment`, with `-` for no colours: `danger-subtle icon=octagon-xmark; 90:warning-subtle icon=triangle-exclamation; 100:- icon=flag`. An unknown id in a cell is reported as `BandIconNotSupported` for that row. XY chart data carries each point's icon in `bulletRangeIcons` beside `bulletRangeLabels` (`null` when no band has an icon).

Any band may also set `"name"` (at most 40 characters; trimmed, and blank means none), for example `"Over budget"`. A named range is called by its name wherever the derived wording (`90 and above`, `Below 80`) would show: chart tooltips and value rows, gauges, Info Card, Table and report tooltips, the capture grid's comment prompt, change history and the dashboard summary; `bulletRangeLabels` carries it too. A longer name is rejected with `BandNameTooLong`. In the Excel Bands column the name goes first, in double quotes (`""` for a quote inside it): `"On plan" success-subtle; "Over budget" [Watch Limit]:danger-subtle icon=octagon-xmark`. A CLI built before range names drops `name` on a `get --json` → `save` round trip, so update the CLI before re-saving metrics or templates that have named ranges.

A CLI older than this release does not know `icon`: a `get` → edit → `save` round trip through an older CLI saves the bands without their icons. Update the CLI before editing metrics or templates whose bands carry icons.

A `lowerBoundMetric` / `upperBoundMetric` must be another metric (not the metric itself) and may use any data interval. Its unit of measure may differ from the owner's when a unit conversion exists between the two units in either direction; every bound is converted to the metric's unit at evaluation and shown in the node's display unit. With no conversion, the save rejects the band. A list metric compares only with a metric on the same list, either way; anything else is rejected as `BandMetricDifferentList`. When a conversion uses a factor metric that has no value for a period, that point is left unpainted. The same rule applies to template rows, widget data items and org-node overrides.

#### Org-node overrides and exclusions

**Org-node overrides with the input or calculation.** `cap model inputs save` and `create`, and `cap model calculations save` and `create` (and `lint --file` for both), take an optional `siteOverrides` list, saved with the metric in one transaction, as the web editor does:

- Omit `siteOverrides` (or send `null`) to leave the stored overrides as they are. Change single rows with `cap model input-overrides save` (or `calculation-overrides save`) instead.
- Send a list to replace the full set: one row per org node, in the [org-node override shape](#org-node-overrides-inputs-and-calculations). A stored override for an org node not in the list is deleted, and `[]` deletes them all. Each row is keyed by `orgNode.id`; its `id` and `metric` are ignored, so a new metric's overrides need neither. Every row needs `orgNode` and `unitOfMeasure`, and two rows for the same org node are rejected.
- `lint` reports what `save` rejects: an empty row as `SiteOverrideEmpty`, a row without `orgNode` or `unitOfMeasure` as `SiteOverrideOrgNodeRequired` / `SiteOverrideUnitRequired`, two rows for one org node as `SiteOverrideDuplicate`, an org node or unit the tenant does not have as `SiteOverrideOrgNodeUnknown` / `SiteOverrideUnitUnknown`, and range limits typed as numbers in an override unit that has no conversion from the metric's unit as `SiteOverrideBandsUnitNotConvertible`.
- List units are the same at every org node. The metric's own save keeps its overrides in line instead of rejecting them: on every save, every override, stored or sent, whose unit breaks the rule takes the metric's unit (so a move onto, off or between list units carries them), and an input on a list unit also gives its overrides its own `precision`. Ranges and the capture flags are kept. A list read with `get --json` before the move therefore still saves.

**List units on single override saves.** `cap model input-overrides save` and `calculation-overrides save` reject an override that swaps a list unit in or out, and `upload-excel` reports it as an error on that row. The error is on `unitOfMeasure`: "… is a list unit, which is the same at every site" for a different unit on a metric on a list unit, and "… is a list unit, which only a metric on that list can use" for a list unit on a metric that holds numbers. On an input on a list unit, the sent `precision` is replaced by the input's own.

**Org-node exclusions with the input or calculation.** The same saves take an optional `orgNodeExclusions` list: the org nodes where the metric is left out. Left out (or `null`) keeps the stored exclusions, a list is the whole set, and `[]` removes them all. To change one org node across many metrics, use `cap model metric-org-node-exclusions` instead ([recipe](../recipes/configuration/set-site-overrides-and-exclusions.md)).

`cap model inputs get <id> --json` always includes the stored set as `input.siteOverrides` (`cap model calculations get <id> --json` as `calculation.siteOverrides`; `get-bulk` too), so piping the output to `save --file` keeps the overrides, and an edited list is saved as the full set. To save the metric without touching its overrides, remove the `siteOverrides` field (or set it to `null`).

#### Command

```bash
cat <<'EOF' | cap model inputs create --json
{ ... payload ... }
EOF
```

**Response:**
```json
{ "success": true, "id": "<new-id>" }
```

### Create Calculation

`cap model calculations sample --json | jq .payload > calculation.json` prints a create payload for an After
Aggregations ratio. Replace the discipline and unit ids and the metric names in its formula, then
`cap model calculations lint --file calculation.json` and `create --file calculation.json`. The full set of fields:

```json
{
  "id": "<empty-id>",
  "name": "<calculation name>",
  "friendlyName": "<optional business label>",
  "description": "<description>",
  "discipline": {
    "id": "<discipline-id>"
  },
  "unitOfMeasure": {
    "id": "<unit-id>"
  },
  "dataInterval": {
    "id": 0,
    "name": "Day"
  },
  "precision": 2,
  "bands": [
    { "backgroundColor": "danger-subtle", "foregroundColor": "text-primary" },
    { "lowerBoundValue": 90, "backgroundColor": "warning-subtle", "foregroundColor": "text-primary" },
    { "lowerBoundValue": 95, "backgroundColor": "success-subtle", "foregroundColor": "text-primary" }
  ],
  "calculationPhase": {
    "id": 1,
    "name": "After Aggregations"
  },
  "orgStructureAggregationMethod": {
    "id": 1,
    "name": "Average"
  },
  "timePeriodAggregationMethod": {
    "id": 0,
    "name": "None"
  },
  "formula": "DIV([Numerator], [Denominator], null)",
  "attributeValues": []
}
```

This is an After Aggregations ratio: the engine works it out again at every level and interval, so its time
aggregation is not used, and Average is set for org so a widget that combines several selected sites (a centre value, an XY chart across sites) averages
it. A Before Aggregations calculation needs both methods, chosen like an input's (Sum and Sum for amounts).

`bands` is optional on calculations with the same omit/`null`/empty-list rules as inputs. Calculation bands reject `autoValidate`.

`friendlyName` is optional. Use it for user-facing labels while keeping `name`
stable for formulas, imports, and model identity. Translation arrays are edit-UI
metadata returned by entity GET endpoints; CLI create/save payloads should use
the current-language `name`, `friendlyName`, and `description` fields only.

> **Formula references:** Formulas can reference metrics by name (`[Metric Name]`) or by ID (`[<id>]`). Names are simplest: the save turns them into IDs, so a later rename keeps the formula working. Use `cap model calculations get <id> --json` to see existing formulas with their ID references.

**Command:**
```bash
cat <<'EOF' | cap model calculations create --json
{ ... payload ... }
EOF
```

### Metric Attributes and Applicability

Inputs and calculations take three more optional fields:

```json
"attributeValues": [
  { "id": "<attribute-type-id>", "selectedValues": [{ "id": "<value-id>" }] }
],
"frameworkNodes": [{ "id": "<framework-node-id>" }],
"orgNodeExclusions": [{ "id": "<org-node-id>" }]
```

- **`attributeValues`** sets metric attribute values (types from `cap model metric-attribute-types list`; value ids
  from `values` in `cap model metric-attribute-types get <id> --json`). Each entry names one attribute type and
  the values selected for it. A type in the list gets exactly the values listed; `"selectedValues": []` clears it. A
  type left out keeps its stored value, so `[]` or leaving the field out changes nothing. `cap model inputs get <id>
  --json` (`calculations get`) returns `attributeValues` with every type, its `values` and its `selectedValues`.
- **`frameworkNodes`** links the metric to framework items. Leave it out (or send `null`) to keep the stored links;
  a list is the whole set (a stored link not in it is removed); `[]` removes them all. To change links across many
  metrics, use `cap model metric-framework-nodes` (see the
  [Map Metrics to Frameworks recipe](../recipes/configuration/map-metrics-to-frameworks.md)).
- **`orgNodeExclusions`** hides the metric at those org nodes in capture and reports, with the same rule: left out
  or `null` keeps, a list replaces, `[]` clears. An exclusion is for that exact org node only, and the engine still
  computes the metric there (see [Exclusions are for reporting only](#exclusions-are-for-reporting-only)).
- A framework item or org node id the workspace does not have is refused.

In the input and calculation workbooks (`download-excel` / `upload-excel`), the **Metric applicability** columns
`Framework assignments` and `Org node exclusions` carry the same two lists as full paths joined with `; `. On
upload, a blank cell clears the list, a missing column keeps what is stored, and a path that is unknown or matches
more than one item is an error for that row.

### Update Existing (Save)

Same structure as create, but set `id` to the existing metric's ID. Use `save` instead of `create`:

```bash
cat <<'EOF' | cap model inputs save --json
{ "id": "<existing-id>", ... rest of payload ... }
EOF
```

### Org-Node Overrides (Inputs and Calculations)

`model input-overrides` and `model calculation-overrides` hold one row per metric and org node. A row overrides the unit of measure, precision, colour bands and, for inputs, `requireValidation` / `requireDataCapture` for that node only; the org nodes below it use the metric's settings. A metric on a list unit keeps its unit at every org node (and an input on a list unit its precision), so for those metrics only the bands and the input flags differ by node.

```json
{
  "id": "<empty-id>",
  "metric": { "id": "<metric-id>" },
  "orgNode": { "id": "<org-node-id>" },
  "unitOfMeasure": { "id": "<unit-id>" },
  "precision": 1,
  "requireValidation": true,
  "requireDataCapture": false,
  "bands": [
    { "backgroundColor": "danger-subtle", "foregroundColor": "text-primary" },
    { "lowerBoundValue": 90, "backgroundColor": "success-subtle", "foregroundColor": "text-primary" }
  ]
}
```

```bash
cat <<'EOF' | cap model input-overrides save --json
{ ... payload ... }
EOF
```

Calculation overrides use the same shape without `requireValidation` / `requireDataCapture`.

The CLI has no `delete` for overrides. To remove one, `get` the input or calculation with `--json`, drop that org node's row from `siteOverrides` and `save --file` it: the list is the full set, so the stored override for that org node is deleted. A row whose values equal the metric's still counts as an override; remove it rather than resetting it. The web app's Overrides pages can also delete selected rows.

`save` adds an override when `id` is empty and changes the stored one when `id` is its id (from `list --json`). It
refuses with a 400 that names the field and says why (exit code 2, `errors` under `details` with `--json`):

- `orgNode: <org node> already has an override (<id>).` A new override for an org node and metric that already have
  one; save again with that `id` to change it.
- `orgNode: An override keeps its site. …` or `metric: An override keeps its metric. …` A stored override can't move:
  delete it and add a new one.
- `metric: <metric> is not an input.` (or `a calculation`): an `input-overrides` row names a calculation, or the other way round.
- `orgNode: <org node>: this site doesn't exist.`, `unitOfMeasure: …: this unit of measure doesn't exist.`, and
  `bands: …: range limits are in <unit>, which has no conversion from <metric unit>.`

`narrative-overrides save` refuses the same duplicate, move and unknown org node. Excel uploads and `copy` still update the stored override for an org node and metric.

**`bands` on an override:**

- `null` (or omitted) uses the metric's `bands` at this node. Overrides never reach the org nodes below them.
- `[]` turns formatting off at this node.
- A list replaces the metric's bands at this node, with the same structure rules as metric bands.
- Constant bounds (`lowerBoundValue` / `upperBoundValue`) are typed in the override's own `unitOfMeasure`. Values are always stored in the metric's unit, so each bound is converted to the metric unit and then shown in the node's display unit. An override with constant bounds whose unit has no conversion from the metric unit is rejected.
- A spreadsheet-template row or widget data item that sets its own `bands` still wins for colour. Inheriting from the template ("use metric default") means the node's effective bands: the override's, else the metric's. Template rows do not change `requireComment` or `autoValidate`.
- An input override may set `requireComment` and `autoValidate` on a band. They follow the list: `[]` turns both off, and `null` uses the input's bands and flags. Constant bounds stay in the override unit and are converted to the metric unit before the check. Calculation overrides reject both flags.

An override applies only to its own org node; org nodes below it use the metric's settings. `get --json` returns `bands` (absent or `null` = the metric's bands); the table output shows `Bands: Metric bands`, `None (formatting off)` or the band count. `list` uses the same three labels in a Bands column (a discipline group row shows `-`). The override Excel workbook has a `Bands` column in the same compact text format as metric workbooks (`danger-subtle; 90:warning-subtle; [Target]:success/white`): blank uses the metric's bands, `none` turns formatting off, and a workbook without the column leaves stored bands unchanged. An input override cell accepts ` auto` and ` !comment`; a calculation override rejects both. Any override cell accepts ` icon=<id>` and a quoted range name before the entry.

Capture, report and Table widget data responses carry `orgNodeBands` (metric id → org node id → bands) next to the metric-level `bands`, only for nodes whose effective bands differ; an empty list there means no formatting at that node.

### Org Nodes and Attribute Types

For the full workflow (list, create, rename, move, delete, Excel), see the
[Build an Org Structure recipe](../recipes/configuration/build-org-structure.md).

**Attribute type** (`cap masterdata org-node-attribute-types create|save`):

```json
{ "id": "<id-on-save>", "name": "Country", "values": [ { "id": "<value-id>", "name": "South Africa" }, { "name": "Namibia" } ] }
```

A save keeps exactly the values sent: a value without `id` is added, an existing value left out is dropped (refused
with HTTP 409 while an org node uses it). `get --json` prints `values` in this shape, so it can be edited and saved back.

**Org node** (`cap masterdata org-nodes create|save`):

```json
{
  "id": "<id-on-save>",
  "name": "Richards Bay Plant",
  "description": "Smelter",
  "path": "Mining Group->Operation 1->Richards Bay Plant",
  "parent": { "id": "<parent-id>" },
  "icon": "<icon-id>",
  "backgroundColor": "#4F7B8A",
  "attributeValues": [
    { "attributeTypeId": "<attribute-type-id>", "selectedValues": [ { "id": "<value-id>" } ] }
  ]
}
```

- `path` may be left out: the server builds it from `parent` and `name` (the parent's path, `->`, then `name`). A
  `create` that sends the path of an org node that already exists updates that org node instead of adding one.
  `parent` is left out only for a top-level org node; a `save` without it moves the org node to the top level.
- `save` sets every field sent and clears `icon`, `backgroundColor` and `image` when they are missing. `get --json`
  prints every field `save` takes, so edit its output and save it back rather than building the body by hand.
- `attributeValues` entries are keyed by `attributeTypeId`; attribute types left out keep their values, and
  `"selectedValues": []` clears one.
- Any org node can capture values. A parent's own value counts in its roll-up (see
  [Org Structure Aggregation Methods](#org-structure-aggregation-methods)), so capture each quantity at one level.

---

## Input Value Operations

### `create` vs `save`

| Command | Purpose | Use When |
|---------|---------|----------|
| `data input-values create` | **Get-or-create** one cell: returns the stored value, or a blank one (empty `id`) that is not stored until you `save` it | Checking whether a value exists at a business key, or getting a stored value's ID |
| `data input-values save` | **Batch upsert** one or more values | Setting values (new or update): numbers, or a list entry's name on a list input |

**`create`** uses CLI flags (no JSON):
```bash
cap data input-values create \
  --org-node <org-node-id> \
  --input <metric-id> \
  --period-type week \
  --start-date 2026-02-09 \
  --json
```

**Units:** values are stored in the metric definition unit. `list`, `get` and the capture grid show each org node's **effective unit**: the node's own unit override (an override never reaches the org nodes below it), converted with the unit's conversion factor (a fixed factor, or the factor metric's value for that node and period).

- Send `unitOfMeasure.id` on every row to say which unit the number is in. A value in the override unit is converted to the metric unit, and a value in the metric unit is stored as sent.
- Omitting `unitOfMeasure` means the metric unit, **except** on an org node that has a unit override. There the save is rejected with `MissingUnitOfMeasure`, because a bare number copied from the screen would be stored off by the conversion factor.
- A unit with no conversion from the metric unit is rejected with `InvalidUnitOfMeasureConversion`.

```json
{
  "id": "<empty-id>",
  "metric": { "id": "<metric-id>" },
  "orgNode": { "id": "<override-org-node-id>" },
  "timePeriodType": { "id": 2, "name": "Month" },
  "startDate": "2026-08-01",
  "value": 1500,
  "unitOfMeasure": { "id": "<us-dollars-unit-id>" }
}
```

**`save`** uses JSON input (batch):
```bash
cat payload.json | cap data input-values save --json
```

> In practice, `save` with zero IDs handles both creation and updates. Use `create` only when you need to get the existing value ID for a specific cell.

`timePeriodType` may be left out of a save row: the CLI fills it from the metric's data interval, and rejects a row whose `timePeriodType` differs from it. For large seed loads, `--chunk-index` and `--chunk-count` (one-based) label the chunk in the `--json` result.

## Save Input Values

> **Important:** The save endpoint uses **business-key upsert** semantics. Each input value is uniquely identified by its business key: `metric` + `orgNode` + `timePeriodType` + `startDate`. The `id` field can be the zero ID (`<empty-id>`) for **both** new values and updates — the API resolves existing records by business key automatically. You only need existing IDs if you want to be explicit, but it's not required. This makes batch saves idempotent — running the same payload again overwrites with the same values, never creating duplicates.

### TimePeriodType Reference

| ID | Name |
|----|------|
| 0 | Day |
| 1 | Week |
| 2 | Month |
| 3 | Quarter |
| 4 | Year |

### Single Value

```bash
cat <<'EOF' | cap data input-values save --json
{
  "inputValues": [
    {
      "id": "<empty-id>",
      "value": 1500,
      "metric": { "id": "<metric-id>" },
      "orgNode": { "id": "<org-node-id>" },
      "timePeriodType": { "id": 2, "name": "Month" },
      "startDate": "2025-03-01T00:00:00Z"
    }
  ]
}
EOF
```

### Batch Save (Multiple Values)

Send multiple input values in a single request. Each entry needs its own full business key:

```bash
cat <<'EOF' | cap data input-values save --json
{
  "inputValues": [
    {
      "id": "<empty-id>",
      "value": 0.08,
      "metric": { "id": "<metric-a-id>" },
      "orgNode": { "id": "<site-1-id>" },
      "timePeriodType": { "id": 2, "name": "Month" },
      "startDate": "2026-01-01T00:00:00Z"
    },
    {
      "id": "<empty-id>",
      "value": 0.09,
      "metric": { "id": "<metric-a-id>" },
      "orgNode": { "id": "<site-2-id>" },
      "timePeriodType": { "id": 2, "name": "Month" },
      "startDate": "2026-01-01T00:00:00Z"
    },
    {
      "id": "<existing-value-id>",
      "value": 0.10,
      "metric": { "id": "<metric-a-id>" },
      "orgNode": { "id": "<site-3-id>" },
      "timePeriodType": { "id": 2, "name": "Month" },
      "startDate": "2026-01-01T00:00:00Z"
    }
  ]
}
EOF
```

### Using a File

For large payloads, save the JSON to a file and pass it with `--file`:

```bash
cap data input-values save --file /path/to/values.json --json
```

### Clear a Value

There is no separate delete command. To remove a captured value, save the same
business key (`metric` + `orgNode` + `timePeriodType` + `startDate`) with
`"value": null` — the same save the web app sends when a cell is emptied:

```bash
cat <<'EOF' | cap data input-values save --json
{
  "inputValues": [
    {
      "id": "<empty-id>",
      "value": null,
      "metric": { "id": "<metric-id>" },
      "orgNode": { "id": "<org-node-id>" },
      "timePeriodType": { "id": 4, "name": "Year" },
      "startDate": "2026-10-01T00:00:00Z"
    }
  ]
}
EOF
```

A stored comment outlives the value. If the cell has a comment, this save clears
the value and keeps the record with its comment; a second `"value": null` save
deletes it. To delete the value and its comment in one save, also send
`"comments": ""`. To record a comment without a value, save `"value": null` with
`"comments": "<text>"`.

Null rows can be mixed with value rows in one batch. Clearing follows the same
rules as any save: a value in a locked period is rejected until the period is
unlocked. Wait for recalculation (`cap data recalculation wait <version>`)
before checking computed values.

### Clear a Narrative Value

Narrative values clear the same way. Save the cell's business key (`narrative`
+ `orgNode` + `timePeriodType` + `startDate`) with `"text": ""`. The save clears
the text in the request's language and leaves the other languages alone.

Leaving `text` out (or sending `null`) keeps the stored text. A save that only
changes the comment or the files therefore clears nothing.

```bash
cat <<'EOF' | cap data narrative-values save
{
  "narrativeValues": [
    {
      "text": "",
      "narrative": { "id": "<narrative-id>" },
      "orgNode": { "id": "<org-node-id>" },
      "timePeriodType": { "id": 3, "name": "Quarter" },
      "startDate": "2026-01-01T00:00:00Z"
    }
  ]
}
EOF
```

The output reads `Saved 0 and cleared 1 narrative value(s).`. With `--json`,
`deletedNarrativeValueIds` lists the deleted values.

The comment and file rules match input values:

- When no text, comment or file is left, the value is deleted.
- A stored comment or file keeps the record. A second empty-text save removes
  the comment, and the files stay until you remove them.
- A locked period rejects the clear until it is unlocked.
- Each clear appears in the cell's history.

The full capture and approval walkthrough is the
[Capture Narrative Text recipe](../recipes/data-management/capture-narrative-text.md).

### Selectable Period Validation and Diagnostics

By default, `data input-values save` submits rows after resolving each metric's
data interval and warning about non-selectable reporting starts. Add
`--strict-selectable-periods` when a seed load must reject rows whose
`startDate` is not one of the tenant's selectable reporting period starts.

Use `cap data time-periods list --data-interval <type> --json` to get valid
`startDate` values. If a date is rejected, run:

```bash
cap data time-periods diagnose <yyyy-MM-dd> --data-interval <type> --json
```

The diagnostic response includes `reportingSelectable`, `selectableRange`,
`selectablePeriod`, `nearestSelectablePeriods`, `mismatchReason`, and
`seedValidity`. Extending the tenant's configured reporting period range is the
administrative action when the requested date is outside `selectableRange`.

JSON save output groups identical period diagnostics by default. Add
`--include-period-diagnostics` to include the grouped diagnostic array, or
`--full-period-diagnostics` when you need one diagnostic per input row. The full
flag implies `--include-period-diagnostics`.

### Workflow: Updating Existing Input Values

1. **List current values** to get IDs and business keys:
   ```bash
   cap data input-values list --template <capture-template-id> --data-interval month --periods "Jan 2026,Feb 2026" --json
   ```

2. **Build payload** — use the existing `id` for updates, or the zero ID for new entries. Include the full business key on every entry.

3. **Save:**
   ```bash
   cat <<'EOF' | cap data input-values save --json
   { "inputValues": [ ... ] }
   EOF
   ```

4. **Verify** by re-listing:
   ```bash
   cap data input-values list --template <capture-template-id> --data-interval week --periods "(W5) Jan 26 2026,(W9) Feb 23 2026" --json
   ```

### Weekly Save Example

Weekly saves use `timePeriodType` ID 1 and `startDate` set to the first day of the week:

```bash
cat <<'EOF' | cap data input-values save --json
{
  "inputValues": [
    {
      "id": "<empty-id>",
      "value": 300,
      "metric": { "id": "<filler-planned-rate-id>" },
      "orgNode": { "id": "<filler-node-id>" },
      "timePeriodType": { "id": 1, "name": "Week" },
      "startDate": "2026-02-09T00:00:00Z"
    },
    {
      "id": "<empty-id>",
      "value": 0.60,
      "metric": { "id": "<cola-plan-pct-id>" },
      "orgNode": { "id": "<site-id>" },
      "timePeriodType": { "id": 1, "name": "Week" },
      "startDate": "2026-02-09T00:00:00Z"
    }
  ]
}
EOF
```

> **Tip:** Get valid week `startDate` values from `cap data time-periods list --data-interval week --json`. Each period's `startDate` field is the value to use.

### Programmatic Batch Save (generate + pipe)

For large batches (50+ values), generate the JSON payload programmatically and pipe it:

```bash
python3 generate_values.py | cap data input-values save --json
```

Or save to a file first (useful for review before submitting):

```bash
python3 generate_values.py > /tmp/values.json
cap data input-values save --file /tmp/values.json --json
```

This is the recommended approach when populating plan metrics, assumptions, or seed data across many org nodes and time periods. Values for periods after today need inputs with `allowFutureValues: true`. It's faster than Excel import and allows full control over the JSON structure.

### List Response Structure

The `data input-values list --json` response returns a **grid structure** matching the capture template layout (abridged):

```json
{
  "timePeriodColumns": [
    { "name": "(W5) Jan 26 2026" },
    { "name": "(W9) Feb 23 2026" }
  ],
  "rows": [
    {
      "id": "<grid-row-id>",
      "name": "Cola Plan %",
      "path": "Cola Plan %->Example Enterprise->Example Site 1",
      "isDataRow": true,
      "unitOfMeasure": { "name": "%", "id": "<uom-id>" },
      "precision": 2,
      "groupingKey": "<org-node-id>",
      "timePeriodColumns": [
        {
          "inputValue": {
            "id": "<value-id-or-zero>",
            "value": 0.6,
            "validationStatus": 2,
            "isLocked": false,
            "userCanCapture": true,
            "attachmentCount": 1
          }
        },
        {
          "inputValue": {
            "id": "<empty-id>",
            "validationStatus": 0,
            "isLocked": false,
            "userCanCapture": true
          }
        }
      ]
    }
  ]
}
```

**Key points:**
- `rows[].timePeriodColumns` aligns with the top-level `timePeriodColumns` by index
- A zero ID in `inputValue.id` means no value has been entered for that cell
- `value` field is absent (not null) when no data exists
- `path` uses `->` separators: `MetricName->OrgPath`
- `groupingKey` is the org node ID for that row
- `attachmentCount` is the number of supporting files on the value (0 when none). `data input-values get <id> --json` lists each file's name, size, and who added it and when (the table output leaves files out); fetch the contents with `data input-values attachments download`

### `--periods` Parameter Format

Specify periods as comma-separated period names (matching output from `time-periods list`):

```bash
# Daily (YYYY-MM-DD format)
--periods "2026-01-15"
--periods "2026-01-15,2026-01-16,2026-01-17"

# Weekly
--periods "(W5) Jan 26 2026"
--periods "(W5) Jan 26 2026,(W9) Feb 23 2026"

# Monthly
--periods "Jan 2026,Feb 2026,Mar 2026"

# Quarterly / Yearly
--periods "Q1 FY 25,Q2 FY 25"
--periods "FY 25"
```

> **Required:** The `--data-interval` flag is mandatory for the `list` command. Without it, the API returns an error.

---

## Payload Templates: Unit of Measure

### Create/Save Unit of Measure

```json
{
  "id": "<empty-id>",
  "name": "USD",
  "symbol": "$",
  "symbolPosition": {
    "id": 1,
    "name": "Prefix"
  },
  "conversions": []
}
```

**Command:**
```bash
# Create
echo '{ ... }' | cap masterdata units create --json

# Update (set id to existing ID)
echo '{ "id": "<existing-id>", ... }' | cap masterdata units save --json
```

> **Note:** `symbolPosition` is an `EnumDTO` with `id` and `name`. Values: `0`/`Suffix` (default), `1`/`Prefix`. Currency symbols (USD, ZAR, EUR) should use Prefix; all other units use Suffix.

### Editing a Unit Without Losing Its Conversions

`save` replaces the unit's whole `conversions` list. A conversion left out of the list is deleted, and a payload with
no `conversions` field deletes them all. Send every conversion you want to keep.

`cap masterdata units get --json` prints the unit as `save` takes it, conversions included, so edit its output and
save it back:

```bash
cap masterdata units get <unit-id> --json > unit.json
# edit unit.json, then:
cap masterdata units save --file unit.json --json
```

A conversion whose `destination` names a unit that doesn't exist refuses the whole save, for example
`HTTP 400 Conversion target unit 'MWH' for unit of measure 'kWh' does not exist.`, and nothing changes. A conversion
with no `destination` is refused with `Each conversion needs a target unit.`

### Conversions

Each item in `conversions` has a `destination` unit and **exactly one** of:

- `conversionFactor` — a fixed number (destination units per one source unit: displayed = stored × factor), or
- `conversionFactorMetric` — the metric (input or calculation) whose value per org node, interval and period supplies the factor, also in destination units per source unit.

Set the unused field to `null` or leave it out. Each destination may appear only once per unit.

Fixed factor (on a `kWh` unit — 1 kWh = 0.001 MWh):

```json
"conversions": [
  {
    "id": "<empty-id>",
    "destination": { "name": "MWh" },
    "conversionFactor": 0.001
  }
]
```

Metric-referenced factor (on a `ZAR` unit — the "USD per ZAR" metric holds USD per 1 ZAR, e.g. 0.054; for a rate quoted as ZAR per USD, reference a calculation such as `1 / [ZAR per USD]`):

```json
"conversions": [
  {
    "id": "<empty-id>",
    "destination": { "name": "USD" },
    "conversionFactorMetric": { "name": "USD per ZAR" }
  }
]
```

`destination` and `conversionFactorMetric` are resolved by `id` or, when the id is empty, by `name`. `cap masterdata units get --json` prints both with their `id` and `name`.

> **Note:** Converted values are blank for periods where the factor metric has no value. A save in the converted unit is rejected until that period's rate has been calculated. `cap data input-values upload-excel` saves the rest of the workbook instead and lists each value without a rate as a warning: wait for `cap data recalculation wait` to report settled, then upload the same file again.

Removing a conversion that colour bands depend on is rejected, and the error names the dependent bands. A band depends on a conversion when it references a metric in a different unit, or when an org-node override in that unit has constant bounds.

---

## Formula Language Quick Reference

```
[Metric Name]                     Reference another metric by name
[Metric Name]|-3:-1|              Reference last 3 periods
IF condition THEN x ELSE y        Conditional logic
SUM([A], [B], [C])                Sum of values
AVG([A], [B])                     Average of values
+ - * / ^ %                       Arithmetic operators
= <> > < >= <=                    Comparison operators
&& || !                           Logical operators
??                                Null coalesce operator
ISFUTURE()                        True if period is in the future
MIN(), MAX(), FIRST(), LAST()     Range aggregation
ABS(x)                            Absolute value; blank stays blank
IFNULL(a, b), COALESCE(a, b, ..) Null handling
DIV(a, b[, fallback])            Safe division; the fallback defaults to 0
SUMPRODUCT(r1, r2)               Sum of products
MEDIAN(...), MEAN(...)            Median; mean (alias of AVG)
STDEV(...), STDEVP(...)           Standard deviation: sample; population
VARIANCE(...), VARIANCEP(...)     Variance: sample; population
FORECAST(alpha, r)                Single exponential smoothing forecast
HOLT(alpha, beta, r)              Holt linear-trend forecast
HOLTWINTERS(a, b, g, period, r)   Holt-Winters additive forecast
HOLTWINTERSM(a, b, g, period, r)  Holt-Winters multiplicative forecast
```

**Safe division pattern:**
```
DIV([Numerator], [Denominator], null)
```

A missing or zero denominator stays no-data. Use the two-argument
`DIV([Numerator], [Denominator])` or `IF [Denominator] <> 0 THEN ... ELSE 0`
only when a numeric zero is the intended answer; in a reported KPI a missing or zero denominator then makes a
period without data look like a real zero.

Use `cap model formula-validation validate <calculation-name> --formula '<formula>' --json` to verify formula syntax and circular-dependency behavior before saving a named calculation. Omit `<calculation-name>` for syntax-only/dependency validation; the CLI sends an internal collision-resistant sentinel name so the validation request cannot be mistaken for a real metric.

### Formula Parser Provenance

The formula language is parser-backed. Runtime parsing and core formula behavior come from the `Formula.Parser` v1.4.3 package, implemented with F#/FParsec. This bundled CLI reference is a curated subset for common Capstone usage, not a full grammar specification. If a construct is not listed here, validate it before use rather than assuming the document is exhaustive.

Capstone registers these additional time functions:

```
NOW, YEARSTART, YEAREND, MONTHSTART, MONTHEND, DATEOFFSET,
MONTH, YEAR, DAYS, WEEKS, MONTHS, QUARTERS, YEARS, ISFUTURE
```

The authoritative pre-save check is the API validation endpoint exposed by the CLI:

```bash
cap model formula-validation validate <calculation-name> --formula '<formula>' --json
cap model formula-validation validate --formula '<formula>' --json
```

You can also pipe the formula through stdin:

```bash
echo '[A] + [B]' | cap model formula-validation validate Total --json
echo '[A] + [B]' | cap model formula-validation validate --json
```

---

## Workflow: Creating a New Input

1. Identify the discipline, unit, and aggregation pattern with `cap masterdata disciplines list --json`, `cap masterdata units list --json`, and the aggregation tables above
2. Copy the Input payload template
3. Fill in name, optional friendlyName, description, discipline ID, unit ID, aggregation IDs
4. Run `cat <<'EOF' | cap model inputs create --json`
5. Verify with `cap model inputs get <new-id> --json`

## Workflow: Creating a New Calculation

1. Identify which metrics to reference in the formula — use `cap model metrics list --json` to find their names
2. Choose the calculation phase (Before/After Aggregations)
3. Choose aggregation methods: both are required Before Aggregations (Sum and Sum for amounts); After Aggregations only the org method is used, when a widget combines several selected sites (Average for a ratio or rate, Sum for an amount) — see Calculation Phases and Common Aggregation Patterns above
4. Copy the Calculation payload template
5. Fill in name, optional friendlyName, description, discipline ID, unit ID (both looked up in the target tenant), and a formula that references metrics by name (`[Metric Name]`)
6. Run `cat <<'EOF' | cap model calculations create --json`
7. Verify with `cap model calculations get <new-id> --json`, using the id the create returns; other calculations reference this one by name, not by that id

**Important notes:**
- **Formula validation** happens at create time — the API checks syntax, verifies every metric the formula names exists, and detects circular dependencies
- **Names are unique** — no two metrics (inputs and calculations together) can share a name; `lint`, `create` and `save` refuse a name another input or calculation already uses with `NameNotUnique`
- **Automatic engine pickup** — a `ComputableItemChange` message is published after create, so the calculation engine processes new calculations without manual intervention
- **Computed values visibility** — `cap reporting computed-values query --metrics <new-id>` reads the new calculation directly, with no template. To see it in `computed-values list` or a download, a Report Template must show it. A report template without a picked list of metrics shows every calculation its row types and filters match, so new ones show up automatically; a template that picks its metrics shows only those, so add the new calculation to its `spreadsheetTemplateMetrics`. Check with `cap templates report-templates resolve-content --id <id>`.

---

## Batch Calculation Creation

Formulas reference metrics by name, so a set of calculations that build on each other needs no ID capture and the
same payloads work in any tenant. Create them in dependency order: the save checks that every metric a formula names
already exists.

### Strategy

1. **Batch 1:** Calculations that reference only existing metrics
2. **Batch 2:** Calculations that reference Batch 1 calculations by name
3. **Batch 3:** Calculations that reference Batch 2 calculations by name

The discipline and unit ids are the only ids in the payload. They differ per tenant: look them up in the target tenant
with `cap masterdata disciplines list --json` and `cap masterdata units list --json`.

### Example

```bash
# Batch 1: Cost Per Unit (references the existing Total Cost and Units Produced)
cat <<'EOF' | cap model calculations create --json
{
  "id": "<empty-id>",
  "name": "Cost Per Unit",
  "friendlyName": "Cost/unit",
  "discipline": { "id": "<cost-discipline-id>" },
  "unitOfMeasure": { "id": "<currency-unit-id>" },
  "dataInterval": { "id": 0, "name": "Day" },
  "precision": 2,
  "calculationPhase": { "id": 1, "name": "After Aggregations" },
  "orgStructureAggregationMethod": { "id": 1, "name": "Average" },
  "timePeriodAggregationMethod": { "id": 0, "name": "None" },
  "formula": "DIV([Total Cost], [Units Produced], null)",
  "attributeValues": []
}
EOF

# Batch 2: Margin Per Unit (references Batch 1's Cost Per Unit by name)
cat <<'EOF' | cap model calculations create --json
{
  ...
  "name": "Margin Per Unit",
  "formula": "[Price Per Unit] - [Cost Per Unit]",
  ...
}
EOF
```

### Tips

- Run `cap model calculations lint --file <payload>.json` first: it reports an unknown metric name or a name already in use
- Verify each batch with `cap model calculations list` before proceeding
- Keep the payloads: since they hold names, not ids, the same files rebuild the set in another tenant once its discipline and unit ids are filled in

---

## Related Documentation

- [Commands Reference](./commands.md) -- Quick command lookup
- [Glossary](./glossary.md) -- Term definitions
- [Create Metric Recipe](../recipes/configuration/create-metric.md) -- Interactive wizard
