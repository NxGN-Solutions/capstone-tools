# Recipe: Set Up Data Source

> Create a data source and point input data feeds at it, so Capstone imports values on a schedule.

## When to Use

- "Connect to our SQL database for automated data"
- "Import readings from our plant database"
- "Pull figures from Xero or Sage Payroll"
- "How do I automate data collection?"
- "Configure a data source for [system name]"

## Required Context

Before starting, Claude should know:
- [ ] What system the data comes from (SQL Server, PostgreSQL, Xero, Sage Payroll)
- [ ] Its connection details (for a database, a connection string; for Sage Payroll, the URL and credentials)
- [ ] Which inputs will receive data from this source

**If missing:** Claude will ask clarifying questions in Step 1.

Connection details hold credentials. Never print them in chat, logs or files you share; read them from a file or an
environment variable the user controls.

---

## Step-by-Step

### Step 1: Determine the Data Source Type

**Purpose:** Pick the type. A save sends the type as its number.

| Id | Type | Imports data? | Connection details |
|----|------|---------------|--------------------|
| 0 | Manual | No: values are captured by people | None |
| 1 | SQL Server | Yes, every 15 minutes | A SQL Server connection string |
| 5 | PostgreSQL | Yes, every 20 minutes | A PostgreSQL connection string; with no password, Azure Managed Identity is used |
| 2 | Xero | Yes, every 2 hours | None from the CLI: the Xero sign-in is made in the web app |
| 7 | Sage Payroll | Yes, every 2 hours | JSON: `Url`, `Username`, `Password`, `ApiKey` (see Step 3) |
| 3 | REST | No: can be saved, but no feed runs | — |
| 4 | MQTT | No: MQTT is a data export target, not an import source | — |
| 6 | Sage | No: can be saved, but no feed runs | — |

Only SQL Server and PostgreSQL sources can feed narratives (text); every importing type can feed inputs.

**Ask if not provided:**
- "What system are you connecting to?"
- "How does it expose data? (database, accounting system, payroll system)"

---

### Step 2: Check Existing Data Sources

**Purpose:** See what's already configured and avoid duplicates.

```bash
cap masterdata data-sources list --json
```

Each row has `id`, `name` and `dataSourceTypeName` (for example `Manual`, `SQLServer`, `SagePayroll`). The list
returns every source; `--search`, `--limit` and `--offset` are not applied yet.

**Present to user:**
```
Existing data sources:
1. Manual Capture (Manual — used for human data entry)
2. Plant Historian (SQLServer — meter readings)

Does your new source overlap with any of these?
```

A create whose name matches an existing source updates that source instead of adding a second one, so pick a new
name for a new source. That update also skips the type checks (narrative feeds, Manual start and stop): to change an
existing source's type, `save` it with its `id` (see "Update a Data Source").

---

### Step 3: Gather Connection Details

**SQL Server and PostgreSQL:** the connection string the import service will use, for a read-only account
(for example `Server=db.example.com;Database=erp;User Id=reader;Password=…` or
`Host=db.example.com;Database=erp;Username=reader;Password=…`). The import service must be able to reach the server.

**Sage Payroll:** a JSON block, as a string. The names are case-sensitive:

```json
{ "Url": "https://<sage address>/", "Username": "<user>", "Password": "<password>", "ApiKey": "<api key>" }
```

Optional: `IntegrateOrgStructure` (default `true`, also imports the company, branch, department and employee structure
as sites, with employee details as site attributes) and `DataDelayDays` (default 6, days after a period ends before it is imported).

**Xero:** nothing. Create the source (Step 4), then ask the user to open it in the web app and choose
**Authorize Xero**; only master data managers can connect. The CLI cannot make or change a Xero connection, and a save
from the CLI keeps the stored one.

---

### Step 4: Create the Data Source

The user puts the connection details in a file they control (here `plant.conn`); `jq --rawfile` reads it, so the
password never appears in the command or in chat:

```bash
jq -n --rawfile conn plant.conn \
  '{ name: "Plant Historian", description: "Daily meter readings from the plant historian database",
     dataSourceType: { id: 1 }, connectionDetails: ($conn | rtrimstr("\n")) }' \
  | cap masterdata data-sources create --json
```

For Sage Payroll the file holds the JSON block from Step 3; for Manual or Xero leave `connectionDetails` out.

**What to look for:**
- Success response: `{ "success": true, "id": "<new-id>" }`. Record the id for Step 5.
- `dataSourceType` is required and must be one of the ids in Step 1; without it the save is refused with
  `Data source type is required` (or `Data source type does not exist` for an unknown id).
- Capstone does not test the connection when it saves. The first import shows whether it works (Step 7).

