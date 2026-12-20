# Testing, QA, and Debugging

Playwright browser/component automation, trace inspection, root-cause debugging, and safety guards.

Covers end-to-end QA (`qa`), Playwright CLI/component testing and trace analysis, systematic debugging (`investigate`), and destructive-command safety (`guard`).

## Skills (6)

| Skill | Description |
| :--- | :--- |
| [`guard`](./guard/SKILL.md) | Full safety mode: destructive command warnings + directory-scoped edits. (gstack) |
| [`investigate`](./investigate/SKILL.md) | Systematic debugging with root cause investigation. (gstack) |
| [`playwright-cli`](./playwright-cli/SKILL.md) | Automate browser interactions, test web pages and work with Playwright tests. |
| [`playwright-component-testing`](./playwright-component-testing/SKILL.md) | Set up component testing with Playwright using a story gallery — scaffold stories and a gallery dev page driven by the built-in mount fixture, no dedicated component-testing runtime. Use when asked to test React or Vue... |
| [`playwright-trace`](./playwright-trace/SKILL.md) | Inspect Playwright trace files from the command line — list actions, view requests, console, errors, snapshots and screenshots. |
| [`qa`](./qa/SKILL.md) | Systematically QA test a web application and fix bugs found. (gstack) |

## Quick Install

Copy any skill directory into your agent's skills folder:

```bash
cp -r testing-qa/<skill-name> ~/.gemini/config/skills/
```

For workspace-local usage, copy into `.agents/skills/` inside the target repository.

See the [root README](../README.md) for the full curated index and attribution.
