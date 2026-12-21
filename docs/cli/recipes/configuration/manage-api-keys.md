# Recipe: Manage API Keys

> Create, list, rotate, delete and clean up Capstone API keys with `cap auth apikey`.

## When to Use

- "Create an API key for the CLI / MCP / an integration"
- "Rotate this key"
- "Delete a disposable key" or "clean up old test keys"
- "Give a key explicit data or template grants"

## What a key is

An API key signs a client in to **one tenant** without a person logging in. The sign-in service (Identity) issues it and
keeps its secret; Capstone never shows the secret again after create or rotate. A key cannot be edited: to change its
roles or grants, delete it and create a new one.

- **Permissions are fixed at create** from the roles you pick, and never more than you hold yourself. Later changes to
  those roles do not reach the key. If the key's owner loses a permission, the key loses it too.
- **Data and template grants:** with `ApiKeys.Manage` you choose them in a grants file. Without it, the key gets a copy
  of your own template grants and data permissions instead of the file's. The file's `scopePermissions` still apply,
  capped at what you hold.
- A key can never hold the **Data Owner** data permission or the **All Data (Owner)** scope. A key receives no mail,
  and both mark who receives mail. Create refuses them, and a role carrying All Data (Owner) gives the key nothing.
- While `CAPSTONE_API_KEY` is set, the CLI and MCP use the key, even when you are also signed in with OAuth.

## Required Context

- [ ] Signed in (`cap auth login`) with `ApiKeys.Create`, or an existing key that holds it
- [ ] The id of at least one role for the key (Step 1)
- [ ] Optional, `ApiKeys.Manage` only: a grants file (Step 2b)

---

## Step-by-Step

### Step 1: Find a role id

The CLI has no role list. Read the id from a user who holds the role, for example yourself (needs `Security.View`):

```bash
cap security users get you@example.com --json | jq '.user.roles'
# [ { "id": "3f0c…", "name": "Data Capturer" } ]
```

Pick a role whose permissions you all hold yourself; one of your own roles always works. A role that grants a permission
you lack is refused. Without `Security.View` you cannot read users: create the key on the web **API keys** screen,
which lists the roles you may give by name, or ask an administrator for the role id.

### Step 2a: Create

Run create **without `--json`**. Standard output carries only the secret, once; the description, prefix and expiry go
to standard error. Write the secret straight to a private file:

```bash
cap auth apikey create \
  --description "CLI automation" \
  --expires 90 \
  --role <role-id> \
  > capstone-key.txt
chmod 600 capstone-key.txt
```

- `--description` is required (at most 500 characters).
- `--expires` is in days, 1–365 (default 90).
- Repeat `--role` for more roles.

`--json` never contains the secret: it returns `id`, `name`, `keyPrefix`, `expiryDate`, `"secretRedacted": true` and a
`secretDelivery` note.
A key created with `--json` is unusable, so delete it (Step 5) and create it again without `--json`.

### Step 2b: Create with explicit grants (`ApiKeys.Manage`)

```bash
cap auth apikey create \
  --description "scoped ingest" \
  --expires 30 \
  --role <role-id> \
  --grants-file grants.json \
  > capstone-key.txt
```

`grants.json` holds any of these collections (each may be left out or empty):

```json
{
  "dataPermissions": [
    { "orgNodeId": "<org-node-id>", "disciplineNodeId": "<discipline-id>", "permissionType": "Edit" }
  ],
  "spreadsheetCaptureTemplates": [ { "id": "<capture-template-id>", "isSelected": true } ],
  "spreadsheetReportTemplates": [],
  "dashboardTemplates": [ { "id": "<dashboard-template-id>", "isSelected": true } ],
  "orgNodeTemplates": [],
  "scopePermissions": [ { "code": "nxgn.capstone.templates.capture.unrestricted", "isSelected": true } ]
}
```

- **Data permissions:**
  - `permissionType` is `View`, `Edit`, `DataValidation` or `ChangeRequestApproval`.
  - The last two take their approval level as `dataValidationLevelId` or `changeRequestValidationLevelId`.
  - Org node and discipline ids come from `cap masterdata org-nodes list` and `cap masterdata disciplines list`.
  - An entry gives that one site and discipline only: to give the sites or disciplines below it, add an entry for each
    pair. A grants file saved when a grant still covered everything below it lists the parent pairs only: fetch the
    key's grants again before reusing it.
- **Templates:** ids come from `cap templates capture-templates list`, `report-templates list`,
  `dashboard-templates list` and `org-node-templates list`. A template that is not active in this tenant is refused.
- **Scopes:** `scopePermissions` are the **Authorize all** codes, as `cap security users get --json` lists them under
  `scopePermissions`.
- **Ceiling:** you can grant only what you hold yourself. Cells and templates outside your own access are dropped.

### Step 3: List

```bash
cap auth apikey list --json
```

Every key in the tenant, with `id`, description, prefix, owner, roles, status, expiry and last use. The table output
has no id column, so use `--json` to get the id for Steps 4 and 5.

### Step 4: Rotate

Rotation issues a new secret with the same roles and grants, and **the old secret stops working immediately**. Update
every client that uses it right away. Run without `--json` so the new secret is printed:

```bash
cap auth apikey rotate <api-key-id> --force > capstone-key.txt
chmod 600 capstone-key.txt
```

The new key has a new id. With `ApiKeys.Create` you can rotate only keys you own; `ApiKeys.Manage` rotates any key.

### Step 5: Delete

```bash
cap auth apikey delete <api-key-id> --force
```

With `ApiKeys.View` you can delete only keys you own; `ApiKeys.Delete` deletes any key. Without `--force`, the command
asks for confirmation.

### Step 6: Clean up in bulk

`prune` is a dry run unless you add `--force`. It needs at least one filter; when you give several, a key must match
all of them.

```bash
cap auth apikey prune --name-prefix "e2e-"            # review what matches
cap auth apikey prune --name-prefix "e2e-" --force    # delete those matches
cap auth apikey prune --expired --force
cap auth apikey prune --older-than-days 180
```

`--name-prefix` matches the start of the description, ignoring case.

## Use the key

```bash
export CAPSTONE_API_KEY="$(head -n 1 capstone-key.txt)"
cap auth apikey list --json > /dev/null && echo "key works"
```

Any command uses the key while `CAPSTONE_API_KEY` is set; no login is needed. `cap auth login --with-api-key` switches the CLI's saved login to the key without storing it: afterwards, with the
variable unset, commands report "Authentication required" until you run `cap auth login` again. With `--persist` the key
is stored and keeps working without the variable.

The key works only in the tenant it was created in; `auth switch-tenant` is refused.