**Optional: read on a schedule (SQL Server and PostgreSQL).** Without a schedule the source is read on the fixed
interval in Step 1. To read it at set times instead, add `schedule` to the JSON. Use either a CRON, for example
every day at 06:45 and 17:45:

```json
"schedule": { "cronExpression": "0 45 6,17 * * ?", "timeZoneId": "Africa/Johannesburg" }
```

or days around the end of each month, quarter or year (`timePeriodType` id 2 Month, 3 Quarter, 4 Year; offsets are
days from the last day, so `-3` is three days before and `0` the last day):

```json
"schedule": { "periodEndOffsetDays": [-3, 0], "fireTime": "07:30",
              "timePeriodType": { "id": 2 }, "timeZoneId": "Africa/Johannesburg" }
```

A time zone is required. A five-field CRON (`45 6 * * *`) is accepted and stored in the six-field form. A save with
a wrong schedule is refused with the field and the reason. A save without `schedule` removes a stored one, so start
an update from `get --json`, which includes it. Other types ignore `schedule`.

---

### Step 5: Add a Data Feed to an Input

**Purpose:** Tell an input what to read from the source.

A save sends the input's **whole** `inputDataFeeds` list: a feed left out is removed. Start from the stored input and
add the feed:

```bash
cap model inputs get <input-id> --json \
  | jq '.input | .inputDataFeeds += [{
      "name": "Plant Historian Feed",
      "dataSource": { "id": "<data-source-id>" },
      "dataSourceInstruction": "<instruction>",
      "orgNodeOverrides": []
    }]' \
  | cap model inputs save --json
```

**Key fields:**
- `dataSource.id` — the source from Step 4
- `schedule` — optional, SQL Server and PostgreSQL only: the feed's own read times, the same object as the source's
  `schedule` in Step 4. Without it the feed reads when its source does; keep it when you round-trip the input. See the
  feed `schedule` in the [model building reference](../../reference/model-building.md).
- `orgNodeOverrides` — the sites this feed writes, as `[{ "id": "<site-id>" }, …]`; empty means every site. It
  narrows where the feed writes; it does not give a site its own instruction.
- `dataSourceInstruction` — what to read. Its shape depends on the source type:

**SQL Server and PostgreSQL:** a query that returns `OrgNodeId`, `TimePeriod` and `Value`, one row per site and period.
Capstone puts a set of rows named `context` in front of the query, one per site and period being imported, with
`OrgNodeId`, `OrgNodeName`, `OrgNodePath`, `TimePeriod`, `StartInclusive` and `EndExclusive`. Join to it:

```sql
SELECT c.OrgNodeId, c.TimePeriod, u.kWhConsumed AS Value
FROM context c
INNER JOIN UtilityReadings u
    ON u.SiteCode = c.OrgNodeName
    AND u.ReadingDate >= c.StartInclusive
    AND u.ReadingDate < c.EndExclusive
```

**Xero:** a JSON instruction. `SourceType` is `Report`, `Invoices` or `InvoiceLines`; for `Report`, `ReportId` is one
of `BalanceSheet`, `BankSummary`, `BudgetSummary`, `ExecutiveSummary`, `ProfitAndLoss`, `TrialBalance`, and
`FieldName` is the report row label exactly as Xero shows it. For `Invoices`, `FieldName` is the contact name.

```json
{ "SourceType": "Report", "ReportId": "ProfitAndLoss", "FieldName": "Total Income" }
```

A report value goes to every site in `orgNodeOverrides`, or to the top-level sites when it is empty.

**Sage Payroll:** a JSON instruction with `SourceType` `GenericGet`, the Sage `ReportId`, the `FieldName` to read,
`Method` `Sum` (default), `Count` or `Exists`, and optional `Filters` (`[{ "FilterField": "…", "FilterValue": "…" }]`) with
`FilterMethod` `OR` (default) or `AND`. `FieldName` must hold a number, also for `Count` and `Exists`; a feed whose
field is not numeric imports nothing. Each row goes to the site named after its employee.

```json
{ "SourceType": "GenericGet", "ReportId": "EMPEQUITYINFO", "FieldName": "<numeric field>", "Method": "Count" }
```

A SQL Server or PostgreSQL source can also feed narrative text: set `narrativeDataFeeds` on the narrative with
`cap model narratives save`. The query returns `OrgNodeId`, `TimePeriod` and `Text`, and a narrative can have only one
feed per data source (see the [Create Narrative recipe](create-narrative.md)).

---

### Step 6: Verify Configuration

```bash
# The data source. With Master Data manage rights it shows the connection details: do not echo them to the user.
# Without them, connectionDetails is empty and hasConnectionDetails says whether one is stored.
cap masterdata data-sources get <data-source-id> --json

# The input lists the new feed, and its other feeds are still there
cap model inputs get <input-id> --json
```

