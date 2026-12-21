# Recipe: Manage Users

> Add or update users and their access in bulk from Excel with `cap security users`, or change one person's access
> from a JSON file, then check them.

## When to Use

- "Add these people to the tenant"
- "Give the site managers View on their sites"
- "Grant the new dashboard to the reporting team"
- "Give this person one more site, or tick an **Authorize all** box for them"
- "What can this person see?"

## Required Context

- [ ] Authenticated session (`cap auth login`) in the tenant the users belong to
- [ ] `Security.View` to download and check users; `Security.Manage` to upload; both to save
- [ ] The people's emails, and the role, template and site or discipline names they need

Use the workbook to add people and for changes across many people. Use
[Change one person's access](#change-one-persons-access) for one person, for **Authorize all** boxes, and for a person
with more grants than one workbook cell holds. The CLI has no remove: to remove someone from the tenant, use the web
app (**Security → Users**).

A role does not always bring the **Authorize all** boxes its name suggests; a person with only **Data Capturer**, for
example, may still need View, Edit and capture templates ticked. Check with `get` (Step 4) and tick them with `save`.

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
- **Data permissions:** edit the `View Grants`, `Edit Grants`, `Data Validation Grants`, `Change Request Grants` and
  `Data Owner Grants` columns. Each entry is `Org node path | Discipline path`, plus `| Level` for validation and change
  request levels; separate entries with `;`. An entry gives that one site and discipline. Add ` (and below)` after a
  path to give every site or discipline below it too, for example
  `Mining Group (and below) | Environmental (and below)`; a download writes whole branches that way.
- A workbook downloaded before the columns were renamed (`View Permissions` and so on) still uploads: in those columns
  every entry gives the site and discipline and everything below them, as it did then.
- **Do not edit or delete** the older `... Org Node Paths`, `... Discipline Paths` and `... Level` columns, and do not
  delete a `... Grants` column: without one, the upload rebuilds that kind from the older columns, which can grant
  more than before.
- **Authorize all** grants cannot be set here; each person keeps the ones they have. Set them with
  [Change one person's access](#change-one-persons-access).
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
`... Grants` columns, or run `save --dry-run` on an edited file (below), which names each change by path where you may read it.

---

## Change one person's access

Always in this order: get, edit, dry run, save. The dry run is what shows you a change someone else made since your
get; a save without it would overwrite that change and only report it afterwards.

### 1. Get the person

```bash
cap security users get someone@example.com --json > someone.json
```

The file is for this tenant only: its ids mean nothing in another tenant, and `save` refuses it there.

### 2. Edit the file

- **Data permissions:** add or remove entries in `user.dataPermissions`. Each entry is one `orgNodeId`,
  `disciplineNodeId` and `permissionType` (`View`, `Edit`, `DataValidation`, `ChangeRequestApproval`, `DataOwner`),
  plus `dataValidationLevelId` or `changeRequestValidationLevelId` for the two level types. Copy an existing entry for
  the shape; a new entry needs no `id`. Org node and discipline ids come from `cap masterdata org-nodes list --json`
  and `cap masterdata disciplines list --json`; level ids from `cap data lookups get change-request-validation-levels
  --json` and the `validationLevels` of `cap system tenants get <tenant> --json`, or from an entry the person already
  has. An entry gives that one site and discipline only: to give the sites or disciplines below it, add an entry for
  each pair (the workbook's ` (and below)` does this for you). Start from a file you have just fetched: a file saved
  when a grant still covered everything below it lists the parent pairs only, and saving it again removes the pairs
  below.
- **Authorize all:** in `user.scopePermissions`, set `isSelected` to `true` or `false`. Leave `isDirect` alone (it is
  read-only) and leave rows with `isInheritedFromRole: true` to their role.
- **Roles, templates, profile:** edit `roles`, the `isSelected` of each template, or the name fields. Everything in the
  file is saved as written, so change only what you mean to.

### 3. Dry run

```bash
cap security users save --file someone.json --dry-run
```

It lists every change against the person as they are now, by site and discipline path (ids where you may not read the
site or discipline), and saves nothing. Anything you did not mean to change (for example a role someone added after
your get): get again and redo the edit.

### 4. Save

```bash
cap security users save --file someone.json --json
```

| Exit code | Meaning |
| --- | --- |
| `0` | Saved and read back as sent, or nothing to save |
| `6` | Saved, but `notStored` lists something not stored as sent |
| `2` | Refused before saving: wrong tenant, not `get` output, or the person is gone |

Any other exit code is an error from the server. If the message starts "Saved, but failed to read the user back", the
save went through: run `get` to check the person.

`notStored` is not an error to retry. Each entry has a reason:

- A grant beyond what you may hand out ([Commands: Users](../../reference/commands.md#users) lists the limits). Such
  a grant also stays when you remove it from the file, and shows as removed.
- A template no longer in the tenant.
- An **Authorize all** box you unticked that a wider grant still covers (an all-data grant covers View, Edit,
  Validation and Change request validation; an all-templates grant covers the four template boxes), or that a role in
  the same file gives.
- Someone changed the person between your save and the read back.

A person without a default tenant cannot be saved: set one in the web app first.

---

## Related

- [Commands: Users](../../reference/commands.md#users): every column and rule
- [Manage API Keys](./manage-api-keys.md): keys use the same grant limits
- [Export to Excel](./export-to-excel.md): the general download and upload workflow
