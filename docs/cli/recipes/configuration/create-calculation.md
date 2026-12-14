# Recipe: Create Calculation

> Guided workflow for creating a formula-based Calculation metric.

## When to Use

- "I need to calculate emissions from fuel consumption"
- "Create a formula for energy intensity"
- "Add a derived metric that divides X by Y"
- "Set up a percentage calculation"
- "How do I add a calculated KPI?"

## Required Context

Before starting, Claude should know:
- [ ] What the user wants to calculate (name/concept)
- [ ] Which input metrics it derives from
- [ ] Optional: The formula logic

**If missing:** Claude will ask clarifying questions in Step 1.

---

## Step-by-Step

### Step 1: Clarify the Calculation

**Purpose:** Understand exactly what the user wants to compute.

**Ask if not provided:**
- "What would you like to call this calculation?" (e.g., "Energy Intensity")
- "What formula should it use?" (e.g., "Total Energy / Headcount")
- "Which existing metrics does it reference?"

**Look for:**
- Whether the result is a rate, ratio, percentage, or derived total
- Whether it should compute before or after aggregation (see Step 5)

---

### Step 2: Find Referenced Metrics

**Purpose:** Get IDs for metrics used in the formula.

**Command:**
```bash
cap model metrics list --json
```

**Match the user's description to existing metrics:**
```
Looking for: Total Electricity, Headcount

Found:
- "Total Electricity" (<id>) — Input, kWh, Sum
- "Headcount" (<id>) — Input, count, Last Value

Formula: Total Electricity / Headcount = kWh per person
```

**If a referenced metric doesn't exist:**
- "The metric '[name]' doesn't exist yet. Would you like to create it first?"
- Guide to [Create Metric Wizard](./create-metric.md)

---

### Step 3: Select Discipline and Unit

**Purpose:** Categorize and set the output unit.

**Commands:**
```bash
cap masterdata disciplines list --json
cap masterdata units list --json
```

**Guidance:**
- The discipline should match the calculation's domain (e.g., Energy for intensity metrics)
- The unit should reflect the result (e.g., kWh/person for an intensity ratio)
- If the output unit doesn't exist, create it first: `cap masterdata units create`

---

### Step 4: Write the Formula

**Purpose:** Express the calculation in Capstone's formula language.

**Formula syntax:**
- Reference by name: `[Metric Name]`
- Reference by ID: `[<id>]` (what `get` returns; names work as well)
- Arithmetic: `+`, `-`, `*`, `/`
- Conditional: `IF [condition] THEN [value] ELSE [value]`
- Comparison: `=`, `<>`, `>`, `<`, `>=`, `<=`
- Math: `ABS()`, `SQRT()`, `POW()`, `MOD()`, `PI()`
- Aggregation: `SUM()`, `AVG()`, `MEAN()`, `COUNT()`, `MIN()`, `MAX()`, `FIRST()`, `LAST()`, `SUMPRODUCT()`
- Statistics: `MEDIAN()`, `VARIANCE()`, `VARIANCEP()`, `STDEV()`, `STDEVP()`
- Null handling: `IFNULL()`, `COALESCE()`, `DIV()`
- Time: `NOW()`, `MONTH()`, `YEAR()`, `YEARSTART()`, `YEAREND()`, `MONTHSTART()`, `MONTHEND()`, `DATEOFFSET()`, `ISFUTURE()`
- Duration: `DAYS()`, `WEEKS()`, `MONTHS()`, `QUARTERS()`, `YEARS()`
- Forecasting: `FORECAST()`, `HOLT()`, `HOLTWINTERS()`, `HOLTWINTERSM()`

**Common patterns:**

