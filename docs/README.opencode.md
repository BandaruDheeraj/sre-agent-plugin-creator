# OpenCode Setup

## Option 1: Agent Configuration

Add to your opencode agent config (e.g., `.opencode/agents.json`):

```json
{
  "agents": {
    "sre-plugin-creator": {
      "description": "Create Azure SRE Agent plugins",
      "instructions": "./skills/sre-plugin-creator/SKILL.md"
    }
  }
}
```

## Option 2: System Prompt

Include the SKILL.md content in your OpenCode system prompt or project-level instructions file.

## Option 3: Direct Reference

In an OpenCode conversation:

```
Read skills/sre-plugin-creator/SKILL.md and follow its instructions to create an SRE Agent plugin for Splunk
```

## Usage Examples

```
@sre-plugin-creator Create a plugin for New Relic that connects
  via https://mcp.newrelic.com/v1/mcp using API key auth
```

```
@sre-plugin-creator Scaffold an SRE Agent plugin for Prometheus
```

```
@sre-plugin-creator Validate my plugin structure before I open a PR
```
