# Capstone Tooling Agent Guide

This repository contains binary distributions and agent-facing documentation for Capstone tools. It does not contain Capstone application source code.

The canonical public home for the latest tooling downloads, CLI skills, MCP
skills, and documentation is
`https://github.com/NxGN-Solutions/capstone-tools`. Point CLI users and agents
to that repository when they need current guidance.

## Choose The Right Tool

- Use the CLI (`cap`) for repeatable command-line work, scripting, JSON export/import, local cache workflows, and deterministic operations.
- Use the MCP server (`capstone-mcp`) when Claude Desktop should call Capstone tools directly through MCP.
- Use both when an implementation workflow needs Claude Desktop exploration plus repeatable CLI commands.

## First Steps

1. Identify the user's operating system and shell.
2. Find out which environment the user was given (for example demo or prod). If they don't know, ask; don't pick one because its release is marked Latest. `environments/<slug>/README.md` names each environment's API URL.
3. Download the matching zip from that environment's latest release (`demo-v<version>` or `prod-v<version>`), otherwise use the latest generic release.
4. Verify the `.sha256` checksum when possible.
5. Extract the package to a stable local path.
6. If macOS or Windows blocks the binary, unblock it as shown in [Unblock The Binary](#unblock-the-binary).
7. Use the included `config/` helpers when present; they already contain the correct environment API URL, so don't ask the user for it.
8. If no `config/` folder is present, ask the user for the Capstone API URL.
9. Authenticate through the user's browser or configured MCP login flow.

## Unblock The Binary

The binaries are not signed by Apple or Microsoft. A zip downloaded in a web browser is marked as coming from the
internet, and the operating system may refuse to run `cap` or `capstone-mcp` from it. On macOS the message says the
file "cannot be opened" or that Apple cannot check it; Claude Desktop then fails to start the MCP server without
saying why. A zip fetched with `curl` or `gh` is not marked.

macOS, on the extracted folder:

```bash
xattr -dr com.apple.quarantine <extracted-folder>
```

Windows PowerShell, on the zip before extracting it:

```powershell
Unblock-File .\capstone-cli-win-x64.zip
```

Only unblock a file whose `.sha256` checksum matches.

## CLI Usage Rules

- Prefer `--json` for all machine-readable commands.
- Set `CAPSTONE_OUTPUT_VERSION=2` when a workflow needs the shared
  `{ ok, data, error, warnings, meta }` JSON envelope from commands using the
  shared formatter. Leave it unset for legacy per-command JSON shapes.
- Run `cap schema --json`, `cap concepts --json`, and `cap workflows list --json` before planning unfamiliar work.
- Use the `exitCodes` section from `cap schema --json` instead of grepping
  stderr text.
- Interpret exit codes consistently: `0` success, `1` local CLI failure or
  cancellation, `2` validation/client-actionable failure, `3` auth/tenant
  failure, `4` server/API/network/rate-limit/malformed-response failure, `5`
  timeout, and `6` partial result.
- Use the `upsertIdentity` section from `cap schema --json` for imports:
  flat entities match by exact full name only after trimming leading/trailing
  whitespace, and tree entities match by exact full path only after trimming
  leading/trailing whitespace. Matching is case-sensitive. CLI Excel upload
  uses the same identity semantics as the web app Excel upload;
  `upsertIdentity.surfaces` lists that single `excel-upload` surface.
- For rerunnable tenant builds, load masterdata, model definitions, and
  widget/dashboard templates with `upload-excel --json` (masterdata/model take
  the file positionally, templates take `-f <file>`); use `create --file` or
  `save --file` for single items.
- For backup and restore, use `download-excel` / `upload-excel` (the same files
  the web app uses); `cap workflows show backup-restore --json` lists the upload order.
- After model or seed changes, run `cap data recalculation wait <version>
  --json`, then use `cap reporting computed-values audit --metrics <ids>
  --strict --json` for automation-safe output verification.
- Before live dashboard data checks, run `cap templates dashboard-templates
  audit <dashboard-template-id> --strict --json` to catch missing widget
  references or structural template issues.
- Cache tenant discovery data in a workspace folder before making repeated list calls.
- Keep create/save payloads in explicit JSON files under a workspace `scratch/` folder.
- After a successful mutation, refresh the relevant cache file and update notes.
- For environment-scoped packages, prefer `config/configure-cli.sh` or `config/configure-cli.ps1` over manually entering the API URL.

Load the full CLI skill from `skills/capstone-cli/SKILL.md`.

## MCP Usage Rules

- Configure Claude Desktop with an absolute path to `capstone-mcp` or `capstone-mcp.exe`.
- Set `CAPSTONE_API_URL` in the MCP server environment.
- For environment-scoped packages, start from `config/claude-desktop.capstone-mcp.json` and only replace the binary path.
- Use MCP resources and prompts for exploration before making changes.
- Keep user authentication local to the user's machine; never copy credential files between machines.

Load the full MCP skill from `skills/capstone-mcp/SKILL.md`.

## Safety Boundaries

- Do not assume source-repository access is available.
- Do not ask users to paste tokens into chat.
- Do not embed API keys or GitHub tokens in config files committed to a repo.
- Do not bypass Capstone API authorization; the tooling should operate only as the authenticated user.
- Do not edit generated package contents as a substitute for updating the source docs and publishing a new release.

## Reference Map

- `README.md` - download and setup overview.
- `CLAUDE.md` - Claude-oriented setup and operating guidance.
- `docs/cli/` - CLI recipes and reference docs.
- `docs/mcp/` - MCP setup, tools, resources, prompts, and recipes.
- `manifest.json` - current release metadata and checksums.
- `environments/<slug>/manifest.json` - environment-specific release metadata for update checks.
- `LICENSE.md`, `SECURITY.md`, `SUPPORT.md` - distribution terms and support boundaries.
