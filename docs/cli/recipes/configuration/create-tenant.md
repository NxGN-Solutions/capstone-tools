# Recipe: Create and Configure a Tenant

> Create a tenant, set its reporting calendar, approval levels and who can join, change it later, and delete it,
> through `cap system tenants`.

## When to Use

- "Set up a new tenant for a client"
- "Add a change-request approval level"
- "Our fiscal year starts in October, not January"
- "Let people ask to join the tenant"
- "Delete the test tenant"

## Required Context

- [ ] Signed in with `cap auth login` (the tenant is created for, and first joined by, the person signed in)
- [ ] **System Manage** to create and save tenants, **System Delete** to delete one
- [ ] The tenant's name, the month its fiscal year starts, its first year and the reporting periods people capture in
- [ ] `jq`, or any editor, to change the JSON files

Plan the fiscal year start and the reporting periods before data is captured. Removing a reporting period later
deletes the values captured in it, and a new fiscal year start leaves captured values at their old period starts.

---

## Step-by-Step

### Step 1: Start from the sample

```bash
cap system tenants sample --json > sample.json
cap system tenants schema --json        # required and optional fields
```

The sample's `payload` is a tenant ready to create: January fiscal year, first year 2024, Month, Quarter and Year
periods, one validation level and one change-request level (both First Wins), and one placeholder user.

### Step 2: Fill in the tenant

```bash
jq '.payload | .name = "Northwind Operations" | .firstMonth = {"id": 7} | .users = []' sample.json > tenant.json
```

| Field | What to set |
|-------|-------------|
| `name` | The tenant's name; at most 250 characters |
| `firstMonth` | The fiscal year's first month, `{"id": 1}` (January) to `{"id": 12}` |
| `firstDay` | The first day of the week, `{"id": 0}` (Sunday) to `{"id": 6}` (Saturday) |
| `firstYear`, `lastYear` | The model's first and last fiscal years, named by the calendar year they end in. Selectable periods, calculations and data feeds stop at the end of `lastYear`; without it they run to the end of the fiscal year after the current one. Uploads do not check it: a value for a later period is saved but never calculated |
| `timePeriodTypes` | At least one of `{"id": 0}` Day, `1` Week, `2` Month, `3` Quarter, `4` Year |
| `validationLevels`, `changeRequestLevels` | `name`, `sortOrder` and `approvalRule`: `{"id": 0}` First Wins or `{"id": 1}` Consensus |
| `provisioningMode` | Who can join: `{"id": 0}` Manual (an administrator adds each member, the default), `1` Auto (added on first sign-in, with the `defaultRoleTemplate` roles), `2` Approval (people ask, an administrator approves) |
| `domainAllowlist` | Email domains people sign in from, for example `["example.com"]` |
| `users` | Leave empty: you become the first member, with your current roles |

Keep at least one change-request level: without one nobody can approve a change request, and submitted requests wait
until a level is added.

### Step 3: Create it, once

```bash
cap system tenants create --file tenant.json
```

```
Tenant saved: <tenant-id>
```

A name must not already belong to a tenant, including one you are not a member of. Names that differ only in spaces
or punctuation, or in letter case, count as the same name. A taken name is refused and nothing changes:

```
Error: Failed to save tenant: HTTP 400 One or more errors occurred!
  statusCode: 400
  errors:
    - name: A tenant called 'Northwind Operations' already exists. Open it to change it, or pick another name.
```

The command exits with code 2.

If you belong to that tenant, `get` it and `save` the file to change it; otherwise pick another name or ask that
tenant's administrator.

### Step 4: Check it

```bash
cap system tenants list
cap system tenants get <tenant-id> --json
```

The new tenant is in `list`, and `get` shows you as its member (`"isSelected": true` with your roles). To work in it:

```bash
cap auth switch-tenant <tenant-id>
```

### Step 5: Change it later

Edit the file `get` prints and save it back. `save` reads the `get --json` output as it is.

```bash
cap system tenants get <tenant-id> --json > current.json
jq '.tenant.changeRequestLevels += [{"name": "Finance", "sortOrder": 2, "approvalRule": {"id": 1}}]
    | .tenant.provisioningMode = {"id": 2}' current.json > edited.json
cap system tenants save --file edited.json
```

```
Tenant saved: <tenant-id>
```

- **Members are replaced** by the users with `"isSelected": true` in the file. Tick (`true`) or untick (`false`) people
  in the list `get` printed; don't write a new list. Saving the tenant you are signed in to keeps you as long as you stay in that list.
  A ticked member whose email domain is not in `domainAllowlist` (when that list is not empty) is refused, naming the
  person under `users`, for example `- users: Jane Doe (jane@example.com): Email domain is not allowed for this
  organization.` (exit code 2). Add the domain to `domainAllowlist` or untick them, then save again.
- **Removing a reporting period** from `timePeriodTypes` deletes the input values captured in it, permanently.
- Calculations restart only when the calendar changes (first month, first day, years or reporting periods).
- AI settings are left as they are; change them with [Configure a Tenant's AI](./configure-ai.md).

To change only the fiscal year start or the first day of the week:

```bash
cap system tenants fiscal-config update --first-month 10 --tenant-id <tenant-id>
```

```
Tenant fiscal configuration updated; recalculation queued.
```

### Step 6: Delete a tenant

Deleting removes the tenant and all its data permanently. You can't delete the tenant you are signed in to:

```bash
cap auth switch-tenant <another-tenant-id>
cap system tenants delete <tenant-id>          # asks to confirm; --yes skips the question in scripts
```

```
Tenant deleted.
```

---

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `Switch to another tenant before deleting this tenant.` (exit code 2) | You are signed in to the tenant you are deleting | `cap auth switch-tenant` to another tenant, then delete |
| `Tenant ID is required for save. Use create for new tenants.` | The file has no `id` | Save the file `get --json` printed, or use `create` |
| `TimePeriodTypes must contain at least one interval` | `timePeriodTypes` is empty | Keep at least one period |
| `A tenant called '...' already exists.` | The name, or one that differs only in case, spaces or punctuation, belongs to a tenant | Pick another name, or, if you belong to that tenant, `get` it and `save` it to change it |
| Change requests stay waiting | The tenant has no change-request level, or nobody holds one | Add a level (Step 5) and grant it under the user's data permissions |

## Related

- [Configure a Tenant's AI](./configure-ai.md)
- [Seed Tenant From Excel](../data-management/seed-tenant.md): load the model and data once the tenant exists
- [Commands: Tenants](../../reference/commands.md#tenants)
