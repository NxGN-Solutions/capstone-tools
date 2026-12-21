# Recipe: Build Dashboard

> Guided workflow for creating a dashboard with widget templates.
>
> **Visual standard:** before choosing any colors, spacing, section styling, or
> widget placement, read the
> [Dashboard Design System](../../reference/dashboard-design-system.md) — it
> defines the normative shell/section/placement contracts and brand token
> derivation this recipe's payloads should follow.
>
> **MCP alternative:** Dashboards can also be created and modified via MCP using the `templates_dashboards_create`, `templates_dashboards_get`, `templates_dashboards_save`, `templates_dashboards_lint` and `templates_dashboards_delete` tools (MCP has no rename tool; use the CLI). See [MCP Tool Reference — Dashboard Templates](../../../capstone-mcp/reference/tools.md#dashboard-templates-5-tools).

## When to Use

- "I need a dashboard for energy metrics"
- "Build a dashboard showing our KPIs"
- "Create a dashboard with charts and cards"
- "Set up a reporting dashboard"
- "How do I create a dashboard?"

## Required Context

Before starting, Claude should know:
- [ ] What the dashboard should show (metrics, KPIs, domain)
- [ ] Optional: Preferred widget types (cards, charts, pies)
- [ ] Optional: Target audience (executive, operational, site-level)

**If missing:** Claude will ask clarifying questions in Step 1.

---

## Step-by-Step

### Step 1: Plan the Dashboard Layout

**Purpose:** Determine what widgets and layout sections the dashboard needs.

**Ask if not provided:**
- "What metrics or KPIs should appear on this dashboard?"
- "Who will use it? (Executives want summaries, operators want details)"
- "Do you want trend charts, single-value cards, or breakdowns?"

**Suggest a layout based on common patterns:**

```
Executive Energy Dashboard
┌─────────────────────────────────────────────────┐
│ Section: Overview                                │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│ │ InfoCard │ │ InfoCard │ │ InfoCard │         │
│ │ Total    │ │ Diesel   │ │ Energy   │         │
│ │ Energy   │ │ CO2e     │ │ Intensity│         │
│ └──────────┘ └──────────┘ └──────────┘         │
├─────────────────────────────────────────────────┤
│ Section: Trends                                  │
│ ┌────────────────────────────────────────┐      │
│ │ XYChart — Monthly Energy Trend         │      │
│ └────────────────────────────────────────┘      │
├─────────────────────────────────────────────────┤
│ Section: Breakdown                               │
│ ┌──────────────────┐ ┌──────────────────┐       │
│ │ PieChart         │ │ PieChart         │       │
│ │ Energy by Source │ │ Emissions by Type│       │
│ └──────────────────┘ └──────────────────┘       │
└─────────────────────────────────────────────────┘
```

**Get user confirmation on the layout before proceeding.**

---

### Step 2: Create Widget Templates

**Purpose:** Build the individual widgets that will populate the dashboard.

For each widget in the plan, follow the [Create Widget Template](./create-widget-template.md) recipe.

Create TextBlock widget templates for authored text areas, status notes, alerts, and explanatory content. Do not model those as dashboard node callouts. The dashboard template positions the TextBlock; the TextBlock widget template owns its title, description, footnote, panel styling, and text-slot styling.

**Example — create 3 InfoCards:**

```bash
# 1. Total Energy InfoCard
echo '{
  "name": "Total Energy | Static | Month | Card",
  "title": "Total Energy",
  "widgetType": { "id": 0, "name": "Info Card" },
  "discipline": { "id": "<energy-discipline-id>" },
  "dataRangeMode": { "id": 1, "name": "Static" },
  "dataInterval": { "id": 2, "name": "Month" },
  "metricSelectionMode": { "id": 0, "name": "Static" },
  "dataItems": [
    { "metric": { "id": "<total-energy-id>" }, "metricPartitioningMode": { "id": 0 }, "partitioningRankMode": { "id": 0 }, "dataPeriodStart": 0, "dataPeriodEnd": 0, "sortOrder": 1 }
  ]
}' | cap templates widget-templates create --json
# → Returns widget ID: widget-1-id

# 2. Diesel CO2e InfoCard
echo '{
  "name": "Diesel CO2e | Static | Month | Card",
  "title": "Diesel Emissions",
  "widgetType": { "id": 0, "name": "Info Card" },
  "discipline": { "id": "<emissions-discipline-id>" },
  "dataRangeMode": { "id": 1, "name": "Static" },
  "dataInterval": { "id": 2, "name": "Month" },
  "metricSelectionMode": { "id": 0, "name": "Static" },
  "dataItems": [
    { "metric": { "id": "<diesel-co2e-id>" }, "metricPartitioningMode": { "id": 0 }, "partitioningRankMode": { "id": 0 }, "dataPeriodStart": 0, "dataPeriodEnd": 0, "sortOrder": 1 }
  ]
}' | cap templates widget-templates create --json
# → Returns widget ID: widget-2-id
```

**Record all widget template IDs** — they're needed for the dashboard template in Step 4.

---

### Step 3: Verify Widget Templates

**Purpose:** Confirm all widgets were created before assembling the dashboard.

**Command:**
```bash
cap templates widget-templates list --json
```

**Check that all planned widgets exist:**
```
Created widget templates:
- widget-1-id: Total Energy (InfoCard)
- widget-2-id: Diesel Emissions (InfoCard)
- widget-3-id: Energy Intensity (InfoCard)
- widget-4-id: Monthly Energy Trend (XYChart)
- widget-5-id: Energy by Source (PieChart)
- widget-6-id: Emissions by Type (PieChart)
```

---

### Step 4: Create the Dashboard Template

**Purpose:** Assemble widgets into sections with a layout hierarchy.

Dashboard templates use a tree structure where **sections** are parent nodes and **widgets** are leaf nodes.

**Command:**
```bash
cat <<'EOF' | cap templates dashboard-templates create --json
{
  "id": "<empty-id>",
  "name": "Executive Energy Dashboard",
  "description": "Monthly energy KPIs, trends, and breakdowns",
  "filedUnder": { "id": "<energy-discipline-id>" },
  "useTabSheet": false,
  "showOrgNodeFilter": true,
  "showDataIntervalFilter": false,
  "defaultDataInterval": { "id": 2, "name": "Month" },
  "dashboardStyle": {
    "backgroundColor": "surface-canvas",
    "foregroundColor": "text-primary",
    "contentPadding": { "top": 2, "right": 2, "bottom": 2, "left": 2, "unit": { "id": 1, "name": "Rem" } },
    "contentWidth": { "id": 3, "name": "Wide" },
    "contentAlignment": { "id": 2, "name": "Center" }
  },
  "treeItems": [
    {
      "id": "<id>",
      "name": "Overview",
      "path": "Overview",
      "isWidget": false,
      "sortOrder": 1,
      "parent": null,
      "nodeLayout": {
        "layoutMode": { "id": 2, "name": "Grid" },
        "headerBehavior": { "id": 3, "name": "Collapsible" },
        "spacing": {
          "padding": { "top": 1, "right": 1, "bottom": 1, "left": 1, "unit": { "id": 1, "name": "Rem" } },
          "gap": { "id": 3, "name": "M" }
        },
        "responsive": { "stackBelow": { "id": 1, "name": "Sm" }, "columns": 2, "wrap": true }
      },
      "nodeStyle": {
        "backgroundColor": "surface-muted",
        "foregroundColor": "text-primary",
        "typography": { "id": 2, "name": "Standard" },
        "borderRadius": { "value": 8, "unit": { "id": 0, "name": "Px" } }
      }
    },
    {
      "id": "<id>",
      "name": "Total Energy",
      "path": "Overview->Total Energy",
      "isWidget": true,
      "sortOrder": 1,
      "parent": { "id": "<id>", "path": "Overview" },
      "widgetTemplate": { "id": "<widget-1-id>" },
      "widgetType": { "id": 0, "name": "Info Card" },
      "widgetSize": { "id": 2, "name": "50%" },
      "placementLayout": {
        "widthBehavior": { "id": 0, "name": "WidgetSizeDefault" },
        "horizontalAlignment": { "id": 4, "name": "Stretch" }
      }
    },
    {
      "id": "<id>",
      "name": "Diesel Emissions",
      "path": "Overview->Diesel Emissions",
      "isWidget": true,
      "sortOrder": 2,
      "parent": { "id": "<id>", "path": "Overview" },
      "widgetTemplate": { "id": "<widget-2-id>" },
      "widgetType": { "id": 0, "name": "Info Card" },
      "widgetSize": { "id": 2, "name": "50%" }
    },
    {
      "id": "<id>",
      "name": "Energy Intensity",
      "path": "Overview->Energy Intensity",
      "isWidget": true,
      "sortOrder": 3,
      "parent": { "id": "<id>", "path": "Overview" },
      "widgetTemplate": { "id": "<widget-3-id>" },
      "widgetType": { "id": 0, "name": "Info Card" },
      "widgetSize": { "id": 2, "name": "50%" }
    },
    {
      "id": "<id>",
      "name": "Trends",
      "path": "Trends",
      "isWidget": false,
      "sortOrder": 2,
      "parent": null
    },
    {
      "id": "<id>",
      "name": "Monthly Energy Trend",
      "path": "Trends->Monthly Energy Trend",
      "isWidget": true,
      "sortOrder": 1,
      "parent": { "id": "<id>", "path": "Trends" },
      "widgetTemplate": { "id": "<widget-4-id>" },
      "widgetType": { "id": 2, "name": "XY Chart" },
      "widgetSize": { "id": 5, "name": "100%" }
    },
    {
      "id": "<id>",
      "name": "Breakdown",
      "path": "Breakdown",
      "isWidget": false,
      "sortOrder": 3,
      "parent": null
    },
    {
      "id": "<id>",
      "name": "Energy by Source",
      "path": "Breakdown->Energy by Source",
      "isWidget": true,
      "sortOrder": 1,
      "parent": { "id": "<id>", "path": "Breakdown" },
      "widgetTemplate": { "id": "<widget-5-id>" },
      "widgetType": { "id": 1, "name": "Pie Chart" },
      "widgetSize": { "id": 1, "name": "33%" }
    },
    {
      "id": "<id>",
      "name": "Emissions by Type",
      "path": "Breakdown->Emissions by Type",
      "isWidget": true,
      "sortOrder": 2,
      "parent": { "id": "<id>", "path": "Breakdown" },
      "widgetTemplate": { "id": "<widget-6-id>" },
      "widgetType": { "id": 1, "name": "Pie Chart" },
      "widgetSize": { "id": 1, "name": "33%" }
    }
  ]
}
EOF
```

**Tree structure key points:**
- Sections (`isWidget: false`) are parent nodes with `parent: null` for top-level
- Widgets (`isWidget: true`) reference a section via `parent: { "id": "<section-id>", "path": "<section-path>" }`
- Every item carries its `path`: its name for a top-level section, else its parent's path, `->`, and its name (`Overview->Total Energy`). An item with a `parent` but no `path` needs `parent.path`; without either the API refuses it (`parent.path is required when a parent object is supplied without an explicit item path`)
- `sortOrder` controls display order within each section
- `filedUnder` (optional, `{ "id": "<discipline-id>" }`) files the dashboard under a discipline in the dashboard list (the web editor's **Filed under**, on its Template stage). It doesn't limit what the dashboard shows. Omit it or send `null` to leave the dashboard unfiled; `save` replaces it, so `get --json | save` keeps it. Excel column: `Filed Under` (the discipline's path)
- `icon`, `backgroundColor`, `image` (optional) give the dashboard's gallery card a look, as on a site: an icon class, a palette colour or hex, and `{ "type", "fileName", "data" }` (base64; a new image is a PNG, JPEG, GIF or WebP of 24 KB or less). `save` replaces them, so `get --json | save` keeps them. Excel columns: `Card Icon`, `Card Background Color`, `Card Image Type`, `Card Image File Name`, `Card Image Data`
- `nameOnBand` (default `true`) shows the dashboard's name on that colour or image band; `false` keeps it below the band. A save that leaves it out puts it on the band, so `get --json | save` is the safe edit. Excel column: `Card Name On Band`
- Use sequential zero IDs for `id` on create — the API assigns real IDs
- `orgNodeTemplate` on the dashboard is its default org structure, supplied to all widgets. Set `showOrgNodeTemplateFilter: true` with `orgNodeTemplates` (and `allowPhysicalStructure`) to let viewers switch structures; every widget then runs on the selected one. Do not hardcode table widget org-node-template context unless maintaining a legacy template.
- `showOrgNodeFilter` defaults to `true`. Set it to `false` and supply `defaultOrgNode` (`id` / `name` / `path`) for a dedicated dashboard that always renders one org node. Hidden without `defaultOrgNode` is rejected. While the Sites filter is shown, `orgNodes` (a list of `id` / `name` / `path`) limits the sites viewers can pick, as on report templates; empty means every site. A limit needs a fixed org structure (`SiteLimitRequiresFixedStructure`), its sites must belong to that structure (`SiteNotInStructure`), and `defaultOrgNode` must be one of them (`DefaultOutsideLimit`). A hidden Sites filter stores no limit. Time periods still have no template default. The data interval now does: `showDataIntervalFilter` (default `false`) and `defaultDataInterval` (`{ "id": 2, "name": "Month" }`, omit for Match selected periods). `allowConditionalFormattingToggle` (default `true`) shows the dashboard-wide formatting toggle. `showConditionalFormatting` and `showChangeRequests` set the dashboard-wide value: `true`, `false`, or omitted for each widget's own setting. While the toggle is shown it starts on that value; while hidden the value applies.
- `defaultCompareOrgNode` (`id` / `name` / `path`, a real site) is where XY bridge bars that follow the dashboard's comparison site start; leave it out to start each chart on its bar's own site. `allowCompareChange` (default `true`) gives viewers a Compare with button beside Site; `false` fixes the comparison site and needs `defaultCompareOrgNode` (`DashboardCompareDefaultMissing`). `compareOrgNodes` (list of `id` / `name` / `path`, real sites) limits the sites Compare with offers; leave it empty to offer every real site the viewer can see. The default must be one of them (`DashboardCompareDefaultOutsideLimit`), and a fixed comparison site keeps no limit. It guides the viewer's picker only: `--compare-with` on a single chart is not checked against it. Lint codes a comparison site or limit site that is gone or generated by an org node template (`DashboardCompareSiteUnknown`, `DashboardCompareSiteNotPhysical`, `DashboardCompareLimitSiteNotReal`). Changing the org structure keeps both.
- `dashboardStyle` styles the dashboard canvas/page area, not the internals of widget templates
- `nodeLayout` and `nodeStyle` apply to structural nodes; `placementLayout` (layout only) applies to widget placements — widget chrome (background/border/shadow/radius/padding/accent) is owned by each widget's own `styleConfiguration`, not by the placement. There is no `placementStyle`; a save ignores one
- Shell-frame objects — the dashboard-level `header` (`title`/`eyebrow`/`subtitle`/`badge`/`style`), `filterRegion`, and `tabStrip` — are documented under [Shell Styling Fields](#shell-styling-fields-header-filter-region-tab-strip) below (in `schema`/`sample`; they persist and round-trip)

**TextBlock widget shape for text areas:**
```json
{
  "id": "<id>",
  "name": "Escalation Trigger",
  "path": "<section-path>->Escalation Trigger",
  "isWidget": true,
  "sortOrder": 1,
  "parent": { "id": "<section-id>", "path": "<section-path>" },
  "widgetTemplate": { "id": "<textblock-widget-template-id>", "name": "Escalation Trigger Text" },
  "widgetType": { "id": 6, "name": "Text Block" },
  "widgetSize": { "id": 5, "name": "100%" },
  "placementLayout": {
    "widthBehavior": { "id": 2, "name": "Fill" },
    "responsive": { "fullWidthBelow": { "id": 2, "name": "Md" } }
  }
}
```

For commentary and text areas, place a Text Block widget template like this one; there is no Narrative placement (widget type 5 is refused). Use dashboard callouts (on a section or a Text Block placement) only for short structural annotations, not for widget-like text cards.

- The CLI `save` command accepts both bare JSON and the `get --json` wrapper format (`{"tenant": "...", "dashboardTemplate": {...}}`) — it auto-unwraps the `dashboardTemplate` property

**What to look for:**
- Success response: `{ "success": true, "id": "<new-dashboard-id>" }`

---

### Step 5: Verify the Dashboard

**Purpose:** Confirm the dashboard structure is correct.

**Command:**
```bash
cap templates dashboard-templates get <dashboard-id> --json
```

**Check the hierarchy:**
```
Dashboard: Executive Energy Dashboard

Sections:
1. Overview
   - Total Energy (Info Card)
   - Diesel Emissions (Info Card)
   - Energy Intensity (Info Card)
2. Trends
   - Monthly Energy Trend (XY Chart)
3. Breakdown
   - Energy by Source (Pie Chart)
   - Emissions by Type (Pie Chart)
```

---

### Step 6: Query Dashboard Data

**Purpose:** Test the dashboard with real data.

**Commands:**
```bash
# Get all widget data as CSV (for AI analysis)
cap reporting dashboards get-data <dashboard-id> \
  --org-node <org-node-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --json

# Get AI-generated insights for a specific section
cap reporting dashboards get-insights <dashboard-id> <section-node-id> \
  --org-node <org-node-id> \
  --data-interval month \
  --periods "Jan 2026" \
  --json
```

**To drill into a specific widget:**
```bash
# get-data auto-detects the data interval from the widget template
cap reporting widgets get-data <widget-template-id> \
  --org-node <org-node-id> \
  --periods "Jan 2026" \
  --json
```

> **Tip:** Use `dashboards get-data` for a full dashboard sweep, then `widgets get-data` to drill into specific widgets that need attention. See [Verify Data](../reporting/verify-data.md) for the complete data verification workflow including troubleshooting empty values.

**What to check:**
- All expected metrics have values (empty = missing data or misconfigured calculation)
- Values appear at the right org node levels (enterprise, sites, etc.)
- Calculation-derived metrics are computing (may need 15-30 seconds after creation)

**Present confirmation:**
```
Dashboard created and verified!

ID: <dashboard-id>
Name: Executive Energy Dashboard
Sections: 3 (Overview, Trends, Breakdown)
Widgets: 6
Data: All metrics returning values

Query data:
  cap reporting dashboards get-data <dashboard-id> --org-node <id> --data-interval month --periods "Jan 2026" --json

View in web UI:
  Navigate to Dashboards > Executive Energy Dashboard
```

---

## Example Interaction

**User:** "Create a dashboard for our monthly safety metrics"

**Claude:** I'll help you build a safety dashboard. Let me find the relevant metrics and disciplines.

```bash
cap masterdata disciplines list --json
cap model metrics list --json
```

Found under "Social > Health & Safety":
- Safety Incidents (Input, count)
- Near Misses (Input, count)
- Training Hours (Input, hours)
- LTIFR (Calculation, rate)

**Claude:** Here's a suggested layout:

```
Safety Dashboard
├── KPIs: Incidents (Card), Near Misses (Card), LTIFR (Card)
├── Trends: Monthly Incidents (XYChart)
└── Breakdown: Incidents by Type (PieChart)
```

Does this work, or would you like to adjust?

**User:** "Looks good, go ahead"

**Claude:** I'll create the widget templates first, then assemble them into a dashboard.

*(Creates each widget template, then assembles the dashboard template)*

Dashboard created! You can view it in the web UI or query data:
```bash
cap reporting dashboards get-data <id> --org-node <id> --data-interval month --periods "Jan 2026" --json
```

---

## Section Visual Properties

Dashboard sections support visual properties that make the dashboard navigable and professional:

| Property | Type | Max Length | Description |
|----------|------|------------|-------------|
| `icon` | string | 50 chars | FontAwesome CSS class (e.g., `"fas fa-gauge-high"`) |
| `backgroundColor` | string | 50 chars | Registry colour token (`cap meta lookups get color-tokens`) or hex `#rgb`/`#rrggbb`/`#rrggbbaa` (e.g., `"#004A7C"`) |
| `image` | object | 24 KB | `{ "type", "fileName", "data" }`, base64 PNG, JPEG, GIF or WebP (alternative to icon) |

### Example Section with Visual Properties

```json
{
  "name": "Key Metrics",
  "isWidget": false,
  "sortOrder": 1,
  "parent": null,
  "icon": "fas fa-gauge-high",
  "backgroundColor": "#004A7C"
}
```

### Colour Strategy

Use **one primary colour per dashboard** (or per tab in tabbed dashboards) rather than varying colours per section. This creates a cohesive visual identity without a "Christmas tree" effect.

| Dashboard Theme | Suggested Colour | Hex |
|----------------|-----------------|-----|
| Financial / P&L | Dark Blue | `#004A7C` |
| OEE / Efficiency | Amber/Orange | `#e09e00` |
| Production / Operations | Green | `#00806a` |
| Cost Analysis | Brown | `#b77a46` |
| Revenue Analysis | Dark Gray | `#2C3E50` |
| General / Mixed | Blue | `#4196cb` |

### Icon Selection

Use [FontAwesome Pro 6.6 Solid](https://fontawesome.com/icons) icons. Format: `"fas fa-{icon-name}"`. Choose icons that communicate the section's purpose at a glance:

| Section Type | Suggested Icon | Class |
|-------------|---------------|-------|
| KPIs / Headlines | Gauge | `fas fa-gauge-high` |
| Trends / Charts | Trend arrow | `fas fa-arrow-trend-up` |
| Breakdowns | Pie chart | `fas fa-chart-pie` |
| Comparisons | Scale | `fas fa-scale-balanced` |
| Cost / Financial | Invoice | `fas fa-file-invoice-dollar` |
| Production | Factory | `fas fa-industry` |
| Targets | Bullseye | `fas fa-bullseye` |
| AI / Insights | Lightbulb | `fas fa-lightbulb` |

---

## Widget Sizing Guidelines

Choose widget sizes based on content type and screen compatibility:

| Widget Type | Recommended Size | ID | Rationale |
|-------------|-----------------|-----|-----------|
| **InfoCard** | 50% | 2 | Two cards per row; readable on smaller monitors |
| **PieChart** | 33% | 1 | Compact; pairs well alongside other widgets |
| **XYChart (daily)** | 100% | 5 | Daily data has many points; full width prevents label crowding |
| **XYChart (comparison)** | 50% | 2 | Fewer points; side-by-side enables visual comparison |
| **Table** | 100% | 5 | Dense rows/columns usually need full dashboard width |
| **TextBlock** | 100% | 5 | Text cards and status notes usually read best across the section width |
| **AI Summary** | 100% | 5 | Always full width; placed last in a section |

Specify widget size in the treeItems entry:

```json
{
  "name": "Filler Throughput | Card",
  "path": "<section-path>->Filler Throughput | Card",
  "isWidget": true,
  "sortOrder": 1,
  "parent": { "id": "<section-id>", "path": "<section-path>" },
  "widgetTemplate": { "id": "<widget-template-id>" },
  "widgetType": { "id": 0, "name": "Info Card" },
  "widgetSize": { "id": 2, "name": "50%" }
}
```

---

## Variations

### Tab-Based Dashboard

For dashboards with multiple pages/tabs:

```json
{
  "name": "Operations Dashboard",
  "useTabSheet": true,
  "treeItems": [
    { "name": "Energy", "path": "Energy", "isWidget": false, "sortOrder": 1, "parent": null },
    { "name": "Water", "path": "Water", "isWidget": false, "sortOrder": 2, "parent": null },
    { "name": "Waste", "path": "Waste", "isWidget": false, "sortOrder": 3, "parent": null }
  ]
}
```

Each top-level section becomes a tab.

### 3-Level Tab Nesting (Tab → Section → Widget)

> **CRITICAL:** For 3-level nesting, every tree item AND parent reference **must** include a `path` field. The API resolves parent references using path-based fallback when placeholder IDs can't be matched. Without paths, sections become orphaned top-level nodes.

```json
{
  "useTabSheet": true,
  "treeItems": [
    {
      "id": "<id>",
      "name": "Monthly Summary",
      "path": "Monthly Summary",
      "isWidget": false, "sortOrder": 1, "parent": null
    },
    {
      "id": "<id>",
      "name": "Key Metrics",
      "path": "Monthly Summary->Key Metrics",
      "isWidget": false, "sortOrder": 1,
      "parent": { "id": "<id>", "path": "Monthly Summary" }
    },
    {
      "name": "Revenue Card",
      "path": "Monthly Summary->Key Metrics->Revenue Card",
      "isWidget": true, "sortOrder": 1,
      "parent": { "id": "<id>", "path": "Monthly Summary->Key Metrics" },
      "widgetTemplate": { "id": "<widget-template-id>" },
      "widgetType": { "id": 0, "name": "Info Card" },
      "widgetSize": { "id": 2, "name": "50%" }
    }
  ]
}
```

**Path rules:**
- Path separator is `->` (matches the `TreeNodeService.PathSeparator`)
- Tabs: `path` = node name (e.g., `"Monthly Summary"`)
- Sections: `path` = `"Tab->Section"` (e.g., `"Monthly Summary->Key Metrics"`)
- Widgets: `path` = `"Tab->Section->Widget"` (e.g., `"Monthly Summary->Key Metrics->Revenue Card"`)
- Parent references must include both `id` and `path`

### Adding AI Summary Widgets

An AI Summary writes checked insights about the widgets around it, or about metrics it picks. Like every other widget, the placement points at a **widget template** of its type: create an AI Summary widget template first (`cap templates widget-templates sample --widget-type ai-summary --json` shows the shape; see [Creating widget templates](create-widget-template.md)), then place it.

The template decides what the summary reads (`scope`):

| `scope` | Reads |
|---|---|
| `Descendants` (id 1) | The widgets in the section where it is placed, and every section under it. Alone in a section with no subsections it reads nothing |
| `Peers` (id 0) | The widgets in its section and in the sections beside it (same parent), without the sections under those. Placed directly on a tab it reads only the widgets placed directly on the tabs |
| `PickedMetrics` (id 2) | The metrics in its `dataItems`, wherever it is placed |

`leaveOutWidgetTypes` drops whole widget types from a section scope (text blocks often repeat values already in the cards). The template also sets its title, subtitle and footnote, at most how many insights (`maxInsights`, 1–8), which kinds (`insightTypes`) and their order (`insightOrder`).

**Preferred pattern:** Place the AI Summary in its **own dedicated section** named "Insights" with a `fas fa-lightbulb` icon, using the same background colour as the other sections in that tab, on a template with scope `Peers` so it summarizes all sibling sections' widgets.

```
Tab: Cost Analysis [bg: #b77a46]
├── Section: Cost Headlines [bg: #b77a46]
│   └── (info cards...)
├── Section: Cost Breakdown [bg: #b77a46]
│   └── (<id>)
└── Section: Insights [icon: fas fa-lightbulb, bg: #b77a46]   ← dedicated section
    └── AI Summary (template scope: Peers)                     ← analyzes all peer sections
```

**Section JSON:**
```json
{
  "name": "Insights",
  "isWidget": false,
  "sortOrder": 99,
  "icon": "fas fa-lightbulb",
  "backgroundColor": "<same-as-other-sections-in-tab>",
  "parent": { "id": "<tab-id>", "path": "<tab-path>" }
}
```

**Widget JSON:**
```json
{
  "name": "AI Summary",
  "isWidget": true,
  "sortOrder": 1,
  "parent": { "id": "<insights-section-id>", "path": "<tab>->Insights" },
  "widgetTemplate": { "id": "<ai-summary-widget-template-id>" },
  "widgetType": { "id": 3, "name": "AI Summary" },
  "widgetSize": { "id": 5, "name": "100%" }
}
```

**Key fields:**
- `widgetTemplate` — an AI Summary widget template; a template of another type is refused
- `widgetType` — `{ "id": 3, "name": "AI Summary" }`
- `widgetSize` — always `100%` (full width)

**Design rules:**
- Always place in a dedicated "Insights" section — not mixed in with other widgets
- Use `fas fa-lightbulb` icon for the section
- Match the section's `backgroundColor` to the tab's other sections
- At most one AI Summary per section
- Place the Insights section last (highest `sortOrder`) within the tab

### Validating a Dashboard

Before saving, lint the file: it reports exactly what save would refuse, each error with its code, including the checks against the tenant's data (widget templates, org structures, default site). `create` and `save` run the same lint and send nothing it refuses.

```bash
# What save would refuse, with codes (exit 2 when there are errors)
cap templates dashboard-templates lint --file dashboard.json
# A saved dashboard, as it is stored
cap templates dashboard-templates lint --id <id>
```

After creating or updating a dashboard, verify the structure matches your design:

```bash
# Structure check — CLI outputs the raw API DashboardTemplateDTO format
cap templates dashboard-templates get <id> --json
```

> **Tip:** The CLI's `get --json` output contains the full `DashboardTemplateDTO` with flat `treeItems` and `EnumDTO` objects — the same format the API uses for GET and SAVE.

### Updating an Existing Dashboard

#### Roundtrip Format

The CLI's `get --json` output is directly roundtrippable with `save --file`:

```bash
# Full roundtrip — no conversion needed
cap templates dashboard-templates get <id> --json > dashboard.json
# Edit dashboard.json as <id>
cap templates dashboard-templates save --file dashboard.json --json
```

The `get --json` output wraps the raw API `DashboardTemplateDTO` in `{ "tenant": "...", "dashboardTemplate": { ... } }`. The `save` command auto-unwraps via the `dashboardTemplate` property.

The `dashboardTemplate` contains a flat `treeItems` array with `EnumDTO` objects — this is the same format the API uses internally.

#### API DTO Contract Reference

The `DashboardTemplateTreeItemDTO` defines the SAVE format:

```
DashboardTemplateSaveRequest (DashboardTemplateDTO):
  UseTabSheet: bool              ← legacy tab flag; root nodes render as tabs
  DashboardStyle: DashboardTemplateCanvasStyleDTO?
    BackgroundColor: string?
    ForegroundColor: string?
    FontFamily: EnumDTO?          ← Theme, Sans, Serif, Mono, Nunito, Roboto, Poppins, Arial
    FontWeight: EnumDTO?          ← Default, Normal, Medium, Semibold, Bold
    FontSize: DashboardLayoutStructuredLengthDTO?   ← 8–96 px/rem
    PagePadding: DashboardLayoutStructuredLengthDTO?   ← space between the app frame and the page; null = standard frame
    HeaderPlacement: EnumDTO?      ← Default (inset), FullWidth (edge to edge, ignores page padding)
    ContentPadding: DashboardLayoutStructuredLengthDTO?
    ContentWidth: EnumDTO?         ← Default, FullWidth, Constrained, Wide
    ContentAlignment: EnumDTO?     ← Default, Start, Center, Stretch
  Header: DashboardTemplateHeaderDTO?               ← dashboard-level title object (NOT a node)
    Title: string?                ← heading text; blank ⇒ falls back to the template name
    Eyebrow: string?              ← metadata line above the title (≤250 chars, plain text)
    Subtitle: string?             ← metadata line below the title (≤250 chars, plain text)
    Badge: string?                ← governance pill (≤250 chars, plain text)
    Style: DashboardTemplateNodeStyleDTO?           ← reuses the node-style slot (header.style.*)
  FilterRegion: DashboardTemplateFilterRegionDTO?   ← stylable org-node/time-period filter container
    Style: DashboardTemplateNodeStyleDTO?            ← reuses the node-style slot
    Position: EnumDTO?            ← Above, Below
    Spacing: DashboardTemplateLayoutSpacingDTO?      ← padding and margin around the filter bar
    Bar: DashboardTemplateFilterBarDTO?              ← backgroundColor, borderColor, borderWidth, padding
    Controls: DashboardTemplateFilterControlsDTO?    ← backgroundColor, foregroundColor, borderColor of the filter buttons
  TabStrip: DashboardTemplateTabStripDTO?            ← stylable canvas-root tab strip
    Style: DashboardTemplateNodeStyleDTO?            ← only meaningful when the canvas resolves to a Tabs layout
    HoverBackgroundColor: string?                    ← tab .nav-link:hover background
    HoverForegroundColor: string?                    ← tab .nav-link:hover text colour
    TabBorderRadius: DashboardLayoutStructuredLengthDTO?   ← each tab's top corners (single value)

DashboardTemplateTreeItemDTO extends TreeNodeDTO:
  IsWidget: bool
  WidgetTemplate: NamedDTO?       ← { "id": "id", "name": "template name" }; required on every widget placement
  WidgetType: EnumDTO?            ← { "id": 2, "name": "XY Chart" }; required on every widget placement
  WidgetSize: EnumDTO?            ← { "id": 2, "name": "50%" }
  SortOrder: int
  NodeLayout: DashboardTemplateNodeLayoutDTO?           ← structural nodes only (layoutMode Tabs is rejected; use useTabSheet; nested sections may take a width to sit in the parent's row, see the dashboard design system)
  NodeStyle: DashboardTemplateNodeStyleDTO?             ← structural nodes only
  PlacementLayout: DashboardTemplatePlacementLayoutDTO? ← widget placements only (layout only; widget chrome lives on the widget template's styleConfiguration)
  Callout: DashboardTemplateCalloutDTO?                 ← structural nodes and Text Block placements only
  LinkedDashboardTemplate: NamedDTO?                    ← widget placements: the dashboard a click opens
  LinkedTabId: Guid?                                    ← optional top-level section of that dashboard, opened as its tab
  LinkedReportTemplate: NamedDTO?                       ← widget placements: the report a click opens (at most one target)
  LinkedTargetCanOpen: bool                             ← read only; save ignores it

TreeNodeDTO extends TreePathDTO:
  Parent: TreePathDTO?            ← { "id": "parent-id" }
  Icon: string?
  BackgroundColor: string?        ← registry color token or #RGB/#RRGGBB/#RRGGBBAA
  Image: ImageDTO?                ← { "type", "fileName", "data" }, 24 KB or less

TreePathDTO extends NamedDTO:
  Path: string?                   ← "Tab->Section->Widget"
```

Use `cap templates dashboard-templates schema --json` for the machine-readable field catalogue and `cap templates dashboard-templates sample --json` for a styled sample. Safe colors are registry tokens from `cap meta lookups get color-tokens` or `#RGB`/`#RRGGBB`/`#RRGGBBAA` hex values. Strict saves reject invalid identifiers, `rgb(...)`/`rgba(...)`, `var(...)`, raw CSS, HTML, scripts, callbacks, and URL values. Excel uploads warn at the cell level and ignore invalid color cells in the JSON and color columns instead of failing the row; the exception is the dashboard's `Card Background Color` and a section's `Background Color`, where a changed value that is not a token or hex is refused. Structured lengths use numeric values with `Px` or `Rem` units, not free-text CSS shorthand.

> **Automation coverage.** The shell-unification objects — the dashboard `header` (`title`/`eyebrow`/`subtitle`/`badge`/`style`), `filterRegion`, and `tabStrip` — are listed in `cap templates dashboard-templates schema --json` and emitted by `sample --json`, and they persist and round-trip through `save`/`create`/`get`. Excel coverage: all three have dedicated workbook columns (`headerJson`, `filterRegionJson`, `tabStripJson`).

#### Shell Styling Fields (header, filter region, tab strip)

These shape the dashboard *shell* — the frame around the widgets. They are additive: omit them and the dashboard renders exactly as before.

**Header** (dashboard-level, NOT a tree item) is the dashboard title plus optional report metadata. Set it on the root `header` property — there is no header node and no `nodeKind`. A blank `title` falls back to the template name; the header renders before any tab strip and replaces the legacy name-based title only when it carries content:

```json
"header": {
  "title": "ESG Performance",
  "eyebrow": "Sustainability Report",
  "subtitle": "Consolidated group results for @[orgNode]",
  "badge": "Confidential",
  "style": { "titleColor": "text-primary", "headerBackgroundColor": "surface-muted" }
}
```

Header text takes the widget text tokens in their stored form — `[metric-guid]`, `[metric-guid]#format(M,2)` (a value in its own number format, including `text`, `number` or `text and number` for a rating on a list unit, which prints its words by default; the header has no token checks, so an unreadable format prints as written), `#trend[metric-guid]`, `@[period]`/`@[period:-1]`, `{narrative-guid}` — plus the selection tokens `@[periods]` (the selected periods as a range, e.g. "Q1–Q3 FY 26"), `@[orgNode]` and `@[interval]`. Never hard-code a period in the header; leave the badge empty, the period picker shows the period. Name the site with `@[orgNode]` in the subtitle:

```json
"header": {
  "title": "Group ESG Overview",
  "subtitle": "Environment, social and governance for @[orgNode]"
}
```

Metric tokens in the header show the **last selected period's** value. Check what viewers see:

```bash
cap reporting dashboards header <dashboard-template-id> --org-node <id> --periods "Q1 FY 26, Q2 FY 26, Q3 FY 26"
# Title: Group ESG Overview
# Subtitle: Environment, social and governance for Operation 2
```

**Filter region** (dashboard-level, not a tree item) styles the filter area, the filter bar inside it and the filter buttons on the bar, and positions it Above or Below the content:

| Field | Styles | Unset |
|-------|--------|-------|
| `style.backgroundColor`, `style.borderColor`, `style.borderWidth`, `style.borderRadius`, `style.shadow` | The filter region's box | No box |
| `style.foregroundColor` | Words on the bar (the reset link and the fixed-filter note), when `bar.backgroundColor` is set | Default colors |
| `style.fontFamily` | The region and every word in the bar and its buttons | Inherited |
| `bar.backgroundColor` | The bar behind the filter buttons | Toolbar grey |
| `bar.borderColor`, `bar.borderWidth` | The line under the bar (single-value width, border-width bounds; 0 hides it) | 1px grey line |
| `bar.padding` | Space inside the bar around the filter buttons, per side (padding bounds); it adds to `spacing.padding`. Left 0 here and in `spacing.padding` lines the first button up with the header | 8px top and bottom, 12px at the sides |
| `controls.backgroundColor`, `controls.borderColor` | The filter buttons (site, period, interval, switches) | White, grey outline |
| `controls.foregroundColor` | Every word and icon in the filter buttons | Default text colors |
| `spacing.padding`, `spacing.margin` | Space around the bar | 1rem 1.5rem padding |
| `style.fontSize`, `style.fontWeight`, `style.typography`, `style.contentBackgroundColor`, `style.headerBackgroundColor`, `style.titleColor`, `style.accentColor`, `style.accentWidth` | Nothing: ignored with a save warning (the bar and its buttons keep their own text size and weight) | — |

The download button keeps its accent. Open, changed and missing-choice highlights on the filter buttons always show.
Pick bar and button colours with readable contrast (WCAG AA); the editor preview shows them as you set them.

```json
"filterRegion": {
  "position": { "id": 1, "name": "Below" },
  "style": { "backgroundColor": "surface-muted", "borderRadius": { "value": 8, "unit": { "id": 0, "name": "Px" } } },
  "bar": { "backgroundColor": "surface-muted", "borderWidth": { "value": 0, "unit": { "id": 0, "name": "Px" } } },
  "controls": { "foregroundColor": "text-primary", "borderColor": "#DDDDDE" }
}
```

**Tab strip** (dashboard-level) styles the canvas-root tab strip, its tabs and the active tab; only meaningful when the canvas renders as Tabs, which the API turns on only through `useTabSheet: true` (`nodeLayout.layoutMode: Tabs` and a canvas `dashboardStyle.layoutMode` are rejected by the validator). The `style` box fields style the strip; its header fields style the **active tab**:

| Field | Styles | Unset |
|-------|--------|-------|
| `style.backgroundColor`, `style.borderWidth`, `style.borderRadius`, `style.shadow` | The strip | Transparent strip, default line |
| `style.foregroundColor`, `style.fontFamily`, `style.fontWeight`, `style.fontSize` | Tab labels | Inherited |
| `style.borderColor` | The strip line and the active tab's side borders | The app border color |
| `style.typography` | Tab spacing: Compact, Standard or Emphasis | The app's tab padding |
| `tabBorderRadius` | Each tab's top corners (single value, same bounds as `borderRadius`) | 4px |
| `hoverBackgroundColor`, `hoverForegroundColor` | A tab on hover | Default hover |
| `style.headerBackgroundColor` | The active tab's background | White |
| `style.titleColor` | The active tab's label | The accent, then the label color |
| `style.accentColor` | The active tab's underline | No underline |
| `style.accentWidth` | The underline's thickness | 2px |
| `style.contentBackgroundColor` | Nothing: ignored with a save warning (the tab body's background is the tab node's `nodeStyle.contentBackgroundColor`) | — |

```json
"tabStrip": {
  "style": {
    "backgroundColor": "surface-muted",
    "foregroundColor": "text-primary",
    "headerBackgroundColor": "surface"
  },
  "tabBorderRadius": { "value": 4, "unit": { "id": 0, "name": "Px" } },
  "hoverBackgroundColor": "surface-muted",
  "hoverForegroundColor": "text-primary"
}
```

#### Designing good-looking dashboards

Defaults already match the Capstone corporate theme, so style only with intent:

- **Start from semantic color tokens** (`surface`, `surface-muted`, `text-primary`, `border`), not raw hex — they stay on-theme and accessible. Reserve hex for the deliberate brand/CI slots described in the dashboard design system.
- **Lean on layout before style.** `nodeLayout.layoutMode: Grid` + `responsive.columns` gives clean alignment; `spacing.gap` tokens (XS–XL) keep rhythm consistent. Reach for colors/borders only after the layout reads well.
- **Establish hierarchy with the dashboard `header`** (title → subtitle; the eyebrow and badge are optional and best left empty) instead of styling many section titles differently.
- **No accents unless asked.** Leave the accent fields unset on the header, tab strip, sections, cards, text blocks and other widgets unless the user asks for accents on that kind of element. Then apply them only there, with one colour, side and width throughout. On the dashboard (`header.style`, `tabStrip.style`, a section's `nodeStyle`) the accent fields are `accentColor` and `accentWidth`; `accentSide` exists only on widget template styles, and a dashboard save refuses it (`UnknownField`).
- **Keep contrast safe.** Any foreground/background pair you set should stay legible; the corporate accent is `primary #064181` (NxGN brand blue) — never the old indigo `#6172f3` or `#787cf4`.
- **Dashboard placement is layout-only.** `placementLayout` (width behaviour, alignment, min-height, spacing, responsive) positions a widget; the widget's frame *and* its chart/card/table internals are both owned by the widget template's own `styleConfiguration` and are not restyled from the dashboard.
- **Use callouts sparingly** for genuine notes/warnings on a section or a Text Block placement (the only places a callout is accepted) — not as decoration.

#### Widget Type Rules (CRITICAL)

`widgetType` is **REQUIRED on ALL widgets**. The validator rejects widget placements that omit it because the frontend and reporting endpoints route by widget type.

A tree item is either a section (`isWidget: false`) or a widget placement (`isWidget: true`). Every widget placement has the same shape:

| Field | Required | Notes |
|-------|----------|-------|
| `widgetTemplate` | Yes | `{ "id": "<id>" }` of a widget template of the same type (`cap templates widget-templates list`) |
| `widgetType` | Yes | One of the types in the [Widget Type table](#enum-reference-tables): Info Card, Pie Chart, XY Chart, AI Summary, Table, Text Block, Gauge |
| `widgetSize` | No | Default width in the section |

There is no Narrative placement: widget type 5 is refused (`WidgetTypeRequired`), and a placement has no `narrative` field. For commentary, place a Text Block widget template.

> **Common errors:**
> - **Missing `widgetType`:** validation fails (`WidgetTypeRequired`); all widget placements must declare their type.
> - **Missing `widgetTemplate`:** validation fails (`WidgetTemplateRequired`); lint reports `WidgetTemplateNotFound` for an id that does not exist in the workspace.
> - **Widget fields on a section:** a section with `widgetTemplate` or `widgetType` is refused (`WidgetFieldsOnSection`).

#### Enum Reference Tables

**Widget Size** (`WidgetSize` EnumDTO):

| Display | EnumDTO |
|---------|---------|
| `25%` | `{"id": 0, "name": "25%"}` |
| `33%` | `{"id": 1, "name": "33%"}` |
| `50%` | `{"id": 2, "name": "50%"}` |
| `66%` | `{"id": 3, "name": "66%"}` |
| `75%` | `{"id": 4, "name": "75%"}` |
| `100%` | `{"id": 5, "name": "100%"}` |

**Widget Type** (`WidgetType` EnumDTO):

| Display | EnumDTO |
|---------|---------|
| `Info Card` | `{"id": 0, "name": "Info Card"}` |
| `Pie Chart` | `{"id": 1, "name": "Pie Chart"}` |
| `XY Chart` | `{"id": 2, "name": "XY Chart"}` |
| `AI Summary` | `{"id": 3, "name": "AI Summary"}` |
| `Table` | `{"id": 4, "name": "Table"}` |
| `Text Block` | `{"id": 6, "name": "Text Block"}` |
| `Gauge` | `{"id": 7, "name": "Gauge"}` |

Id 5 belonged to the retired Narrative placement and is refused.

#### Workflow: Modify an Existing Dashboard

The CLI's `get --json` output is directly roundtrippable — no conversion needed:

```bash
# 1. GET the current dashboard
cap templates dashboard-templates get <id> --json > dashboard.json

# 2. Edit dashboard.json (the treeItems array inside dashboardTemplate):
#    - To ADD a widget: append a new treeItem with the parent section's ID
#    - To REMOVE a widget: delete its treeItem (omitted items get deleted!)
#    - To SWAP a widget: change the widgetTemplate.id to the new template
#    - To RESIZE: change widgetSize to a different EnumDTO
#    - Existing items MUST keep their real IDs
#    - ALL widgets MUST have widgetType EnumDTO

# 3. Save (auto-unwraps the dashboardTemplate wrapper)
cap templates dashboard-templates save --file dashboard.json --json
```

**Important:** The save endpoint uses the flat `treeItems` format (same as create). When modifying an existing dashboard, include **all existing items** (with their real IDs) plus any new items. Omitting existing items will delete them.

#### Rename a Dashboard

Rename without editing the layout payload. The argument is the dashboard template's ID or its exact name:

```bash
# Check first: finds the dashboard and shows the rename, saves nothing (the name check runs on the real rename)
cap templates dashboard-templates rename "Executive Energy Dashboard" --name "Energy Overview" --dry-run
cap templates dashboard-templates rename <id> --name "Energy Overview"
```

A name another dashboard template already uses is refused ("Dashboard template already exists."). Links from other
dashboards' widgets follow the rename, because they point at the ID.

#### Delete a Dashboard

```bash
cap templates dashboard-templates delete <id>
```

`delete` takes the ID only (find it with `cap templates dashboard-templates list`). A dashboard that another
dashboard's widget links to (`linkedDashboardTemplate`) can't be deleted: the API refuses with HTTP 409 and lists the
linking dashboards under `uses`, and the command exits with an error. Remove or change those links first (get, edit
`linkedDashboardTemplate`, save), then delete. Deleting removes the dashboard's sections and placements with it; it
never removes widget templates.

---

## Related Recipes

- [Create Widget Template](./create-widget-template.md) — Create individual widgets ✅
- [Create Metric Wizard](./create-metric.md) — Create metrics for widgets ✅
- [Verify Data](../reporting/verify-data.md) — Confirm widgets and dashboards return expected data ✅
- [Talk to Your Dashboard](../exploration/talk-to-your-dashboard.md) — Analyze dashboard data ✅
- [Deep Dashboard Analysis](../analysis/deep-dashboard-analysis.md) — Cross-metric pattern discovery ✅
