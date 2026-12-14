# Widget Time Period Aggregation

Time period aggregation controls how widget values are combined when the selected date range contains multiple periods.

## When It Matters

Set `timePeriodAggregationMethod` when a widget needs one displayed value from multiple selected periods:

- Dynamic InfoCards
- Dynamic Pie/Donut slices
- XY charts configured as aggregated summaries

Use `{ "id": 0, "name": "None" }` only when the widget should keep periods separate, such as an XY time series with one point per period or a static period-offset card where each data item resolves a single period.

## Lookup

```bash
cap templates lookups get timePeriodAggregationMethod --json
cap meta lookups get timePeriodAggregationMethod --domain templates --json
```

| ID | Name | Use Case |
|----|------|----------|
| 0 | None | Keep each period separate |
| 1 | Sum | Additive totals such as revenue, cost, hours, consumption, counts |
| 2 | Average | Rates, percentages, utilization, averages |
| 3 | Last Value | Snapshots such as status, fleet size, headcount, balance |
| 4 | Min | Lowest value across the selected range |
| 5 | Max | Highest value across the selected range |
| 6 | By metric | Each metric adds up the way it is set up (its own time aggregation); Last Value when the metric has none (None, unset, or a calculation worked out after aggregation). Widgets only |

`cap model lookups get time-period-aggregation-methods` lists 0–5 for metrics: a metric can't be set to By metric (`TimeAggregationInvalid`).

## Where To Set It

Set it at the widget level as the default:

```json
"timePeriodAggregationMethod": { "id": 1, "name": "Sum" }
```

A data item's own method is accepted, but Save folds it into the widget, as the web editor sets one method for the whole widget (each change is reported as a lint note). On a widget set to By metric, InfoCard rows and Pie/Donut slices keep their own method, which wins over the metric's; on any other method Save folds them:

- InfoCard: picked rows whose methods (theirs, else the card's) differ get the most common one as the card's, with none on the rows (`SettingRetiredMapped`).
- Pie/Donut: slices' own methods become the pie's (the most common one when they differ), with none on the slices.
- XY chart: a series' own method is cleared (`XySeriesPeriodTotalCleared`); every series uses the chart's.
- Table: cleared (`SettingRetiredCleared`); tables don't combine periods. A matrix or Against target table keeps the table's and the rows' methods.
- Gauge: its one row keeps its own method; the widget's is the fallback.

A data item method, as sent (kept on a gauge, on a matrix or Against target table, on card rows and pie slices under By metric, or on card rows that all agree):

```json
{
  "metric": { "id": "<metric-id>", "name": "Utilization %" },
  "timePeriodAggregationMethod": { "id": 2, "name": "Average" }
}
```

## Widget Defaults

| Widget | Recommended Default |
|--------|---------------------|
| InfoCard | By metric, so each metric adds up its own way; or Sum, Average or Last Value to make every metric add up the same way |
| Pie/Donut | By metric; or Sum for additive slices, Average only for rate-like slices |
| XY time series | None |
| XY aggregated summary | By metric, or Sum, Average, or Last Value by metric role |
| Table | Not used: each cell is the stored value for its period. Order and limit rank on each site's stored value for the latest period picked; they never combine periods |

## Common Mistakes

- Do not leave Dynamic InfoCards with a null aggregation method. The render path warns and may return no values.
- A Pie/Donut needs a widget aggregation method, or one on every data item (a Dynamic pie needs the widget method). Without one, `lint`, `create` and `save` report `TimePeriodAggregationRequired`; a pie already saved without one gets a warning instead.
- Do not sum rates or percentages. Use Average unless the metric has a stronger domain-specific rule.
- A metric on a list unit (a rating or status) never sums or averages: a sum of "Major" and "Minor" is no entry. Where the widget's or a row's method would be Sum or Average, the widget shows the metric by its own time aggregation (Last Value, Min or Max, else Last Value), so a card can sum incidents beside a risk's rating. `lint`, `create` and `save` refuse Sum or Average where it can only apply to list metrics (`ListUnitPeriodTotalNotAllowed`): on a list metric's own data item, or on the widget when every listed metric without a method of its own is a list metric. A widget already saved that way gets a warning instead.
- Do not use None for single-value summaries that span multiple periods. It is only correct when periods must remain separate or the value field targets exactly one period.
- To mix metric roles in one widget (energy summed beside headcount averaged), set the widget to By metric (`{ "id": 6, "name": "By metric" }`) instead of data-item methods: on any other widget method Save folds data-item methods into one (only a gauge, and a matrix or Against target table, keep the rows'). Check each metric's own time aggregation first (its `timePeriodAggregationMethod` when you read the input or calculation): one set to None reads its latest value.
- On an XY bridge set to By metric, the bridge checks read each bar's own method: steps by site, and Formula parts, need neither bar on Min or Max, and steps by period for two metrics need both on Sum.

## Related Commands

```bash
cap templates widget-templates sample --widget-type info --json
cap templates widget-templates schema --widget-type info --json
cap templates widget-templates sample --widget-type pie --json
cap templates widget-templates schema --widget-type pie --json
cap templates widget-templates sample --widget-type xy --json
```
