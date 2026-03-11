# OpenCode Installation

## Setup

Add the skill to your OpenCode agent configuration (e.g., `.opencode/agents.json`):

```json
{
  "agents": {
    "sre-plugin-creator": {
      "description": "Create Azure SRE Agent plugins that integrate third-party MCP servers",
      "instructions": "./skills/sre-plugin-creator/SKILL.md"
    }
  }
}
```

Alternatively, include the SKILL.md content in your OpenCode system prompt or project-level instructions file.

## Usage

In an OpenCode conversation:

```
@sre-plugin-creator Create a plugin for Splunk that connects via https://mcp.splunk.com/v1/mcp using Bearer token auth
```

```
@sre-plugin-creator Scaffold an SRE Agent plugin for New Relic
```

```
@sre-plugin-creator Validate my plugin structure before I open a PR
```