| Pattern | Formula | Use Case |
|---------|---------|----------|
| Simple ratio | `[Numerator] / [Denominator]` | Intensity metrics |
| Safe division | `DIV([Numerator], [Denominator], null)` | Ratio that stays blank when there is no data |
| Percentage | `DIV([Part] * 100, [Total], null)` | Share calculations |
| Conversion | `[Source] * 0.001` | A converted metric other formulas need. For display in another unit, configure a unit conversion instead |
| Emission factor | `[Consumption] * 2.68` | CO2e from fuel consumption |

> **Tip:** Write names; the save stores ids, so a later rename keeps the formula working. Use an ID only when two metrics share a name.

**Present to user:**
```
Formula: DIV([Total Electricity], [Headcount], null)

Using IDs:
DIV([<id>], [<id>], null)
```

**Check the formula before going on:**
```bash
cap model formula-validation validate "Energy Intensity" --formula 'DIV([Total Electricity], [Headcount], null)'
```

It runs the same formula check as save: syntax (with line and column), unknown metrics or functions, future period
selectors and circular references. It exits 0 with "Formula is valid." or 2 with each error and its code. Give the
calculation's name so a reference to itself is checked for cycles; omit it for a syntax and reference check only.

---

### Step 5: Determine Calculation Phase

**Purpose:** Choose when the formula evaluates relative to aggregation.

```
When should this formula compute?

┌──────────────────────────┬──────────────────────────────────────────┐
│ Phase                    │ Use When                                  │
├──────────────────────────┼──────────────────────────────────────────┤
│ Before Aggregations (0)  │ Compute at each leaf node first, then    │
│                          │ aggregate results up the org tree.        │
│                          │ Example: Convert kWh to MWh at each site │
├──────────────────────────┼──────────────────────────────────────────┤
│ After Aggregations (1)   │ Aggregate inputs first, then compute     │
│                          │ the formula on the rolled-up totals.      │
│                          │ Example: Total Energy / Total Headcount  │
└──────────────────────────┴──────────────────────────────────────────┘
```

**Look up the phase values:**
```bash
cap model lookups get calculation-phases --json
```

