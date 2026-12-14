# Recipe: Create Metric Wizard

> Guided workflow for creating a new Input metric with proper configuration.

## When to Use

- "I need to track diesel consumption"
- "Create a metric for water usage"
- "Add a new KPI for safety incidents"
- "Set up tracking for [something measurable]"
- "How do I add a metric?"

## Required Context

Before starting, Claude should know:
- [ ] What the user wants to measure (metric name/concept)
- [ ] Optional: Description of what it measures
- [ ] Optional: Preferred unit of measure

**If missing:** Claude will ask clarifying questions in Step 1.

---

## Step-by-Step

### Step 1: Clarify What to Measure

**Purpose:** Understand exactly what the user wants to track.

**Ask if not provided:**
- "What would you like to call this metric?" (e.g., "Diesel Consumption")
- "What does it measure?" (brief description)
- "Do you have a preferred unit?" (e.g., litres, kWh, tonnes)

**Look for:**
- Clear, descriptive name
- Understanding of whether it's a count, amount, rate, or percentage
- Any regulatory or framework context

---

### Step 2: Select Discipline (Category)

**Purpose:** Categorize the metric for organization and reporting.

**Command:**
```bash
cap masterdata disciplines list --json
```

**Present to user:**
```
Available disciplines:
1. Environmental
   - Energy
   - Emissions
   - Water
   - Waste
2. Social
   - Health & Safety
   - Employee Engagement
3. Governance
   - Ethics
   - Compliance
```

**Get user selection:**
- "Which discipline best fits this metric?"
- If they're unsure, help categorize based on what they're measuring

