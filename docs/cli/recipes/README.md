# CLI Recipes

> Step-by-step workflows for common Capstone tasks.

---

## Platform Support

Recipes work on **Windows (PowerShell), macOS, and Linux**. All examples use `cap` as the command name — substitute `.\cap.exe` on Windows when running from an extracted package.

For shell-specific syntax translation (environment variables, JSON input, file paths), see the **[Cross-Platform CLI Guide](../reference/platform-guide.md)**.

## How Recipes Work

Recipes are **step-by-step guides** that Claude follows to accomplish multi-step tasks. Each recipe:

1. **Checks prerequisites** — What information is needed before starting
2. **Executes commands** — In the right order with error handling
3. **Synthesizes results** — Combines data into meaningful insights

### When to Use Recipes vs Direct Commands

| Situation | Approach |
|-----------|----------|
| Multi-step analysis | Use a recipe |
| Creating entities with dependencies | Use a recipe |
| Simple data retrieval | Direct command |
| Single entity lookup | Direct command |

### Recipe Format

Each recipe includes:
- **When to Use** — Trigger phrases and scenarios
- **Required Context** — Information needed (will ask if missing)
- **Step-by-Step** — Commands with expected outputs
- **Example Interaction** — Complete worked example

---

## Recipe Categories

### Exploration (Discovery)

| Recipe | Description | Status |
|--------|-------------|--------|
| [Discover Tenant Structure](./exploration/discover-tenant-structure.md) | Explore org hierarchy, disciplines, frameworks, metrics | ✅ Available |
| [Talk to Your Data](./exploration/talk-to-your-data.md) | Analyze specific metrics over time | ✅ Available |
| [Talk to Your Dashboard](./exploration/talk-to-your-dashboard.md) | Get insights from dashboard widgets | ✅ Available |
| [Check Data Completeness](./exploration/check-completeness.md) | Audit data quality and coverage | ✅ Available |
| [Find Who Changed a Setup Item](./exploration/find-who-changed-setup.md) | Who changed an input, site, template or user, when, how, and from what | ✅ Available |

### Analysis

| Recipe | Description | Status |
|--------|-------------|--------|
| [Compare Operations](./analysis/compare-operations.md) | Compare Site A vs Site B | ✅ Available |
| [Dashboard Comparison](./analysis/dashboard-comparison.md) | Compare dashboard data across periods or locations | ✅ Available |
| [Deep Dashboard Analysis](./analysis/deep-dashboard-analysis.md) | Comprehensive cross-metric pattern discovery | ✅ Available |
| [Find Trends](./analysis/find-trends.md) | Time-series trend analysis | ✅ Available |
| [Spot Anomalies](./analysis/spot-anomalies.md) | Detect outliers and unusual values | ✅ Available |
| [Target Gap Analysis](./analysis/target-gap-analysis.md) | Actual vs target performance | ✅ Available |

### Reporting

| Recipe | Description | Status |
|--------|-------------|--------|
| [Verify Data](./reporting/verify-data.md) | Confirm widgets, dashboards, and reports return expected data | ✅ Available |
| [Generate Narrative](./reporting/generate-narrative.md) | AI-written performance summary | ✅ Available |
| [Review Data Changes](./reporting/review-data-changes.md) | What changed at a site: values, locks and decisions, who and how | ✅ Available |

### Configuration

