# Recipe: Configure a Tenant's AI

> Turn AI on or off for a tenant, choose whose key pays (the NxGN default or the client's key), the provider and the model, test a key, and read usage, through `cap system tenants ai-config`.

## When to Use

- "Turn AI Summaries off for this tenant"
- "Use the client's own Anthropic key"
- "Try DeepSeek on a test tenant"
- "Why is AI unavailable for this tenant?"
- "How many AI requests did this tenant make last month?"

## Required Context

- [ ] Authenticated session (`cap auth login`) or `CAPSTONE_API_KEY`
- [ ] **System Manage** to change settings (**System View** to read them)
- [ ] For another tenant than your current one: **Tenants Scope Unrestricted**
- [ ] For the client's key: the key, in a file or ready to paste. Never put it on the command line

A tenant that has never saved AI settings uses the defaults: AI on, the NxGN default, Default model. The NxGN default is the model and key the deployment sets, and its provider follows that model (Claude Haiku 4.5 on Anthropic unless the deployment chooses another). With `--key-source nxgn`, `--provider` is ignored.

---

## Step-by-Step

### Step 1: See the current settings

```bash
cap system tenants ai-config get --tenant-id <tenant-id>
```

The output shows AI on/off, key source, provider, model (`default` follows the provider's default), whether a client key is stored (`API key : set (ending a91e)`), its status (`Healthy`, `Failing`, `Unknown`) and the last test. Usage has its own command, `ai-config usage`. The key itself is never shown.

### Step 2: Turn AI on or off

```bash
cap system tenants ai-config set --tenant-id <tenant-id> --ai off
```

`set` changes only the options you pass and keeps the rest. It saves the tenant, as the tenant page does: everything other than its AI settings goes back as it was, and an AI-only change doesn't recalculate the tenant's data. Because the members go back too, a
member whose email domain is not in the tenant's domain list refuses the save, naming the person under `users`; add
the domain or untick them on the tenant page first. The AI settings are stored before that check.

### Step 3: Use the client's key

The key is read from standard input (or a hidden prompt on a terminal) and tested with the provider before it is stored. A key that fails the test is not stored, and the current settings stay in use.

```bash
cap system tenants ai-config set --tenant-id <tenant-id> \
  --ai on --key-source client --provider anthropic --api-key-stdin < client-key.txt
```

Anthropic keys must belong to a workspace. Changing the provider removes the stored key, so pass a new one with the provider change.

### Step 4: Try DeepSeek

To try DeepSeek on a tenant, use the client's key. The client's DeepSeek key needs a recorded confirmation that the tenant accepts its data location (the People's Republic of China). The CLI prints the notice before sending.

```bash
cap system tenants ai-config set --tenant-id <tenant-id> \
  --ai on --key-source client --provider deepseek --model deepseek-flash \
  --acknowledge-data-location --api-key-stdin < deepseek-key.txt
```

### Step 4b: Use the client's Microsoft Foundry deployment

A client with its own Microsoft Foundry deployment gives you three things: the resource or project address from its
Foundry portal, the deployment name, and a deployment key. Capstone keeps only the resource part of the address and
sends the key nowhere else. The save makes one real call to the deployment, so a wrong name or key saves nothing.

```bash
cap system tenants ai-config set --tenant-id <tenant-id> \
  --ai on --key-source client --provider foundry \
  --endpoint https://<resource>.services.ai.azure.com/api/projects/<project> \
  --model <deployment-name> --api-key-stdin < foundry-key.txt
```

- The address must be `https://<resource>.services.ai.azure.com` or `https://<resource>.openai.azure.com`.
- `--model` is the deployment name exactly as the Foundry portal shows it. `ai-config models --provider foundry` has
  no list.
- Changing `--endpoint` to another resource needs a new key; the stored key is removed.
- Changing `--model` alone is tested with the stored key; a name the resource doesn't have saves nothing.
- Switching to `--key-source nxgn` keeps the Foundry address and key. Coming back needs `--model <deployment-name>`
  again.
- If the client's Azure content filter blocks a summary, Capstone asks once more; a second block shows as a failed
  request.

### Step 5: Choose a model

```bash
cap system tenants ai-config models --provider anthropic
cap system tenants ai-config set --tenant-id <tenant-id> --model claude-sonnet-5-5
cap system tenants ai-config set --tenant-id <tenant-id> --model default
```

`default` follows the provider's default, so the tenant moves when NxGN changes it.

### Step 6: Test a key

```bash
cap system tenants ai-config test --tenant-id <tenant-id>
cap system tenants ai-config test --tenant-id <tenant-id> --provider anthropic --api-key-stdin < new-key.txt
cap system tenants ai-config test --tenant-id <tenant-id> --provider foundry \
  --endpoint https://<resource>.services.ai.azure.com --model <deployment-name> --api-key-stdin < foundry-key.txt
```

Without a key, `test` tests the key the tenant uses now. A Foundry test without a key keeps the stored address: another `--endpoint` is refused with `ai_endpoint_changed` ("Enter the key for the new address."). A Foundry test with a key needs a valid Azure AI address and a deployment name, or it is refused with `ai_endpoint_invalid`. A passing test of a failing stored key restores AI at once. `test` exits 1 when the test fails. Tests are limited to 10 a minute per person.

### Step 6b: Narrative summaries in every language

Narrative AI summaries (summary narratives, set with `summarisedNarrative`) are written in the default language only. To write one per
language that has text as well, which costs an AI call per language:

```bash
cap system tenants ai-config set --tenant-id <tenant-id> --all-languages on
```

`--all-languages off` goes back to the default language only. `ai-config get` shows the setting.

### Step 7: Remove the client's key

```bash
cap system tenants ai-config set --tenant-id <tenant-id> --key-source nxgn
cap system tenants ai-config remove-key --tenant-id <tenant-id>
```

While AI uses the client's key, the key can't be removed: first turn AI off (`--ai off`) or switch to the NxGN default (`--key-source nxgn`). `remove-key` then forgets the stored key and leaves AI as it is. The key still works at the provider: ask the client to revoke it there.

### Step 8: Read usage

```bash
cap system tenants ai-config usage --tenant-id <tenant-id> --from 2026-09-01 --to 2026-09-30 --group-by model
```

Group by `feature`, `model` or `day`. Usage lists requests, tokens and failures; no prompt, response or key is recorded.
The features are `DashboardSummary` (dashboard AI Summary), `NarrativeSummary` (narrative AI summaries) and
`ConnectionTest`.

---

## When AI Summaries fail

`cap reporting dashboards get-insights` explains why AI didn't run:

| Code | Meaning | What to do |
|---|---|---|
| `ai_disabled` | AI is off for the tenant | `ai-config set --ai on` |
| `ai_unavailable` + reason | The key or settings can't work (`key_rejected`, `permission_denied`, `billing`, `model_unavailable`, `not_configured`) | Fix the key or settings; retrying won't help |
| `ai_busy` + reason | The provider is rate limiting or unreachable | Retry shortly |
| `ai_request_invalid` | The provider rejected the request itself ("The AI request failed.") | Not a key problem and retrying won't help; report it to NxGN |
| `ai_content_blocked` | The provider's content policy blocked the request twice | Retry; if it keeps happening, the client checks the content filter on its deployment |

The reason is sent only to callers who can manage the tenant's AI settings; other callers get the code alone.

## MCP

The MCP tools `system_tenantAiConfig_get`, `system_tenantAiConfig_set` and `system_tenantAiUsage_get` read and change the same settings, but never take a key or record the DeepSeek confirmation: a tool argument passes through an AI conversation. Use the tenant page or this CLI for those. MCP can change a Foundry deployment name, but moving to another Foundry resource needs that resource's key, so it needs the page or this CLI too: with AI on MCP is refused, and with AI off the new address is saved and the stored key is removed.

## Related

- [Commands reference](../../reference/commands.md#tenant-ai-configuration)
- [Manage API Keys](./manage-api-keys.md)
