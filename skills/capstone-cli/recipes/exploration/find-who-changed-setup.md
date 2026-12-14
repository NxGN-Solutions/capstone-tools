# Recipe: Find Who Changed a Setup Item

> Find who changed an input, calculation, site, template, user or other setup item, when, how, and what it was before.

## When to Use

- "Who changed the formula of this calculation?"
- "What did this input's bands look like last week?"
- "What has Jane changed this month?"
- "Which templates were deleted in November?"

This is for setup (configuration). Changes to captured values (who entered, approved, rejected, locked or changed
a number or a narrative) are in the Data Change Log: `cap data changes list`, see
[Review Data Changes](../reporting/review-data-changes.md). One value's own history is also on the value:
`cap data input-values history --metric <id> --org-node <id> --data-interval <interval> --start-date <date>` for a
number, `cap data narrative-values history <value-id>` for a narrative.

## Required Context

Before starting, Claude needs at least one of:
- [ ] **The item** — its name, so you can find its id
- [ ] **The person** — their email, their id, or their current name
- [ ] **The kind of item and a date range** — for example templates in November

## What a row is

Each row is one changed field, with its value before and after. Creating or deleting a whole item is one row with no
field. Adding or removing a part of an item (a band, a widget, a data feed, a site override, an excluded site) is a
row on that item. A Created row lists no starting values. Names are as they were when the change was made, so an
item renamed since still shows its older rows. Rows are never edited and are kept for as long as the workspace
exists. History starts from the day configuration history was switched on: an older item has no Created row.

A `User` item records the person's access only (workspaces, roles, permissions, data and template access), named by
email. Their name, email, language and time zone are managed at sign-in and are not recorded. Changes from an
integration show `Integration` as the person.

`How` says how the change arrived: `Web`, `ExcelUpload` followed by the file name, `Cli`, `ApiKey`, or `Integration`
(`Integration Identity` for changes copied from the sign-in service). A tenant's AI key and the connection details of
data sources and data exports show only as `changed`; an API key's secret is never recorded.

Reading the history needs the Configuration History view permission (the Auditor and NxGN Admin roles have it).

---

## Step-by-Step

### Step 1: Find the item's id (when you start from an item)

The history filters by id, so a renamed item still matches its older rows. Find the id with the item's own list
command, for example:

```bash
cap model metrics list --search "Water withdrawal" --json        # inputs and calculations
cap masterdata org-nodes list --json                              # sites
cap masterdata units list --json                                  # units of measure
cap templates widget-templates list --json                        # widget templates
```

### Step 2: List the item's changes

```bash
cap system configuration-history list --item <id>                # table, newest first
cap system configuration-history list --item <id> --json         # whole values; the table cuts Before and After at 40 characters
```

### Step 3: Or list one person's changes

```bash
cap system configuration-history list --user "Jane Smith" --since 2026-11-01
cap system configuration-history list --user jane@example.com --json
```

A name matches the person's current name, not an older one an old row may show; the email or id always works. A
name two people share is refused with both ids; run it again with the email or the id. A person with no recorded
changes is refused too.

### Step 4: Or list one kind of item over a date range

```bash
cap system configuration-history list --type DashboardTemplate --since 2026-11-01 --until 2026-11-30
```

`--since` and `--until` are UTC days, both included. `--type` takes `Input`, `Calculation`, `OrgNode`,
`DisciplineNode`, `FrameworkNode`, `SpreadsheetCaptureTemplate`, `SpreadsheetReportTemplate`, `WidgetTemplate`,
`DashboardTemplate`, `Narrative`, `AttributeType`, `UnitOfMeasure`, `OrgNodeTemplate`, `NotificationRule`,
`NotificationTemplate`, `User`, `Role`, `TenantSettings`, `DataSource`, `ApiKey`, `DataExport` or `Translation`.
Filters combine: `--type Input --user jane@example.com --since 2026-11-01`.

### Step 5: Read the rows

With `--json`, `data` holds the rows and `pagination.total` the number of matches. Each row has `changedDate` (UTC),
`changedByName`, `itemType.name`, `itemId`, `itemName`, `action.name` (`Created`, `Changed` or `Deleted`),
`fieldLabel`, `before`, `after`, `source.name` and `sourceName`.

To see what an item looked like at a moment, start from its current state (its own `get` command), take its rows
newest first and put back `before` on each field changed after that moment. A field never changed since the item was
created has no row; its current value is the one it had. This gives a reading, not a restore: `before` and `after` are
display text (references are names, not ids), a secret shows only `changed`, and a part added or removed (a band, a
widget) is one row naming the part, not its values.

### Step 6: Page through a long history

```bash
cap system configuration-history list --type Input --limit 500 --json
cap system configuration-history list --type Input --limit 500 --offset 500 --json
```

The default page is 100 rows; `--limit` takes up to 1000.

To keep every matching row in one spreadsheet instead, download it with the same filters (up to 100,000 changes):

```bash
cap system configuration-history download-excel --type Input -o input-changes.xlsx
```

---

## Example Interaction

**User:** Who changed the Water withdrawal input, and what did they change?

**Claude:**
1. `cap model metrics list --search "Water withdrawal" --json` → one input, id `3f6c…`.
2. `cap system configuration-history list --item 3f6c… --json` → 3 rows.
3. Answer: "Jane Smith changed it twice on 26 Nov through the web: the unit from m³ to ML, and band 2's upper limit
   from 500 to 450. It was created on 12 Oct by an Excel upload (`model.xlsx`)."