| Recipe | Description | Status |
|--------|-------------|--------|
| [Create Metric Wizard](./configuration/create-metric.md) | Guided metric creation | ✅ Available |
| [Create Calculation](./configuration/create-calculation.md) | Formula-based derived metrics | ✅ Available |
| [Create Narrative](./configuration/create-narrative.md) | Text disclosure with its roll-up settings, a data feed or an AI summary | ✅ Available |
| [Build a Framework](./configuration/build-framework.md) | Set up a framework tree and its attribute types, by hand or Excel; move and delete items | ✅ Available |
| [Build an Org Structure](./configuration/build-org-structure.md) | Attribute types and org nodes: create, rename, move, delete, Excel load | ✅ Available |
| [Map Metrics to Frameworks](./configuration/map-metrics-to-frameworks.md) | Link, unlink, copy and Excel-map metrics to framework items | ✅ Available |
| [Set Site Overrides and Exclusions](./configuration/set-site-overrides-and-exclusions.md) | A metric or narrative that differs, or does not apply, at one org node | ✅ Available |
| [Create an Org Node Template](./configuration/create-org-node-template.md) | Another org structure from attribute filters and groupings: lint, create, check the tree, give groups a total | ✅ Available |
| [Create a Capture or Report Template](./configuration/create-capture-or-report-template.md) | Build a capture sheet or a report grid: sample, lint, resolve, create, verify | ✅ Available |
| [Create Widget Template](./configuration/create-widget-template.md) | Create InfoCard, PieChart, XYChart, TextBlock, Table, and Gauge widgets | ✅ Available |
| [Configure Info Card Styles](./configuration/configure-info-card-styles.md) | Style KPI, comparison, alert, tinted, accent, and full-bleed Info Cards | ✅ Available |
| [Configure Gauge Styles](./configuration/configure-gauge-styles.md) | One KPI at one site on a dial of its ranges: shape, scale, range colours and room | ✅ Available |
| [Build Dashboard](./configuration/build-dashboard.md) | Assemble widgets into a dashboard | ✅ Available |
| [Export to Excel](./configuration/export-to-excel.md) | Bulk export/import via Excel | ✅ Available |
| [Set Up Data Source](./configuration/set-up-data-source.md) | Configure external data integrations | ✅ Available |
| [Manage API Keys](./configuration/manage-api-keys.md) | Create, list, rotate, and delete API keys | ✅ Available |
| [Manage Users](./configuration/manage-users.md) | Add or update users and their access in bulk from Excel, then check one | ✅ Available |
| [Create and Configure a Tenant](./configuration/create-tenant.md) | Create a tenant, its calendar, approval levels and who can join; change or delete it | ✅ Available |
| [Configure a Tenant's AI](./configuration/configure-ai.md) | AI on/off, key source, provider, model, key tests and usage | ✅ Available |
| [Set Up a Notification Rule](./configuration/set-up-notification-rule.md) | A reminder or alert email: template, rule, lint, recipients, runs and delivery log | ✅ Available |

### Data Management

| Recipe | Description | Status |
|--------|-------------|--------|
| [Seed Tenant](./data-management/seed-tenant.md) | Full tenant seeding from approved Excel workbooks | ✅ Available |
| [Enter Data](./data-management/enter-data.md) | Manual data entry workflow | ✅ Available |
| [Capture Narrative Text](./data-management/capture-narrative-text.md) | Write, approve or fix narrative text and read its roll-up | ✅ Available |
| [Bulk Import Data](./data-management/bulk-import.md) | Excel upload workflow | ✅ Available |
| [Back Up and Restore](./data-management/backup-restore.md) | Excel download/upload backup and restore, in dependency order | ✅ Available |
| [Raise a Change Request](./data-management/raise-change-request.md) | Propose new values for locked data, submit and follow them | ✅ Available |
| [Review Approvals](./data-management/review-approvals.md) | Change request approval workflow | ✅ Available |
| [Bulk Validate Data](./data-management/bulk-validate-data.md) | Approve or reject a template scope in one run | ✅ Available |
| [Close a Reporting Period](./data-management/close-reporting-period.md) | Lock a period range, check it, and open a gap for a correction | ✅ Available |

---

## Selecting a Recipe

### By User Intent

| User Says... | Recipe |
|--------------|--------|
| "Analyze our [metric] data..." | Talk to Your Data |
| "What insights from the [dashboard]..." | Talk to Your Dashboard |
| "Analyze the entire [dashboard]..." | Deep Dashboard Analysis |
| "Find correlations across all metrics…" | Deep Dashboard Analysis |
| "How does Q1 compare to Q4..." | Dashboard Comparison |
| "Compare [location A] vs [location B] dashboard…" | Dashboard Comparison |
| "Compare [location A] vs [location B]..." | Compare Operations |
| "How is [metric] trending…" | Find Trends |
| "Any unusual values in..." | Spot Anomalies |
| "Are we on track for [target]..." | Target Gap Analysis |
| "What data is missing for..." | Check Data Completeness |
| "Who changed [input/template/site]…" | Find Who Changed a Setup Item |
| "Does this widget have data..." | Verify Data |
| "Verify the dashboard shows values…" | Verify Data |
| "Check if my calculation is computing…" | Verify Data |
| "Test the widget I just created…" | Verify Data |
| "Write a summary of..." | Generate Narrative |
| "What metrics/orgs/frameworks exist..." | Discover Tenant Structure |
| "I need to create a metric for..." | Create Metric Wizard |
| "Create a calculation for..." | Create Calculation |
| "Create a capture sheet / report grid for..." | Create a Capture or Report Template |
| "Why does my new metric not show in the report?" | Create a Capture or Report Template |
| "Create a chart/widget for..." | Create Widget Template |
| "Add an InfoCard/PieChart/XYChart/TextBlock/Table/Gauge..." | Create Widget Template |
| "Style/customize an Info Card..." | Configure Info Card Styles |
| "Make a warning/tinted/accent KPI card..." | Configure Info Card Styles |
| "Show a KPI against its ranges on a dial..." | Configure Gauge Styles |
| "Build a dashboard for..." | Build Dashboard |
| "Export metrics to Excel..." | Export to Excel |
| "Connect to our database or ERP..." | Set Up Data Source |
| "Record/enter [value] for..." | Enter Data |
| "Import this Excel file..." | Bulk Import Data |
| "Seed/set up a fresh tenant…" | Seed Tenant |
| "Upload all the implementation workbooks…" | Seed Tenant |
| "Review/approve pending requests…" | Review Approvals |

### By Task Type

| Task | Available Recipes |
|------|-------------------|
| **Discover what exists** | Discover Tenant Structure |
| **Analyze data** | Talk to Your Data, Find Trends, Compare Operations, Deep Dashboard Analysis |
| **Compare data** | Dashboard Comparison, Compare Operations |
| **Quality check** | Check Data Completeness, Spot Anomalies |
| **Track targets** | Target Gap Analysis |
| **Verify data flows** | Verify Data |
| **Generate reports** | Generate Narrative, Talk to Your Dashboard |
| **Create configuration** | Create Metric Wizard, Create Calculation, Create a Capture or Report Template, Create Widget Template, Configure Info Card Styles, Build Dashboard, Set Up Data Source |
| **Bulk edit via Excel** | Export to Excel |
| **Enter/import data** | Enter Data, Bulk Import Data |
| **Seed a tenant** | Seed Tenant |
| **Manage approvals** | Review Approvals |

---

## All Recipes Available

All 38 recipes are now fully functional. The `reporting` commands shipped 2026-01-28. Dashboard analysis recipes added 2026-01-30. Seed Tenant recipe added 2026-02-07. Configuration recipes (calculations, dashboards, Excel, data sources) added 2026-02-07. Info Card style recipes added 2026-06-23.

---

## Recipe Directory Structure

```
recipes/
├── README.md              # This file
├── exploration/
│   ├── discover-tenant-structure.md
│   ├── talk-to-your-data.md
│   ├── talk-to-your-dashboard.md
│   └── check-completeness.md
├── analysis/
│   ├── compare-operations.md
│   ├── dashboard-comparison.md
│   ├── deep-dashboard-analysis.md
│   ├── find-trends.md
│   ├── spot-anomalies.md
│   └── target-gap-analysis.md
├── reporting/
│   ├── verify-data.md
│   ├── generate-narrative.md
│   └── review-data-changes.md
├── configuration/
│   ├── build-dashboard.md
│   ├── build-framework.md
│   ├── build-org-structure.md
│   ├── configure-gauge-styles.md
│   ├── configure-info-card-styles.md
│   ├── create-calculation.md
│   ├── create-tenant.md
│   ├── create-capture-or-report-template.md
│   ├── create-org-node-template.md
│   ├── create-metric.md
│   ├── create-narrative.md
│   ├── create-widget-template.md
│   ├── export-to-excel.md
│   ├── map-metrics-to-frameworks.md
│   ├── set-site-overrides-and-exclusions.md
│   └── set-up-data-source.md
└── data-management/
    ├── seed-tenant.md
    ├── enter-data.md
    ├── capture-narrative-text.md
    ├── bulk-import.md
    ├── backup-restore.md
    ├── raise-change-request.md
    ├── review-approvals.md
    ├── bulk-validate-data.md
    └── close-reporting-period.md
```

---

## See Also

- [SKILL.md](../SKILL.md) — Vocabulary translation and CLI overview
- [Commands Reference](../reference/commands.md) — Quick command lookup
- [Template Selection Guide](../reference/template-selection.md) — Choose capture/report/widget/dashboard workflow first
- [Glossary](../reference/glossary.md) — Term definitions
