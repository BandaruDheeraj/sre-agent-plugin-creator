# Azure SRE Agent Plugin Creator

A coding-agent skill that guides any AI coding assistant through creating [Azure SRE Agent](https://azure.microsoft.com/en-us/products/sre-agent) plugins. Point your agent at this skill and tell it which MCP server to integrate — it handles the rest.

## What It Does

When activated, the skill walks your coding agent through a structured workflow:

1. **Gathers information** — Asks you for plugin name, MCP server URL, auth method, and other details
2. **Scaffolds the plugin** — Creates all required files (`plugin.json`, `.mcp.json`, `README.md`, `SKILL.md`)
3. **Updates the registry** — Adds your plugin to `marketplace.json`
4. **Opens a PR** — Creates a branch and pull request against [Azure/sre-agent-plugins](https://github.com/Azure/sre-agent-plugins)

## Installation

### GitHub Copilot CLI / Copilot Coding Agent (Recommended)

Copy the skill into your project as a custom agent skill:

```bash
# Option 1: Reference as copilot instructions
cp skills/sre-plugin-creator/SKILL.md .github/copilot-instructions.md

# Option 2: Use as a custom agent
# Add to your .github/copilot-agents.yml:
# - name: sre-plugin-creator
#   description: "Create Azure SRE Agent plugins"
#   skill: ./skills/sre-plugin-creator/SKILL.md
```

### Claude Code

```bash
mkdir -p .claude/commands
cp skills/sre-plugin-creator/SKILL.md .claude/commands/create-sre-plugin.md
```

Then invoke with `/create-sre-plugin` in Claude Code.

### Codex

Tell Codex:

```
Fetch and follow instructions from https://raw.githubusercontent.com/BandaruDheeraj/sre-agent-plugin-creator/refs/heads/main/skills/sre-plugin-creator/SKILL.md
```

**Detailed docs:** [.codex/INSTALL.md](.codex/INSTALL.md)

### OpenCode

Tell OpenCode:

```
Fetch and follow instructions from https://raw.githubusercontent.com/BandaruDheeraj/sre-agent-plugin-creator/refs/heads/main/skills/sre-plugin-creator/SKILL.md
```

**Detailed docs:** [.opencode/INSTALL.md](.opencode/INSTALL.md)

### Cursor

Add the skill content to your Cursor rules or agent configuration:

```bash
cp skills/sre-plugin-creator/SKILL.md .cursor/rules/sre-plugin-creator.md
```

## Plugin Structure

Every Azure SRE Agent plugin follows this structure:

```
plugins/<plugin-name>/
├── plugin.json                    # Plugin metadata (name, description, license)
├── .mcp.json                      # MCP server connection config (URL, auth headers)
├── README.md                      # Human-readable setup guide
└── skills/
    └── <skill_name>/
        └── SKILL.md               # Agent skill instructions (frontmatter + markdown)
```

Plugins are registered in `.github/plugin/marketplace.json` in the [Azure/sre-agent-plugins](https://github.com/Azure/sre-agent-plugins) repository.

## Examples

Complete plugin examples are included in [`examples/`](examples/):

| Plugin | Service | Auth Pattern |
|--------|---------|-------------|
| [`aws`](examples/aws/) | AWS MCP Server | Bearer token (SigV4) |
| [`azure-managed-grafana`](examples/azure-managed-grafana/) | Azure Managed Grafana AMG-MCP | Bearer token (service account or Entra ID) |

These are real plugins contributed to [Azure/sre-agent-plugins](https://github.com/Azure/sre-agent-plugins).

## Existing Plugins

The [Azure/sre-agent-plugins](https://github.com/Azure/sre-agent-plugins) repo already includes integrations for:

| Plugin | Description |
|--------|-------------|
| **Datadog** | Monitoring and analytics platform |
| **Atlassian Rovo** | Jira, Confluence, Compass, JSM |
| **PagerDuty** | Incident management |
| **Elasticsearch** | Log querying, metrics, cluster health |
| **Dynatrace** | Observability platform (logs, metrics, problems) |
| **AWS** | AWS documentation, API calls, and SOPs |
| **Azure Managed Grafana** | Dashboards, Azure Monitor, App Insights, ADX, SQL, ARG |

## Usage Examples

Once installed, just tell your coding agent what to build:

```
Create an SRE Agent plugin for Splunk that connects via
https://mcp.splunk.com/v1/mcp using Bearer token auth
```

```
Scaffold a plugin for New Relic — the MCP endpoint is
https://mcp.newrelic.com/v1/mcp and it uses an API key header
```

```
Help me create and PR a ServiceNow plugin for Azure SRE Agent
```

The skill handles the rest — asking clarifying questions, generating all files, and optionally opening a PR.

## Contributing

1. Fork this repository
2. Create a branch for your changes
3. Submit a PR

To contribute a new plugin to the official registry, use this skill to scaffold it and open a PR against [Azure/sre-agent-plugins](https://github.com/Azure/sre-agent-plugins).

## License

MIT License — see [LICENSE](LICENSE) for details.
