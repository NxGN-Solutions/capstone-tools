# Recipe: Configure Info Card Styles

> Build styled Info Card widget templates with the CLI. Use this when a dashboard
> needs KPI cards, period-comparison cards, alert/exceedance cards, tinted
> metric cards, left-accent cards, or full-bleed showcase cards.
>
> **Visual standard:** the normative card variants (`KPI`, `KPI-Comparison`,
> and the on-request `KPI-Accent` and `KPI-Alert`) and the type ramp live in the
> [Dashboard Design System](../../reference/dashboard-design-system.md) — start
> there; this recipe covers the mechanics and additional showcase styles.
>
> **Accents are opt-in.** Leave `accentColor`, `accentSide` and `accentWidth`
> unset unless the user asks for accents on cards. The accented examples below
> (left-accent, accent frame) are for that case only.

## When to Use

- "Style this Info Card so it matches the dashboard mockup"
- "Create an alert card for exceedances"
- "Create blue, teal, purple, or warning KPI cards"
- "Show current vs previous period with a styled trend"
- "Make the card content run edge to edge inside the widget"
- "Use the CLI to demonstrate Info Card styling flexibility"

## Required Context

Before starting, know:

- [ ] The Info Card widget template ID, or enough metric/discipline context to create one
- [ ] The primary metric ID
- [ ] The discipline ID
- [ ] The data interval (`day`, `week`, `month`, `quarter`, or `year`)
- [ ] Whether the card is a single KPI, period comparison, alert, tinted metric, left-accent metric, or full-bleed showcase card
- [ ] For trends, the calculation metric ID used by the `#trend[...]` token

If any IDs are missing, discover them first:

```bash
cap model metrics list --json
cap masterdata disciplines list --json
cap templates widget-templates list --json
```

## Step-by-Step

### Step 1: Inspect the Live CLI Contract

Always start with the binary's own sample and schema. These commands are
discoverable without repository docs and include the current style fields.

```bash
cap templates widget-templates sample --widget-type info --json
cap templates widget-templates schema --widget-type info --json
```

`--widget-type info-card` is also accepted; `info` is the compact canonical
variant emitted by the sample/schema contract.

The schema lists `styleConfiguration` fields and constraints. Key fields are:

| Field | Use |
|-------|-----|
| `panel` | The card surface and internal layout |
| `title`, `value`, `unit`, `label`, `description`, `footnote` | Text slots |
| `separators` | Lines between values: `borderColor` and `borderWidth` only |
| `trend` | Style for resolved `#trend[...]` text |
| `stateMessages` | No-data, unavailable, or warning messages |
| `panel.padding` | Internal spacing inside the card boundary, `0..64` |
| `panel.gap` | Internal spacing between card sections, `0..64` |
| `panel.accentSide` / `panel.accentWidth` | Panel accent edge only |

`padding`, `gap`, `accentSide`, and `accentWidth` are panel-only fields.
Borders render only when `borderColor` and positive `borderWidth` are both set.

Some parts draw less than the shared settings offer, and the web editor's Style
stage offers only what draws:

- `separators` is a line, so it takes only `borderColor` and `borderWidth`.
  Text, background, weight, alignment, font, radius and opacity on `separators`
  are a `StyleSlotPropertyUnsupported` issue.
- `unit` sits in line with its value, so it takes no `textAlign`; align the
  value (`value.textAlign`) instead.

A card saved with one of these before the rule still saves: the server's lint
reports each one it already had as a warning, and a new one as an error.
Remove the setting to clear the warning. The CLI's local check before lint
does not report them; the server's lint does.

`fontSize`, `borderWidth`, `borderRadius`, `padding`, `gap` and `accentWidth`
are whole numbers. A fraction such as `15.5` is refused with HTTP 400 (the
value has the wrong type); the web editor rounds one as it is typed. `opacity`
is a fraction from `0` to `1`.
Panel accents render only when `accentColor`, `accentSide`, and positive
`accentWidth` are all set.

`trend` has its own text settings (`fontWeight`, `fontSize`, `fontFamily`)
beside the per-direction `color` and `icon` and `showLabel`; the web editor's
Style stage edits all of them.

