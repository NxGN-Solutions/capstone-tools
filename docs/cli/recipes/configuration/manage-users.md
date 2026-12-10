# Recipe: Manage Users

> Add or update users and their access in bulk from Excel with `cap security users`, then check one person.

## When to Use

- "Add these people to the tenant"
- "Give the site managers View on their sites"
- "Grant the new dashboard to the reporting team"
- "What can this person see?"

## Required Context

- [ ] Authenticated session (`cap auth login`) in the tenant the users belong to
- [ ] `Security.View` to download and check users; `Security.Manage` to upload
- [ ] The people's emails, and the role, template and site or discipline names they need

The CLI has no single-user save or remove. To remove someone from the tenant, use the web app (**Security → Users**).

---

## Step-by-Step

### Step 1: Download the current users

Always start from a downloaded workbook. Names, time zone and roles are taken from each row as written, so a
hand-made workbook that leaves them out clears them.

```bash
cap security users download-excel -o users.xlsx --json
```

### Step 2: Edit the workbook

Edit `users.xlsx` (in Excel, or with a script). One row per person; match is on `Email`.

- **New person:** add a row with `Email`, `First Name`, `Surname`, `Default Language` (a code from
  `cap auth languages`) and `Roles`. Uploading it creates the person in the sign-in service.
- **Roles:** role names separated by `;`. They replace the person's roles. Roles you may not assign stay as they are.
  A blank cell removes every role, and a person with no role cannot sign in to this tenant.
- **Templates:** names in `Spreadsheet Capture Templates`, `Spreadsheet Report Templates`, `Dashboard Templates`,
  `Org Node Templates`, separated by `;`. An empty cell removes that kind; deleting the column keeps everyone's
  templates of that kind.
- **Data permissions:** edit the `View Permissions`, `Edit Permissions`, `Data Validation Permissions`,
  `Change Request Permissions` and `Data Owner Permissions` columns. Each entry is `Org node path | Discipline path`,
  plus `| Level` for validation and change request levels; separate entries with `;`. A grant on a site or discipline
  covers everything below it.
- **Do not edit or delete** the older `... Org Node Paths`, `... Discipline Paths` and `... Level` columns, and do not
  delete a `... Permissions` column: without one, the upload rebuilds that kind from the older columns, which can grant
  more than before.
- **Authorize all** grants cannot be set here; each person keeps the ones they have.
- Rows you delete from the workbook leave those people unchanged. Every row's default tenant becomes the current tenant.
  Delete the rows of people whose access is wider than yours (see below): their rows would report a grant error even
  though they keep that access.

You can grant only what you may hand out yourself; [Commands: Users](../../reference/commands.md#users) lists the limits.

### Step 3: Upload

```bash
cap security users upload-excel -f users.xlsx --json
```

| Exit code | Meaning |
| --- | --- |
| `0` | Every row saved, no errors |
| `6` | At least one row saved, with row errors; `uploadErrors` lists them by row, column and message. A row with only a grant warning was still saved |
| `2` | Nothing saved (for example a required column is missing) |

Fix the rows `uploadErrors` names and upload again; rows that already saved are simply saved again.

### Step 4: Check one person

```bash
cap security users get someone@example.com
```

It shows their roles, the templates selected for them, how many data permissions they have in this tenant, and which
**Authorize all** scopes they hold (directly or through a role). `--json` lists each data permission by org node and
discipline id only; to read them as site and discipline paths, download the workbook again and look at the person's
`... Permissions` columns.

---

## Related

- [Commands: Users](../../reference/commands.md#users): every column and rule
- [Manage API Keys](./manage-api-keys.md): keys use the same grant limits
- [Export to Excel](./export-to-excel.md): the general download and upload workflow