Values arrive at the source's first read: within about a minute of saving a source on the fixed interval, or at
the next time on its schedule (Step 4). Check them with
`cap data input-values list --template <id> --data-interval <interval> --periods "<period>" --json`. No values after
the run usually means the connection details, the network path or the instruction is wrong.

**Present confirmation:**
```
Data source configured!

Data Source: Plant Historian (SQL Server)
Feeds:
- Electricity Consumption → kWh readings query

Values arrive at the first read: within a minute, or at the next scheduled time.
```

---

### Step 7: Check the First Import Ran

A source on the fixed interval is first read within about a minute of saving; a scheduled source at its next
scheduled time. Wait for that read before checking.

```bash
cap data integration status                                   # the source's state: Ok, Failed, Overdue or NotRunYet
cap data integration log --failed --source "Plant Historian"  # why a run failed, newest attempt first
```

- `NotRunYet` means the first poll has not run; `Overdue` means a feed on the fixed interval has not been read for twice that interval,
  or a scheduled feed missed a read by an hour (the status names the feed and the time it missed).
- A `Failed` state names the source only; `log --failed` shows the message the import service reported. The log needs
  System view.

---

## Example Interaction

**User:** "I want to connect our ERP database to pull monthly financial data"

**Claude:** I'll set up a SQL Server data source. Let me first check what exists.

```bash
cap masterdata data-sources list --json
```

No SQL Server source yet. Please put the read-only connection string in `erp.conn`; I'll read it from there so it
does not appear in our chat.

```bash
jq -n --rawfile conn erp.conn \
  '{ name: "ERP - Financial Data", description: "Monthly revenue and cost data",
     dataSourceType: { id: 1 }, connectionDetails: ($conn | rtrimstr("\n")) }' \
  | cap masterdata data-sources create --json
```

Data source created. Which inputs should read from it, and from which tables?

---

## Variations

### Update a Data Source

A save replaces the name, description, type and connection details, so send all of them. `get --json` prints the
source as `save` takes it, so edit its output. This changes the description and keeps everything else:

```bash
cap masterdata data-sources get <id> --json \
  | jq '.description = "<new description>"' \
  | cap masterdata data-sources save --json
```

To change the type, set `dataSourceType` to `{ "id": <n> }` with the new id from Step 1.

Changing a source from Manual to an importing type starts its feeds at the next run; changing it to Manual stops them.
A source that feeds narratives can only be SQL Server or PostgreSQL.

### Several Feeds on One Input

An input can have several feeds, for example an automated feed and a Manual Capture feed for corrections:

```json
"inputDataFeeds": [
  {
    "name": "Automated Feed",
    "dataSource": { "id": "<sql-source-id>" },
    "dataSourceInstruction": "<SQL query>",
    "orgNodeOverrides": []
  },
  {
    "name": "Manual Capture",
    "dataSource": { "id": "<manual-capture-id>" },
    "dataSourceInstruction": "",
    "orgNodeOverrides": []
  }
]
```

Keep each feed's stored `id` when you edit an existing list.

### Feed Only Some Sites

List the sites the feed writes. Every listed site gets the same instruction:

```json
"orgNodeOverrides": [ { "id": "<site-a-id>" }, { "id": "<site-b-id>" } ]
```

For a different query per site, add one feed per site.

### Delete a Data Source

```bash
cap masterdata data-sources delete <id> --json
```

The delete is refused while any input or narrative has a feed on the source; the error lists them. Remove those feeds
first (Step 5 round trip, without the feed), then delete.

### Bulk Setup via Excel

```bash
# Export current data sources to get the format
cap masterdata data-sources download-excel -o data-sources.xlsx

# Add rows (Name, Description, Data Source Type, Connection Details), then import. Write the type as the download
# does (SQLServer, PostgreSQL, SagePayroll, ...). An upload that changes a type does not start or stop feeds.
cap masterdata data-sources upload-excel data-sources.xlsx --json
```

The workbook holds connection details: store and share it as you would the credentials. Without Master Data manage
rights the download has no Connection Details column, and an upload without that column is refused, so such a file
never clears stored connections. An upload never changes a Xero connection.

---

## Related Recipes

- [Create Metric Wizard](./create-metric.md) — Create inputs that read from the data source ✅
- [Create Narrative](./create-narrative.md) — Narratives fed from a database ✅
- [Export to Excel](./export-to-excel.md) — Bulk manage data sources via Excel ✅
- [Discover Tenant Structure](../exploration/discover-tenant-structure.md) — See existing configuration ✅
