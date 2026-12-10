# Recipe: Check Completeness

> Audit data completeness for a specific time period: how much of the expected data is captured and validated, and
> who must act on the rest.

## When to Use

- "What's missing for Q1?"
- "Data quality audit"
- "Which sites haven't submitted?"
- "Completeness check for reporting"

## Prompt Shortcut

```
/check-completeness period="Q4 2024" orgNode="Region 1"
```

`period` is required. `orgNode` is optional (defaults to entire organization).

---

## Required Context

| What's Needed | Source | If Missing |
|--------------|--------|------------|
| Time period | User request | Ask: "Which period should I check?" |
| Measure | User request | Default: capture; use validation when they ask what is approved or signed off |
| Org scope | User request | Default: every site the user may view |

## Why not count by hand

Do not multiply input metrics × sites × periods and compare it with the values you find. Capstone already counts
progress, and its count follows rules a hand count misses: an input or narrative is expected only where capture is
required at that exact site (a site override wins) and not excluded there, only for periods of the item's own interval
that have ended, and from the workspace's first year on. A Roll Down input can take its value from a site above. A
progress report applies all of this, over exactly the data the user may view.

---

## Workflow

### 1. Find a progress template

A progress template is a report template whose measure is Capture completion (1) or Validation completion (2). The list
does not show the measure, so read each likely template:

```
templates_reports_list()
templates_reports_get({ id: "<template-id>" })    → "Measure: Capture (ID: 1)"
```

**None exists?** Create one. Measure 1 counts capture, 2 validation; row types 0 and 2 are inputs and narratives
(calculations are never counted), metrics as rows, periods as columns:

```
templates_reports_create({ config: "{
  \"name\": \"Capture progress\",
  \"dataGrouping\": { \"id\": 1 },
  \"measure\": { \"id\": 1 },
  \"includedDataTypes\": [{ \"id\": 0 }, { \"id\": 2 }],
  \"dataInterval\": { \"id\": 2 }
}" })
```

A refusal names the layout rule it breaks; fix that setting and create again. Creating needs template manage rights:
if the create itself is refused, ask an administrator for a progress template rather than counting by hand.

### 2. Resolve the site

`data_computedValues_list` takes site ids. Skip this step for the whole organization.

```
model_orgNodes_list()    → the id of the site named in orgNode
```

### 3. Read the counts

```
data_computedValues_list({
  templateId: "<progress-template-id>",
  timePeriodNames: "Aug 2026,Sep 2026,Oct 2026",
  dataInterval: 2,                                   // 2 month, 3 quarter, 4 year: match the period names
  orgNodeIds: "<site-id>"
})
```

On a progress template the output starts with the measure, "Counted over the data you may view." when the user's data
access is restricted, the total (for example `Captured: 14%, 83 of 585`) and the whole-period figure of each group in
the first two levels. Each cell shows one value's state or the share done of several; `Not due` means nothing in it has
ended yet.

**"Too many values to count. Narrow the sites or the period."** The selection holds more than 65,000 expected values.
Ask again for fewer sites or fewer periods; nothing is counted until it fits.

### 4. Name the people

```
reporting_completion_followUps()
```

This list always covers the **whole workspace over the last 12 closed months**, and stops earlier when the workspace's
last reporting year has ended. It ignores the period and site asked for, so say that when you show it next to the
counts. Late means not captured, or not validated.

It needs Data Validation manage, and only holders of All Data (View) or unrestricted data access get it. When it is
refused or says the list is not available, name people from the report instead: turn on Who is next in the progress
template, and each row names its capturers, the open level's validators, or whoever must fix a rejected value. A save
replaces the whole template, so read it with `templates_reports_get`, send its full configuration back with
`showWhoIsNext: true` through `templates_reports_save`, and keep every other setting as it was.

---

## Present Results

Lead with the total, then the gaps by site or discipline, then the people.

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

Use a template with measure 2: a captured value still awaiting a validation level is not done.

### Period comparison

Pass a longer `timePeriodNames` list: each column carries its own figure.

### Discipline focus

Pass `disciplineNodeIds` to `data_computedValues_list` to count one discipline only.

---

## Edge Cases

- **Parent sites:** each site counts its own values; a group row adds up the sites beneath it. A parent's computed
  totals are no sign that its sites captured anything.

---

## CLI Equivalent

[CLI: Check Completeness](../../../capstone-cli/recipes/exploration/check-completeness.md)
