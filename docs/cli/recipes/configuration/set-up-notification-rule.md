# Recipe: Set Up a Notification Rule

> Make a reminder or alert email: pick the template it sends, write the rule, check it, create it, then confirm who it
> reaches and what it sent.
>
> **Reference:** [Notification Rules](../../reference/commands.md#notification-rules) has every field, the option ids,
> the lint codes, the Excel columns and the skip reasons.

## When to Use

- "Remind capturers before month end"
- "Email me a weekly summary of the values captured at Plant A"
- "Tell approvers when a change request is waiting for them"
- "Why did nobody get the reminder?"

## Required Context

Before starting, Claude should know:
- [ ] What should trigger the email: a schedule (a reminder) or something happening (an event)
- [ ] For an event: each time it happens, or a summary on a schedule
- [ ] When it sends: a weekday and time (cron), or days before or after each month, quarter or year end
- [ ] Which site and discipline it covers (optional; none means the whole workspace)
- [ ] The time zone the schedule is in

**If missing:** Claude will ask clarifying questions.

Creating and saving rules needs `MasterData.Manage`; reading, `lint` and `runs` need `MasterData.View`.

---

## Step-by-Step

### Step 1: Pick the Template

**Purpose:** The template is the email's text, and what it is **Written for** decides which rules can send it.

```bash
cap notifications templates list --json \
  | jq '.data[] | {id, name, writtenFor, isActive}'
```

| The rule | Needs a template written for | Seeded example |
|----------|------------------------------|----------------|
| Scheduled reminder | A digest (Pending capture, Pending validation, Pending change requests or Data feed changes digest) | `Data Capture Reminder` |
| Event Driven, each time | That event | `Input Value Captured` |
| Event Driven, summary | That event's summary | `Input Value Captured Summary` |

Pick a template with `isActive` true: the rule editor offers only those, and `lint` warns
(`TemplateUnavailable`) about an inactive one. Keep the id:

```bash
TEMPLATE_ID=$(cap notifications templates list --json \
  | jq -r '.data[] | select(.name == "Data Capture Reminder") | .id')
echo "$TEMPLATE_ID"
```

To change the wording first, see the Notification Templates section of the
[command reference](../../reference/commands.md#notification-templates).

---

### Step 2: Find the Scope (optional)

**Purpose:** Limit the rule to one site and discipline. Leave both out to cover the whole workspace.

```bash
cap masterdata org-nodes list --search "Plant A" --json | jq '.data[] | {id, path}'
cap masterdata disciplines list --json
```

A scheduled reminder checks only its own site and discipline, not the ones below them: make one rule per site, or
leave the scope out. An event rule also covers the sites below its site (its discipline only), and a Data Feed
Changes rule the sites and disciplines below.

---

### Step 3: Write the Rule

**Purpose:** The rule file. Every reference is an `id`; the option ids are in the
[Rule JSON table](../../reference/commands.md#rule-json).

A month-end capture reminder, three days before and on each month end at 09:00:

```bash
jq -n --arg template "$TEMPLATE_ID" '{
  name: "Month-end capture reminder",
  triggerType: { id: 1 },
  timePeriodType: { id: 2 },
  periodEndOffsetDays: [-3, 0],
  fireTime: "09:00",
  timeZoneId: "Africa/Johannesburg",
  template: { id: $template },
  channel: { id: 1 },
  priority: { id: 0 },
  isActive: true
}' > rule.json
```

To scope it, add `orgNode: { id: "<org node id>" }` and `disciplineNode: { id: "<discipline id>" }`.

For a weekly summary of captured values instead, every Monday at 08:00, take the `Input Value Captured Summary`
template's id in Step 1 and write (a schedule is cron or period ends, never both):

```bash
jq -n --arg template "$TEMPLATE_ID" '{
  name: "Weekly captured values",
  triggerType: { id: 2 },
  priority: { id: 1 },
  cronExpression: "0 8 * * 1",
  timeZoneId: "Africa/Johannesburg",
  template: { id: $template },
  channel: { id: 1 },
  isActive: true
}' > rule.json
```

**Remember:**
- `isActive` left out saves an **inactive** rule that sends nothing.
- `priority` (Send) is required on every rule, also on a Scheduled one.
- `channel` must be `1` (Email); the other channels save but every send fails.

---

### Step 4: Lint the Rule

**Purpose:** See every problem before saving, and when it will send.

```bash
cap notifications rules lint --file rule.json --json \
  | jq '{errors, warnings, nextRuns: .counts.nextRuns}'
```

**What to look for:**
- `errors` is empty (the command exits `0`). Each error has a `code`, a `field` and a `message`; fix the file and lint
  again. The codes are in the [lint table](../../reference/commands.md#lint-a-notification-rule).
- `nextRuns` lists the next five sends (`fireAtUtc`, and `periodName` for period-end rules). Check the dates are the
  ones the user expects. An event rule that sends each time has none.
- A `RuleInactive` warning means `isActive` is false.

---

### Step 5: Create the Rule

```bash
RULE_ID=$(cap notifications rules create --file rule.json --json | jq -r '.id')
cap notifications rules get "$RULE_ID"
```

**What to look for:** `Active: yes` and a `Next Fire (UTC)` matching the first of `nextRuns`. To change the rule later,
start from the stored copy so other-language names are kept:

```bash
cap notifications rules get "$RULE_ID" --json | jq '.notificationRule' > rule.json
# edit rule.json (for example "isActive": false), then:
cap notifications rules lint --file rule.json
cap notifications rules save --file rule.json
```

---

### Step 6: Check Who It Reaches

```bash
cap notifications rules recipients "$RULE_ID"
```

This lists everyone granted on the rule's site and discipline for the template's notification type, with why
(`Access`). It is who **can** get the rule, not who each send mails: a reminder mails only the people among them with
pending work they can act on. Names and emails need `MasterData.Manage`; with `MasterData.View` you get the count.

---

### Step 7: After It Sends: Runs and Delivery Log

```bash
cap notifications rules runs "$RULE_ID" --limit 5
cap notifications delivery-log list --rule "$RULE_ID" --since 2026-12-01
```

**What to look for:**
- `runs`: `Result` is Dispatched, Skipped or Error; `Recipients` is the people found, `Sent` the emails queued. A
  skipped run names its reason as a code, for example `ALL_DATA_CAPTURED` (nothing to remind about) or
  `EMPTY_TABLE_RENDERINGS` (nobody in scope has pending work they can act on). The
  [skip reason table](../../reference/commands.md#a-rules-runs) has every code and what the web app calls it.
- `delivery-log list`: one row per email, with its status (Pending, Processing, Sent or Failed).
- No runs at all: check `Active` and `Next Fire (UTC)` with `rules get`, and the rule's issues with
  `cap notifications rules lint --id "$RULE_ID"`.

---

## Example Interaction

**User:** "Remind capturers three days before month end and on the day."

**Claude:**
1. Finds the `Data Capture Reminder` template's id (Step 1).
2. Asks whether it covers the whole workspace or one site; the user says the whole workspace.
3. Writes `rule.json` with period-end offsets `[-3, 0]` at 09:00 in the user's time zone (Step 3).
4. Lints it: no errors, and the next five sends fall three days before and on month ends (Step 4).
5. Creates it and confirms `Active: yes` (Step 5).
6. Shows how many people it reaches (Step 6), and after the first send, its runs and the delivery log (Step 7).
