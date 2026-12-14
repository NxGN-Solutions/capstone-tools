# Recipe: Review Data Changes

> What changed last week at a site: who entered, changed, cleared, locked, approved or rejected which values, when,
> how, and the value before and after.

## When to Use

- "What changed last week at the Durban plant?"
- "Who changed the electricity figure for October, and from what?"
- "Which values came in through an Excel upload this month?"
- "What did Jane reject, and why?"
- "Was this period locked, and by whom?"

This is for captured values. Setup changes (a metric's formula, a template, a user's access) are in
[Find Who Changed a Setup Item](../exploration/find-who-changed-setup.md).

## Required Context

Before starting, Claude needs at least one of:
- [ ] **The site** — its name, so you can find its id
- [ ] **The metric or narrative** — its name, so you can find its id
- [ ] **The person** — their name, email or id
- [ ] **A date range** — the default is the last 30 days

## What a row is

The log has three views, as Data Management > Data Change Log shows them:

| View | Rows |
|------|------|
| `changes` (default) | Each value added, updated, cleared or submitted, and each data lock and unlock |
| `validation` | Each approval and rejection, with the level and how it was decided |
| `rejected` | Rejections only |

A row names the metric or narrative (`Deleted metric` when it no longer exists), the site, the period, how the change
arrived, the value before and after (a narrative's text, cut to 200 characters), the unit, who made it (`System` for
automatic changes, `AI` for an AI-written summary) and the value's validation status after it. A data lock row names the disciplines it covers in
place of a metric, and covers its sites and everything below them.

`How` is `CaptureSheet`, `ExcelUpload` (with the file name), `Cli`, `ApiKey`, `Import` (with the data source),
`ChangeRequest` (with its number), `DataLocks`, `AiSummary`, `SetupChange` (a value changed by saving a narrative's
setup) or `Unknown` (an older row that does not say).

You see the rows for the metrics and sites your data access lets you see. Reading the log needs the Data Capture or
Data Validation view permission.

---

## Step-by-Step

### Step 1: Find the site's id

The log filters by id, so a renamed site or metric still matches its older rows.

```bash
cap masterdata org-nodes list --json                              # sites
cap model metrics list --search "Electricity" --json              # inputs
cap model narratives list --json                                  # narratives
```

### Step 2: List last week's changes at the site

```bash
cap data changes list --site <site-id> --since 2026-11-30 --until 2026-12-06
```

`--since` and `--until` are UTC days, both included. Without `--since` the log reads the last 30 days.

The table shows When, Metric, Site, Period, How, Change, Before -> After, Unit, Who and Status after. A long text or
description is cut in the table; `--json` keeps descriptions and comments whole, while a narrative's `beforeText`
and `afterText` arrive as a 200-character preview. A decision row shows its comment (the reason) in Before -> After.
An input on a list unit shows each side as its entry and number, `Moderate (2) -> Major (3)`, named from today's
list; in `--json` its `beforeText` and `afterText` hold the entry names beside `previousValue` and `newValue`.

### Step 3: Narrow it down

```bash
cap data changes list --site <site-id> --how ExcelUpload                     # uploads only
cap data changes list --site <site-id> --change Cleared                      # values removed
cap data changes list --metric <metric-id> --site <site-id> --since 2026-01-01
cap data changes list --user jane@example.com --since 2026-11-01
```

`--user` takes the name the log shows, the user's email, or their id, and finds people with rows in the dates you
asked for. A name two people share is refused with both ids; run it again with the email or the id.

### Step 4: See the decisions

```bash
cap data changes list --view validation --site <site-id> --since 2026-11-30
cap data changes list --view rejected --user "Jane Smith"
cap data changes list --view validation --decision AutoValidated
```

`--decision` (`Approved`, `Rejected` or `AutoValidated`) and `--level <id>` work on the `validation` and `rejected`
views; `--how` and `--change` work on `changes`. The CLI refuses a filter the view would ignore. Validation level ids
are the `validationLevels` in `cap system tenants get <tenant> --json`.

### Step 5: Read the rows

With `--json`, `data` holds the rows and `pagination.total` the number of matches. Each row has `changedDate` (UTC),
`kind` (`0` input, `1` narrative, `2` data lock), `name`, `site`, `period`, `how.name`, `sourceName`,
`changeRequestNumber`, `change.name`, `previousValue`, `newValue`, `precision`, `unit`, `beforeText`, `afterText`,
`who`, `statusAfter.name`, `awaitingLevel`, `olderLine`, and on a decision `level`, `decision.name`,
`decidedVia.name` and `comment`. `beforeText` and `afterText` hold a narrative's text, or a list input's entry names for
`previousValue` and `newValue` (null for a number that is no entry). `olderLine` is `true` on a line recorded before the log kept how a change arrived:
its level, numbers and status after were not recorded, so read its `description`.

### Step 6: Page through a long log

```bash
cap data changes list --site <site-id> --limit 500 --json
cap data changes list --site <site-id> --limit 500 --offset 500 --json
```

The default page is 100 rows; `--limit` takes up to 1000.

---

## Example Interaction

**User:** What changed last week at the Durban plant?

**Claude:**
1. `cap masterdata org-nodes list --json` → Durban Plant, id `7b21…`.
2. `cap data changes list --site 7b21… --since 2026-11-30 --until 2026-12-06 --json` → 4 rows.
3. `cap data changes list --view validation --site 7b21… --since 2026-11-30 --until 2026-12-06 --json` → 1 row.
4. Answer: "Three values came in on 2 Dec through an Excel upload (`November.xlsx`): electricity went from 1,250 to
   1,300 kWh. Jane Smith cleared the diesel figure on 3 Dec, and November was locked on 5 Dec. Sipho rejected the
   water figure on 4 Dec at Level 1: 'Meter reading missing'."

## Related Recipes

- [Find Who Changed a Setup Item](../exploration/find-who-changed-setup.md) — setup, not values
- [Close a Reporting Period](../data-management/close-reporting-period.md) — data locks
- [Enter Data](../data-management/enter-data.md) — capture and validate values
