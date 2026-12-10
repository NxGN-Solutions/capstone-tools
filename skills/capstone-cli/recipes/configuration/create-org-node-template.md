# Recipe: Create an Org Node Template

> Build another org structure from the physical one: pick org nodes by their attribute values, group them by
> attribute types, and let reports, dashboards and table widgets show values on it.
>
> **MCP:** there is no org node template tool. MCP reads values on a template's structure through the
> `orgNodeTemplateKey` parameter of `data_computedValues_list`, `data_computedValues_query`,
> `reporting_dashboards_getData` and `apps_dashboard_render`.

## When to Use

- "Show our sites by commodity instead of by region"
- "A view of only the owner-operated sites, grouped by region type"
- "Give the commodity view a group total at the top"
- "Change the commodity view to show only the groups"

## Required Context

Before starting, know:

- [ ] Which org nodes belong in the view (the filter), as attribute types and values. Create missing attribute types
  and tag the org nodes first: [Build an Org Structure](./build-org-structure.md).
- [ ] How to group them, top level first.
- [ ] Whether viewers need the org nodes under each group or only the groups.
- [ ] Permissions: `Templates.Manage` to create and save, `Templates.Delete` to delete.

**If missing:** list the attribute types (Step 1) and ask which ones define the view.

---

## Step-by-Step

### Step 1: Find the attribute types and value ids

```bash
export CAPSTONE_API_URL=<api url>
cap masterdata org-node-attribute-types list --json \
  | jq '.data[] | {id, name, values: [.valueDetails[] | {id, name}]}'
```

Filters need value **ids** (`valueDetails[].id`), not only names.

### Step 2: Start from the sample

```bash
cap templates org-node-templates sample --json | jq '.payload' > template.json
cap templates org-node-templates schema --json | jq '.fieldLookups'   # the three visibility modes
```

Edit `template.json`:

- `name` and `description`.
- `orgNodeTemplateGroupings`: one entry per attribute type to group by, `sortOrder` 1 at the top. A new template and
  its groupings need no `id`.
- `orgNodeTemplateFilters`: per attribute type, its `id` and the `selectedValues` ids an org node must carry. Remove
  the entry to keep every org node.
- `visibilityMode`: `{ "id": 0 }` the groups with every org node below them; `1` only the groups (needs a grouping);
  `2` like 0, but a nested group's org nodes sit below the group they belong to.

Example, sites grouped by Commodity, South African sites only:

```json
{
  "name": "By Commodity",
  "description": "South African sites by commodity",
  "orgNodeTemplateType": { "id": 0 },
  "visibilityMode": { "id": 0 },
  "translatedNames": [],
  "translatedDescriptions": [],
  "orgNodeTemplateGroupings": [
    { "orgNodeAttributeType": { "id": "<Commodity type id>" }, "sortOrder": 1 }
  ],
  "orgNodeTemplateFilters": [
    { "id": "<Country type id>", "selectedValues": [ { "id": "<South Africa value id>" } ] }
  ]
}
```

### Step 3: Lint

```bash
cap templates org-node-templates lint --file template.json --json | jq '{errors, warnings}'
```

Errors are what save would refuse: `NameNotUnique` (another template has the name), `InvalidFilterValue` (a value id
that is not a value of its type), and validation errors (name, Grouping Nodes Only without a grouping).

The warning `RollDownBlankOnUnanchoredGroups` means the top-level groups have no physical org node above them, so Roll
Down inputs (targets, factors, limits) and the ratios and bands that use them are blank on those groups. Totals still
add up. If the groups need those values, see Step 6.

### Step 4: Create

```bash
cap templates org-node-templates create --file template.json --json
```

Create lints first. The result carries the new `id`. The template's org nodes are built straight away.

### Step 5: Check the tree

```bash
cap masterdata org-nodes list --template <template-id> --json | jq '.data[] | {name, path}'
```

Group nodes are named after the attribute values; org nodes without a value go into `Unknown`. Values show on the
structure through a report template that opens on it or lets viewers switch to it:

```bash
cap reporting computed-values list --template <report-template-id> --org-node-template <template-id> \
  --data-interval month --periods "Jan 2026" --json
```

There is no preview of an unsaved template in the CLI: create it, check it, and change it with Step 7.

### Step 6: Give the groups a total (optional)

A template's top level is its first grouping, so a one-attribute view (Coal, Manganese) has no overall total, and
Roll Down values are blank on the groups. To put the groups under the root org node:

1. Create an attribute type with one value named exactly like the root org node (for example *Reporting Group* with
   the value `Mining Group`) and set it on the root, so every org node inherits it.
2. Group by it first (`sortOrder` 1) and by the pivot attribute second (`sortOrder` 2).
3. Set `"visibilityMode": { "id": 2 }`.

Lint again: the warning is gone, and `org-nodes list --template` shows `Mining Group->Coal->...`.

### Step 7: Change or remove it later

```bash
cap templates org-node-templates get <id> --output-version 2 --json > template.json   # edit, then:
cap templates org-node-templates lint --file template.json --json
cap templates org-node-templates save --file template.json
cap templates org-node-templates delete <id>
```

Use `--output-version 2`: plain `get --json` is a short summary that save cannot use. Save rebuilds the template's org
nodes; ones the new rule still produces keep their values, and ones it no longer produces are removed with the setup
made on them (overrides, exclusions, default sites).

Delete is refused (409) while a report, dashboard or table widget template uses the structure, or anything is set up
on one of its org nodes; the error lists every use. A delete that succeeds removes the template's org nodes and the
values calculated on them. The physical org nodes are not touched.

---

## Common Problems

| Symptom | Cause | Fix |
|---|---|---|
| `InvalidFilterValue` | A value name or a value of another type in `selectedValues` | Use `valueDetails[].id` from Step 1 |
| `Grouping Nodes Only requires at least one grouping.` | Visibility mode 1 with no grouping | Add a grouping, or use mode 0 |
| 409 `Org node template already exists.` | A new template with a taken name | Pick another name, or `get` the existing one and `save` it |
| The root repeats under every group (`Coal->Mining Group->...`) | Mode 0 with groups that have no org node of their name | Step 6 |
| Targets blank on the groups | `RollDownBlankOnUnanchoredGroups` | Step 6 |
| Many org nodes under `Unknown` | They have no value for the grouping attribute, on themselves or above | Set the value on them or on a parent |
| A reporting-only user cannot list templates | `list` needs `Templates.View` | Read the structure ids from the report template: `cap templates report-templates get <id> --json` |

## Related

- [Build an Org Structure](./build-org-structure.md): attribute types and org nodes.
- [Create a Capture or Report Template](./create-capture-or-report-template.md): reports that open on a structure.
- [Commands](../../reference/commands.md#get-schema-and-sample-for-org-node-templates): payload fields, lint codes and
  permissions.
