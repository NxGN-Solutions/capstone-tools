# MCP Resources Reference

> Auto-loaded contextual data that eliminates discovery tool calls.

---

## How Resources Work

Resources are **read-only data** that Claude can access automatically. They're loaded into context when relevant, providing background knowledge about the tenant without explicit tool calls.

| Behavior | Details |
|----------|---------|
| **Loaded by** | Claude Desktop (automatic, not user-triggered) |
| **Cache** | Model data: 5 min TTL; Data availability: 1 min TTL |
| **Invalidation** | On tenant switch (`auth_switchTenant`), all caches clear |
| **Format** | JSON |

---

## Resource URIs

### `capstone://user/context`

Current user identity and tenant context.

**Content:**
- `user` (email) and `displayName`
- `currentTenant` with `id` and `name`; left out when no workspace is selected

**Updates:** On authentication or tenant change.

**Use:** Verify authentication state. Understand what the user can access.

---

### `capstone://model/metrics`

A flat list of the metrics in the current workspace, as JSON.

**Content:** `totalCount` (the number of metrics in the workspace) and a `metrics` list holding at most the first 1000
metrics. Each metric has exactly these fields:
- `id`, `name`
- `path` (empty: metrics are a flat list, not a tree)
- `discipline` (the discipline name)
- `unitOfMeasure`, `dataInterval`, `precision`
- `isEditable`

It does not include the metric type (input or calculation), descriptions, formulas, calculation phase or aggregation
methods: use `model_metrics_list` or `model_metrics_get` for those. When `totalCount` is above 1000, use
`model_metrics_list` with `search`, `metricType` or `disciplineId` to reach the rest.

**Cache TTL:** 5 minutes.

**Use:** Answer "what metrics exist?" without calling `model_metrics_list`. Find metric IDs for data queries.

---

### `capstone://model/organization`

Organization structure tree.

**Content:**
- `totalCount`, the tenant's `attributeTypes`, and every org node the signed-in user may see, with `id`, `name`, `icon` and `attributeValues` (in `attributeTypes` order)
- Parent-child relationships (`parentId` and `parentName` per node; both left out for a top-level node)
- Tree paths with `->` between levels (e.g., "Corporate->Region 1->Site A")
- No level or org node template field: work out depth from the number of `->` in `path`, or by following `parentId`

**Cache TTL:** 5 minutes.

**Use:** Answer "what locations exist?" without calling `model_orgNodes_list`. Understand hierarchy depth and structure. Use `parentId`/`parentName` to determine direct parent-child relationships (e.g., "which nodes are direct children of Example Enterprise?").

---

### `capstone://model/disciplines`

Discipline (metric category) hierarchy.

**Content:**
- Every discipline the caller can see (View or Edit grants, plus the disciplines below them), with id, name and path
- No parent ids and no level field: read the hierarchy from `path` (e.g., `Environmental->Energy->Electricity`); depth is the number of `->`
- The discipline attribute types

**Cache TTL:** 5 minutes.

**Use:** Understand how metrics are categorized. Map user questions about "environmental" or "social" to specific disciplines.

---

### `capstone://model/frameworks`

Reporting framework hierarchy.

**Content:**
- All frameworks (GRI, SASB, CDP, TCFD, etc.)
- Framework nodes representing disclosure topics, each with `id`, `name` and `path`
- No parent ids: read the hierarchy from `path`

**Cache TTL:** 5 minutes.

**Use:** Understand which reporting standards are configured. Map metrics to framework disclosures.

---

### `capstone://data/availability`

Data availability by time period, for day periods only.

**Content:**
- `dataInterval`, `earliestDate` and `latestDate` (left out when there is no data), `availablePeriods` and `scope`
- Which day periods have data, across every metric and org node. The resource sends a default request, which asks for day periods; for months, quarters or years call the `data_availability` tool with `dataInterval` (`month`, `quarter` or `year`)

**Cache TTL:** 1 minute (shorter because data changes more frequently).

**Use:** Check whether there is any data and its date range. To find months, quarters or years with data, use the `data_availability` tool.

---

### `capstone://guide/tool-selection`

Decision guide for choosing the right Capstone tool based on user intent.

**Content:**
- **Quick decision matrix** — maps common needs (monthly totals, ad-hoc queries, visual charts, etc.) directly to the right tool and key parameter
- Step-by-step decision tree: SEE → DATA → special cases
- Common scenario walkthroughs (monthly summaries, weekly trends, site comparisons)
- Key parameter guide (dataInterval, time periods, orgNodeIds)
- Resource cross-references

**Cache TTL:** None (static content, never changes).

**Use:** Consult when deciding which tool to call for a user's question. Start with the decision matrix for fast routing. Especially useful for distinguishing between `data_computedValues_list` (template-based), `data_computedValues_query` (ad-hoc by metric ID), and `reporting_dashboards_getData` (full dashboard export).

---

## Resource Usage Strategy

### Before Tools

Check resources first to avoid unnecessary tool calls:

```
1. Check capstone://model/metrics → already know metric names and IDs
2. Check capstone://model/organization → already know org node IDs
3. Call data_availability (dataInterval: "quarter") → know which quarters have data
4. Call data_computedValues_list → get the actual values
```

Without resources, this would require 3 discovery tool calls before the data query.

### Fallback

If a resource returns an error (e.g., not authenticated), fall back to the corresponding tool:

| Resource | Fallback Tool |
|----------|--------------|
| `capstone://user/context` | `auth_whoami` |
| `capstone://model/metrics` | `model_metrics_list` |
| `capstone://model/organization` | `model_orgNodes_list` |
| `capstone://model/disciplines` | `model_disciplines_list` |
| `capstone://model/frameworks` | `model_frameworks_list` |
| `capstone://data/availability` | `data_availability` |

---

## See Also

- [SKILL.md](../SKILL.md) — Quick start with resources
- [Tools Reference](./tools.md) — Full tool documentation
