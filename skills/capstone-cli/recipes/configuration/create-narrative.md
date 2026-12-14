# Recipe: Create Narrative

> Set up a narrative (a text disclosure written once per site and period), check it with `lint` before it is saved,
> and optionally have a database feed or an AI summary write its text.

## When to Use

- "Add a narrative for water commentary"
- "We need a quarterly key-messages disclosure at every site"
- "Have the AI write a group summary from the site commentary"
- "Import our incident notes from the database as a narrative"

For numbers, use [Create Metric](create-metric.md). To write narrative values, use `cap data narrative-values`
([Enter Data](../data-management/enter-data.md)).

## Required Context

- [ ] Authenticated session (`cap auth login`) or `CAPSTONE_API_KEY`
- [ ] The narrative's name and what people should write about
- [ ] Its discipline and capture interval
- [ ] What parent sites and longer or shorter periods should show (Step 1 explains the choices)
- [ ] Optional: a SQL Server or PostgreSQL data source for a feed, or the narrative an AI summary should read

**If missing:** ask in Step 1.

---

## Step-by-Step

### Step 1: Clarify the narrative

**Ask if not provided:**
- "What should it be called, and what should people write about?" The name is the unique key widget text refers to
  (`{Narrative Name}`), so it can't contain `{` or `}`. A shorter display name goes in `friendlyName`.
- "How often is it written?" One of the workspace's intervals: Day 0, Week 1, Month 2, Quarter 3, Year 4.
- "Must every site write it, and does it need validation?" (`requireDataCapture`, `requireValidation`)
- "What should a parent site show?" (`orgRollUpMethod`) None 0: only its own text. Roll Down 1: a site without text
  shows the nearest site above it that has text. Compile 2: its own text, then every site below it, each under its path.
- "What should a shorter period show?" (`finerPeriodMethod`) None 0, or Inherit 1: the text of the capture period it
  falls in.
- "What should a longer period show?" (`coarserPeriodMethod`) None 0, Latest 1: the latest capture period with text,
  or Compile 2: each capture period's text under its name.
- "Is the text typed, imported from a database, or written by the AI from another narrative?" A narrative has data
  feeds or an AI summary, not both.

If the user has no preference, use None, Inherit and Latest.

---

### Step 2: Look up the ids

```bash
cap masterdata disciplines list --json
cap model narratives list --json        # names already taken, and the narrative an AI summary would read
```

For a feed, also:

```bash
cap masterdata data-sources list --json   # a SQL Server or PostgreSQL source
cap masterdata org-nodes list --json      # sites, if the feed writes only some of them
```

---

### Step 3: Write the payload and lint it

Write the full definition to a file. `lint` checks the same rules as `save`, so it needs all three reporting settings
(`create` would fill them in, `lint` doesn't):

```bash
cat > narrative.json <<'EOF'
{
  "name": "Water | Commentary",
  "friendlyName": "Water commentary",
  "description": "What changed in water use this quarter, and why.",
  "reference": "",
  "discipline": { "id": "<discipline-id>" },
  "captureInterval": { "id": 3, "name": "Quarter" },
  "requireDataCapture": true,
  "requireValidation": true,
  "orgRollUpMethod": { "id": 2, "name": "Compile" },
  "finerPeriodMethod": { "id": 1, "name": "Inherit" },
  "coarserPeriodMethod": { "id": 1, "name": "Latest" },
  "frameworkNodes": [],
  "attributeValues": [],
  "metricIds": []
}
EOF
cap model narratives lint --file narrative.json
```

Errors are what `save` would refuse (exit code 2); fix them and lint again. Warnings never block a save. Every field is
described in the [model building reference](../../reference/model-building.md#create-narrative-definition).

---

### Step 4: Create it

```bash
cap model narratives create --file narrative.json --json
```

Note the `id` it returns. `create` lints first and prints any warnings.

`create` sends no id, so a name another narrative already has, letter for letter, **updates that narrative** instead
of being refused (a variant in case or spacing is refused as taken). Check the name against `model narratives list`
(Step 2) before creating.

---

### Step 5 (optional): Add a data feed or an AI summary

Both are edits of the saved narrative: get it, add the source, lint, save.

```bash
cap model narratives get <narrative-id> --json > narrative-saved.json
```

**A data feed** (the source must be SQL Server or PostgreSQL; see [Set Up Data Source](set-up-data-source.md)). Add to
the narrative in `narrative-saved.json`:

```json
"narrativeDataFeeds": [
  {
    "name": "Water notes",
    "dataSource": { "id": "<data-source-id>" },
    "dataSourceInstruction": "<query returning OrgNodeId, TimePeriod, Text>",
    "orgNodeOverrides": []
  }
]
```

An empty `orgNodeOverrides` feeds every site. Text arrives on the next read (every 15 minutes, or at the feed's or its source's scheduled times; see the feed `schedule` in the [model building reference](../../reference/model-building.md#narrative-data-feeds)) in the default language.
The query columns and feed rules are in the
[model building reference](../../reference/model-building.md#narrative-data-feeds).

**An AI summary** (AI must be on for the workspace; see [Configure a Tenant's AI](configure-ai.md)). Add:

```json
"summarisedNarrative": { "id": "<narrative-it-reads-id>" },
"narrativeAiPrompts": [
  { "name": "Board tone", "prompt": "Summarise for the board. Lead with risks, then progress." }
]
```

The summary narrative must be captured as often as, or less often than, the narrative it reads. About two minutes
after that narrative's text changes, the AI writes this narrative's values, marked "Generated by AI". Prompt rules are
in the [model building reference](../../reference/model-building.md#narrative-ai-prompts).

Then lint and save:

```bash
cap model narratives lint --file narrative-saved.json
cap model narratives save --file narrative-saved.json --json
```

---

### Step 6: Verify

```bash
cap model narratives lint --id <narrative-id>      # the stored narrative passes every rule
cap model narratives get <narrative-id>            # settings, feeds, AI summary
cap model narratives list --json                   # it is listed
cap model narratives ai-status <narrative-id>      # AI summary only: current, waiting, failed, paused
```

To see text, write it ([Capture Narrative Text](../data-management/capture-narrative-text.md)) or wait for the feed or
the AI, then `cap data narrative-values list`.

---

### Step 7: Remove a test narrative

Delete a summary narrative before the narrative it reads. Anything still in use (a template, a dashboard, or an AI
summary that reads it) is kept, and `delete-preview` lists the uses.

```bash
cap model narratives delete-preview --ids <narrative-id> --json
cap model narratives delete <narrative-id>
```

---

## Notes

- Changing the capture interval later deletes the narrative's values, locked and approved ones included. `lint` warns
  with the counts first.
- Start every save file from `get --json`: a missing field keeps some settings and clears others (the AI summary and
  friendly name are cleared). Each field's rule is in the
  [model building reference](../../reference/model-building.md#create-narrative-definition).
- Many narratives at once: `cap model narratives download-excel`, edit, `upload-excel`
  ([Export to Excel](export-to-excel.md)).

## Related Recipes

- [Create Metric](create-metric.md)
- [Set Up Data Source](set-up-data-source.md)
- [Configure a Tenant's AI](configure-ai.md)
- [Generate Narrative](../reporting/generate-narrative.md) (an AI write-up of dashboard figures, not a narrative definition)
