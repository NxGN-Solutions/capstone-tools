# Recipe: Build an Org Structure

> Create attribute types and org nodes, check the tree, rename, move and delete org nodes, and load many at once
> from Excel.

## When to Use

- "Set up our sites: a group, three regions and their operations"
- "Add a new operation under the Southern region"
- "Rename Plant 2 to Richards Bay Plant"
- "Move Operation 3 under the new Northern region"
- "Tag every site with its country"
- "Load our 400 sites from a spreadsheet"

## Required Context

Before starting, Claude should know:
- [ ] The hierarchy: which org nodes sit under which (names, and the parent of each)
- [ ] Any attributes to tag them with (country, business unit) and their values
- [ ] Whether the user wants a few changes (commands) or a bulk load (Excel)

**If missing:** Claude lists the current tree (Step 1) and asks where the new org nodes go.

**Org nodes are reporting units.** Add one for a site, operation or business unit that reports the model, or most of
it. Monitoring stations, boreholes, meters and sample points stay metrics on their org node: see
[Org nodes are reporting units](../../reference/model-building.md#org-nodes-are-reporting-units-not-measurement-points).

---

## Step-by-Step

### Step 1: See the Current Tree

**Purpose:** Find the parent IDs and check names before adding anything.

**Command:**
```bash
cap masterdata org-nodes list --json | jq '.data[] | {id, name, path, parentId}'
cap masterdata org-nodes list --parent <region-id> --json   # one org node and everything under it
cap masterdata org-nodes list --search "plant" --json        # name, description or path contains "plant"
```

- With no options the list returns every org node you may see; `pagination.total` counts them.
- Paths use `->` between levels: `Mining Group->Operation 1->Sub Operation 1`. A top-level org node has no
  `parentId`.
- `--parent` with an ID that isn't in the tree fails with `NOT_FOUND`.

---

### Step 2: Create Attribute Types (Optional)

**Purpose:** Attribute types tag org nodes (country, business unit). Org node templates and report filters use them;
to build a view grouped by them, see [Create an Org Node Template](./create-org-node-template.md).

**Command:**
```bash
cat <<'EOF' | cap masterdata org-node-attribute-types create --json
{ "name": "Country", "values": [ { "name": "South Africa" }, { "name": "Namibia" } ] }
EOF
cap masterdata org-node-attribute-types list --search "Country" --json   # value IDs are in valueDetails
```

A name and at least one value are required. To add a value later, send every existing value (with its `id`) plus the
new one. `get --json` prints the type as `save` takes it, so add the value to its output:

```bash
cap masterdata org-node-attribute-types get <country-type-id> --json \
  | jq '.values += [{"name": "Botswana"}]' \
  | cap masterdata org-node-attribute-types save --json
```

A value still used by an org node can't be dropped: the save is refused with HTTP 409 and lists every use.

---

### Step 3: Create Org Nodes

**Purpose:** Add each org node under its parent, top of the tree first.

**Command:**
```bash
cat <<'EOF' | cap masterdata org-nodes create --json
{
  "name": "Northern Region",
  "parent": { "id": "<mining-group-id>" },
  "attributeValues": [
    { "attributeTypeId": "<country-type-id>", "selectedValues": [ { "id": "<south-africa-value-id>" } ] }
  ]
}
EOF
```

- Leave out `path`: the server builds it from the parent and the name (`Mining Group->Northern Region`). A `path`
  that already exists would update that org node instead of adding one.
- Leave out `parent` only for a top-level org node.
- Leave out `attributeValues` when there is nothing to tag.
- The answer gives the new `id`; use it as the `parent` of the org nodes below.

**What to look for:** `"success": true` and an `id`. A name already used under the same parent is refused.

---

### Step 4: Rename or Retag an Org Node

**Purpose:** Change an org node's name, description, look or attributes.

`save` replaces the org node's placement and fields with what you send. `get --json` prints every field `save`
takes (extra fields such as `parentPath` are ignored), so read the org node, change what you need, and save the file. A rename changes `name` and the last part of
`path`:

```bash
cap masterdata org-nodes list --search "Plant 2" --json | jq '.data[] | {id, path}'

cap masterdata org-nodes get <plant-2-id> --json \
  | jq '.name = "Richards Bay Plant" | .path = ((if .parentPath then .parentPath + "->" else "" end) + .name)' \
  > plant-2.json
cap masterdata org-nodes save --file plant-2.json --json
```

> **CAUTION:** a `save` without `parent` moves the org node to the top level, and one without `icon`,
> `backgroundColor` or `image` clears them. Start from `get --json`, not a hand-built body, so they are kept.

- Attributes you leave out of `attributeValues` keep their values. To clear one, send it with
  `"selectedValues": []`.
- Edit the org node itself, not one an org node template builds (its `get --json` shows `orgNodeTemplate`): every
  org node save rebuilds those, so an edit to one is lost.

---

### Step 5: Move Org Nodes

**Purpose:** Put org nodes, with everything under them, under a new parent.

**Command:**
```bash
cap masterdata org-nodes move --ids <operation-3-id> --parent <northern-region-id> --json
cap masterdata org-nodes move --ids <id> --top-level --json
```

- All listed org nodes move, or none: a move under the node itself or one of its own children fails with HTTP 422,
  and a parent that already has an org node with the same name fails with HTTP 409.
- Captured data moves with the org node. Totals and narrative roll-ups recalculate for the whole workspace, and people
  with access to the new parent get access to the moved org nodes; access already given stays.

**Confirm with the user first** when the org nodes hold data: "Moving Operation 3 under Northern Region changes the
Northern and Southern totals and who can see Operation 3's data. Proceed?"

---

### Step 6: Delete Org Nodes (Optional)

**Purpose:** Remove an org node that was added by mistake.

> **CAUTION: delete removes the org node, everything under it and all their captured data** (input and narrative
> values, change requests, attachments). Prefer tagging a decommissioned site with an attribute. Confirm with the
> user, naming the org nodes under it.

**Command:**
```bash
cap masterdata org-nodes list --parent <org-node-id> --json   # what goes with it
cap masterdata org-nodes delete <org-node-id> --json
```

While the org node or one below it is in use, the delete is refused with HTTP 409 and nothing is deleted. Every use
is listed under `uses`: the org node that has it (`item`), the kind of use and the record's name. For example:

```json
{
  "error": {
    "code": "API_ERROR",
    "message": "Failed to delete org node: HTTP 409 'Northern Region' is still in use. Remove these first: input and calculation exclusions (1).",
    "details": {
      "statusCode": 409,
      "uses": [
        { "item": "Plant 4", "kind": "input and calculation exclusions", "name": "Input | Environmental | Energy | Diesel" }
      ]
    }
  }
}
```

Uses include inputs and narratives that capture there, overrides and exclusions, capture and report templates and
dashboards that list it, copies in manual org structures and notification rules. Clear them, then delete again. An
attribute type in use is refused the same way.

---

### Step 7: Load Many Org Nodes from Excel (Optional)

**Purpose:** Create or update hundreds of org nodes at once.

**Command:**
```bash
cap masterdata org-nodes download-excel --output org-nodes.xlsx
# add or edit rows: Name, Path and Parent Path are required; one column per attribute type
cap masterdata org-nodes upload-excel org-nodes.xlsx --json
```

- Rows match existing org nodes by **Path**; a new path creates an org node under its Parent Path. A parent can be a
  row in the same file.
- An upload never deletes org nodes. A blank attribute cell clears that value; a missing attribute column keeps
  them.
- `upload-excel` waits for the upload to finish and prints its status: `Succeeded` with `processedRows`, or row errors
  (`errors`, with row and column) while the other rows still save. If it times out, the upload keeps running: check it
  with `cap masterdata org-nodes upload-status <upload-id> --json`.
- Files up to 100 MB are accepted.

Attribute types load the same way with `cap masterdata org-node-attribute-types download-excel` and `upload-excel`;
upload them before the org nodes that use their values.

---

### Step 8: Verify

**Purpose:** Confirm the tree is what the user asked for.

**Command:**
```bash
cap masterdata org-nodes list --parent <top-id>
cap masterdata org-nodes get <org-node-id> --json | jq '{name, path, parent: .parent.name, attributeValues}'
```

Check each path and parent against the request, and the attribute values on a few org nodes.

---

## Example Interaction

**User:** "Add a Northern Region under Mining Group and move Operation 3 into it."

**Claude:** Let me find Mining Group and Operation 3.
```bash
cap masterdata org-nodes list --json | jq '.data[] | {id, path}'
```
→ `Mining Group` (`<group-id>`), `Mining Group->Operation 3` (`<op3-id>`). Creating the region:
```bash
cat <<'EOF' | cap masterdata org-nodes create --json
{ "name": "Northern Region", "parent": { "id": "<group-id>" } }
EOF
```
→ `"success": true`, ID `<north-id>`. Operation 3 holds captured data, so its totals will move to Northern Region.
Shall I move it? *(User: yes)*
```bash
cap masterdata org-nodes move --ids <op3-id> --parent <north-id> --json
cap masterdata org-nodes list --parent <north-id>
```
→ `Mining Group->Northern Region` and `Mining Group->Northern Region->Operation 3`. Done; totals recalculate over the
next few minutes.

---

## Related Recipes

- [Seed Tenant](../data-management/seed-tenant.md) — Set up a whole tenant in order ✅
- [Set Site Overrides and Exclusions](./set-site-overrides-and-exclusions.md) — A metric that differs, or does not apply, at one org node ✅
- [Export to Excel](./export-to-excel.md) — Bulk download, edit and upload ✅
- [Command Reference: Listing Tree Nodes](../../reference/commands.md#listing-tree-nodes) — Every list flag ✅
