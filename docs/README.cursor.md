# Cursor Setup

## Option 1: Rules Directory

Copy the skill into your Cursor rules:

```bash
mkdir -p .cursor/rules
cp skills/sre-plugin-creator/SKILL.md .cursor/rules/sre-plugin-creator.md
```

## Option 2: Direct Reference

In Cursor Agent chat, reference the skill file:

```
Read skills/sre-plugin-creator/SKILL.md and use it to create an SRE Agent plugin for Splunk
```

## Usage Examples

```
Create a plugin for Grafana that connects via
https://grafana.example.com/api/mcp using Bearer token auth
```

```
Scaffold an SRE Agent plugin for ServiceNow
```
