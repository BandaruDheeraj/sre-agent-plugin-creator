# Claude Code Setup

## Option 1: Slash Command (Recommended)

Copy `SKILL.md` to your project's commands directory:

```bash
mkdir -p .claude/commands
cp skills/sre-plugin-creator/SKILL.md .claude/commands/create-sre-plugin.md
```

Then invoke in Claude Code:

```
/create-sre-plugin Create a plugin for Grafana
```

## Option 2: Project Instructions

Add to `.claude/project-instructions.md` or `CLAUDE.md`:

```
When asked to create an Azure SRE Agent plugin, follow the instructions
in skills/sre-plugin-creator/SKILL.md.
```

## Option 3: Direct Reference

In a Claude Code conversation, reference the file:

```
Read skills/sre-plugin-creator/SKILL.md and use it to create an SRE Agent plugin for Splunk
```

## Usage Examples

```
/create-sre-plugin Create a plugin for Grafana Cloud that connects
  via https://grafana-mcp.grafana.net/mcp using Bearer token
```

```
/create-sre-plugin Scaffold a ServiceNow SRE Agent plugin
```

```
/create-sre-plugin Help me finalize and PR my new PagerDuty plugin
```
