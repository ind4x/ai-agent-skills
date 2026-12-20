# MCP and Plugin Development

Building MCP servers, MCP apps, agent plugins, hooks, commands, and reusable `SKILL.md` skills.

Covers the full authoring lifecycle for extending coding agents with custom MCP servers, plugins, hooks, slash commands, `CLAUDE.md` guidance, and standalone skills.

## Skills (10)

| Skill | Description |
| :--- | :--- |
| [`agent-development`](./agent-development/SKILL.md) | This skill should be used when the user asks to "create an agent", "add an agent", "write a subagent", "agent frontmatter", "when to use description", "agent examples", "agent tools", "agent colors", "autonomous agent"... |
| [`build-mcp-app`](./build-mcp-app/SKILL.md) | This skill should be used when the user wants to build an "MCP app", add "interactive UI" or "widgets" to an MCP server, "render components in chat", build "MCP UI resources", make a tool that shows a "form", "picker"... |
| [`build-mcp-server`](./build-mcp-server/SKILL.md) | This skill should be used when the user asks to "build an MCP server", "create an MCP", "make an MCP integration", "wrap an API for Claude", "expose tools to Claude", "make an MCP app", or discusses building something... |
| [`claude-md-improver`](./claude-md-improver/SKILL.md) | Audit and improve CLAUDE.md files in repositories. Use when user asks to check, audit, update, improve, or fix CLAUDE.md files. Scans for all CLAUDE.md files, evaluates quality against templates, outputs quality report... |
| [`command-development`](./command-development/SKILL.md) | This skill should be used when the user asks to "create a slash command", "add a command", "write a custom command", "define command arguments", "use command frontmatter", "organize commands", "create command with file... |
| [`hook-development`](./hook-development/SKILL.md) | This skill should be used when the user asks to "create a hook", "add a PreToolUse/PostToolUse/Stop hook", "validate tool use", "implement prompt-based hooks", "use ${CLAUDE_PLUGIN_ROOT}", "set up event-driven... |
| [`mcp-integration`](./mcp-integration/SKILL.md) | This skill should be used when the user asks to "add MCP server", "integrate MCP", "configure MCP in plugin", "use .mcp.json", "set up Model Context Protocol", "connect external service", mentions "${CLAUDE_PLUGIN_ROOT}... |
| [`plugin-structure`](./plugin-structure/SKILL.md) | This skill should be used when the user asks to "create a plugin", "scaffold a plugin", "understand plugin structure", "organize plugin components", "set up plugin.json", "use ${CLAUDE_PLUGIN_ROOT}", "add... |
| [`skill-creator`](./skill-creator/SKILL.md) | Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run evals to test a skill, benchmark skill... |
| [`skill-development`](./skill-development/SKILL.md) | This skill should be used when the user wants to "create a skill", "add a skill to plugin", "write a new skill", "improve skill description", "organize skill content", or needs guidance on skill structure, progressive... |

## Quick Install

Copy any skill directory into your agent's skills folder:

```bash
cp -r mcp-plugin-development/<skill-name> ~/.gemini/config/skills/
```

For workspace-local usage, copy into `.agents/skills/` inside the target repository.

See the [root README](../README.md) for the full curated index and attribution.