**If no suitable discipline exists:**
- "The discipline you need doesn't exist yet. Would you like to create it first?"
- Create it with `cap masterdata disciplines create` ([example](../../reference/commands.md#creating-and-deleting-disciplines)), and check the tree design in [Disciplines decide who sees what](../../reference/model-building.md#disciplines-decide-who-sees-what)

---

### Step 3: Select Unit of Measure

**Purpose:** Ensure values have correct units for display and calculations.

**Command:**
```bash
cap masterdata units list --json
```

**Filter by relevance:**
- Energy metrics: kWh, MWh, GJ, BTU
- Volume metrics: L, kL, m³, gallons
- Mass metrics: kg, tonnes, lbs
- Count metrics: count, FTE, headcount
- Rates: per hour, per 100 employees
- A choice per period (a rating, a status): a list unit, `Kind` List (see [List units](../../reference/model-building.md#list-units))

**Present to user:**
```
Suggested units for [metric type]:
- litres (L) — volume measurement
- kilolitres (kL) — larger volume
- cubic metres (m³) — large volume

Or search all units: [name]
```

**If unit doesn't exist:**
- "This unit isn't configured. Would you like to create it?"
- Guide to `cap masterdata units create` if needed

---

### Step 4: Determine Aggregation Methods

**Purpose:** Define how values combine across sites (org aggregation) and across periods (time aggregation). An
input needs both, and so does a Before Aggregations calculation.

**Explain the options — across sites (`orgStructureAggregationMethod`):**

```
How should a parent site's value be worked out from its own value and its sites below?

┌──────────────┬─────────────────────────────────────────────────┐
│ Method       │ Use When                                        │
├──────────────┼─────────────────────────────────────────────────┤
│ Sum          │ Values add up (consumption, emissions, hours)   │
│              │ Example: Total diesel across all sites          │
├──────────────┼─────────────────────────────────────────────────┤
│ Average      │ Values should average (rates, scores, %)        │
│              │ Example: Average satisfaction score             │
│              │ (each level averages its direct children, so    │
│              │ higher up it is an average of averages)         │
├──────────────┼─────────────────────────────────────────────────┤
│ Count        │ Count the children that have data               │
│              │ Example: Number of direct children with data    │
│              │ (plus the node itself if it has a value)        │
├──────────────┼─────────────────────────────────────────────────┤
│ Roll Down    │ One value set high up applies below it          │
│              │ Example: A target or factor set at the root     │
├──────────────┼─────────────────────────────────────────────────┤
│ None         │ Node-specific, doesn't roll up                  │
│              │ Example: Site-specific certification status     │
├──────────────┼─────────────────────────────────────────────────┤
│ Max / Min    │ The highest / lowest site below, or the node's  │
│              │ own value when that is higher / lower           │
│              │ Example: Peak dust reading at any station       │
└──────────────┴─────────────────────────────────────────────────┘
```

**Explain the options — across periods (`timePeriodAggregationMethod`):**

```
How should a quarter or year be worked out from the months in it?

┌──────────────┬─────────────────────────────────────────────────┐
│ Method       │ Use When                                        │
├──────────────┼─────────────────────────────────────────────────┤
│ Sum          │ Values add up over time (consumption, hours)    │
│              │ Example: Quarterly diesel = sum of the months   │
├──────────────┼─────────────────────────────────────────────────┤
│ Average      │ Values should average (rates, scores, factors)  │
│              │ Example: Average satisfaction score             │
├──────────────┼─────────────────────────────────────────────────┤
│ Last Value   │ Most recent value matters (snapshots)           │
│              │ Example: Current headcount, account balance     │
├──────────────┼─────────────────────────────────────────────────┤
│ Min / Max    │ Lowest or highest value in the period           │
│              │ Example: Peak demand                            │
├──────────────┼─────────────────────────────────────────────────┤
│ None         │ Values only at the metric's own interval        │
│              │ Example: Shows nothing at quarter for a month   │
│              │ metric                                          │
└──────────────┴─────────────────────────────────────────────────┘
```

**Decision guidance:**
- "Is [metric name] something that adds up, or should it average?"
- "If Site A uses 100L and Site B uses 150L, is the total 250L (Sum) or 125L (Average)?"
- "If January is 100L and February 150L, is the two-month value 250L (Sum), 125L (Average) or 150L (Last Value)?"

**Common patterns:**
| Metric Type | Across sites | Across periods |
|-------------|--------------|----------------|
| Consumption (fuel, water, energy) | Sum | Sum |
| Emissions | Sum | Sum |
| Hours worked | Sum | Sum |
| Headcount | Sum | Last Value |
| Rates (per hour, per employee) | Average | Average |
| Percentages | Average | Average |
| Scores | Average | Average |
| Targets, factors, limits | Roll Down | Average |
| Peak readings (dust, noise, concentration) | Max | Max |
| Lowest readings (pH, compliance %) | Min | Min |

---

### Step 5: Determine Data Interval

**Purpose:** Define how often data is captured.

**Options:**
- **Monthly** — Most common for operational metrics
- **Quarterly** — Financial and reporting metrics
- **Annual** — Strategic targets, certifications
- **Weekly/Daily** — High-frequency operational data

**Ask:**
- "How often will this data be captured?"
- Default to Monthly if user is unsure

**Fixed values** (targets, limits, conversion and emission factors, exchange rates, assumptions) use Average time aggregation and Roll Down org aggregation, captured at the root org node. For the data interval, use the interval at which the value changes, and default to Year because it means the fewest values to capture. A monthly exchange rate uses Month. Set `allowFutureValues: true` when values are entered ahead of their period, such as next year's targets or rates. See the Modelling Rules in the [Model Building Reference](../../reference/model-building.md#modelling-rules).

> **Warning:** Changing an input's data interval later deletes all of its captured values, including locked ones. Choose the interval carefully. Before any interval change, export the values with `cap data input-values download-excel` so you can reload them.

---

### Step 6: Confirm Before Creating

**Purpose:** Verify all selections before committing.

**Present summary:**
```
Ready to create metric:

Name:           Diesel Consumption
Description:    Monthly diesel fuel usage for fleet vehicles
Discipline:     Environmental > Energy
Unit:           litres (L)
Aggregation:    Sum across sites, Sum across periods
Data Interval:  Monthly

Proceed? [Yes/No]
```

**Wait for user confirmation before executing.**

---

### Step 7: Check, Then Create the Metric

**Purpose:** Catch errors before anything is saved, then create the input.

Save the payload as `input.json`:

```json
{
  "id": "<empty-id>",
  "name": "Diesel Consumption",
  "description": "Monthly diesel fuel usage for fleet vehicles",
  "reference": "",
  "discipline": { "id": "<discipline-id>" },
  "unitOfMeasure": { "id": "<unit-id>" },
  "dataInterval": { "id": 2, "name": "Month" },
  "precision": 0,
  "orgStructureAggregationMethod": { "id": 0, "name": "Sum" },
  "timePeriodAggregationMethod": { "id": 1, "name": "Sum" },
  "allowFutureValues": false,
  "requireValidation": false,
  "requireDataCapture": false,
  "inputDataFeeds": [
    {
      "id": "<empty-id>",
      "name": "Manual Capture",
      "dataSource": { "id": "<manual-capture-datasource-id>" },
      "dataSourceInstruction": "",
      "orgNodeOverrides": []
    }
  ],
  "attributeValues": []
}
```

Lint it first. Lint runs the checks `create` runs, without saving:

```bash
cap model inputs lint --file input.json
```

Exit code 2 means `create` would refuse it: fix each listed error. Warnings and notes never block, but tell the user about them. Then create it:

```bash
cap model inputs create --file input.json --json
```

> **Note:** Use the zero ID for `id` when creating new metrics. Enum fields use `{ "id": <int>, "name": "<name>" }` format and entity references use `{ "id": "<id>" }` format. See [Model Building Reference](../../reference/model-building.md) for enum ID lookup tables and payload templates.

**What to look for:**
- Success response: `{ "success": true, "id": "<new-id>" }`
- The returned ID is needed if other calculations will reference this metric

**If error:**
- `VALIDATION_ERROR` → Check JSON structure matches DTO format (common: using flat field names instead of nested objects)
- A name already used by another input or calculation is refused (`[NameNotUnique]` lint error); a name close to an existing one saves with a
  `NameSimilarToExisting` note
- `DataFeedDataSourceRequired` → the feed needs a data source id; see [Model Building Reference](../../reference/model-building.md#data-feeds-for-inputs) to find the manual-capture data source

---

### Step 8: Verify Creation

**Purpose:** Confirm the metric was created correctly.

**Command:**
```bash
cap model inputs get <new-id> --json
```

**Present confirmation:**
```
✅ Metric created successfully!

ID:             <id>
Name:           Diesel Consumption
Description:    Monthly diesel fuel usage for fleet vehicles
Type:           Input
Discipline:     Environmental > Energy
Unit:           litres (L)
Aggregation:    Sum
Data Interval:  Monthly

Next steps:
- Enter data: "Record 500 litres of diesel for Site A in March"
- View in list: cap model inputs list --json
```

---

### Step 9: Set Attributes (Optional)

**Purpose:** Tag the metric with your own categories (for example Scope 1/2/3, or Material/Not material), so
widget and template filters can select metrics by them.

**Find or create the attribute type:**
```bash
cap model metric-attribute-types list --json
```

If the type doesn't exist yet, create it with at least one value:
```bash
cat <<'EOF' | cap model metric-attribute-types create --json
{ "id": "<empty-id>", "name": "Scope", "values": [{ "name": "Scope 1" }, { "name": "Scope 2" }, { "name": "Scope 3" }] }
EOF
```

→ `{ "success": true, "id": "<attribute-type-id>" }`

**Get the value IDs** (`values` lists each value's `id` and `name`):
```bash
cap model metric-attribute-types get <attribute-type-id> --json
```

**Set the value on the metric.** Save the metric with `attributeValues`: one entry per attribute type, with the
selected values. Starting from the stored input keeps everything else as it is:
```bash
cap model inputs get <new-id> --json \
  | jq '.input | .attributeValues = [{ "id": "<attribute-type-id>", "selectedValues": [{ "id": "<scope-1-value-id>" }] }]' \
  | cap model inputs save --json
```

For a calculation, use `cap model calculations get` / `save` and `.calculation`. The same `attributeValues` field can
also go straight into the Step 7 create payload.

- A type you leave out of `attributeValues` keeps its stored value.
- `"selectedValues": []` clears that type on the metric.

**Read it back:**
```bash
cap model inputs get <new-id> --json
```

`input.attributeValues` lists every metric attribute type, with its `values` and, under `selectedValues`, the ones
this metric has.

**If error:** removing a value from an attribute type (`cap model metric-attribute-types save`) or deleting the type
while anything uses it (a metric, narrative, template or widget filter) is refused, with the list of what uses it. Clear those uses first.

---

## Example Interaction

**User:** "I need to track diesel consumption at our sites"

**Claude:** I'll help you create a diesel consumption metric. Let me gather a few details.

**Claude:** What discipline should this fall under? Here are your options:
```bash
cap masterdata disciplines list --json
```
→ Environmental > Energy seems like a good fit for fuel consumption. Is that right?

**User:** "Yes, Environmental/Energy"

**Claude:** And for the unit of measure, I see these options for volume:
- litres (L)
- kilolitres (kL)
- gallons (gal)

**User:** "Litres"

**Claude:** How should values aggregate? Since diesel consumption adds up (Site A's usage + Site B's usage = total usage), **Sum** is appropriate. Agreed?

**User:** "Yes"

**Claude:** Here's what I'll create:
```
Name:           Diesel Consumption
Discipline:     Environmental > Energy
Unit:           litres (L)
Aggregation:    Sum
Data Interval:  Monthly
```
Proceed?

**User:** "Yes"

**Claude:**
```bash
cat <<'EOF' | cap model inputs create --json
{
  "id": "<empty-id>",
  "name": "Diesel Consumption",
  "description": "Monthly diesel fuel usage for fleet vehicles",
  "reference": "",
  "discipline": { "id": "<id>" },
  "unitOfMeasure": { "id": "<id>" },
  "dataInterval": { "id": 2, "name": "Month" },
  "precision": 0,
  "orgStructureAggregationMethod": { "id": 0, "name": "Sum" },
  "timePeriodAggregationMethod": { "id": 1, "name": "Sum" },
  "allowFutureValues": false,
  "requireValidation": false,
  "requireDataCapture": false,
  "inputDataFeeds": [],
  "attributeValues": []
}
EOF
```

→ `{ "success": true, "id": "<id>" }`

Metric created! You can now enter data using: "Record 500 litres of diesel for Site A in March"

---

## Variations

### Creating a Calculation Instead

If user wants a formula-derived metric:
- "This sounds like a calculation (derived from other metrics) rather than an input. Would you like to create a calculation instead?"
- Calculations require additional decisions: calculation phase (Before/After Aggregation), formula syntax, and ID references
- See [Model Building Reference](../../reference/model-building.md#create-calculation) for the payload template, enum IDs, and the batch creation pattern for calculations that reference each other

### Bulk Creation

If user needs many similar metrics:
- "Would you like to create multiple metrics at once? I can download the input workbook with `cap model inputs download-excel`, add rows to it, and upload it with `cap model inputs upload-excel`." See [Export to Excel](export-to-excel.md) for the workbook layout.

### Rate Metrics

If metric is a rate (per employee, per hour):
- "Rate metrics typically use **Average** aggregation. Sum would give meaningless results."
- Explain why: "2 injuries/million hours + 3 injuries/million hours ≠ 5 injuries/million hours"

---

## Related Recipes

- [Discover Tenant Structure](../exploration/discover-tenant-structure.md) — See what's configured ✅
- [Enter Data](../data-management/enter-data.md) — Record values for your new metric ✅
- [Talk to Your Data](../exploration/talk-to-your-data.md) — Analyze metric values ✅
- [Map Metrics to Frameworks](./map-metrics-to-frameworks.md) — Link your new metric to framework items ✅
