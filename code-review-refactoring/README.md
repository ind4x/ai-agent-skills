# Code Review, Refactoring, and Docs

Code review, surgical minimal edits, documentation standards, troubleshooting, and TypeScript setup.

Combines the `ponytail` workflow suite for lean engineering with structured PR/diff reviews, `docs-writer`, `readme-writer`, troubleshooting, and TypeScript initialization.

## Skills (11)

| Skill | Description |
| :--- | :--- |
| [`code-reviewer`](./code-reviewer/SKILL.md) | Use this skill to review code. It supports both local changes (staged or working tree) and remote Pull Requests (by ID or URL). It focuses on correctness, maintainability, and adherence to project standards. |
| [`docs-writer`](./docs-writer/SKILL.md) | Always use this skill when the task involves writing, reviewing, or editing files in the `/docs` directory or any `.md` files in the repository. |
| [`ponytail`](./ponytail/SKILL.md) | Lazy senior dev mode: the smallest change that fully solves the task, and a reply a busy human understands in one read. Use on any coding task (writing, fixing, refactoring, reviewing, choosing dependencies) and when... |
| [`ponytail-audit`](./ponytail-audit/SKILL.md) | Quality audit of a whole repo: bugs, security holes, what breaks under real load, risky code without tests, slow paths, and what to delete, merge or split. Ranked, each finding explained in plain English. One-shot... |
| [`ponytail-debt`](./ponytail-debt/SKILL.md) | List every `shortcut:` comment (and older `ponytail:` ones) as a debt ledger. One-shot report, changes nothing. Use for "ponytail debt", "what did ponytail defer", "list the shortcuts", /ponytail-debt. |
| [`ponytail-gain`](./ponytail-gain/SKILL.md) | Show ponytail's measured savings (code, cost, speed) from the benchmark. One-shot display. Use for /ponytail-gain, "what does ponytail save", "ponytail impact". |
| [`ponytail-help`](./ponytail-help/SKILL.md) | Quick reference for ponytail levels, skills and commands. One-shot display. Use for /ponytail-help, "ponytail help", "how do I use ponytail". |
| [`ponytail-review`](./ponytail-review/SKILL.md) | Quality review of a change: is the logic right, is it safe, does it hold under real load, is risky code tested, is it fast enough, and is every line needed. Reads the connected code, not only the diff. Each finding is... |
| [`readme-writer`](./readme-writer/SKILL.md) | Creates, rewrites, or standardizes project `README.md` files following the ind4x repository house style (clean prose, zero emojis/badges, ASCII architecture diagrams, structured tables, and standardized MIT License and... |
| [`troubleshoot`](./troubleshoot/SKILL.md) | Investigate unexpected chat agent behavior by analyzing direct debug logs in JSONL files. Use when users ask why something happened, why a request was slow, why tools or subagents were used or skipped, or why... |
| [`typescript-setup`](./typescript-setup/SKILL.md) | How to set up a new TypeScript project |

## Quick Install

Copy any skill directory into your agent's skills folder:

```bash
cp -r code-review-refactoring/<skill-name> ~/.gemini/config/skills/
```

For workspace-local usage, copy into `.agents/skills/` inside the target repository.

See the [root README](../README.md) for the full curated index and attribution.
