# Capstone Tooling Downloads

This repository distributes the Capstone CLI and Capstone MCP server as prebuilt binaries. It intentionally does not contain application source code.

The latest CLI skills, public documentation, release manifests, and checksums
live in this repository:
`https://github.com/NxGN-Solutions/capstone-tools`. Point CLI users and agents
there for current operating guidance instead of private source-repository docs.

## What To Download

Use the latest GitHub Release for the environment you need to access, then choose the asset for your operating system.

| Tool | Asset | Use when |
|------|-------|----------|
| CLI | `capstone-cli-linux-x64.zip` | Running `cap` on Linux |
| CLI | `capstone-cli-osx-arm64.zip` | Running `cap` on Apple Silicon macOS |
| CLI | `capstone-cli-win-x64.zip` | Running `cap.exe` on Windows |
| MCP | `capstone-mcp-linux-x64.zip` | Connecting Claude Desktop to Capstone on Linux |
| MCP | `capstone-mcp-osx-arm64.zip` | Connecting Claude Desktop to Capstone on Apple Silicon macOS |
| MCP | `capstone-mcp-win-x64.zip` | Connecting Claude Desktop to Capstone on Windows |

Each zip has a matching `.sha256` checksum. The environment manifest lists the current release version, channel, tools, runtime IDs, file names, and checksums.

Environment-specific deployments update `environments/<slug>/manifest.json`, so demo and production can stay on their own latest versions. Before the first release, see `manifest.example.json` for the expected structure.

Manual demo and production deployments publish environment-scoped releases:

| Environment | Release tag pattern | Manifest |
|-------------|---------------------|----------|
| Demo | `demo-v<version>` | `environments/demo/manifest.json` |
| Production | `prod-v<version>` | `environments/prod/manifest.json` |

Environment-scoped packages include a `config/` folder with `configure-cli.sh`, `configure-cli.ps1`, shell environment files, a CLI `config.json`, and a Claude Desktop MCP config template already pointed at that deployment's API URL.

## Version

Current published version: `see environment manifests`

Channel: `environment-specific`

Release: see GitHub Releases

Environment: `see environment release assets`

API URL: `see environment release assets`

Manifest: `see environments/<slug>/manifest.json`

If that release URL returns 404, no matching release has been published yet. Use the repository docs and wait for the first release assets.

The CLI and MCP server are released together because they share the same Capstone API contracts. If the Capstone API/contracts version is bumped, install the matching tooling release.

## CLI Quick Start

Extract the CLI package, then run:

```bash
./cap config set api-url <capstone-api-url>
./cap auth login
./cap auth whoami
./cap schema --json
```

Windows PowerShell:

```powershell
.\cap.exe config set api-url <capstone-api-url>
.\cap.exe auth login
.\cap.exe auth whoami
.\cap.exe schema --json
```

For an environment-scoped release, run the included helper instead:

```bash
./config/configure-cli.sh
```

Windows PowerShell:

```powershell
.\config\configure-cli.ps1
```