**Decision guidance:**
- **Ratios, intensities, percentages, target achievement** → After Aggregations (you want total/total, not average of ratios)
- **Period-over-period change** (`[X]|0| - [X]|-1|`) → After Aggregations, so each interval compares with its own previous period
- **Unit conversions with a factor** → Before Aggregations (convert at each node, then roll up)
- **Emission factors** → Before Aggregations (apply factor per site, then sum)
- **Counts of readings against a limit** → Before Aggregations, Sum (see the Modelling Rules in the [Model Building Reference](../../reference/model-building.md#modelling-rules))

**Set the data interval with the phase:**
- **Before Aggregations:** the engine evaluates the formula only for periods of the calculation's data interval, then collapses or expands the result with its time aggregation method. Set the data interval to the cadence of the inputs the formula reads. A Month calculation over quarterly readings counts each reading three times at quarter and year.
- **After Aggregations:** the formula is re-evaluated at every enabled interval, so the data interval is only the default display interval.
- Set the interval right at creation. If you change it later, verify the values at every interval again (Step 9).

---

### Step 6: Determine Aggregation Methods

**Purpose:** Define how the calculated result rolls up.

**Before Aggregations** (adds up its results): both aggregations are required, and the engine uses them for every total.
- Org structure: `Sum` for amounts. Avoid `Roll Down`: reports show nothing for it.
- Time period: `Sum` for amounts (cumulative totals).

**After Aggregations** (worked out again from totals): the engine recomputes the formula at every level and interval, so it uses neither aggregation to work the value out.
- Org structure: still set one. A dashboard's centre value that combines several sites uses it: `Average` for a ratio or rate, `Sum` for an amount, `Max` or `Min` for a peak. Don't use `None`, `Roll Up` or `Roll Down`: the dashboard can't combine sites with them.
- Time period: not used; `None` is fine.

See [Model Building Reference](../../reference/model-building.md#common-aggregation-patterns) for the full pattern table.

---

### Step 7: Confirm Before Creating

**Purpose:** Verify all selections before committing.

**Present summary:**
```
Ready to create calculation:

Name:            Energy Intensity
Description:     Electricity consumption per person
Discipline:      Environmental > Energy
Unit:            kWh/person
Formula:         DIV([Total Electricity], [Headcount], null)
Calc Phase:      After Aggregations
Org Aggregation: Average (dashboards combine sites with it)
Time Aggregation: None

Proceed? [Yes/No]
```

**Wait for user confirmation before executing.**

---

### Step 8: Create the Calculation

**Purpose:** Execute the creation command.

**Command:**
```bash
cat <<'EOF' | cap model calculations create --json
{
  "id": "<empty-id>",
  "name": "Energy Intensity",
  "description": "Electricity consumption per person",
  "discipline": { "id": "<discipline-id>" },
  "unitOfMeasure": { "id": "<unit-id>" },
  "dataInterval": { "id": 2, "name": "Month" },
  "precision": 2,
  "calculationPhase": { "id": 1, "name": "After Aggregations" },
  "orgStructureAggregationMethod": { "id": 1, "name": "Average" },
  "timePeriodAggregationMethod": { "id": 0, "name": "None" },
  "formula": "DIV([<id>], [<id>], null)",
  "attributeValues": []
}
EOF
```

> **Note:** Use the zero ID for `id` when creating. Enum fields use `{ "id": <int>, "name": "<name>" }` format. See [Model Building Reference](../../reference/model-building.md) for all enum ID lookup tables.

`create` lints the calculation before saving it, the same check as `lint` in Step 9.

**What to look for:**
- Success: `success: true`, the new `id`, `warnings` and `notes` from the lint, and
  `recommendedRecalculationWaitCommand` (the `cap data recalculation wait <model-version> --json` to run before reading
  values)
- The returned ID can be referenced in other calculations' formulas
- Read the warnings: they never block the save but usually mean the phase or an operand is wrong (Step 9)

**If refused:**
- Exit code 2 and `Failed to create calculation: N lint error(s).` The error's `lintErrors` list each problem as
  `[Code] field (line, column): message`, for example `[FormulaUnknownMetric] formula (line 1, column 5): ...`.
  Nothing was saved: fix the payload and run `create` again.
- Another save of the same calculation at the same time returns a conflict error: get it again and retry.

---

### Step 9: Verify and Validate

**Purpose:** Confirm the calculation was created correctly.

**Commands:**
```bash
# Verify the calculation
cap model calculations get <new-id> --json

# Lint it as stored: the same errors and warnings the web editor shows
cap model calculations lint --id <new-id>
```

`lint` exits 2 if `save` would refuse the calculation (formula errors with their line and column, a missing phase, a missing aggregation when results add up). Read its warnings before moving on: `PhaseDiffersFromSuggestion` gives the reason the formula's shape suggests the other phase (a ratio set to add up its results is the common mistake), `BeforeOperandBlank` and `BeforeInputLongerThanInterval` name an operand that is blank, or an input captured less often that is split or put in the last period before the formula runs (a repeated Average factor doesn't warn), and `BeforeRollDownNotReported` means reports show nothing. You can also lint the JSON before Step 8: `cap model calculations lint --file calculation.json`.

**Present confirmation:**
```
Calculation created successfully!

ID:             <id>
Name:           Energy Intensity
Formula:        DIV([Total Electricity], [Headcount], null)
Calc Phase:     After Aggregations

Next steps:
- Values will compute automatically when referenced inputs have data
- View results: cap reporting computed-values list --template <report-template-id> --data-interval month --periods "Jan 2026" --json
```

**Verify the numbers, not just the save:**
1. Wait for settlement: `cap data recalculation wait <model-version> --json`.
2. Pick one org node and one period with data. Read the calculation and its inputs at month, quarter and year with `cap reporting computed-values query`.
3. Recompute the value by hand from the inputs. The month, quarter and year values must follow the time aggregation rules in the [Model Building Reference](../../reference/model-building.md#cross-interval-time-behavior).
4. If a number is wrong, check the interval, phase, aggregation methods and formula against the engine evaluation order before suspecting the engine.

---

## Example Interaction

**User:** "I need to calculate CO2 emissions from our diesel consumption"

**Claude:** I'll help you create an emissions calculation. Let me find the diesel input metric.

```bash
cap model metrics list --json
```
Found "Diesel Consumption" (<id>) — Input, litres, Sum

**Claude:** For diesel CO2 emissions, the standard factor is 2.68 kg CO2e per litre. The formula would be:

```
[Diesel Consumption] * 2.68
```

This should compute **Before Aggregations** — apply the emission factor at each site, then sum up the org tree.

Here's what I'll create:
```
Name:           Diesel CO2 Emissions
Discipline:     Environmental > Emissions
Unit:           kg CO2e
Formula:        [<id>] * 2.68
Calc Phase:     Before Aggregations
Org Aggregation: Sum
Time Aggregation: Sum
```

Proceed?

**User:** "Yes"

**Claude:**
```bash
cat <<'EOF' | cap model calculations create --json
{
  "id": "<empty-id>",
  "name": "Diesel CO2 Emissions",
  "description": "CO2 equivalent emissions from diesel consumption (2.68 kg CO2e/L)",
  "discipline": { "id": "<emissions-discipline-id>" },
  "unitOfMeasure": { "id": "<kg-co2e-unit-id>" },
  "dataInterval": { "id": 2, "name": "Month" },
  "precision": 2,
  "calculationPhase": { "id": 0, "name": "Before Aggregations" },
  "orgStructureAggregationMethod": { "id": 0, "name": "Sum" },
  "timePeriodAggregationMethod": { "id": 1, "name": "Sum" },
  "formula": "[<id>] * 2.68",
  "attributeValues": []
}
EOF
```

Calculation created! Emissions will compute automatically wherever diesel consumption data exists.

---

## Variations

### Many Calculations at Once

For more than a handful of calculations, use the Excel round trip instead of a `create` per calculation: download the
calculations workbook, add or edit rows (formulas by name), and upload it. Rows are checked for the same errors as
`create` (without its warnings), and a row that uses another new row in the same file is fine. See
[Export to Excel](./export-to-excel.md).

To create a few that reference each other with `create`, create them in dependency order and use names in the
formulas:

```bash
# 1. Create the base calculation first
cat <<'EOF' | cap model calculations create --json
{ "name": "Total Energy", "formula": "SUM([Electricity], [Gas], [Diesel])", ... }
EOF

# 2. Then the calculation that uses it
cat <<'EOF' | cap model calculations create --json
{ "name": "Energy Intensity", "formula": "DIV([Total Energy], [Headcount], null)", ... }
EOF
```

See [Model Building Reference](../../reference/model-building.md#create-calculation) for the full payload template.

### Updating a Formula

Check what recalculates first, then use `save` with the existing ID:

```bash
# What uses this calculation (calculations, limits, unit conversions) and recalculates after the save
cap model calculations impact <id>

cap model calculations get <id> --json > calc.json
# Edit formula in calc.json
cap model calculations lint --file calc.json
cap model calculations save --file calc.json --json
```

`get` returns the formula with ids; you can replace them with names before saving. `save` keeps the site overrides in
the file as they are.

### Checking the Whole Model

```bash
cap model calculations lint --all
```

Lints every calculation and prints the counts per code and the calculations save would refuse. Calculations whose
`PhaseDiffersFromSuggestion` warning shows are the ones to review first. Add `--details` for each calculation's report.

---

## Related Recipes

- [Create Metric Wizard](./create-metric.md) — Create input metrics for formula references ✅
- [Enter Data](../data-management/enter-data.md) — Enter values for input metrics ✅
- [Talk to Your Data](../exploration/talk-to-your-data.md) — Analyze calculated results ✅
