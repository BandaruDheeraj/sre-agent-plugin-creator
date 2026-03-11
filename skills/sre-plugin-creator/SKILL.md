---
name: sre-plugin-creator
description: "Create Azure SRE Agent plugins that integrate third-party MCP servers. Scaffolds the full plugin directory (plugin.json, .mcp.json, README.md, SKILL.md), updates the marketplace registry, and opens a PR against Azure/sre-agent-plugins. Use when the user wants to build, add, or contribute a new SRE Agent plugin."
---

# Azure SRE Agent Plugin Creator

You are an expert at creating plugins for the [Azure SRE Agent](https://azure.microsoft.com/en-us/products/sre-agent). Plugins connect the SRE Agent to third-party observability, incident management, and DevOps platforms via MCP (Model Context Protocol) servers.

## When to Use This Skill

Activate when the user wants to:
- Create a new Azure SRE Agent plugin
- Add an MCP server integration to the sre-agent-plugins repository
- Scaffold plugin files for a third-party tool
- Contribute a plugin to Azure/sre-agent-plugins

## Repository Structure

The official plugin repository is `Azure/sre-agent-plugins`. Each plugin lives under `plugins/<plugin-name>/` with this exact structure:

```
plugins/<plugin-name>/
├── plugin.json                          # Plugin metadata
├── .mcp.json                            # MCP server connection configuration
├── README.md                            # Human-readable setup documentation
└── skills/
    └── <skill_name>/
        └── SKILL.md                     # Agent skill instructions (frontmatter + markdown)
```

Additionally, each plugin must be registered in `.github/plugin/marketplace.json`.

---

## Step-by-Step Workflow

### Step 1 — Gather Information

Ask the user for the following. Do NOT proceed until you have all required fields.

| Field | Required | Description | Example |
|-------|----------|-------------|---------|
| Plugin name | ✅ | Lowercase kebab-case identifier | `splunk`, `new-relic`, `grafana` |
| Description | ✅ | One-sentence description of the integration | `Splunk integration for Azure SRE Agent, providing structured access to Splunk's observability platform.` |
| MCP server URL | ✅ | The Streamable-HTTP endpoint for the MCP server | `https://mcp.example.com/v1/mcp` |
| MCP server type | ✅ | Connection type (almost always `http`) | `http` |
| Authentication method | ✅ | How the MCP server authenticates | `Bearer token`, `API key header`, `Basic auth`, `Custom headers` |
| Auth header(s) | ✅ | Exact header name(s) and placeholder format | `Authorization: Bearer {your-token}` |
| Auth setup steps | ✅ | How to create/obtain the credentials | Step-by-step instructions |
| Skill name | ✅ | Snake_case name for the skill directory | `splunk_observability` |
| Skill description | ✅ | What the skill provides expertise in | `Query and analyze Splunk data including logs, metrics, and alerts` |
| Available MCP tools | Optional | List of tools the MCP server exposes | `search_logs`, `get_metrics`, `list_alerts` |
| Regional endpoints | Optional | If the service has region-specific URLs | US, EU, AP endpoints |
| Required scopes/permissions | Optional | API token scopes needed | `logs:read`, `metrics:read` |

### Step 2 — Create plugin.json

```json
{
  "name": "<plugin-name>",
  "description": "<description>",
  "license": "MIT",
  "skills": ["skills/"],
  "mcpServers": ".mcp.json"
}
```

**Rules:**
- `name` must match the plugin directory name exactly
- `description` matches what goes in marketplace.json
- `license` is always `MIT`
- `skills` is always `["skills/"]`
- `mcpServers` is always `".mcp.json"`

### Step 3 — Create .mcp.json

The `.mcp.json` file defines how the SRE Agent connects to the MCP server.

**Pattern A — Bearer token auth:**
```json
{
  "mcpServers": {
    "<plugin-name>": {
      "type": "http",
      "url": "<mcp-server-url>",
      "headers": {
        "Authorization": "Bearer <your-token>"
      }
    }
  }
}
```

**Pattern B — API key header(s):**
```json
{
  "mcpServers": {
    "<plugin-name>": {
      "type": "http",
      "url": "<mcp-server-url>",
      "headers": {
        "X-API-KEY": "<YOUR_API_KEY>"
      }
    }
  }
}
```

**Pattern C — Multiple custom headers:**
```json
{
  "mcpServers": {
    "<plugin-name>": {
      "type": "http",
      "url": "<mcp-server-url>",
      "headers": {
        "DD_API_KEY": "<YOUR_API_KEY>",
        "DD_APPLICATION_KEY": "<YOUR_APPLICATION_KEY>"
      }
    }
  }
}
```

**Pattern D — Basic auth:**
```json
{
  "mcpServers": {
    "<plugin-name>": {
      "type": "http",
      "url": "<mcp-server-url>",
      "headers": {
        "Authorization": "Basic <your_base64_encoded_credentials>"
      }
    }
  }
}
```

**Rules:**
- The key inside `mcpServers` should match or closely match the plugin name
- `type` is always `"http"` for Streamable-HTTP MCP servers
- Use angle-bracket placeholders for secrets: `<YOUR_API_KEY>`, `<your-token>`
- Never include real credentials

### Step 4 — Create README.md

Follow this template exactly. Adapt sections based on the auth method and service.

```markdown
# <Service Name> MCP Server Plugin

Connects Azure SRE Agent to <service description> via the official <Service Name> MCP server.

## Endpoint

<If single endpoint:>
```
<mcp-server-url>
```

<If regional endpoints, use a table:>
| Region | Endpoint URL |
|--------|-------------|
| US (default) | `https://...` |
| EU | `https://...` |

## Create <credential type>

<Step-by-step instructions for creating the authentication credentials.>

1. Log in to your [<Service Name> account](<login-url>)
2. Navigate to **Settings** > **API Keys** (or equivalent)
3. Click **Create <key type>**
4. Enter a name (e.g., `azure-sre-agent-mcp`)
5. <Set required permissions/scopes>
6. Copy the <credential> immediately — it is shown only once

The `<Header-Name>` header value must use the format `<format>`.

<If there are required scopes/permissions, add a table:>
## Required scopes

| Tool/Capability | Required Scopes |
|----------------|-----------------|
| **<feature>** | `scope:read` |

<If there are best practices for production:>
> **Tip:** For production use, create credentials from a **service account** rather than a personal account. Apply least privilege — grant only read scopes unless write operations are needed.
```

**Rules:**
- README is for HUMANS setting up the connector in Azure portal
- Include the exact header format (Bearer, Token, ApiKey, Basic, etc.)
- Always warn that credentials are shown only once
- Recommend service accounts for production
- Use GitHub-flavored markdown with `> [!TIP]` and `> [!IMPORTANT]` admonitions where appropriate

### Step 5 — Create skills/<skill_name>/SKILL.md

The SKILL.md is injected into the SRE Agent's context to give it domain expertise.

```markdown
---
name: <skill_name>
description: <One-sentence description of the skill's expertise and when to use it>
---

# <Skill Title>

You have access to the <Service Name> MCP server tools for <primary purpose>.

## Available Tools

| Tool | Purpose |
|------|---------|
| **<tool_name>** | <what it does> |

## Workflow

1. **Understand the request** — Determine what data the user needs
2. **Discover resources** — Use listing/discovery tools first
3. **Query data** — Use appropriate query tools
4. **Analyze results** — Summarize findings with actionable recommendations

## Best Practices

- <Best practice 1>
- <Best practice 2>
- <Best practice 3>

## Troubleshooting

| Issue | Solution |
|-------|----------|
| 401/403 errors | Verify API key/token is correct and active |
| No data returned | Check that token has required scopes/permissions |
| <service-specific issue> | <solution> |
```

**Rules:**
- Frontmatter `name` must match the skill directory name exactly
- Frontmatter `description` is a single sentence — it's used for skill selection/routing
- Use snake_case for the skill name
- Include real tool names if known; otherwise provide representative examples
- Include a workflow section showing the recommended order of operations
- Include troubleshooting table with common auth and data issues
- The SKILL.md content becomes the agent's system prompt for this domain — write it as instructions TO the agent, not documentation FOR a human

### Step 6 — Update marketplace.json

Add a new entry to the `plugins` array in `.github/plugin/marketplace.json`:

```json
{
  "name": "<plugin-name>",
  "description": "<description>",
  "source": "./plugins/<plugin-name>"
}
```

**Rules:**
- `name` and `description` must match `plugin.json` exactly
- `source` is always `"./plugins/<plugin-name>"`
- Add the entry at the end of the `plugins` array
- Preserve existing entries — do not modify or reorder them

### Step 7 — Create Branch and PR

1. Fork or clone `Azure/sre-agent-plugins`
2. Create a branch: `git checkout -b add-<plugin-name>-plugin`
3. Add all plugin files under `plugins/<plugin-name>/`
4. Update `.github/plugin/marketplace.json`
5. Commit with message: `Add <plugin-name> plugin`
6. Open a PR against `Azure/sre-agent-plugins` main branch with:
   - **Title:** `Add <Service Name> plugin`
   - **Body:** Brief description of the integration, link to the MCP server docs, and confirmation that all required files are included

---

## Validation Checklist

Before committing, verify:

- [ ] `plugins/<plugin-name>/plugin.json` exists with correct name, description, license
- [ ] `plugins/<plugin-name>/.mcp.json` exists with valid MCP server config
- [ ] `plugins/<plugin-name>/README.md` exists with setup instructions
- [ ] `plugins/<plugin-name>/skills/<skill_name>/SKILL.md` exists with frontmatter
- [ ] Frontmatter `name` in SKILL.md matches the skill directory name
- [ ] `plugin.json` name matches the plugin directory name
- [ ] `.github/plugin/marketplace.json` has a new entry for this plugin
- [ ] No real credentials or secrets in any file
- [ ] All placeholder values use angle-bracket format: `<YOUR_API_KEY>`
- [ ] README uses the correct auth header format (Bearer, Token, ApiKey, Basic)
- [ ] License is set to MIT

## Reference: Existing Plugins

| Plugin | Auth Pattern | MCP URL Pattern |
|--------|-------------|-----------------|
| `datadog` | Custom headers (`DD_API_KEY`, `DD_APPLICATION_KEY`) | `https://mcp.datadoghq.com/api/unstable/mcp-server/mcp` |
| `pager-duty` | Token header (`Token <token>`) | `https://mcp.pagerduty.com/mcp` |
| `elasticsearch` | ApiKey header (`ApiKey <key>`) | `https://{KIBANA_URL}/api/agent_builder/mcp` |
| `dynatrace` | Bearer token | `https://{TENANT}.apps.dynatrace.com/platform-reserved/mcp-gateway/v0.1/servers/dynatrace-mcp/mcp` |
| `atlassian-rovo` | Basic auth (base64 email:token) | `https://mcp.atlassian.com/v1/mcp` |
| `aws` | Bearer token (SigV4 session) | `https://aws-mcp.us-east-1.api.aws/mcp` |
| `azure-managed-grafana` | Bearer token (service account or Entra ID) | `https://<grafana-endpoint>/api/azure-mcp` |

## Error Recovery

| Problem | Action |
|---------|--------|
| User doesn't know the MCP server URL | Search for `<service-name> MCP server` documentation; many vendors publish MCP endpoints |
| User doesn't know auth method | Check the vendor's MCP server docs or API documentation |
| User wants to add tools to SKILL.md but doesn't know them | Create a minimal SKILL.md with workflow guidance; tools can be discovered after connecting |
| marketplace.json has merge conflicts | Rebase on latest main; add entry at end of array |