The binaries are not signed by Apple or Microsoft, so a zip downloaded in a browser may be blocked. Check the
`.sha256` checksum, then unblock it: on macOS run `xattr -dr com.apple.quarantine <extracted-folder>`; on Windows run
`Unblock-File <zip>` in PowerShell before extracting. See [AGENTS.md](AGENTS.md#unblock-the-binary).

See [CLI documentation](docs/cli/) and [CLI agent instructions](skills/capstone-cli/SKILL.md).

For machine-readable workflows, prefer `--json`. Set
`CAPSTONE_OUTPUT_VERSION=2` to opt into the shared JSON envelope
`{ ok, data, error, warnings, meta }` on commands that use the shared
formatter. Run `cap schema --json` to discover supported command arguments,
output models, the exit-code contract, and the `upsertIdentity` import
contract. For automation, treat exit code `0` as success, `1` as local CLI
failure or cancellation, `2` as validation/client-actionable failure, `3` as
auth/tenant failure, `4` as server/API/network/rate-limit/malformed-response
failure, `5` as timeout, and `6` as partial result. Do not grep stderr text for
control flow. For imports and upserts, flat entities match by exact full name only
after trimming leading/trailing whitespace, and tree entities match by exact
full path only after trimming leading/trailing whitespace. Matching is
case-sensitive. CLI Excel upload uses the same identity semantics as the web
app Excel upload; `upsertIdentity.surfaces` lists that single `excel-upload`
surface. For rerunnable tenant builds, load masterdata, model definitions, and
widget/dashboard templates with `upload-excel --json`; use `create --file` or
`save --file` for single items. For backup and restore, use `download-excel` / `upload-excel`, the same files the
web app uses; run `cap workflows show backup-restore --json` for the upload order.
For post-build analysis checks, pair `cap data recalculation wait <version> --json`
with `cap reporting computed-values audit --metrics <ids> --strict --json`.
Before live dashboard checks, run `cap templates dashboard-templates audit
<dashboard-template-id> --strict --json` to catch missing widget references or
structural template issues.

## Breaking Changes

### Master data `get --json` prints the save shape

`get --json` for frameworks, disciplines, org nodes, units, data sources and the
org node, discipline, framework and metric attribute types now prints each
field as `save` takes it, so the output can be edited and saved back. Fields
that were names are now objects with an `id`:

| Field | Was | Now | Name in jq |
|---|---|---|---|
| `parent` (frameworks, disciplines, org nodes) | `"GRI 303"` | `{ "id", "name" }` | `.parent.name` |
| `orgNodeTemplate`, `referenceNode` (org nodes) | a name | `{ "id", "name" }` (`referenceNode` adds `path`) | `.orgNodeTemplate.name` |
| `values` (attribute types) | `["Critical", …]`, ids in `valueDetails` | `[{ "id", "name" }]`; `valueDetails` is gone | `[.values[].name]` |
| `symbolPosition` (units) | `"Suffix"` | `{ "id", "name" }` | `.symbolPosition.name` |
| `conversions[].destination`, `conversionFactorMetric` (units) | a name | `{ "id", "name" }` | `.conversions[].destination.name`, `.conversionFactorMetric.name` |
| `dataSourceType` (data sources) | `"SQLServer"` | `{ "id", "name" }` | `.dataSourceType.name` |

`list --json` is unchanged; attribute type lists still carry `valueDetails`.

### Notification template save errors and fields

A refused notification template save (`POST Notifications/Templates`) now
answers HTTP 400 with the field-keyed body
`{ "errors": { "<field>": ["..."] } }`, as other validated saves do. It used
to answer `{ "error": "..." }`. `cap notifications templates create` and
`save` list each field's messages under `errors`.

Templates no longer carry `isDefault`: it is gone from `get` and `list`, and
the Excel sheet ignores an `Is Default` column. The Excel headers are now
`Written for` and `Available to rules`; the old `Sends On` and `Is Active`
headers are still read. New commands: `cap notifications templates tokens`
and `cap notifications templates lint` (exit code `2` on errors).

### Tenant commands

`cap system tenants delete` deletes a tenant and all its data in one step, with
no force option or background operation; it refuses the tenant you are signed in
to. `create` and `save` accept the `get --json` output as it is, and
`schema`/`sample` list the who-can-join fields (`provisioningMode`,
`autoLinkPolicy`, `domainAllowlist`, `defaultRoleTemplate`). See the recipe
`docs/cli/recipes/configuration/create-tenant.md`.

## MCP Quick Start

Extract the MCP package and configure Claude Desktop to run the absolute path to `capstone-mcp` or `capstone-mcp.exe`.

macOS/Linux:

```json
{
  "mcpServers": {
    "capstone": {
      "command": "/absolute/path/to/capstone-mcp",
      "env": {
        "CAPSTONE_API_URL": "<capstone-api-url>"
      }
    }
  }
}
```

Windows:

```json
{
  "mcpServers": {
    "capstone": {
      "command": "C:\\absolute\\path\\to\\capstone-mcp.exe",
      "env": {
        "CAPSTONE_API_URL": "<capstone-api-url>"
      }
    }
  }
}
```

Restart Claude Desktop, then ask Claude to log in to Capstone.

For an environment-scoped release, start from `config/claude-desktop.capstone-mcp.json`; it already contains the correct `CAPSTONE_API_URL`.

See [MCP documentation](docs/mcp/) and [MCP agent instructions](skills/capstone-mcp/SKILL.md).

## Agent Files

This repository includes agent-facing context:

- [AGENTS.md](AGENTS.md) for coding agents.
- [CLAUDE.md](CLAUDE.md) for Claude Code and Claude Desktop users.
- [llms.txt](llms.txt) as a compact index for LLM ingestion.
- [skills/capstone-cli/SKILL.md](skills/capstone-cli/SKILL.md) for CLI workflows.
- [skills/capstone-mcp/SKILL.md](skills/capstone-mcp/SKILL.md) for MCP workflows.

## Security Model

The binaries contain no customer data and no embedded credentials. Access to Capstone data is controlled by the Capstone API through user authentication, tenant selection, and server-side authorization.

## License And Support

These downloads and documents are distributed under the [Capstone Tools Distribution License](LICENSE.md). This is a binary and documentation distribution repo, not an open-source source-code repository.

For help, use your Capstone implementation, support, or account contact. Security reporting guidance is in [SECURITY.md](SECURITY.md), and support request guidance is in [SUPPORT.md](SUPPORT.md).

Last updated: `2026-12-17T10:17:46Z`