`trend.colorBy` chooses what colours a `#trend` arrow (the editor's **Colour
by**):

- `"Reading"`, the default when `colorBy` is absent: where the trend metric's
  ranges say good, watch or bad about the value, the arrow takes that colour
  (the theme's success, amber or danger shade; on a dark panel, their light
  tint). Ranges read good, watch or bad from their colour (green, amber or
  red), or, on an uncoloured range, from Require comment (bad) and
  Auto-validate (good). The site's own ranges are read first, then the
  metric's. Where the ranges give no verdict, the direction's own `color`
  applies, as before.
- `"Direction"`: the direction's `color` always applies, whatever the ranges
  say.

`reporting widgets get-data … --json` shows the reading on each trend span as
`displaySeverity` (`Positive` = good, `Watch`, `Negative` = bad, `Neutral` =
no verdict, `Unknown` = no value), and in `accessibleLabel` ("Trend up, bad").
With `showLabel: true` the card also writes the reading after the direction
word ("Up Bad"). A viewer who turns conditional formatting off sees direction
colours only.

`trend.showLabel` `false` hides the direction word beside a plain trend arrow; absent or `true` shows it.

`trend.shape` is `"Plain"` (the default when absent: the arrow and word in the
text) or `"Pill"`: a small chip in the reading's colours that always names the
direction, and the reading when the ranges give one ("Down · Good"), whatever
`showLabel` says. A pill ignores the trend's own colour, fill, border and
radius. It turns grey, keeping its words, when the ranges give no verdict,
under `colorBy: "Direction"`, and when the viewer turns formatting off.

Two settings shape how a reading looks:

- `value.rangeFill: false` leaves the card's value plain: no range fill or text
  colour behind it. The range's icon stays, and screen readers still hear the
  range. Absent or `true` paints the fill, as before. Only `value` takes
  `rangeFill`.
