# Recipe: Map Metrics to Frameworks

> Link inputs and calculations to framework items (a GRI disclosure, a CDP question, an internal standard), check the
> links, and change many at once.

## When to Use

- "Link our water metrics to GRI 303"
- "Which metrics answer CDP C6?"
- "Unlink Diesel Consumption from GRI 302-1"
- "Give GRI 2024 the same metrics as GRI 2021"
- "Map 200 metrics to the new framework from a spreadsheet"

## Required Context

Before starting, Claude should know:
- [ ] Which framework items (names or paths) the user means
- [ ] Which metrics, or which discipline, to link
- [ ] Whether the user wants to add links, remove them, or make one framework item match another

**If missing:** Claude asks which framework and which metrics in Step 1.

---

## Step-by-Step

### Step 1: Find the Framework Item IDs

**Purpose:** Every link command takes framework item IDs.

**Command:**
```bash
cap masterdata frameworks list --json | jq '.data[] | select(.path | contains("303")) | {id, name, path}'
```

With no options the list returns the whole framework tree. `--parent <id>` keeps one framework item and everything
under it, and `--search` matches name, description or path (`cap masterdata frameworks list --search "303" --json`).
You can also pick items by `path`, for example `select(.path | startswith("GRI->"))` for one framework. Each item has an `id`, a `name` and a full
`path` (for example `GRI->GRI 303->303-3`). Link metrics to the item the report asks about, usually a leaf.

---

### Step 2: See What Is Linked Today

**Purpose:** Know the current links before changing them.

**Command:**
```bash
# Only the metrics linked to this framework item
cap model metric-framework-nodes list --framework-nodes <framework-node-id> --linked-only --json

# Every metric, with isSelected = linked to this item; narrow by name, type or discipline
cap model metric-framework-nodes list --framework-nodes <framework-node-id> --search "water" --json
cap model metric-framework-nodes list --framework-nodes <framework-node-id> --metric-type 0 --discipline-nodes <discipline-id> --json
```

- One page per call: `--limit` (default 100, up to 1000) and `--offset` page on the server. `pagination.total` and the
  text footer give the full count, and `counts` gives `all` and `linked`.
- `--metric-type` takes `0` (Input) or `1` (Calculation).
- Leave out `--framework-nodes` to see which metrics are linked to any framework item.
- Each row's `id` is the metric ID used in Step 3.

---

### Step 3: Link or Unlink Metrics

**Purpose:** Change individual links.

**Command:**
```bash
cat <<'EOF' | cap model metric-framework-nodes save --json
{
  "metricFrameworkNodes": [
    { "metricId": "<metric-id>", "frameworkNodeId": "<framework-node-id>", "isSelected": true },
    { "metricId": "<other-metric-id>", "frameworkNodeId": "<framework-node-id>", "isSelected": true },
    { "metricId": "<old-metric-id>", "frameworkNodeId": "<framework-node-id>", "isSelected": false }
  ]
}
EOF
```

- `"isSelected": true` links the metric (an existing link is kept); `false` removes the link.
- Links not in the list are not touched, so send only the changes.
- Use `--file links.json` instead of stdin for a long list.

**What to look for:** `Saved N association(s)`. Run Step 2 again to see the result.

**Another route, one metric at a time:** an input or calculation payload has its own `frameworkNodes` list,
`[{ "id": "<framework-node-id>" }, ...]`. On `cap model inputs save` (or `calculations save`) leaving it out or sending
`null` keeps the stored links, a list replaces them all, and `[]` removes them all. Use it when you are editing the
metric anyway; use `save` above to change one framework item across many metrics. See
[Metric Attributes and Applicability](../../reference/model-building.md#metric-attributes-and-applicability).

---

### Step 4: Copy One Framework Item's Links to Others (Optional)

**Purpose:** Give new framework items (a new edition, a sister standard) the same metrics as an existing one.

> **CAUTION: copy replaces, it does not only add.** Copy makes each destination match the source. Every metric
> linked to the source is linked to each destination, and every link on a destination whose metric is not linked to
> the source is **removed**. A source with no links clears every destination. Before copying, list each destination
> (Step 2 with `--linked-only`) and keep the output. To restore a removed link afterwards, `save` it again with
> `"isSelected": true`.

**Confirm with the user first:** "Copying will make <destinations> carry exactly the metrics of <source>. Their own
links that <source> doesn't have will be removed: <list from Step 2>. Proceed?"

**Command:**
```bash
cap model metric-framework-nodes copy <source-framework-node-id> <destination-id>[,<destination-id>] --json
```

The first argument is the source ID, the second a comma-separated list of destination IDs. A destination equal to the
source is skipped. To only add links, use `save` (Step 3) or an Excel upload (Step 5) instead.

---

### Step 5: Map Many Links with Excel (Optional)

**Purpose:** Add links in bulk from a spreadsheet.

**Command:**
```bash
cap model metric-framework-nodes download-excel -o MetricFrameworkNodes.xlsx
```

The workbook has two columns: `Metric` (the metric's name) and `Framework Path` (the framework item's full path, as
`cap masterdata frameworks list` shows it). Download writes every link in the workspace.

Add one row per new link, then upload:
```bash
cap model metric-framework-nodes upload-excel MetricFrameworkNodes.xlsx --json
```

- **Upload only adds.** Rows that are already links are kept. Deleting a row from the workbook does **not** unlink
  it: use `save` with `"isSelected": false` (Step 3).
- The same metric and path twice in one workbook is an error, and so is an unknown metric name or path. Those rows
  are reported (`uploadErrors`, with row and column); the other rows still save.

See [Export to Excel](./export-to-excel.md) for the general download, edit and upload steps and how to read upload
results.

---

### Step 6: Verify

**Purpose:** Confirm the links are what the user asked for.

**Command:**
```bash
cap model metric-framework-nodes list --framework-nodes <framework-node-id> --linked-only --json
```

Check `counts.linked` and the metric names against the request. For one metric, `cap model inputs get <metric-id>
--json` (or `calculations get`) shows its `frameworkNodes`.

---

## Example Interaction

**User:** "Link our water withdrawal metrics to GRI 303-3"

**Claude:** Let me find GRI 303-3.
```bash
cap masterdata frameworks list --json | jq '.data[] | select(.path | endswith("303-3")) | {id, path}'
```
→ `GRI->GRI 303->303-3`, ID `<gri-303-3-id>`. What is linked to it today?
```bash
cap model metric-framework-nodes list --framework-nodes <gri-303-3-id> --search "withdrawal" --json
```
→ 3 metrics match, none linked. I'll link all three:
```bash
cat <<'EOF' | cap model metric-framework-nodes save --json
{
  "metricFrameworkNodes": [
    { "metricId": "<surface-water-id>", "frameworkNodeId": "<gri-303-3-id>", "isSelected": true },
    { "metricId": "<groundwater-id>", "frameworkNodeId": "<gri-303-3-id>", "isSelected": true },
    { "metricId": "<third-party-water-id>", "frameworkNodeId": "<gri-303-3-id>", "isSelected": true }
  ]
}
EOF
```
→ `Saved 3 association(s)`. Checking:
```bash
cap model metric-framework-nodes list --framework-nodes <gri-303-3-id> --linked-only --json
```
→ `counts.linked` is 3. All three water withdrawal metrics are now linked to GRI 303-3.

---

## Related Recipes

- [Create Metric Wizard](./create-metric.md) — Create the metrics to link ✅
- [Export to Excel](./export-to-excel.md) — Bulk download, edit and upload ✅
- [Command Reference: Metric Framework Links](../../reference/commands.md#metric-framework-links) — Every flag ✅
