# Data Model Reference

> Enum tables, aggregation patterns, analysis techniques, and query patterns for Capstone MCP tools.

---

## Enum Tables

### Data Interval (Time Period Types)

| ID | Name | Description |
|----|------|-------------|
| 0 | Day | Daily data capture |
| 1 | Week | Weekly data capture |
| 2 | Month | Monthly data capture (most common) |
| 3 | Quarter | Quarterly data capture |
| 4 | Year | Annual data capture |

### Metric Types

| ID | Name | Description |
|----|------|-------------|
| 0 | Input | Manual data entry or automated ingestion |
| 1 | Calculation | Formula-derived from other metrics |

### Widget Types

| ID | Name | Use Case |
|----|------|----------|
| 0 | InfoCard | Single KPI value with optional comparison |
| 1 | PieChart | Part-to-whole relationships, breakdowns |
| 2 | XYChart | Time series, trends, multi-metric comparison |
| 4 | Table | Metric-backed dashboard table/grid |
| 7 | Gauge | One metric at one site on a dial of its ranges |

### Calculation Phases

| ID | Name | Use When |
|----|------|----------|
| 0 | Before Aggregations | Compute at every org node and period at the data interval, then combine the results with its org and time aggregation methods. Use for conversions, site-level rates |
| 1 | After Aggregations | Compute after rollup. Use for ratios of aggregated totals, company-wide rates |

> **Phase matters for accuracy:** A ratio like "cost per unit" should be calculated After Aggregations — otherwise you'd average site-level ratios instead of dividing total cost by total units.

### Org Structure Aggregation Methods

How metric values combine up the org hierarchy. Values can be captured at any org node, not only at the lowest sites,
and each level combines its direct children's results with the node's own value:

| ID | Name | Use When |
|----|------|----------|
| 0 | Sum | Values add up (consumption, cost, throughput): the children's values plus the node's own value |
| 1 | Average | Values average across the direct children and the node's own value (rates, scores, percentages). Higher up it is an average of averages, not weighted by sites |
| 2 | Count | The number of direct children with a value, plus 1 if the node has its own value. One level above the sites it counts children with data (for example regions), not sites |
| 3 | None | Node-specific, doesn't roll up |
| 4 | Roll Up | A child's value if any child has one (which child is not guaranteed), else the node's own value |
| 5 | Roll Down | The node's own value, else the nearest ancestor's value (assumptions, targets) |
| 6 | Min | The lowest of the node's own value and its direct children's values (lowest pH, worst compliance %) |
| 7 | Max | The highest of the node's own value and its direct children's values (peak dust, noise or concentration) |

### Time Period Aggregation Methods

How metric values combine across time periods:

| ID | Name | Use When |
|----|------|----------|
| 0 | None | Each period shown separately (time series) |
| 1 | Sum | Values sum across periods (cumulative metrics) |
| 2 | Average | Values average across periods (rates, scores) |
| 3 | Last Value | Most recent period only (snapshots) |
| 4 | Min | Minimum value across periods |
| 5 | Max | Maximum value across periods |

### Validation Status

| ID | Name | Description |
|----|------|-------------|
| 0 | Validation Required | Captured or changed; waits for validation |
| 1 | Rejected | Rejected during validation; the capturer must fix it |
| 2 | Approved | Completed every required validation level |
| 3 | Validation In Progress | Moving through the validation levels |

`data_inputValues_list` shows a row's most urgent status: Rejected, then Validation Required, then Validation In Progress, then Approved. A row with any locked value shows Locked.

---

## Common Aggregation Patterns

Understanding these patterns helps interpret computed values correctly:

| Metric Type | Org Agg | Time Agg | Example |
|-------------|---------|----------|---------|
| **Throughput/Volume** | Sum | Sum | Electricity consumption: kWh across sites and months |
| **Cost/Revenue** | Sum | Sum | Financial totals: dollars across departments |
| **Rates/Scores (%)** | Average | Average | OEE percentage, safety scores |
| **Assumptions** | Roll Down | Average | Budget assumptions: set at parent, inherited |
| **Targets** | Roll Down | Average | Annual targets: set once, cascade down |
| **Per-unit ratios** | Average | Not used | Cost per unit: an After Aggregations calculation, worked out again from totals at every site and interval. Average is used only when a widget combines several selected sites (a centre value, an XY chart across sites) |
| **Headcount/Balance** | Sum or None | Last Value | Point-in-time snapshots |

> **Interpretation guide:** When analyzing data, check the aggregation method to understand what a value means at different org levels. A "Sum" metric at a parent node is the total of its children plus its own value. An "Average" metric is the mean of its direct children and its own value.

---

## Three-Part Query Pattern

All data queries in Capstone require three dimensions:

### 1. What (Template or Metrics)

Templates define **which metrics are visible** in a query. They act as a filter lens: either a picked list of metrics, or row types plus discipline and framework filters. The `templates_reports_get` and `templates_captures_get` tools do not list the picks; use `templates_reports_resolve_content` for report templates.

| Template Type | Tool | Purpose |
|---------------|------|---------|
| Report Template | `templates_reports_list` | Filter metrics for computed values |
| Capture Template | `templates_captures_list` | Filter metrics for input values |
| Dashboard Template | `templates_dashboards_list` | Organize widgets for dashboard data |
| Widget Template | `templates_widgets_list` | Define single widget data source |

### 2. Where (Org Node)

Org nodes determine the **scope** of the data:

- **Root node** = company-wide (all data rolled up)
- **Intermediate node** = regional/divisional view
- **Leaf node** = individual site/facility data

Use `model_orgNodes_list` to discover the hierarchy.

### 3. When (Time Periods)