- `reading.shape` sets how a `#reading` token looks: `"Chip"` (the default
  when absent: the reading's icon and word on its light fill) or `"Plain"`
  (the icon and word in the reading's colour, no fill). `reading` takes only
  `shape`; its colours always come from the ranges. With formatting off, a
  chip turns grey and keeps its word.
- `rangeIcon` sets how a value's range icon looks: `colorBy` `"Value"`
  (default, the value's colour) or `"Reading"` (the range's good, watch or
  bad colour; on a solid range fill the icon keeps the value's colour),
  `weight` `"Solid"` (default) or `"Outline"`, and `size` `"Small"`,
  `"Regular"` (default) or `"Large"`. Tables take the same `rangeIcon`.
  Table downloads (Word, PDF, PowerPoint) draw the icons in this style;
  info card downloads and MCP renders draw no value icons.

```json
"styleConfiguration": {
  "value": { "rangeFill": false },
  "reading": { "shape": "Chip" },
  "rangeIcon": { "colorBy": "Reading", "weight": "Outline", "size": "Small" },
  "trend": { "shape": "Pill" }
}
```

`trendLine` styles the small trend lines under the card's values (a value gets
one through its `dataItems[].trendLine`; see the widget template recipe):

- `colorBy`: `"Range"` (the default when absent) draws each part of a line in
  the colour its metric's range gives that period, in the range's solid colour
  (`danger-subtle` draws as `danger`); a part whose range has no colour takes
  `lineColor`. `"Single"` draws the whole line in `lineColor`.
  With formatting off, a line is always one colour.
- `dotColorBy`: the end dot's colour, `"Range"` (its last period's range
  colour) or `"Single"` (`lineColor`); absent follows `colorBy`. Use
  `"colorBy": "Single"` with `"dotColorBy": "Range"` for a quiet line that
  still ends on its reading.
- `lineColor`: a registry token or safe hex; absent is `info`.
- `targetColor`: the dashed target line's colour; absent is `text-muted`.
- `width`: `"Thin"`, `"Regular"` (the default when absent) or `"Bold"`.
- `targetWidth`: the dashed target's width, `"Thin"`, `"Regular"` (default)
  or `"Bold"`.
- `showLabels`: `false` hides the periods and target key under the line, on
  the dashboard, in downloads and in the MCP card; absent shows them. The
  CLI's Under the value column keeps the caption as data.

```json
"styleConfiguration": {
  "trendLine": { "colorBy": "Single", "lineColor": "text-muted", "dotColorBy": "Range", "targetWidth": "Thin", "showLabels": false }
}
```

The dashboard downloads (PDF, Word, PowerPoint, including a CLI download) draw
the same line as a small picture with its period range in words under it.

Style values are checked by `lint`, `create`, `save` and the Excel upload, with
the same code and words on every channel. Each issue's `field` is
`styleConfiguration` and its `params` carry `path` and `allowed`:

| Code | When | Message |
|------|------|---------|
| `StyleSlotValueInvalid` (error) | A value outside its rules, such as a font size of 120 | `A style value is not valid: styleConfiguration.value.fontSize (8 to 96).` |
| `StyleSlotPropertyUnsupported` (error) | A setting the part doesn't have: `padding`, `gap`, `accentSide` or `accentWidth` off `panel`, or a table-only setting such as `lineHeight`. An `accentColor` on a text part is accepted, but only the panel draws an accent, so Save clears it (note `SettingRetiredCleared`); on `trend` it becomes the colour of each direction that has none (note `SettingRetiredMapped`) | `This style setting is not supported: styleConfiguration.title.padding. Use one of: …` (the settings that part has) |
| `StyleSlotPropertyUnsupported` (error; a warning when the saved card already has that setting) | A setting the part doesn't draw: anything but `borderColor` and `borderWidth` on `separators`, or `unit.textAlign` | `This style setting is not supported: styleConfiguration.separators.fontSize. Use one of: borderColor, borderWidth.` |
| `TrendIconWithoutLabel` (warning) | A trend direction with `icon: "none"` while `showLabel` is not `true`: only its colour shows the direction | `The unknown trend has no icon and no label, so only its colour shows it. Pick an icon or turn on Show direction label.` |
| `TrendRangesGiveNoVerdict` (note; `field` is the text field, such as `footnote`, and `params` carry `metric`) | Colour by is Reading and a `#trend` token's metric has no range of its own that reads good, watch or bad, so its arrow shows its direction colour | `#trend on Energy intensity is coloured by direction, not by its ranges: none of its ranges reads good, watch or bad.` |

A style the server can't read at all (a part that is not an object, an
unknown part or setting, a value of the wrong JSON type) is refused with HTTP
400 naming the setting, before lint runs.

### Step 2: Create or Export the Template JSON

For a new card, start from the sample and replace placeholders. The sample
command returns an envelope; extract the `payload` object before using it as a
create file.

```bash
cap templates widget-templates sample --widget-type info --json > info-card-sample.json
jq '.payload' info-card-sample.json > info-card.json
```

If `jq` is not available, copy the `payload` object from
`info-card-sample.json` into `info-card.json`.

For an existing card, export the template:

```bash
cap templates widget-templates get <widget-template-id> --json > info-card.json
```

Edit `info-card.json` and set `widgetTemplate.styleConfiguration` to one of the
style fragments below. If the exported JSON is not wrapped in `widgetTemplate`,
the CLI still accepts the inner widget object for `create` and `save`.

### Step 3: Choose a Style Pattern

Use these fragments as the value for `styleConfiguration`.

#### Quiet KPI Card

Use for plain operational KPIs where the value is the focus.

```json
{
  "panel": {
    "backgroundColor": "surface",
    "foregroundColor": "text-primary",
    "borderColor": "border",
    "borderWidth": 1,
    "borderRadius": 8,
    "padding": 20,
    "gap": 8,
    "fontFamily": "theme"
  },
  "title": {
    "foregroundColor": "text-primary",
    "fontWeight": "Bold",
    "fontSize": 16
  },
  "value": {
    "foregroundColor": "text-primary",
    "fontWeight": "Bold",
    "fontSize": 34
  },
  "unit": {
    "foregroundColor": "text-secondary",
    "fontWeight": "Normal",
    "fontSize": 14
  },
  "label": {
    "foregroundColor": "text-secondary",
    "fontSize": 14
  }
}
```

#### Period Comparison Card

