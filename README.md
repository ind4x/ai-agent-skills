# ai-agent-skills

A library of 108 agent skills, sorted into 8 category folders. Each skill is a standalone directory with a `SKILL.md` file in the open Agent Skills format, so you can link or copy only the ones you want.

Most of these skills were written by other people. This repository is a curated mirror, not an original work. See the disclaimer below.

---

## Disclaimer and attribution

> **Notice:** The skills in this repository were **not originally authored by me**. I collected, curated, sanitized, sorted into domain folders, and dereferenced them into standalone portable directories (Youssef Fellah, [ind4x_](https://github.com/ind4x)) to centralize tooling and make it easier to share. Credit and intellectual property remain with the original authors, contributors, and engineering teams: Google, Anthropic, Microsoft, the CAO project, and the open-source communities behind Playwright, Hardhat, FastAPI, and other toolkits.

This repository has no LICENSE file. Each skill stays under whatever terms its original authors set. Check the upstream source of a skill before reusing it outside personal use.

---

## How the repository is organized

The top level holds 8 category folders. Each category folder has its own `README.md` with domain notes, tool requirements, and usage. Each skill folder inside a category has a `SKILL.md`.

```text
ai-agent-skills/
├── <category>/
│   ├── README.md          # category guide
│   └── <skill-name>/
│       └── SKILL.md       # skill definition (plus any bundled files)
└── README.md              # this file
```

## Categories

Category counts and entry points:

| Category | Directory | Skills | Domain Focus | Reference |
| :--- | :--- | :---: | :--- | :--- |
| **Knowledge Analysis & Reverse Engineering** | [`analysis-reverse-engineering/`](./analysis-reverse-engineering) | **7** | Skills for deep codebase knowledge graph generation, binary/web reverse engineering, and lifecycle artifact reporting. | [Category Guide](./analysis-reverse-engineering/README.md) |
| **Code Review, Refactoring & Typings** | [`code-review-refactoring/`](./code-review-refactoring) | **21** | Skills for rigorous static analysis, diff reviews, minimal surgical changes (Ponytail philosophy), Pylance profiling, and strict type enforcement. | [Category Guide](./code-review-refactoring/README.md) |
| **Design & UI/UX Engineering** | [`design-ui/`](./design-ui) | **8** | Skills for high-craft UI/UX, design systems, frontend styling, typography, animations, optical alignment, and eliminating AI aesthetic clichés. | [Category Guide](./design-ui/README.md) |
| **Integrations, Frameworks & Connectors** | [`integrations-frameworks/`](./integrations-frameworks) | **13** | Skills for enterprise web frameworks (FastAPI, Typer), GitHub API automation, and external chat bridge integrations (Telegram, Discord, iMessage). | [Category Guide](./integrations-frameworks/README.md) |
| **MCP & Plugin Development** | [`mcp-plugin-development/`](./mcp-plugin-development) | **25** | Skills for building, testing, and packaging Model Context Protocol (MCP) servers, plugins, hooks, tools, and agent customization rules. | [Category Guide](./mcp-plugin-development/README.md) |
| **Multi-Agent Systems & Orchestration** | [`multi-agent-orchestration/`](./multi-agent-orchestration) | **20** | Skills for coordinating distributed multi-agent teams, CLI Agent Orchestrator (CAO) protocols, shared board swarms, and recursive decomposition. | [Category Guide](./multi-agent-orchestration/README.md) |
| **Specialized Domains (Blockchain, Hardware, Math)** | [`specialized-domains/`](./specialized-domains) | **8** | Domain-specific skills for EVM smart contract development, embedded IoT hardware (M5Stack, Cardputer), and formal mathematical proofs. | [Category Guide](./specialized-domains/README.md) |
| **Testing, Quality Assurance & Debugging** | [`testing-qa/`](./testing-qa) | **6** | Skills for end-to-end browser automation with Playwright, systematic root-cause investigation, and destructive action safety guards. | [Category Guide](./testing-qa/README.md) |
| **Total** | `8 Categories` | **108 Skills** | *Full Autonomous Agent Skill Coverage* | [Master Catalog](#complete-skills-catalog) |

---

## Complete Skills Catalog

The complete index of all centralized skills is presented below, organized by functional domain:

### Knowledge Analysis & Reverse Engineering (`analysis-reverse-engineering/`)

**Guide:** [`analysis-reverse-engineering/README.md`](./analysis-reverse-engineering/README.md)  
**Scope:** Skills for deep codebase knowledge graph generation, binary/web reverse engineering, and lifecycle artifact reporting.

| Skill Folder | Display Name | Core Purpose & Capabilities |
| :--- | :--- | :--- |
| [`create-canvas`](./analysis-reverse-engineering/create-canvas/SKILL.md) | **create-canvas** | Create a Copilot extension canvas at user, workspace, or plugin scope. |
| [`graphify`](./analysis-reverse-engineering/graphify/SKILL.md) | **graphify** | Use for any question about a codebase, its architecture, file relationships, or project content — especially when graphify-out/ exists, where the question should be treated as a graphify query first. Turns any input (code, docs, papers, images, videos) into a persistent knowledge graph with god nodes, community detection, and query/path/explain tools. |
| [`playground`](./analysis-reverse-engineering/playground/SKILL.md) | **playground** | Creates interactive HTML playgrounds — self-contained single-file explorers that let users configure something visually through controls, see a live preview, and copy out a prompt. Use when the user asks to make a playground, explorer, or interactive tool for a topic. |
| [`project-artifact`](./analysis-reverse-engineering/project-artifact/SKILL.md) | **project-artifact** | Generate and publish a project status artifact — an opinionated, tabbed status page for a project too big for one update (overview & success criteria, the workstream sequence, next steps, plus background, plan, risks & open questions, and decisions/FAQ when they earn a tab) — published with the built-in Artifact tool to a default-private claude.ai page the user can share with teammates. Use when a piece of work spans several workstreams and you want a shareable overview kept current. Each artifact is backed by a small per-project config in the plugin data dir, so refreshing it re-gathers live state, redeploys the same URL, and reports only the delta. For software projects whose workstreams are PRs, also read swe.md (the X.Y PR-numbering convention; pulling PR state with gh/git; a per-PR detail block). Needs the built-in Artifact tool (claude.ai login). Not for single-PR changes or public docs. |
| [`receipts`](./analysis-reverse-engineering/receipts/SKILL.md) | **receipts** | Generate a personal Claude Code usage & impact report ("receipts") from this machine's local session transcripts — for justifying Claude Code usage/spend to a manager, self-review, or "what have I been using this for" check-ins. Mines ~/.claude/projects locally (no extra API calls beyond one final write-up), cross-references local git history, and writes a markdown report plus a self-contained HTML receipt to your home directory. Use when the user asks for "receipts", an "impact report", "usage report", wants to "show my Claude Code activity", "prove the value of Claude Code", or runs `/receipts`. |
| [`reverse-engineer-anything`](./analysis-reverse-engineering/reverse-engineer-anything/SKILL.md) | **reverse-engineer-anything** | Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser targets with REA. Use shipped-artifact or requested runtime evidence to explain features, compare versions, decompile code, or guide a reconstruction. Skip REA for ordinary source-repository architecture analysis. |
| [`session-report`](./analysis-reverse-engineering/session-report/SKILL.md) | **session-report** | Generate an explorable HTML report of Claude Code session usage (tokens, cache, subagents, skills, expensive prompts) from ~/.claude/projects transcripts. |

### Code Review, Refactoring & Typings (`code-review-refactoring/`)

**Guide:** [`code-review-refactoring/README.md`](./code-review-refactoring/README.md)  
**Scope:** Skills for rigorous static analysis, diff reviews, minimal surgical changes (Ponytail philosophy), Pylance profiling, and strict type enforcement.

| Skill Folder | Display Name | Core Purpose & Capabilities |
| :--- | :--- | :--- |
| [`add-python-version-support`](./code-review-refactoring/add-python-version-support/SKILL.md) | **add-python-version-support** | Guide changes required when a project adds a newer Python version above its current tested ceiling while preserving its existing minimum. Use when asked to support, test, certify, or prepare for a newer Python release at the upper end of the support range without dropping existing runtimes. |
| [`code-reviewer`](./code-review-refactoring/code-reviewer/SKILL.md) | **code-reviewer** | Use this skill to review code. It supports both local changes (staged or working tree) and remote Pull Requests (by ID or URL). It focuses on correctness, maintainability, and adherence to project standards. |
| [`docs-writer`](./code-review-refactoring/docs-writer/SKILL.md) | **docs-writer** | Always use this skill when the task involves writing, reviewing, or editing files in the `/docs` directory or any `.md` files in the repository. |
| [`drop-python-version-support`](./code-review-refactoring/drop-python-version-support/SKILL.md) | **drop-python-version-support** | Guide changes required when a project drops one or more oldest supported Python versions and raises its minimum supported version. Use when asked to remove the oldest supported runtimes, raise the minimum Python requirement, modernize code after raising the Python floor, or upgrade/migrate by replacing older runtimes. |
| [`ponytail`](./code-review-refactoring/ponytail/SKILL.md) | **ponytail** | > Lazy senior dev mode: the smallest change that fully solves the task, and a reply a busy human understands in one read. Use on any coding task (writing, fixing, refactoring, reviewing, choosing dependencies) and when the user says "ponytail", "be lazy", "simplest solution", "yagni", or complains about over-engineering or bloat. Levels: lite, full (default), ultra. |
| [`ponytail-audit`](./code-review-refactoring/ponytail-audit/SKILL.md) | **ponytail-audit** | > Quality audit of a whole repo: bugs, security holes, what breaks under real load, risky code without tests, slow paths, and what to delete, merge or split. Ranked, each finding explained in plain English. One-shot report, changes nothing. Use for "audit this codebase", "review the whole repo", "find bloat", "what can I delete", /ponytail-audit. |
| [`ponytail-debt`](./code-review-refactoring/ponytail-debt/SKILL.md) | **ponytail-debt** | > List every `shortcut:` comment (and older `ponytail:` ones) as a debt ledger. One-shot report, changes nothing. Use for "ponytail debt", "what did ponytail defer", "list the shortcuts", /ponytail-debt. |
| [`ponytail-gain`](./code-review-refactoring/ponytail-gain/SKILL.md) | **ponytail-gain** | > Show ponytail's measured savings (code, cost, speed) from the benchmark. One-shot display. Use for /ponytail-gain, "what does ponytail save", "ponytail impact". |
| [`ponytail-help`](./code-review-refactoring/ponytail-help/SKILL.md) | **ponytail-help** | > Quick reference for ponytail levels, skills and commands. One-shot display. Use for /ponytail-help, "ponytail help", "how do I use ponytail". |
| [`ponytail-review`](./code-review-refactoring/ponytail-review/SKILL.md) | **ponytail-review** | > Quality review of a change: is the logic right, is it safe, does it hold under real load, is risky code tested, is it fast enough, and is every line needed. Reads the connected code, not only the diff. Each finding is explained in plain English. Use for "review this", "code review", "review the last commit", "review my PR", "is this over-engineered", /ponytail-review. |
| [`pylance-docs`](./code-review-refactoring/pylance-docs/SKILL.md) | **pylance-docs** | Use when the user explicitly asks for the Pylance docs skill, or when an answer depends on current official Pylance documentation for settings, diagnostics, configuration, troubleshooting, feature behavior, or supported workflows. |
| [`pylance-python-profiling`](./code-review-refactoring/pylance-python-profiling/SKILL.md) | **pylance-python-profiling** | Use when the user wants to profile Python code with Pylance: capture CPU time (Tachyon), trace calls (sys.monitoring), or memory (Memray); profile a whole run or a specific region between two source locations; add sub-region markers; and explore the resulting profile (hot functions, call trees, time slices). Also use for the 3.15+ interpreter requirement and related error guidance. |
| [`pylance-refactoring`](./code-review-refactoring/pylance-refactoring/SKILL.md) | **pylance-refactoring** | Use when the user explicitly asks for the Pylance refactoring skill, or when they want named automated Python refactorings applied to one file, many files, a workspace, a folder subset, or a composed cleanup workflow such as workspace-wide unused-import cleanup, wildcard-import conversion followed by unused-import cleanup, inferred type annotations, or Pylance fix-all. |
| [`python-add-type-annotations`](./code-review-refactoring/python-add-type-annotations/SKILL.md) | **python-add-type-annotations** | Use when the user explicitly asks for the Python type annotation skill, or when they want to make their own Python source type-safe by adding inline type annotations to one file, a set of files, or a package/workspace in bulk — annotating function return types, parameters, module-level and class-level variables/constants (including dataclass and similar fields), validating diagnostics against a baseline, and reporting newly surfaced type errors. |
| [`python-fact-grounded-coding`](./code-review-refactoring/python-fact-grounded-coding/SKILL.md) | **python-fact-grounded-coding** | Use when the user explicitly asks for the Python fact-grounded coding skill, or when a Python coding, debugging, explanation, or bug-fix task should be grounded in verified Pylance facts, runtime values, diagnostics, selected interpreter state, tests, or debugger evidence before changing code or reporting a conclusion. |
| [`python-type-inference`](./code-review-refactoring/python-type-inference/SKILL.md) | **python-type-inference** | Use when the user explicitly asks for the Python type inference skill, or when a task needs the single correct type for a specific Python symbol — a function return, parameter, module-level value, or class/instance field — and that type must be verified against real code rather than guessed. This is the shared core used by the type-annotation and stub-writing skills. |
| [`python-write-stubs`](./code-review-refactoring/python-write-stubs/SKILL.md) | **python-write-stubs** | Use when the user explicitly asks for the Python stub-writing skill, wants to create or improve `.pyi` type stubs for a third-party Python package, or needs partial stubs under a workspace `typings/` directory without modifying installed package source. Generates stubs through Pylance, resolves uncertain types with the Python type-inference skill, and validates public API, diagnostics, runtime compatibility, and type completeness. |
| [`readme-writer`](./code-review-refactoring/readme-writer/SKILL.md) | **readme-writer** | Creates, rewrites, or standardizes project `README.md` files following the ind4x repository house style (clean prose, zero emojis/badges, ASCII architecture diagrams, structured tables, and standardized MIT License and Author footers). Activate whenever creating a new repository README, rewriting an existing README to match other projects, or auditing README consistency. |
| [`troubleshoot`](./code-review-refactoring/troubleshoot/SKILL.md) | **troubleshoot** | Investigate unexpected chat agent behavior by analyzing direct debug logs in JSONL files. Use when users ask why something happened, why a request was slow, why tools or subagents were used or skipped, or why instructions/skills/agents did not load. |
| [`typescript-setup`](./code-review-refactoring/typescript-setup/SKILL.md) | **typescript-setup** | How to set up a new TypeScript project |
| [`typescript-update`](./code-review-refactoring/typescript-update/SKILL.md) | **typescript-update** | Guidance for updating to the newer versions of TypeScript. Use this when you need to upgrade TypeScript or as part of a larger dependency update process. |

### Design & UI/UX Engineering (`design-ui/`)

**Guide:** [`design-ui/README.md`](./design-ui/README.md)  
**Scope:** Skills for high-craft UI/UX, design systems, frontend styling, typography, animations, optical alignment, and eliminating AI aesthetic clichés.

| Skill Folder | Display Name | Core Purpose & Capabilities |
| :--- | :--- | :--- |
| [`agui-author`](./design-ui/agui-author/SKILL.md) | **agui-author** | Author live dashboard UI from an agent via the `emit_ui` MCP tool. Emit one of six allow-listed components (approval_card, choice_prompt, diff_summary, progress, metric, agent_card) with JSON props and it renders in any AG-UI client watching the fleet. Use when you want the operator to see a decision, a diff, or a status readout instead of scrolling terminal text. Arbitrary HTML/markup is refused. |
| [`frontend-design`](./design-ui/frontend-design/SKILL.md) | **frontend-design** | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography, and making choices that don't read as templated defaults. |
| [`generative_ui`](./design-ui/generative_ui/SKILL.md) | **generative_ui** | How to render rich interactive HTML widgets inline in the chat or as standalone artifacts. Use this skill when you want to show the user diagrams, data visualizations, interactive controls, educational walkthroughs, or any rich visual content beyond plain text and markdown. |
| [`impeccable`](./design-ui/impeccable/SKILL.md) | **impeccable** | Use when the user wants to design, redesign, shape, critique, audit, polish, clarify, distill, harden, optimize, adapt, animate, colorize, extract, or otherwise improve a frontend interface. Covers websites, landing pages, dashboards, product UI, app shells, components, forms, settings, onboarding, and empty states. Handles UX review, visual hierarchy, information architecture, cognitive load, accessibility, performance, responsive behavior, theming, anti-patterns, typography, fonts, spacing, layout, alignment, color, motion, micro-interactions, UX copy, error states, edge cases, i18n, and reusable design systems or tokens. Also use for bland designs that need to become bolder or more delightful, loud designs that should become quieter, live browser iteration on UI elements, or ambitious visual effects that should feel technically extraordinary. Not for backend-only or non-UI tasks. |
| [`make-interfaces-feel-better`](./design-ui/make-interfaces-feel-better/SKILL.md) | **make-interfaces-feel-better** | Design engineering principles for making interfaces feel polished. Use when building UI components, reviewing frontend code, implementing animations, hover states, shadows, borders, typography, micro-interactions, enter/exit animations, or any visual detail work. Triggers on UI polish, design details, "make it feel better", "feels off", stagger animations, border radius, optical alignment, font smoothing, tabular numbers, image outlines, box shadows. |
| [`opendesign`](./design-ui/opendesign/SKILL.md) | **opendesign** | Use when starting any design task — HTML pages, slide decks, interactive prototypes, UI kits, brand systems. Establishes the base designer role, workflow, and taste rules, and routes to specialist skills for the artifact type. |
| [`ui-ux-pro-max`](./design-ui/ui-ux-pro-max/SKILL.md) | **ui-ux-pro-max** | UI/UX design intelligence for web and mobile. Includes 50+ styles, 161 color palettes, 57 font pairings, 161 product types, 99 UX guidelines, and 25 chart types across 10 stacks (React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter, Tailwind, shadcn/ui, and HTML/CSS). Actions: plan, build, create, design, implement, review, fix, improve, optimize, enhance, refactor, and check UI/UX code. Projects: website, landing page, dashboard, admin panel, e-commerce, SaaS, portfolio, blog, and mobile app. Elements: button, modal, navbar, sidebar, card, table, form, and chart. Styles: glassmorphism, claymorphism, minimalism, brutalism, neumorphism, bento grid, dark mode, responsive, skeuomorphism, and flat design. Topics: color systems, accessibility, animation, layout, typography, font pairing, spacing, interaction states, shadow, and gradient. Integrations: shadcn/ui MCP for component search and examples. |
| [`unslop-ai-design`](./design-ui/unslop-ai-design/SKILL.md) | **unslop-ai-design** | Strict 20-rule design rubric to eliminate AI frontend clichés, decorative clutter, and poor UI defaults. Covers removing vanity badges, redundant labels, random italics, decorative embellishments, and monospace overuse; enforcing visual hierarchy, dominant CTAs, product-first visuals, concentric border radii, optical alignment, text-wrap balance, tabular numbers, and production-ready states. |

### Integrations, Frameworks & Connectors (`integrations-frameworks/`)

**Guide:** [`integrations-frameworks/README.md`](./integrations-frameworks/README.md)  
**Scope:** Skills for enterprise web frameworks (FastAPI, Typer), GitHub API automation, and external chat bridge integrations (Telegram, Discord, iMessage).

| Skill Folder | Display Name | Core Purpose & Capabilities |
| :--- | :--- | :--- |
| [`add-app-to-server`](./integrations-frameworks/add-app-to-server/SKILL.md) | **add-app-to-server** | This skill should be used when the user asks to "add an app to my MCP server", "add UI to my MCP server", "add a view to my MCP tool", "enrich MCP tools with UI", "add interactive UI to existing server", "add MCP Apps to my server", or needs to add interactive UI capabilities to an existing MCP server that already has tools. Provides guidance for analyzing existing tools and adding MCP Apps UI resources. |
| [`convert-web-app`](./integrations-frameworks/convert-web-app/SKILL.md) | **convert-web-app** | This skill should be used when the user asks to "add MCP App support to my web app", "turn my web app into a hybrid MCP App", "make my web page work as an MCP App too", "wrap my existing UI as an MCP App", "convert iframe embed to MCP App", "turn my SPA into an MCP App", or needs to add MCP App support to an existing web application while keeping it working standalone. Provides guidance for analyzing existing web apps and creating a hybrid web + MCP App with server-side tool and resource registration. |
| [`create-mcp-app`](./integrations-frameworks/create-mcp-app/SKILL.md) | **create-mcp-app** | This skill should be used when the user asks to "create an MCP App", "add a UI to an MCP tool", "build an interactive MCP View", "scaffold an MCP App", or needs guidance on MCP Apps SDK patterns, UI-resource registration, MCP App lifecycle, or host integration. Provides comprehensive guidance for building MCP Apps with interactive UIs. |
| [`discord-access`](./integrations-frameworks/discord-access/SKILL.md) | **access** | Manage Discord channel access — approve pairings, edit allowlists, set DM/group policy. Use when the user asks to pair, approve someone, check who's allowed, or change policy for the Discord channel. |
| [`discord-configure`](./integrations-frameworks/discord-configure/SKILL.md) | **configure** | Set up the Discord channel — save the bot token and review access policy. Use when the user pastes a Discord bot token, asks to configure Discord, asks "how do I set this up" or "who can reach me," or wants to check channel status. |
| [`fastapi`](./integrations-frameworks/fastapi/SKILL.md) | **fastapi** | FastAPI best practices and conventions. Use when working with FastAPI APIs, Pydantic models, dependencies, streaming responses including Server-Sent Events (SSE), and serving frontend apps. Keeps FastAPI code clean and up to date with the latest features and patterns. |
| [`imessage-access`](./integrations-frameworks/imessage-access/SKILL.md) | **access** | Manage iMessage channel access — approve pairings, edit allowlists, set DM/group policy. Use when the user asks to pair, approve someone, check who's allowed, or change policy for the iMessage channel. |
| [`imessage-configure`](./integrations-frameworks/imessage-configure/SKILL.md) | **configure** | Check iMessage channel setup and review access policy. Use when the user asks to configure iMessage, asks "how do I set this up" or "who can reach me," or wants to know why texts aren't reaching the assistant. |
| [`migrate-oai-app`](./integrations-frameworks/migrate-oai-app/SKILL.md) | **migrate-oai-app** | This skill should be used when the user asks to "migrate from OpenAI Apps SDK", "convert OpenAI App to MCP", "port from window.openai", "migrate from skybridge", "convert openai/outputTemplate", or needs guidance on converting OpenAI Apps SDK applications to MCP Apps SDK. Provides step-by-step migration guidance with API mapping tables. |
| [`permissioned-github`](./integrations-frameworks/permissioned-github/SKILL.md) | **permissioned-github** | Guidelines for interacting with GitHub and request permissions from the user when commands fail due to restrictions in the agent environment. |
| [`telegram-access`](./integrations-frameworks/telegram-access/SKILL.md) | **access** | Manage Telegram channel access — approve pairings, edit allowlists, set DM/group policy. Use when the user asks to pair, approve someone, check who's allowed, or change policy for the Telegram channel. |
| [`telegram-configure`](./integrations-frameworks/telegram-configure/SKILL.md) | **configure** | Set up the Telegram channel — save the bot token and review access policy. Use when the user pastes a Telegram bot token, asks to configure Telegram, asks "how do I set this up" or "who can reach me," or wants to check channel status. |
| [`typer`](./integrations-frameworks/typer/SKILL.md) | **typer** | Typer best practices and conventions. Use when working with Typer CLIs. Keeps Typer code clean and up to date with the latest features and patterns, updated with new versions. Write new code or refactor and update old code. |

### MCP & Plugin Development (`mcp-plugin-development/`)

**Guide:** [`mcp-plugin-development/README.md`](./mcp-plugin-development/README.md)  
**Scope:** Skills for building, testing, and packaging Model Context Protocol (MCP) servers, plugins, hooks, tools, and agent customization rules.

| Skill Folder | Display Name | Core Purpose & Capabilities |
| :--- | :--- | :--- |
| [`agent-customization`](./mcp-plugin-development/agent-customization/SKILL.md) | **agent-customization** | **WORKFLOW SKILL** — Create, update, review, fix, or debug VS Code agent customization files (.instructions.md, .prompt.md, .agent.md, SKILL.md, copilot-instructions.md, AGENTS.md). USE FOR: saving coding preferences; troubleshooting why instructions/skills/agents are ignored or not invoked; configuring applyTo patterns; defining tool restrictions; creating custom agent modes or specialized workflows; packaging domain knowledge; fixing YAML frontmatter syntax. DO NOT USE FOR: general coding questions (use default agent); runtime debugging or error diagnosis; MCP server configuration (use MCP docs directly); VS Code extension development. INVOKES: file system tools (read/write customization files), ask-questions tool (interview user for requirements), subagents for codebase exploration. FOR SINGLE OPERATIONS: For quick YAML frontmatter fixes or creating a single file from a known pattern, edit the file directly — no skill needed. |
| [`agent-development`](./mcp-plugin-development/agent-development/SKILL.md) | **agent-development** | This skill should be used when the user asks to "create an agent", "add an agent", "write a subagent", "agent frontmatter", "when to use description", "agent examples", "agent tools", "agent colors", "autonomous agent", or needs guidance on agent structure, system prompts, triggering conditions, or agent development best practices for Claude Code plugins. |
| [`agy-customizations`](./mcp-plugin-development/agy-customizations/SKILL.md) | **agy-customizations** | Comprehensive guide and reference for the Antigravity Customization System. Use to explain how customizations work, their loading priority, discovery mechanisms, and to guide the creation of skills, rules, plugins, hooks, and MCP servers. |
| [`antigravity_guide`](./mcp-plugin-development/antigravity_guide/SKILL.md) | **antigravity-guide** | Provides a comprehensive guide, quick reference, and sitemap for Google Antigravity (AGY), including the Antigravity CLI (agy), Antigravity 2.0, Antigravity IDE, Python SDK, slash commands, keybindings, and customizations (skills, rules, MCP, sidecars). Activate this skill when the user asks questions about how to use, configure, or customize Antigravity, AGY, the agy CLI, the Antigravity IDE, or Antigravity 2.0. |
| [`build-mcp-app`](./mcp-plugin-development/build-mcp-app/SKILL.md) | **build-mcp-app** | This skill should be used when the user wants to build an "MCP app", add "interactive UI" or "widgets" to an MCP server, "render components in chat", build "MCP UI resources", make a tool that shows a "form", "picker", "dashboard" or "confirmation dialog" inline in the conversation, or mentions "apps SDK" in the context of MCP. Use AFTER the build-mcp-server skill has settled the deployment model, or when the user already knows they want UI widgets. |
| [`build-mcp-server`](./mcp-plugin-development/build-mcp-server/SKILL.md) | **build-mcp-server** | This skill should be used when the user asks to "build an MCP server", "create an MCP", "make an MCP integration", "wrap an API for Claude", "expose tools to Claude", "make an MCP app", or discusses building something with the Model Context Protocol. It is the entry point for MCP server development — it interrogates the user about their use case, determines the right deployment model (remote HTTP, MCPB, local stdio), picks a tool-design pattern, and hands off to specialized skills. |
| [`build-mcpb`](./mcp-plugin-development/build-mcpb/SKILL.md) | **build-mcpb** | This skill should be used when the user wants to "package an MCP server", "bundle an MCP", "make an MCPB", "ship a local MCP server", "distribute a local MCP", discusses ".mcpb files", mentions bundling a Node or Python runtime with their MCP server, or needs an MCP server that interacts with the local filesystem, desktop apps, or OS and must be installable without the user having Node/Python set up. |
| [`claude-automation-recommender`](./mcp-plugin-development/claude-automation-recommender/SKILL.md) | **claude-automation-recommender** | Analyze a codebase and recommend Claude Code automations (hooks, subagents, skills, plugins, MCP servers). Use when user asks for automation recommendations, wants to optimize their Claude Code setup, mentions improving Claude Code workflows, asks how to first set up Claude Code for a project, or wants to know what Claude Code features they should use. |
| [`claude-md-improver`](./mcp-plugin-development/claude-md-improver/SKILL.md) | **claude-md-improver** | Audit and improve CLAUDE.md files in repositories. Use when user asks to check, audit, update, improve, or fix CLAUDE.md files. Scans for all CLAUDE.md files, evaluates quality against templates, outputs quality report, then makes targeted updates. Also use when the user mentions "CLAUDE.md maintenance" or "project memory optimization". |
| [`claude-security`](./mcp-plugin-development/claude-security/SKILL.md) | **claude-security** | Claude Security: scan the codebase (the whole repository or a scoped part of it), scan changes (this branch's or a pull request's diff, or one commit), or suggest patches (findings turned into targeted patch files, each verified by a panel of agents, that you apply when you choose). Use when the user asks to scan, audit or check code with Claude Security, to scan their changes with Claude Security, or to fix or patch Claude Security findings. |
| [`command-development`](./mcp-plugin-development/command-development/SKILL.md) | **command-development** | This skill should be used when the user asks to "create a slash command", "add a command", "write a custom command", "define command arguments", "use command frontmatter", "organize commands", "create command with file references", "interactive command", "use AskUserQuestion in command", or needs guidance on slash command structure, YAML frontmatter fields, dynamic arguments, bash execution in commands, user interaction patterns, or command development best practices for Claude Code. |
| [`example-command`](./mcp-plugin-development/example-command/SKILL.md) | **example-command** | An example user-invoked skill that demonstrates frontmatter options and the skills/<name>/SKILL.md layout |
| [`example-skill`](./mcp-plugin-development/example-skill/SKILL.md) | **example-skill** | This skill should be used when the user asks to "demonstrate skills", "show skill format", "create a skill template", or discusses skill development patterns. Provides a reference template for creating Claude Code plugin skills. |
| [`hook-development`](./mcp-plugin-development/hook-development/SKILL.md) | **hook-development** | This skill should be used when the user asks to "create a hook", "add a PreToolUse/PostToolUse/Stop hook", "validate tool use", "implement prompt-based hooks", "use ${CLAUDE_PLUGIN_ROOT}", "set up event-driven automation", "block dangerous commands", or mentions hook events (PreToolUse, PostToolUse, Stop, SubagentStop, SessionStart, SessionEnd, UserPromptSubmit, PreCompact, Notification). Provides comprehensive guidance for creating and implementing Claude Code plugin hooks with focus on advanced prompt-based hooks API. |
| [`hookify-writing-rules`](./mcp-plugin-development/hookify-writing-rules/SKILL.md) | **writing-hookify-rules** | This skill should be used when the user asks to "create a hookify rule", "write a hook rule", "configure hookify", "add a hookify rule", or needs guidance on hookify rule syntax and patterns. |
| [`mcp-apps-builder`](./mcp-plugin-development/mcp-apps-builder/SKILL.md) | **mcp-apps-builder** | Load the official MCP Apps builder skills (create-mcp-app, migrate-oai-app, add-app-to-server, convert-web-app) from github.com/modelcontextprotocol/ext-apps. Use when the user says "build an MCP App", "add a ui:// view to my MCP server", "create an interactive MCP App from scratch", "migrate from OpenAI Apps SDK to MCP", or "turn my web app into a hybrid MCP App". Targets the MCP Apps SDK (SEP-1865 ui:// resources) specifically. Not for regular web frontends, REST APIs, CAO provider adapters, SKILL.md authoring, or plugins. |
| [`mcp-integration`](./mcp-plugin-development/mcp-integration/SKILL.md) | **mcp-integration** | This skill should be used when the user asks to "add MCP server", "integrate MCP", "configure MCP in plugin", "use .mcp.json", "set up Model Context Protocol", "connect external service", mentions "${CLAUDE_PLUGIN_ROOT} with MCP", or discusses MCP server types (SSE, stdio, HTTP, WebSocket). Provides comprehensive guidance for integrating Model Context Protocol servers into Claude Code plugins for external tool and service integration. |
| [`migrate-agent-settings`](./mcp-plugin-development/migrate-agent-settings/SKILL.md) | **migrate-agent-settings** | Migrates the user's MCP servers, skills, slash commands, subagents, and instruction files from other coding agents (Claude Code, Codex, Cursor, Gemini CLI) into one new Antigravity plugin. Use when the user wants to bring over, import, or migrate their setup or config from another agent or tool. Don't use for installing Marketplace plugins or authoring a new plugin from scratch (use the plugin skill). |
| [`migrate-customizations`](./mcp-plugin-development/migrate-customizations/SKILL.md) | **migrate-customizations** | Guide a safe, reversible migration of VS Code agent customizations when launched from the Agent Customizations Migrations page with VS Code-generated migration context. |
| [`plugin`](./mcp-plugin-development/plugin/SKILL.md) | **plugin** | How to manage and create plugins — namespaced bundles of skills, agents, rules, MCP servers and hooks that install, enable and disable as a single unit. Use this skill when the user wants to enable, disable, install or uninstall a plugin, when they want to create a new plugin, or when a new customization should be packaged into a plugin rather than left loose. Also triggered by the /plugin slash command. Don't use for the underlying customization system itself — discovery roots, loading priority, or authoring a standalone skill, agent, rule, hook or MCP server outside a plugin; see the customizations guide skill for those. |
| [`plugin-settings`](./mcp-plugin-development/plugin-settings/SKILL.md) | **plugin-settings** | This skill should be used when the user asks about "plugin settings", "store plugin configuration", "user-configurable plugin", ".local.md files", "plugin state files", "read YAML frontmatter", "per-project plugin settings", or wants to make plugin behavior configurable. Documents the .claude/plugin-name.local.md pattern for storing plugin-specific configuration with YAML frontmatter and markdown content. |
| [`plugin-structure`](./mcp-plugin-development/plugin-structure/SKILL.md) | **plugin-structure** | This skill should be used when the user asks to "create a plugin", "scaffold a plugin", "understand plugin structure", "organize plugin components", "set up plugin.json", "use ${CLAUDE_PLUGIN_ROOT}", "add commands/agents/skills/hooks", "configure auto-discovery", or needs guidance on plugin directory layout, manifest configuration, component organization, file naming conventions, or Claude Code plugin architecture best practices. |
| [`skill-creator`](./mcp-plugin-development/skill-creator/SKILL.md) | **skill-creator** | Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run evals to test a skill, benchmark skill performance with variance analysis, or optimize a skill's description for better triggering accuracy. |
| [`skill-development`](./mcp-plugin-development/skill-development/SKILL.md) | **skill-development** | This skill should be used when the user wants to "create a skill", "add a skill to plugin", "write a new skill", "improve skill description", "organize skill content", or needs guidance on skill structure, progressive disclosure, or skill development best practices for Claude Code plugins. |
| [`ui-plugin-navigation`](./mcp-plugin-development/ui-plugin-navigation/SKILL.md) | **ui-plugin-navigation** | Discover UI plugin panels relevant to the current task and surface a one-click pill in chat to open (toggle) them in the side pane. Use when a running UI plugin's panel would help with what the user is doing, or right after the user enables a new UI plugin pane and a shortcut to open it is handy. |

### Multi-Agent Systems & Orchestration (`multi-agent-orchestration/`)

**Guide:** [`multi-agent-orchestration/README.md`](./multi-agent-orchestration/README.md)  
**Scope:** Skills for coordinating distributed multi-agent teams, CLI Agent Orchestrator (CAO) protocols, shared board swarms, and recursive decomposition.

| Skill Folder | Display Name | Core Purpose & Capabilities |
| :--- | :--- | :--- |
| [`automation`](./multi-agent-orchestration/automation/SKILL.md) | **automation** | Interactive guide to design and create a scheduled background automation. Use this skill when the user wants to create an automated or recurring scheduled task (e.g. "summarize my emails every morning", "every Monday send me a to-do list"). Also triggered by the /automation slash command. |
| [`cao-agent-routing`](./multi-agent-orchestration/cao-agent-routing/SKILL.md) | **cao-agent-routing** | Find and select the best installed CAO agent profile for a task before delegating with assign or handoff. Use when a supervisor needs to route coding, documentation, infrastructure, review, research, or other specialist work and the user has not already chosen an agent profile. |
| [`cao-learning`](./multi-agent-orchestration/cao-learning/SKILL.md) | **cao-learning** | Report task outcomes and distill lessons so the team improves across runs — report_outcome after each unit of work, retrospector handoffs at natural boundaries, and applying injected lessons. Use in workflows that run repeatedly over similar work items. Requires memory.learning_enabled; degrade silently when the tools report disabled. |
| [`cao-mcp-apps`](./multi-agent-orchestration/cao-mcp-apps/SKILL.md) | **cao-mcp-apps** | Enable, operate, and extend CAO's MCP Apps surface — the host-rendered fleet dashboard visible inside MCP App hosts (Claude Desktop, ChatGPT, VS Code Copilot, Goose, Postman). Use when the user says "enable MCP Apps in CAO", "the ui://cao views aren't rendering", "rebuild MCP Apps bundles", "add a new ui://cao/* view", or "configure the MCP Apps OAuth scope layer". Operates on the CAO_MCP_APPS_ENABLED surface and cao_mcp_apps/ build system. Not for the localhost:9889 browser dashboard, not for plugins, providers, or session management. |
| [`cao-memory`](./multi-agent-orchestration/cao-memory/SKILL.md) | **cao-memory** | Store, recall, and forget durable facts with CAO memory — user preferences, project conventions, decisions, and corrections that should persist across sessions and agents. Use proactively to check memory before asking the user, and to save anything worth remembering. Distinct from any provider-native memory. |
| [`cao-plugin`](./multi-agent-orchestration/cao-plugin/SKILL.md) | **cao-plugin** | Create a new CAO (CLI Agent Orchestrator) plugin. Use this skill whenever the user wants to add a plugin that reacts to CAO lifecycle or messaging events, scaffold a plugin package, understand plugin requirements, or integrate an external system (Discord, Slack, dashboards, logging, metrics) with CAO. Also use when the user asks what plugin events are available, how plugin discovery works, or how to install a plugin into a CAO environment. |
| [`cao-provider`](./multi-agent-orchestration/cao-provider/SKILL.md) | **cao-provider** | Create a new CLI agent provider for CAO (CLI Agent Orchestrator). Use this skill whenever the user wants to add support for a new CLI-based AI agent (e.g., a new coding assistant CLI), integrate a new provider, or scaffold a provider implementation. Also use when the user asks about the provider architecture, what files to modify, or how providers work in CAO. |
| [`cao-session-liveness`](./multi-agent-orchestration/cao-session-liveness/SKILL.md) | **cao-session-liveness** | Verify whether a CAO session is actually alive and what it really said, before reporting progress or completion to a user. Use alongside cao-session-management whenever you launch, poll, or report on a CAO session — especially when a session appears stalled, a send times out, or a status value looks inconsistent with the output. |
| [`cao-session-management`](./multi-agent-orchestration/cao-session-management/SKILL.md) | **cao-session-management** | Interact with CAO (CLI Agent Orchestrator) — launch multi-agent sessions, check status, send follow-up instructions, unblock stuck terminals, or shut down sessions. Use when working with CAO sessions in any capacity. |
| [`cao-supervisor-protocols`](./multi-agent-orchestration/cao-supervisor-protocols/SKILL.md) | **cao-supervisor-protocols** | Supervisor-side orchestration patterns for assign, handoff, and idle inbox delivery in CAO |
| [`cao-worker-protocols`](./multi-agent-orchestration/cao-worker-protocols/SKILL.md) | **cao-worker-protocols** | Worker-side callback and completion rules for assigned and handed-off tasks in CAO |
| [`cao-workflow`](./multi-agent-orchestration/cao-workflow/SKILL.md) | **cao-workflow** | Author and run CAO Python workflow scripts — multi-step, parameterized, fan-out orchestrations executed by `cao workflow run`. Use when the user wants a repeatable multi-step job (e.g. data analysis over many files, a review pipeline, a parameterized batch). Authoring ends at a validated script file; running it is a separate, user-approved step. |
| [`migrate-workflows`](./multi-agent-orchestration/migrate-workflows/SKILL.md) | **migrate-workflows** | Automatically migrate legacy workflows to modern skills across global and workspace configurations. Scans for existing workflows, creates target SKILL.md files, and safely archives old workflow files. |
| [`model-router`](./multi-agent-orchestration/model-router/SKILL.md) | **model-router** | Routes tasks from a Gemini 4 Neon orchestrator to either direct execution or a `swarm` of workers pinned to the optimal Gemini 4 model (Hydrogen, Neon, Carbon, Argon) and effort level (low, medium, high, xhigh). Activate when planning multi-step, parallel, heavy-reasoning, or domain-specialist work, or when deciding whether to delegate via `swarm` or escalate a stalled worker. |
| [`native_swarm`](./multi-agent-orchestration/native_swarm/SKILL.md) | **swarm** | (Preview & Quota Heavy) Run a swarm: several agents working in parallel on one task, each in its own conversation, collaborating through a shared message board. Use when the work splits into pieces that can be done at the same time, or when a second pair of eyes should check the first pair's work. |
| [`recursive-decomposition`](./multi-agent-orchestration/recursive-decomposition/SKILL.md) | **recursive-decomposition** | Decompose dense codebase-wide, multi-document, PDF, and aggregation work even when the input fits the context window, following Recursive Language Models (Zhang, Kraska, Khattab, 2025). Use when the user asks to analyse all files, a whole repo, all docs, large PDFs, or to aggregate or multi-hop across scattered sources. Skip one file, one function, a single needle, or a one-page PDF conversion. Triggers: long context, context rot, large codebase, many files, all files, big document, multi-document, PDF, aggregate, summarize everything, codebase-wide, multi-hop, recursive, sub-agents, map-reduce. |
| [`run-workflow`](./multi-agent-orchestration/run-workflow/SKILL.md) | **run-workflow** | How to write and run a dynamic workflow script with the `run_workflow` tool: a Python script that orchestrates many agents with `agent`, `parallel`, `pipeline`, and `phase`. Use when a task splits into many independent or staged pieces of agent work (fan out over files, modules, bugs, or review angles, then aggregate), or when the user asks for a workflow. Don't use for a single delegated task (use a subagent) or for legacy workflow files (see migrate-workflows). |
| [`spec`](./multi-agent-orchestration/spec/SKILL.md) | **spec** | Turn vague intent into a precise, executable spec in five phases. (gstack) |
| [`swarm_monitor`](./multi-agent-orchestration/swarm_monitor/SKILL.md) | **swarm_monitor** | ONLY for the native-swarm worker whose brief says it is the monitor. On a timer, it checks whether the whole swarm has stalled and calls on the one member who can unstick it. Coordinators and other workers: do not load this. |
| [`swarm_narrator`](./multi-agent-orchestration/swarm_narrator/SKILL.md) | **swarm_narrator** | ONLY for the native-swarm worker whose brief says it is the narrator. It watches the board and keeps the facts behind the user's Overview (view.json) current. Coordinators and other workers: do not load this. |

### Specialized Domains (Blockchain, Hardware, Math) (`specialized-domains/`)

**Guide:** [`specialized-domains/README.md`](./specialized-domains/README.md)  
**Scope:** Domain-specific skills for EVM smart contract development, embedded IoT hardware (M5Stack, Cardputer), and formal mathematical proofs.

| Skill Folder | Display Name | Core Purpose & Capabilities |
| :--- | :--- | :--- |
| [`cardputer-buddy`](./specialized-domains/cardputer-buddy/SKILL.md) | **cardputer-buddy** | Iterate on the Cardputer-Adv MicroPython app bundle (Claude Buddy, Snake, Hello) after the device is already provisioned via m5-onboard. Use when the user wants to add a new app, push a single changed .py without re-flashing, watch device serial logs, or run a one-shot REPL command. Trigger on "add an app", "push to the cardputer", "tail the device", "run on the device", or follow-up work after /maker-setup. |
| [`hardhat`](./specialized-domains/hardhat/SKILL.md) | **hardhat** | Use when working with Hardhat 3 projects — writing or modifying Solidity tests, TypeScript tests, or any code touching hardhat.config.ts, the `hardhat` import, or `network.create()`. Covers test-layer choice, forge-std cheatcodes, the network connection API, `networkHelpers`, and the compile-then-typecheck workflow. For toolbox-specific guidance (clients, contract calls, assertions), also load the matching `hardhat-toolbox-*` skill. |
| [`hardhat-toolbox-mocha-ethers`](./specialized-domains/hardhat-toolbox-mocha-ethers/SKILL.md) | **hardhat-toolbox-mocha-ethers** | Use alongside the `hardhat` skill when the project depends on `@nomicfoundation/hardhat-toolbox-mocha-ethers`. Covers the ethers helpers exposed on `network.create()`, contract interaction (`ethers.deployContract`, calling functions, `connect`), TypeChain-typed contract instances, and the chai matchers from `@nomicfoundation/hardhat-ethers-chai-matchers` (`.to.emit`, `.to.be.revertedWith*`, `.to.changeEtherBalance(s)`). |
| [`hardhat-toolbox-viem`](./specialized-domains/hardhat-toolbox-viem/SKILL.md) | **hardhat-toolbox-viem** | Use alongside the `hardhat` skill when the project depends on `@nomicfoundation/hardhat-toolbox-viem`. Covers the viem clients exposed on `network.create()`, contract interaction (`viem.deployContract`, `read`, `write`, `getContractAt`), and `viem.assertions` (revert / event / balance assertions). |
| [`m5-onboard`](./specialized-domains/m5-onboard/SKILL.md) | **m5-onboard** | End-to-end onboarding for a freshly-plugged-in M5Stack ESP32 device (Cardputer, Cardputer-Adv, Core, CoreS3, Stick) — detect on USB, flash UIFlow 2.0 firmware, and install the Claude Buddy MicroPython app bundle. Use whenever the user plugs in or wants to flash/provision/reset an M5Stack or ESP32 board, or says "m5-onboard go". |
| [`math-olympiad`](./specialized-domains/math-olympiad/SKILL.md) | **math-olympiad** | Solve competition math problems (IMO, Putnam, USAMO, AIME) with adversarial verification that catches the errors self-verification misses. Activates when asked to 'solve this IMO problem', 'prove this olympiad inequality', 'verify this competition proof', 'find a counterexample', 'is this proof correct', or for any problem with 'IMO', 'Putnam', 'USAMO', 'olympiad', or 'competition math' in it. Uses pure reasoning (no tools) — then a fresh-context adversarial verifier attacks the proof using specific failure patterns, not generic 'check logic'. Outputs calibrated confidence — will say 'no confident solution' rather than bluff. If LaTeX is available, produces a clean PDF after verification passes. |
| [`siege`](./specialized-domains/siege/SKILL.md) | **siege** | Work on one hard mathematics problem in rounds: each round a judge writes a few self-contained questions, independent workers answer them, and the judge keeps a ledger of what is proved, refuted and open, until the judge concludes or the rounds run out, and then a proof.md says plainly what is and is not proved. A run takes hours and dozens of worker runs. Usage: /math-proof:siege [NAME=value settings] <the problem, stated in full, or the path of a file holding it>. |
| [`solo`](./specialized-domains/solo/SKILL.md) | **solo** | Work on one hard mathematics problem in this session yourself, with no sub-agents: reason in stages, record each settled step in a notes file so that nothing written is lost if a response is cut off, and end with a self-contained proof.md. Usage: /math-proof:solo <the problem, stated in full, or the path of a file holding it>. |

### Testing, Quality Assurance & Debugging (`testing-qa/`)

**Guide:** [`testing-qa/README.md`](./testing-qa/README.md)  
**Scope:** Skills for end-to-end browser automation with Playwright, systematic root-cause investigation, and destructive action safety guards.

| Skill Folder | Display Name | Core Purpose & Capabilities |
| :--- | :--- | :--- |
| [`guard`](./testing-qa/guard/SKILL.md) | **guard** | Full safety mode: destructive command warnings + directory-scoped edits. (gstack) |
| [`investigate`](./testing-qa/investigate/SKILL.md) | **investigate** | Systematic debugging with root cause investigation. (gstack) |
| [`playwright-cli`](./testing-qa/playwright-cli/SKILL.md) | **playwright-cli** | Automate browser interactions, test web pages and work with Playwright tests. |
| [`playwright-component-testing`](./testing-qa/playwright-component-testing/SKILL.md) | **playwright-component-testing** | Set up component testing with Playwright using a story gallery — scaffold stories and a gallery dev page driven by the built-in mount fixture, no dedicated component-testing runtime. Use when asked to test React or Vue components in isolation with Playwright, or to migrate off @playwright/experimental-ct-react / -vue. |
| [`playwright-trace`](./testing-qa/playwright-trace/SKILL.md) | **playwright-trace** | Inspect Playwright trace files from the command line — list actions, view requests, console, errors, snapshots and screenshots. |
| [`qa`](./testing-qa/qa/SKILL.md) | **qa** | Systematically QA test a web application and fix bugs found. (gstack) |

---

---

## Installing skills

Clone the repository once, then link or copy individual skills into the skills directory your agent reads. The examples assume the clone lives at `~/ai-agent-skills`.

```bash
git clone https://github.com/ind4x/ai-agent-skills.git ~/ai-agent-skills
```

### Google Antigravity / Gemini CLI

Link a skill, or a whole category, into `~/.gemini/skills/`:

```bash
# One skill
ln -s ~/ai-agent-skills/design-ui/impeccable ~/.gemini/skills/impeccable

# A whole category
ln -s ~/ai-agent-skills/design-ui/* ~/.gemini/skills/
```

### Claude Code

Copy a skill into the project-level or user-level `.claude/skills/` directory:

```bash
mkdir -p .claude/skills
cp -r ~/ai-agent-skills/code-review-refactoring/code-reviewer .claude/skills/
```

### CLI Agent Orchestrator (CAO)

Register a skill with the CAO skill toolchain:

```bash
cao skills link ~/ai-agent-skills/multi-agent-orchestration/cao-workflow
```

### GitHub Copilot CLI and VS Code agent

Place skills in the `.github/skills/` directory of the target repository:

```bash
mkdir -p .github/skills
cp -r ~/ai-agent-skills/testing-qa/playwright-cli .github/skills/
```

---

## Author

Youssef Fellah ([ind4x_](https://github.com/ind4x)): https://github.com/ind4x. Curator and maintainer of this collection, not the author of the skills in it.

---

## Collaborators

There are no external collaborators yet. Issues and pull requests are welcome.
