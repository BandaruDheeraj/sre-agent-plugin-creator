# GitHub Copilot CLI Setup

## Option 1: Custom Agent (Recommended)

Add this to your `.github/copilot-agents.yml` or equivalent config:

```yaml
- name: sre-plugin-creator
  description: "Build, debug, and test Azure SRE Agent plugins"
  skill: ./skills/sre-plugin-creator/SKILL.md
```

## Option 2: Copilot Instructions

Copy the contents of `skills/sre-plugin-creator/SKILL.md` into `.github/copilot-instructions.md` in any repo where you want this skill available.

## Option 3: Direct Reference

Reference the SKILL.md file when starting a conversation:

```
copilot "Create an SRE Agent plugin for Splunk" --instructions ./skills/sre-plugin-creator/SKILL.md
```

## Usage Examples

```
@sre-plugin-creator Create a plugin for Grafana that connects via
  https://grafana.example.com/api/mcp using Bearer token auth
```

```
@sre-plugin-creator Scaffold an SRE Agent plugin for ServiceNow
```

```
@sre-plugin-creator Help me open a PR to Azure/sre-agent-plugins
  for my new Splunk plugin
```
