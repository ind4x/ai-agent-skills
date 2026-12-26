# AI Agent Skills

A curated, pruned library of **45 standalone agent skills** in the open `SKILL.md` format, combining original skills authored by `ind4x` with selected third-party skills actively used across software engineering, UI design, testing, MCP authoring, Web3, and multi-agent workflows.

Built-in platform internals, template stubs, chat bridges, and unrelated domain dumps are intentionally excluded so the collection stays focused and usable.

## Attribution Notice

Only the five skills listed under **Authored by ind4x** below are original works. The remaining third-party skills are curated from open-source ecosystems (Google, Anthropic, Microsoft, Hardhat, Playwright, FastAPI, Typer, and independent contributors) and organized here as portable directories. All credit and intellectual property remain with their respective authors. This repository does not carry an overarching license file.

## Authored by ind4x

| Skill | Standalone Repo | Summary |
| :--- | :--- | :--- |
| [`design-sources`](./design-ui/design-sources/SKILL.md) | [design-sources](https://github.com/ind4x/design-sources) | Curated web design reference directory and pre-design sourcing workflow. |
| [`dev-team`](./multi-agent-orchestration/dev-team/SKILL.md) | [dev-team](https://github.com/ind4x/dev-team) | Orchestrates a 16-persona software engineering team via subagents with explicit tool boundaries and handoff contracts. |
| [`model-router`](./multi-agent-orchestration/model-router/SKILL.md) | [model-router](https://github.com/ind4x/model-router) | Routes orchestrator tasks to direct execution or swarm workers across Helium, Hydrogen, Neon, Carbon, and Argon. |
| [`readme-writer`](./code-review-refactoring/readme-writer/SKILL.md) | [readme-writer](https://github.com/ind4x/readme-writer) | Creates, rewrites, and standardizes project README.md files. |
| [`unslop-ai-design`](./design-ui/unslop-ai-design/SKILL.md) | [unslop-ai-design](https://github.com/ind4x/unslop-ai-design) | Strict 20-rule design rubric for eliminating AI frontend clichés and visual clutter. |

## Categories

| Category | Skills | Focus | Guide |
| :--- | :---: | :--- | :--- |
| **Analysis and Reverse Engineering** | 2 | Knowledge-graph codebase exploration and binary, packaged, or runtime reverse engineering. | [README](./analysis-reverse-engineering/README.md) |
| **Code Review, Refactoring, and Docs** | 11 | Code review, surgical minimal edits, documentation standards, troubleshooting, and TypeScript setup. | [README](./code-review-refactoring/README.md) |
| **Design and UI Engineering** | 7 | Curated design references, anti-slop quality rubrics, UI polish rules, and frontend design systems. | [README](./design-ui/README.md) |
| **Integrations and Frameworks** | 2 | Focused Python backend and CLI framework workflows for FastAPI and Typer. | [README](./integrations-frameworks/README.md) |
| **MCP and Plugin Development** | 10 | Building MCP servers, MCP apps, agent plugins, hooks, commands, and reusable `SKILL.md` skills. | [README](./mcp-plugin-development/README.md) |
| **Multi-Agent Orchestration** | 4 | Multi-role dev-team orchestration, model routing across worker tiers, recursive task decomposition, and spec-driven planning. | [README](./multi-agent-orchestration/README.md) |
| **Specialized Domains (Web3)** | 3 | Hardhat smart contract development with ethers.js/Mocha and viem toolboxes. | [README](./specialized-domains/README.md) |
| **Testing, QA, and Debugging** | 6 | Playwright browser/component automation, trace inspection, root-cause debugging, and safety guards. | [README](./testing-qa/README.md) |

## Complete Skills Index

### Analysis and Reverse Engineering (`analysis-reverse-engineering/`)

| Skill | Summary |
| :--- | :--- |
| [`graphify`](./analysis-reverse-engineering/graphify/SKILL.md) | Use for any question about a codebase, its architecture, file relationships, or project content — especially when graphify-out/ exists, where the question should be treated as a graphify... |
| [`reverse-engineer-anything`](./analysis-reverse-engineering/reverse-engineer-anything/SKILL.md) | Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser targets with REA. Use shipped-artifact or requested runtime evidence to explain features, compare... |

### Code Review, Refactoring, and Docs (`code-review-refactoring/`)

| Skill | Summary |
| :--- | :--- |
| [`code-reviewer`](./code-review-refactoring/code-reviewer/SKILL.md) | Use this skill to review code. It supports both local changes (staged or working tree) and remote Pull Requests (by ID or URL). It focuses on correctness, maintainability, and adherence to... |
| [`docs-writer`](./code-review-refactoring/docs-writer/SKILL.md) | Always use this skill when the task involves writing, reviewing, or editing files in the `/docs` directory or any `.md` files in the repository. |
| [`ponytail`](./code-review-refactoring/ponytail/SKILL.md) | Lazy senior dev mode: the smallest change that fully solves the task, and a reply a busy human understands in one read. Use on any coding task (writing, fixing, refactoring, reviewing... |
| [`ponytail-audit`](./code-review-refactoring/ponytail-audit/SKILL.md) | Quality audit of a whole repo: bugs, security holes, what breaks under real load, risky code without tests, slow paths, and what to delete, merge or split. Ranked, each finding explained in... |
| [`ponytail-debt`](./code-review-refactoring/ponytail-debt/SKILL.md) | List every `shortcut:` comment (and older `ponytail:` ones) as a debt ledger. One-shot report, changes nothing. Use for "ponytail debt", "what did ponytail defer", "list the shortcuts"... |
| [`ponytail-gain`](./code-review-refactoring/ponytail-gain/SKILL.md) | Show ponytail's measured savings (code, cost, speed) from the benchmark. One-shot display. Use for /ponytail-gain, "what does ponytail save", "ponytail impact". |
| [`ponytail-help`](./code-review-refactoring/ponytail-help/SKILL.md) | Quick reference for ponytail levels, skills and commands. One-shot display. Use for /ponytail-help, "ponytail help", "how do I use ponytail". |
| [`ponytail-review`](./code-review-refactoring/ponytail-review/SKILL.md) | Quality review of a change: is the logic right, is it safe, does it hold under real load, is risky code tested, is it fast enough, and is every line needed. Reads the connected code, not... |
| [`readme-writer`](./code-review-refactoring/readme-writer/SKILL.md) | Creates, rewrites, or standardizes project `README.md` files following the ind4x repository house style (clean prose, zero emojis/badges, ASCII architecture diagrams, structured tables, and... |
| [`troubleshoot`](./code-review-refactoring/troubleshoot/SKILL.md) | Investigate unexpected chat agent behavior by analyzing direct debug logs in JSONL files. Use when users ask why something happened, why a request was slow, why tools or subagents were used... |
| [`typescript-setup`](./code-review-refactoring/typescript-setup/SKILL.md) | How to set up a new TypeScript project |

### Design and UI Engineering (`design-ui/`)

| Skill | Summary |
| :--- | :--- |
| [`design-sources`](./design-ui/design-sources/SKILL.md) | Curated web design reference directory and pre-design sourcing workflow for AI agents. Maps project archetypes to high-craft inspiration galleries (A1 Gallery + MCP, Godly, Minimal Gallery... |
| [`frontend-design`](./design-ui/frontend-design/SKILL.md) | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography, and making choices that don't read as... |
| [`impeccable`](./design-ui/impeccable/SKILL.md) | Use when the user wants to design, redesign, shape, critique, audit, polish, clarify, distill, harden, optimize, adapt, animate, colorize, extract, or otherwise improve a frontend... |
| [`make-interfaces-feel-better`](./design-ui/make-interfaces-feel-better/SKILL.md) | Design engineering principles for making interfaces feel polished. Use when building UI components, reviewing frontend code, implementing animations, hover states, shadows, borders... |
| [`opendesign`](./design-ui/opendesign/SKILL.md) | Use when starting any design task — HTML pages, slide decks, interactive prototypes, UI kits, brand systems. Establishes the base designer role, workflow, and taste rules, and routes to... |
| [`ui-ux-pro-max`](./design-ui/ui-ux-pro-max/SKILL.md) | UI/UX design intelligence for web and mobile. Includes 50+ styles, 161 color palettes, 57 font pairings, 161 product types, 99 UX guidelines, and 25 chart types across 10 stacks (React... |
| [`unslop-ai-design`](./design-ui/unslop-ai-design/SKILL.md) | Strict 20-rule design rubric to eliminate AI frontend clichés, decorative clutter, and poor UI defaults. Covers removing vanity badges, redundant labels, random italics, decorative... |

### Integrations and Frameworks (`integrations-frameworks/`)

| Skill | Summary |
| :--- | :--- |
| [`fastapi`](./integrations-frameworks/fastapi/SKILL.md) | FastAPI best practices and conventions. Use when working with FastAPI APIs, Pydantic models, dependencies, streaming responses including Server-Sent Events (SSE), and serving frontend apps... |
| [`typer`](./integrations-frameworks/typer/SKILL.md) | Typer best practices and conventions. Use when working with Typer CLIs. Keeps Typer code clean and up to date with the latest features and patterns, updated with new versions. Write new... |

### MCP and Plugin Development (`mcp-plugin-development/`)

| Skill | Summary |
| :--- | :--- |
| [`agent-development`](./mcp-plugin-development/agent-development/SKILL.md) | This skill should be used when the user asks to "create an agent", "add an agent", "write a subagent", "agent frontmatter", "when to use description", "agent examples", "agent tools"... |
| [`build-mcp-app`](./mcp-plugin-development/build-mcp-app/SKILL.md) | This skill should be used when the user wants to build an "MCP app", add "interactive UI" or "widgets" to an MCP server, "render components in chat", build "MCP UI resources", make a tool... |
| [`build-mcp-server`](./mcp-plugin-development/build-mcp-server/SKILL.md) | This skill should be used when the user asks to "build an MCP server", "create an MCP", "make an MCP integration", "wrap an API for Claude", "expose tools to Claude", "make an MCP app", or... |
| [`claude-md-improver`](./mcp-plugin-development/claude-md-improver/SKILL.md) | Audit and improve CLAUDE.md files in repositories. Use when user asks to check, audit, update, improve, or fix CLAUDE.md files. Scans for all CLAUDE.md files, evaluates quality against... |
| [`command-development`](./mcp-plugin-development/command-development/SKILL.md) | This skill should be used when the user asks to "create a slash command", "add a command", "write a custom command", "define command arguments", "use command frontmatter", "organize... |
| [`hook-development`](./mcp-plugin-development/hook-development/SKILL.md) | This skill should be used when the user asks to "create a hook", "add a PreToolUse/PostToolUse/Stop hook", "validate tool use", "implement prompt-based hooks", "use ${CLAUDE_PLUGIN_ROOT}"... |
| [`mcp-integration`](./mcp-plugin-development/mcp-integration/SKILL.md) | This skill should be used when the user asks to "add MCP server", "integrate MCP", "configure MCP in plugin", "use .mcp.json", "set up Model Context Protocol", "connect external service"... |
| [`plugin-structure`](./mcp-plugin-development/plugin-structure/SKILL.md) | This skill should be used when the user asks to "create a plugin", "scaffold a plugin", "understand plugin structure", "organize plugin components", "set up plugin.json", "use... |
| [`skill-creator`](./mcp-plugin-development/skill-creator/SKILL.md) | Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run evals to... |
| [`skill-development`](./mcp-plugin-development/skill-development/SKILL.md) | This skill should be used when the user wants to "create a skill", "add a skill to plugin", "write a new skill", "improve skill description", "organize skill content", or needs guidance on... |

### Multi-Agent Orchestration (`multi-agent-orchestration/`)

| Skill | Summary |
| :--- | :--- |
| [`dev-team`](./multi-agent-orchestration/dev-team/SKILL.md) | Orchestrates a multi-role software engineering team using specialized subagent personas (product-spec, architect, api-designer, backend, frontend, mobile, database, ai-ml, devops, security, qa... |
| [`model-router`](./multi-agent-orchestration/model-router/SKILL.md) | Routes tasks from a Gemini 4 Neon orchestrator to either direct execution or a `swarm` of workers pinned to the optimal Gemini model (Helium, Hydrogen, Neon, Carbon, Argon) and effort level... |
| [`recursive-decomposition`](./multi-agent-orchestration/recursive-decomposition/SKILL.md) | Decompose dense codebase-wide, multi-document, PDF, and aggregation work even when the input fits the context window, following Recursive Language Models (Zhang, Kraska, Khattab, 2025). Use... |
| [`spec`](./multi-agent-orchestration/spec/SKILL.md) | Turn vague intent into a precise, executable spec in five phases. (gstack) |

### Specialized Domains (Web3) (`specialized-domains/`)

| Skill | Summary |
| :--- | :--- |
| [`hardhat`](./specialized-domains/hardhat/SKILL.md) | Use when working with Hardhat 3 projects — writing or modifying Solidity tests, TypeScript tests, or any code touching hardhat.config.ts, the `hardhat` import, or `network.create()`. Covers... |
| [`hardhat-toolbox-mocha-ethers`](./specialized-domains/hardhat-toolbox-mocha-ethers/SKILL.md) | Use alongside the `hardhat` skill when the project depends on `@nomicfoundation/hardhat-toolbox-mocha-ethers`. Covers the ethers helpers exposed on `network.create()`, contract interaction... |
| [`hardhat-toolbox-viem`](./specialized-domains/hardhat-toolbox-viem/SKILL.md) | Use alongside the `hardhat` skill when the project depends on `@nomicfoundation/hardhat-toolbox-viem`. Covers the viem clients exposed on `network.create()`, contract interaction... |

### Testing, QA, and Debugging (`testing-qa/`)

| Skill | Summary |
| :--- | :--- |
| [`guard`](./testing-qa/guard/SKILL.md) | Full safety mode: destructive command warnings + directory-scoped edits. (gstack) |
| [`investigate`](./testing-qa/investigate/SKILL.md) | Systematic debugging with root cause investigation. (gstack) |
| [`playwright-cli`](./testing-qa/playwright-cli/SKILL.md) | Automate browser interactions, test web pages and work with Playwright tests. |
| [`playwright-component-testing`](./testing-qa/playwright-component-testing/SKILL.md) | Set up component testing with Playwright using a story gallery — scaffold stories and a gallery dev page driven by the built-in mount fixture, no dedicated component-testing runtime. Use... |
| [`playwright-trace`](./testing-qa/playwright-trace/SKILL.md) | Inspect Playwright trace files from the command line — list actions, view requests, console, errors, snapshots and screenshots. |
| [`qa`](./testing-qa/qa/SKILL.md) | Systematically QA test a web application and fix bugs found. (gstack) |

## Installing Skills

Clone the repository once, then copy or symlink only the skills you need:

```bash
git clone git@github.com:ind4x/ai-agent-skills.git
```

- **Global (Antigravity):** copy or symlink into `~/.gemini/config/skills/`
- **Workspace-local:** copy into `.agents/skills/` inside a project
- **Claude Code:** copy into `~/.claude/skills/` or `.claude/skills/`
- **GitHub Copilot CLI / VS Code:** copy into `.github/skills/`

Example:

```bash
cp -r ai-agent-skills/design-ui/design-sources ~/.gemini/config/skills/
```

## Author

- Youssef Fellah ([ind4x](https://github.com/ind4x))

## Collaborators

No external collaborators yet. Open an issue or pull request to suggest skill additions, removals, or sync updates.
