# Recipe: Check Data Completeness

> Find out how much of the expected data is captured and validated, and who must act on the rest.

## When to Use

- "What's missing for Q1?"
- "Data quality audit"
- "Which sites haven't submitted?"
- "Completeness check for reporting"

## Required Context

Before starting, Claude needs:
- [ ] **Period** — Which months, quarters or years to check
- [ ] **Measure** — Captured only, or captured and validated
- [ ] **Locations** — All sites, or specific ones

## Why not count by hand

Do not multiply sites × inputs × periods and compare it with the values you find. Capstone already counts progress, and
its count follows rules a hand count misses: an input or narrative is expected only where capture is required at that
exact site (a site override wins) and not excluded there, only for periods of the item's own interval that have
ended, and from the workspace's first year on. A Roll Down input can take its value from a site above. A progress
report applies all of this, over exactly the data you may view.

---

## Step-by-Step

### Step 1: Find a progress template

A progress template is a report template whose measure is **Capture completion** (1) or **Validation completion** (2).
The list does not show the measure, so read each likely template:

```bash
cap templates report-templates list --json       # full ids and names (the table shortens ids)
cap templates report-templates get <id>          # look at the "Measure" line: Capture or Validation
```

**None exists?** Make one from the sample, set its measure, check it, then create it:

```bash
cap templates report-templates sample --json | jq '.payload
  | .name = "Capture progress"
  | .measure = {"id": 1}
  | .includedDataTypes = [{"id": 0}, {"id": 2}]
  | .metricTypes = []
  | .spreadsheetTemplateMetrics = []
  | .showMetricsInColumns = false
  | .showOnlyRowsWithValues = false
  | .showRowsWithValuesFilter = false
  | .allowMultiTimePeriodSelect = true' > progress.json
cap templates report-templates lint --file progress.json
cap templates report-templates create --file progress.json
```

The template is the sample's `payload`. Measure 1 counts capture, 2 validation. Row types 0 and 2 are inputs and
narratives (calculations are never counted). An empty `spreadsheetTemplateMetrics` takes every input and narrative;
the sample's placeholder metric would be refused. Several periods can be picked at once, as a progress report needs.
Creating needs template manage rights: if it is refused, ask an administrator for a progress template rather than
counting by hand.

`lint` names every layout rule the template breaks (see [Report templates](../../reference/commands.md#report-template-progress)
for the progress layout).

### Step 2: Resolve named sites

The report takes site ids. Skip this step to count every site you may view.

```bash
cap masterdata org-nodes list --json             # find the id of each named site
```

### Step 3: Read the counts

```bash
cap reporting computed-values list \
  --template <progress-template-id> \
  --data-interval month \
  --periods "Jan 2026,Feb 2026,Mar 2026" \
  --org-nodes <site-id> \
  --json
```

Use `--json`: the table output shows no progress figures. Everything sits under `data`. Read:

- `data.measure` — 1 capture, 2 validation.
- `data.groupCells[""]` — the whole selection: `cells` holds one figure per period column and `total` the overall
  figure, each with `expected`, `done` and `percent`.
- `data.groupCells` — every group row's figures, keyed by its path (levels joined with ` -> `), for the "by site" or "by
  discipline" view.
- `completionTotal` on each row — one item at one site; `completion` on each cell. Rows are paged (500 by default),
  but `groupCells` always covers the whole selection, so read totals from there, not by adding rows.
- `data.isScopeRestricted` — true when the counts cover only the data you may view; say so in the answer.

A cell with `notDue: true` has nothing due yet: its periods have not ended, so nothing in it is counted.

**"Too many values to count. Narrow the sites or the period."** The selection holds more than 65,000 expected values.
Ask again for fewer sites or fewer periods; nothing is counted until it fits.

### Step 4: Name the people

```bash
cap reporting completion follow-ups               # top 10 people with the most late values
cap reporting completion follow-ups --json        # everyone
```

This list always covers the **whole workspace over the last 12 closed months**. It ignores the period and sites asked
for, so say that when you show it next to the counts. Late means not captured, or not validated. The output
starts with the months it covers ("Late work from Dec 2025 to Sep 2026"); it stops earlier than last month when the
workspace's last reporting year has ended.

It needs Data Validation manage, and only holders of All Data (View) or unrestricted data access get it. When it is
refused or says it is not available, name people from the report instead: turn on Who is next in the progress
template, and each row's `whoIsNext` names its capturers, the open level's validators, or whoever must fix a rejected
value. `save` replaces the whole template, so start from the stored one:

```bash
cap templates report-templates get <id> --json | jq '.showWhoIsNext = true' > progress.json
cap templates report-templates save --file progress.json
```

### Step 5: Present the result

Lead with the total, then the gaps by site or discipline from `groupCells`, then the people.

```
## Capture progress: Operation 1, Aug–Oct 2026

**14% captured** (83 of 585 expected values).

| Month    | Expected | Captured | Progress |
|----------|----------|----------|----------|
| Aug 2026 | 162      | 32       | 20%      |
| Sep 2026 | 261      | 51       | 20%      |
| Oct 2026 | 162      | 0        | 0%       |

### People to follow up (whole workspace, Dec 2025 to Sep 2026)

| Person        | To capture | To validate         | Rejected |
|---------------|------------|---------------------|----------|
| Tester C      | 2375       | 534 at Manager      | 0        |
| Richard Smith | 2375       |                     | 0        |
| Tester B      | 0          | 1246 at Validator   | 0        |
| Tester A      | 0          |                     | 3        |
```

---

## Variations

### Validation progress

Use a template with measure 2: `done` counts validated values, so a captured value still awaiting a level is not done.

### Progress over time

Pick a longer period list (for example each month of the year): each column carries its own `expected`, `done` and
`percent` in `groupCells[""].cells`.

### One discipline

Add `--discipline-nodes <id>` to step 3.

---

## Related Recipes

- [Enter Data](../data-management/enter-data.md) — Fill gaps one at a time
- [Bulk Import Data](../data-management/bulk-import.md) — Fill gaps via Excel
- [Spot Anomalies](../analysis/spot-anomalies.md) — Check data quality