Use for current vs previous period cards. This pattern keeps the card neutral
and lets the trend direction carry the color.

```json
{
  "panel": {
    "backgroundColor": "surface",
    "borderColor": "border",
    "borderWidth": 1,
    "borderRadius": 8,
    "padding": 20,
    "gap": 12,
    "fontFamily": "theme"
  },
  "title": {
    "foregroundColor": "text-primary",
    "fontWeight": "Bold",
    "fontSize": 16
  },
  "value": {
    "foregroundColor": "text-primary",
    "fontWeight": "Bold",
    "fontSize": 32
  },
  "label": {
    "foregroundColor": "text-secondary",
    "fontSize": 14
  },
  "separators": {
    "borderColor": "border",
    "borderWidth": 1
  },
  "trend": {
    "foregroundColor": "text-secondary",
    "fontWeight": "Normal",
    "fontSize": 14,
    "showLabel": true,
    "up": { "color": "danger", "icon": "arrow-up" },
    "down": { "color": "success", "icon": "arrow-down" },
    "flat": { "color": "neutral", "icon": "equals" },
    "unknown": { "color": "neutral", "icon": "none" }
  }
}
```

For air-quality and exceedance cards, an upward value is usually bad, so `up`
uses red and `down` uses green. For revenue or production cards where higher is
good, swap those two colors.

#### Alert or Exceedance Card

Use for counts, exceedances, threshold breaches, or values that need a warning
visual treatment.

```json
{
  "panel": {
    "backgroundColor": "surface-muted",
    "borderColor": "warning",
    "borderWidth": 1,
    "borderRadius": 8,
    "padding": 18,
    "gap": 10,
    "fontFamily": "theme"
  },
  "title": {
    "foregroundColor": "warning",
    "fontWeight": "Bold",
    "fontSize": 18
  },
  "value": {
    "foregroundColor": "warning",
    "fontWeight": "Bold",
    "fontSize": 34
  },
  "label": {
    "foregroundColor": "text-secondary",
    "fontSize": 14
  },
  "separators": {
    "borderColor": "warning",
    "borderWidth": 1
  },
  "trend": {
    "fontWeight": "Normal",
    "showLabel": true,
    "up": { "color": "danger", "icon": "caret-up" },
    "down": { "color": "success", "icon": "caret-down" },
    "flat": { "color": "neutral", "icon": "equals" },
    "unknown": { "color": "neutral", "icon": "none" }
  }
}
```

#### Tinted Rate Card

Use for rate metrics such as deposition rate, average concentration, intensity,
or other cards that should stand apart without looking like an alert.

```json
{
  "panel": {
    "backgroundColor": "surface-canvas",
    "borderColor": "info",
    "borderWidth": 1,
    "borderRadius": 8,
    "padding": 18,
    "gap": 10,
    "fontFamily": "theme"
  },
  "title": {
    "foregroundColor": "info",
    "fontWeight": "Bold",
    "fontSize": 18
  },
  "value": {
    "foregroundColor": "info",
    "fontWeight": "Bold",
    "fontSize": 36
  },
  "unit": {
    "foregroundColor": "text-secondary",
    "fontWeight": "Normal",
    "fontSize": 14
  },
  "separators": {
    "borderColor": "info",
    "borderWidth": 1
  },
  "trend": {
    "fontWeight": "Normal",
    "showLabel": true,
    "up": { "color": "danger", "icon": "arrow-up" },
    "down": { "color": "info", "icon": "arrow-down" },
    "flat": { "color": "neutral", "icon": "equals" },
    "unknown": { "color": "neutral", "icon": "none" }
  }
}
```

#### Left Accent Metric Card

Only when the user asks for accented cards. Use for pollutant or metric
families where color identifies the metric type, such as blue NO2 and purple
SO2 cards.

