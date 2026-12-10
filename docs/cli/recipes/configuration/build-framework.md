# Recipe: Build a Framework

> Set up a reporting framework (a standard such as GRI, or an internal one) as a tree of framework items, tag the items
> with attribute types, reorganise or remove items, and hand off to linking metrics.

## When to Use

- "Set up GRI 2024 in Capstone"
- "Add the CDP climate questions as a framework"
- "We need a framework for our internal safety standard"
- "Tag every GRI disclosure with a reporting priority"
- "Move the water disclosures under Environment" / "Remove the old SASB framework"

## Required Context

Before starting, Claude should know:
- [ ] The framework's name and its structure (sections and items, usually from the standard's table of contents)
- [ ] Any attributes to tag items with (for example Reporting Priority: Critical, High, Medium, Low)
- [ ] Whether this is a new framework or a change to an existing one

**If missing:** Claude asks for the standard (or a list of its sections) before creating anything.

---

## Step-by-Step

### Step 1: Check What Exists

**Purpose:** Avoid a second copy of a framework, and find the paths to build under.

**Command:**
```bash
cap masterdata frameworks list --json | jq '.data[] | {id, name, path}'
cap masterdata framework-attribute-types list --json
```

A framework item's `path` is its ancestors' names and its own, joined with `->` (for example `GRI->GRI 303->303-3`).
Names must be unique under one parent.

---

### Step 2: Create Attribute Types (Optional)

**Purpose:** Attribute types tag framework items so widgets and spreadsheet templates can pick metrics by them. Create
them before the items, so the items can carry their values.

**Command:**
```bash
cat <<'EOF' | cap masterdata framework-attribute-types create --json
{ "name": "Reporting Priority",
  "values": [{ "name": "Critical" }, { "name": "High" }, { "name": "Medium" }, { "name": "Low" }] }
EOF
```

`create` needs at least one value. Note the new type's `id`; `get <id> --json` lists its values with their ids under
`values`.

---

### Step 3: Create the Items

**Purpose:** Build the tree. For a handful of items, create them one at a time; for a whole standard, use Excel
(Step 4).

**One item at a time**, top-level item first, then each child with its parent's `id` and full `path`:

```bash
cat <<'EOF' | cap masterdata frameworks create --json
{ "name": "GRI 2024", "description": "GRI Standards, 2024 edition", "path": "GRI 2024" }
EOF

cat <<'EOF' | cap masterdata frameworks create --json
{ "name": "GRI 303", "description": "Water and Effluents", "path": "GRI 2024->GRI 303",
  "parent": { "id": "<gri-2024-id>" },
  "attributeValues": [{ "attributeTypeId": "<reporting-priority-id>", "selectedValues": [{ "id": "<critical-value-id>" }] }] }
EOF
```

- `icon` and `backgroundColor` (a hex colour such as `#2E7D32`) are optional.
- `attributeValues` is optional; see [Clearing A Tree-Node Attribute](../../reference/commands.md#clearing-a-tree-node-attribute)
  for how values are kept and cleared on save.
- To change an item later, read it, edit the file and save it: `get --json` prints every field `save` takes,
  `parent` included. `save` replaces the whole item, so a hand-built body without `parent` moves it to the top level
  and one without `icon`, `backgroundColor` or `image` clears them.

```bash
cap masterdata frameworks get <gri-303-id> --json | jq '.description = "Water and Effluents 2018"' > gri-303.json
cap masterdata frameworks save --file gri-303.json --json
```

---

### Step 4: Create or Update Many Items with Excel

**Purpose:** Load a whole standard, or change many items at once.

**Command:**
```bash
cap masterdata frameworks download-excel -o Frameworks.xlsx
```

The download is the current tree, one row per item: `Name`, `Path`, `Parent Path`, `Description`,
`Background Colour`, `Icon`, one column per attribute type, then `ImageType`, `ImageFileName`, `ImageData`. Add a row
per new item (Name, Path and Parent Path are required; Parent Path is empty for a top-level item), and change cells
to update items. Then upload:

```bash
cap masterdata frameworks upload-excel Frameworks.xlsx --json
```

- The upload runs in the background. The command waits for it and prints the result; if it stops waiting
  (`--timeout-seconds`), check later with `cap masterdata frameworks upload-status <upload-id> --json`.
- **An upload only adds and updates.** Deleting a row from the workbook does not delete the item: use Step 6.
- Rows with errors are reported with their row and column; the other rows still save. An attribute cell with a value
  the type doesn't have is an error, and the row keeps its stored value.
- An image too large for one cell is left out of the download; uploading that row with its `ImageFileName` keeps the
  stored image.

---

### Step 5: Reorganise (Optional)

**Purpose:** Move items, each with everything under it, under a new parent or to the top level.

**Command:**
```bash
cap masterdata frameworks move --ids <id>,<id> --parent <new-parent-id> --json
cap masterdata frameworks move --ids <id> --top-level --json
```

All the items move, or none. A move is refused when an item would land under itself or one of its own items, or when
the new parent already has an item with that name. Metric links, narrative links and attribute values stay with the
items.

---

### Step 6: Remove Items (Optional)

**Purpose:** Delete an item and everything under it.

**Confirm with the user first:** "Deleting <item> also deletes every item under it. Proceed?"

**Command:**
```bash
cap masterdata frameworks delete <id> --json
```

- One item per call; its whole branch goes with it.
- The delete is refused while anything uses an item in the branch: a linked input, calculation or narrative, a capture
  or report template that lists it or picks it as its default, or a widget that filters on it. Nothing is deleted, and
  the CLI prints every use under `uses:`. Unlink or change those first, then delete again.
- An id that doesn't exist still reports success (`Deleted framework with ID: …`), so check with `list` that the id
  was the one you meant.

---

### Step 7: Check the Result and Link Metrics

**Purpose:** Confirm the tree, then give it its metrics.

**Command:**
```bash
cap masterdata frameworks list --json | jq '.data[] | select(.path == "GRI 2024" or (.path | startswith("GRI 2024->"))) | {id, path}'
cap masterdata frameworks get <id> --json
```

Next, link inputs and calculations to the items with the
[Map Metrics to Frameworks](./map-metrics-to-frameworks.md) recipe.

---

## Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| A save or move is refused with a duplicate path | The parent already has an item with that name | Rename the item or pick another parent |
| A move is refused: an item cannot be moved under itself | The new parent is the item or one of its own items | Pick a parent outside the branch |
| A delete is refused with `uses:` | Something still uses an item in the branch | Unlink or change each listed use, then delete again |
| `uploadErrors` with an invalid parent path | Parent Path names no item in the workspace or the file | Add the parent row, or fix the path |
| An attribute type create is refused | No values given | Add at least one value |

## Related

- [Map Metrics to Frameworks](./map-metrics-to-frameworks.md): link metrics to the items
- [Export to Excel](./export-to-excel.md): the general download, edit and upload steps
- [Commands reference](../../reference/commands.md): every `masterdata frameworks` option