Time periods can be specified two ways:

| Approach | Parameters | Best For |
|----------|-----------|----------|
| **By name** | `timePeriodNames="Jan 2025,Feb 2025"` | Known periods |
| **By type+count** | `periodType="quarter"`, `periodCount=4` | Most recent N periods |

Use `data_timePeriods_list` to discover available period names.
Use `data_availability` to find the span of periods that data covers.

---

## Metric and Org Node Hierarchy

### Metric Hierarchy

Metrics are a flat list grouped by discipline; inputs and calculations sit side by side:

```
Discipline (for example Energy)
├── Input Metric A (captured)
├── Input Metric B (captured)
├── Calculation Metric C (formula: [A] + [B])
└── Calculation Metric D (formula: [C] / [E])
```

- **Input metrics** hold the values that are captured
- **Calculation metrics** derive values from formulas referencing other metrics. A formula reference is a dependency,
  not a parent-child structure: metrics have no parents or children of their own
- Formulas use `[Metric Name]` or `[ID]` syntax

### Org Node Hierarchy

```
Corporate HQ                 (path "Corporate HQ")
├── Region 1                 (path "Corporate HQ->Region 1")
│   ├── Site A
│   └── Site B
└── Region 2
    └── Site C
```

- Data is usually captured at the bottom of each branch (individual sites), but any org node can hold captured
  values, parents included
- **Parent nodes** show rolled-up values based on aggregation methods; a value captured at the parent itself is
  included (Sum adds it, Average counts it once with the children)
- Different metrics may use different aggregation strategies at the same org level

---

## Analysis Techniques

When analyzing retrieved data, apply these techniques based on the user's question type:

### Quantitative Techniques

| Question Type | Technique | When to Use |
|---------------|-----------|-------------|
| "How much?" | Sum values for the period | User asks about totals |
| "Compared to?" | Calculate absolute and percentage difference | Period-over-period or location comparison |
| "Trending?" | Linear regression on time series | 6+ data points over time |
| "Highest/lowest?" | Sort and identify extremes | Ranking locations or periods |
| "On track?" | Actual vs target, gap percentage | Target tracking |
| "Normal?" | Mean + standard deviation from historical data | Anomaly detection (need 6+ periods) |
| "What's missing?" | A progress report's counts (`/check-completeness`) | Data quality audit |

### Status Classification

Use consistent thresholds when reporting status:

| Status | Threshold | Description |
|--------|-----------|-------------|
| On Track | Within 10% of target | Performing as expected |
| At Risk | 10-25% behind target | Needs attention |
| Behind | >25% behind target | Requires action |

### Anomaly Detection

Use standard deviation thresholds for sensitivity levels:

| Sensitivity | Threshold | Description |
|-------------|-----------|-------------|
| Low | 3 standard deviations | Only extreme outliers |
| Medium | 2 standard deviations | Balanced (recommended default) |
| High | 1.5 standard deviations | More sensitive detection |

### Comparison Fairness

When comparing locations or periods:
1. Check aggregation methods — Sum metrics are additive, Average metrics are not
2. Consider normalizing by production volume, headcount, or area for fair comparison
3. Check the data interval — monthly values won't match quarterly totals unless aggregated
4. Note org level differences — comparing a region (aggregated) to a site (leaf) is misleading

---

## Interpretation Guidance

### Reading Computed Values

`data_computedValues_list` and `data_computedValues_query` return a text table, one row per metric and org node:
- **Columns** — `OrgNode` (when grouped by org node), `Metric`, `Unit`, then one column per time period
- **Values** — formatted text rounded to the metric's precision, with `,` thousands separators (remove them before arithmetic), or `-` when there is no value
- **Footer** — how many rows are shown and, when there are more, which `offset` to use next

### Reading Input Values

`data_inputValues_list` returns a text table, one row per metric and org node:
- **Period columns** — the value for each period, or `-` when none was entered
- **Status** — one status for the whole row, not per cell (which one wins: see `data_inputValues_list` in [tools](./tools.md#data_inputvalues_list))
- **Files** — how many files are attached to the row's values
- No value ids: to change a value, save it by metric, org node and period with `data_inputValues_save`

### Comparing Values

When comparing values across periods or locations:
1. Check if metrics use **Sum** aggregation (values are additive)
2. Check if metrics use **Average** aggregation (values are averages)
3. For fair location comparison, consider normalizing by production volume or headcount
4. Check the **data interval** — monthly values won't match quarterly totals unless aggregated

### Missing Data

- A missing value means no data was captured for that metric/org/period
- This is different from a zero value (which was explicitly entered)
- Use the `/check-completeness` prompt to audit data gaps: it reads a progress report's counts, which know which values
  are expected, rather than counting missing values by hand

### Formula Language Quick Reference

Formulas are used in Calculation metrics. They support:

```
[Metric Name]                     Reference another metric by name
[Metric Name]|-3:-1|              Reference last 3 periods
IF condition THEN x ELSE y        Conditional logic
SUM([A], [B], [C])                Sum of values
AVG([A], [B])                     Average of values
+ - * / ^ %                       Arithmetic operators
= <> > < >= <=                    Comparison operators
&& || !                           Logical operators
```

**Safe division pattern:**
```
IF [Denominator] <> 0 THEN [Numerator] / [Denominator] ELSE 0
```

---

## See Also

- [Tools Reference](./tools.md) — Full parameter documentation with response formats
- [Glossary](./glossary.md) — Domain term definitions with MCP tools
- [Resources](./resources.md) — Auto-loaded context data
- [CLI Model Building](../../capstone-cli/reference/model-building.md) — Detailed model creation reference (for CLI users)
