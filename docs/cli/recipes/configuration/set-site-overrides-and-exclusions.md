# Recipe: Set Site Overrides and Exclusions

> Make a metric or narrative work differently at one org node, or leave it out there, without a second definition.

## When to Use

- "Site B reports diesel in gallons, not litres"
- "The lab needs four decimals for chemical usage"
- "Head office doesn't need validation for this input"
- "Production volume doesn't apply at our offices"
- "Copy Site A's settings to the new sites"

## Required Context

Before starting, Claude should know:
- [ ] The metric or narrative (name or id)
- [ ] The org node(s) where it should differ
- [ ] What should differ: unit, precision, colour bands, require validation, require data capture, or "not applicable here"

**If missing:** ask which org nodes and what should change there.

---

## Override or exclusion?

| The user wants | Use | Command group |
|----------------|-----|---------------|
| Another unit, precision or colour bands for an input | Input override | `cap model input-overrides` |
| The same for a calculation (never its formula) | Calculation override | `cap model calculation-overrides` |
| Require validation or data capture on or off for an input | Input override | `cap model input-overrides` |
| Require validation or data capture on or off for a narrative | Narrative override | `cap model narrative-overrides` |
| The metric does not apply at the org node | Metric exclusion | `cap model metric-org-node-exclusions` |
| The narrative does not apply at the org node | Narrative exclusion | `cap model narrative-org-node-exclusions` |

Rules that hold for all of them:

- **One org node only.** An override or exclusion never reaches the org nodes below it. To change every site in a
  region, set it on each site (or set one and `copy` it).
- **Values are kept.** An exclusion hides the metric or narrative in capture and reports; stored values stay, and
  removing the exclusion shows them again. For metrics the engine still calculates values there, so never use an
  exclusion to change what a calculation adds up. Narrative roll-ups skip the excluded org node.
- **Units are display only.** Values are stored in the metric's unit. A unit override needs a unit conversion from the
  metric's unit; without one the org node keeps showing the metric's unit.

---

## Step-by-Step

### Step 1: Find the ids

```bash
cap model inputs list --json                 # or: cap model calculations list / cap model narratives list
cap masterdata org-nodes list --json
```

### Step 2: See what the org node has today

```bash
cap model input-overrides list --org-nodes <org-node-id> --json
cap model calculation-overrides list --org-nodes <org-node-id> --json
cap model metric-org-node-exclusions list --org-nodes <org-node-id> --excluded-only --json
cap model narrative-overrides list --org-nodes <org-node-id> --json
cap model narrative-org-node-exclusions list --org-nodes <org-node-id> --excluded-only --json
```

Note any existing row for the same metric and org node: saving a new one for that pair is rejected; save with its
`id` to change it.

### Step 3: Set an override

Every field of an override is saved as sent: a flag left out saves as `false`. Copy the unit, precision and both flags
from the metric (`cap model inputs get <metric-id> --json`), then change only what differs at this org node.

```bash
cat <<'EOF' | cap model input-overrides save --json
{
  "id": "<empty-id>",
  "metric": { "id": "<metric-id>" },
  "orgNode": { "id": "<org-node-id>" },
  "unitOfMeasure": { "id": "<unit-id>" },
  "precision": <metric precision, or the new one>,
  "requireValidation": <metric requireValidation>,
  "requireDataCapture": <metric requireDataCapture>
}
EOF
```

- Leave `bands` out to use the metric's colour bands; `[]` turns colour formatting off at that org node. Band shape:
  [Org-node overrides](../../reference/model-building.md#org-node-overrides-inputs-and-calculations).
- Calculation overrides use the same shape without `requireValidation` / `requireDataCapture`.
- Narrative overrides carry only the two flags:

```bash
cat <<'EOF' | cap model narrative-overrides create --json
{
  "narrative": { "id": "<narrative-id>" },
  "orgNode": { "id": "<org-node-id>" },
  "requireValidation": <narrative requireValidation, or the new value>,
  "requireDataCapture": <narrative requireDataCapture, or the new value>
}
EOF
```

### Step 4: Exclude where it does not apply

```bash
cat <<'EOF' | cap model metric-org-node-exclusions save --json
{ "metricOrgNodeExclusions": [ { "metricId": "<metric-id>", "orgNodeId": "<org-node-id>", "isSelected": false } ] }
EOF
```

`isSelected: false` excludes; `true` includes again. Only the pairs you send change. Narratives use
`cap model narrative-org-node-exclusions save` with `{"narrativeOrgNodeExclusions":[{"narrativeId","orgNodeId","isSelected"}]}`.

### Step 5: Copy to other org nodes (optional)

> **Copy overwrites.** Check each destination with Step 2 first and confirm with the user.

```bash
cap model input-overrides copy <source-org-node-id> <dest-id-1>,<dest-id-2> --ids <override-id> --json
cap model metric-org-node-exclusions copy <source-org-node-id> <dest-id-1>,<dest-id-2> --json
```

- Override copy: an override copied onto an org node that already has one for the same metric replaces its unit,
  precision, bands and flags. Without `--ids` every override at the source is copied.
- Exclusion copy: each destination gets the source's state for **every** metric (or narrative): exclusions the source
  lacks are removed at the destination. There is no `--ids` option.

### Step 6: Verify

Repeat Step 2, then check the values show as expected:

```bash
cap reporting computed-values list --template <report-template-id> --data-interval month --periods "Jan 2025" --json
```

See [Verify Data](../reporting/verify-data.md). At an excluded org node the metric is absent from capture and reports; at an overridden org node values show in the
override's unit and precision.

---

## Removing an override or exclusion

- **Exclusion:** save the pair again with `"isSelected": true`.
- **Override:** the CLI has no `delete`. `get` the input, calculation or narrative with `--json`, drop that org node's
  row from `siteOverrides`, and `save --file` it: the list is the full set, so that override is deleted. Leaving
  `siteOverrides` out of a save keeps every stored override. See
  [Create Input](../../reference/model-building.md#create-input) ("Org-node overrides with the input or calculation").

---

## Related Recipes

- [Create Metric Wizard](./create-metric.md)
- [Create Calculation](./create-calculation.md)
- [Export to Excel](./export-to-excel.md) — every override and exclusion group has `download-excel` / `upload-excel`;
  an exclusion upload only adds exclusions.