```json
{
  "panel": {
    "backgroundColor": "surface-muted",
    "borderColor": "border",
    "borderWidth": 1,
    "borderRadius": 8,
    "accentColor": "primary",
    "accentSide": "Left",
    "accentWidth": 5,
    "padding": 18,
    "gap": 10,
    "fontFamily": "theme"
  },
  "title": {
    "foregroundColor": "primary",
    "fontWeight": "Bold",
    "fontSize": 18
  },
  "value": {
    "foregroundColor": "primary",
    "fontWeight": "Bold",
    "fontSize": 34
  },
  "unit": {
    "foregroundColor": "text-secondary",
    "fontWeight": "Normal"
  },
  "separators": {
    "borderColor": "border",
    "borderWidth": 1
  },
  "trend": {
    "fontWeight": "Normal",
    "showLabel": true,
    "up": { "color": "danger", "icon": "arrow-up" },
    "down": { "color": "success", "icon": "arrow-down" },
    "flat": { "color": "neutral", "icon": "equals" },
    "unknown": { "color": "neutral", "icon": "none" }
  }
}
```

For a blue variant, replace the purple values with:

```json
{
  "panel.backgroundColor": "surface-canvas",
  "panel.borderColor": "info",
  "panel.accentColor": "info",
  "title.foregroundColor": "info",
  "value.foregroundColor": "info",
  "separators.borderColor": "info"
}
```

Do not paste this dotted-key object into the CLI payload. It is a compact patch
description; apply the values to the matching nested fields in the previous
fragment.

#### Full-Bleed Showcase Card

Use when the card styling itself must control the full interior of the widget.
This is the right pattern for zero-padding cards, dark showcase panels, or an
accent frame when the user has asked for one.

This showcase is intentionally outside the standard design-system palette and
uses raw hex values to demonstrate custom-brand styling. For normal dashboard
work, prefer registry tokens from `cap meta lookups get color-tokens`.

```json
{
  "panel": {
    "backgroundColor": "#250909",
    "foregroundColor": "#f8fafc",
    "borderColor": "#ef0909",
    "borderWidth": 5,
    "borderRadius": 8,
    "accentColor": "#0008ff",
    "accentSide": "All",
    "accentWidth": 5,
    "padding": 0,
    "gap": 8,
    "fontFamily": "theme"
  },
  "title": {
    "foregroundColor": "#f8fafc",
    "fontWeight": "Bold",
    "fontSize": 20
  },
  "value": {
    "foregroundColor": "#ffffff",
    "fontWeight": "Bold",
    "fontSize": 36
  },
  "label": {
    "foregroundColor": "#cbd5e1",
    "fontSize": 14
  },
  "description": {
    "foregroundColor": "#e2e8f0"
  },
  "footnote": {
    "foregroundColor": "#cbd5e1",
    "fontWeight": "Normal"
  },
  "trend": {
    "fontWeight": "Normal",
    "showLabel": false,
    "up": { "color": "#f87171", "icon": "arrow-up" },
    "down": { "color": "#4ade80", "icon": "arrow-down" },
    "flat": { "color": "#e2e8f0", "icon": "equals" },
    "unknown": { "color": "#cbd5e1", "icon": "circle" }
  }
}
```

With `showLabel: false` every direction needs an icon; a direction with
`icon: "none"` gets the `TrendIconWithoutLabel` warning.

`panel.padding: 0` means no internal Info Card padding. Any space outside the
card surface is dashboard layout padding or dashboard card chrome, not
`styleConfiguration`.

### Step 4: Use Period Comparison Data Items When Needed

For current vs previous cards, use static period offsets and period tokens:

```json
{
  "dataRangeMode": { "id": 1, "name": "Static" },
  "dataInterval": { "id": 3, "name": "Quarter" },
  "showDataIntervalFilter": false,
  "footnote": "#trend[<change-calculation-metric-id>] since @[period:-1]",
  "dataItems": [
    {
      "metric": { "id": "<metric-id>", "name": "Metric to display" },
      "name": "@[period]",
      "dataPeriodStart": 0,
      "dataPeriodEnd": 0,
      "sortOrder": 1,
      "metricPartitioningMode": { "id": 0, "name": "None" },
      "timePeriodAggregationMethod": { "id": 0, "name": "None" },
      "partitioningRankMode": { "id": 0, "name": "None" },
      "partitioningRankLimit": null
    },
    {
      "metric": { "id": "<metric-id>", "name": "Metric to display" },
      "name": "@[period:-1]",
      "dataPeriodStart": -1,
      "dataPeriodEnd": -1,
      "sortOrder": 2,
      "metricPartitioningMode": { "id": 0, "name": "None" },
      "timePeriodAggregationMethod": { "id": 0, "name": "None" },
      "partitioningRankMode": { "id": 0, "name": "None" },
      "partitioningRankLimit": null
    }
  ]
}
```

Raw CLI/API JSON uses stored metric IDs in formula-like tokens. The widget
editor and Widget Template Excel accept metric names and translate them to IDs.

- `showDataIntervalFilter: false` fixes the card at `dataInterval`. Offsets in
  rows and tokens count in the interval the card reads at, unconverted: a card
  that follows the dashboard (`true`, with `dataInterval` only the default)
  reads `-1` as the previous month on a Month dashboard. Fix the interval on
  comparison cards.
- A card reads one period per row: set `dataPeriodStart` and `dataPeriodEnd`
  to the same offset. A wider window reads only its start and gets the
  `DataItemWindowSinglePeriod` warning.
- Two rows of the same metric need different offsets (or a different site
  breakdown or combining); the same metric twice at the same offset is the
  `DataItemDuplicate` error. Give each row its own label: two rows with the
  same label get the `DataItemLabelDuplicate` warning.

### Step 5: Lint, Preview, Save and Verify

Check the draft and see it on real data before saving (nothing is saved):

```bash
cap templates widget-templates lint --file info-card.json
cap templates widget-templates preview --file info-card.json \
  --org-nodes "<org-node-id>" \
  --periods "Q3 FY 25"
```

`preview` renders the draft card exactly as `cap reporting widgets info-card`
renders it once saved, with your data permissions, in one request: text mode
prints each item's label, value and unit, and `--json` prints the info card
render contract. Add `--data-interval quarter` to send a dashboard interval
(a card that fixes its interval ignores it). A draft with an error that stops
it rendering, such as no name, is refused with HTTP 400.

Create a new widget:

```bash
cap templates widget-templates create --file info-card.json --json
```

Update an existing widget:

```bash
cap templates widget-templates save --file info-card.json --json
```

Verify the render contract with the typed Info Card command:

```bash
cap reporting widgets info-card <widget-template-id> \
  --org-nodes "<org-node-id>" \
  --data-interval quarter \
  --periods "Q3 FY 25" \
  --json
```

The JSON response includes resolved text content, data items, warnings, and the
style configuration returned to the dashboard renderer.

## Troubleshooting

| Problem | Check |
|---------|-------|
| Style fields are rejected | Run `cap templates widget-templates lint --file info-card.json`; a `StyleSlotValueInvalid` or `StyleSlotPropertyUnsupported` issue names the setting (`path`) and what it may be (`allowed`). For an HTTP 400, run `cap templates widget-templates schema --widget-type info --json` and use only listed fields |
| Border is missing | Set both `borderColor` and `borderWidth` greater than `0` |
| Accent edge is missing | Set `panel.accentColor`, `panel.accentSide`, and `panel.accentWidth` greater than `0` |
| Padding `0` still leaves outside spacing | That spacing is dashboard layout padding or dashboard chrome, not Info Card internal padding |
| Trend shows the wrong business color | By default (`trend.colorBy` `"Reading"`) the trend metric's ranges colour the arrow, and the direction colours apply only when its ranges give no verdict (note `TrendRangesGiveNoVerdict`): give the metric ranges that read good, watch or bad. With `colorBy: "Direction"` the colour follows the sign; swap `trend.up.color` and `trend.down.color` for metrics where lower is better |
| Trend token shows a GUID in raw JSON | Raw CLI JSON stores metric IDs; verify rendered output with `cap reporting widgets info-card ... --json` |
| Dynamic card returns no value | Set a non-`None` `timePeriodAggregationMethod` for dynamic single-value cards |

## See Also

- [Create Widget Template](./create-widget-template.md)
- [Build Dashboard](./build-dashboard.md)
- [Command Quick Reference](../../reference/commands.md)
- [Template Selection Guide](../../reference/template-selection.md)
- [Widget Time Aggregation](../../reference/widget-time-aggregation.md)
