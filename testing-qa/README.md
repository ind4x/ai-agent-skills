# Testing, Quality Assurance and Debugging

Six skills for browser automation and trace inspection with Playwright, systematic web QA, root-cause debugging, and destructive-command safety guards. See the [main catalog](../README.md) for the rest of the collection.

## What this category covers

- **Playwright testing and diagnostics:** CLI-driven browser automation (`playwright-cli`), story-gallery component testing for React and Vue (`playwright-component-testing`), and command-line trace inspection (`playwright-trace`).
- **QA, debugging, and safety:** End-to-end web QA and bug fixing (`qa`), root-cause investigation (`investigate`), and directory-scoped edit/command safety checks (`guard`).

---

## Skills Catalog

| Skill | Display Name | Core Purpose & Capabilities |
| :--- | :--- | :--- |
| [`guard`](./guard/SKILL.md) | **guard** | Full safety mode: destructive command warnings + directory-scoped edits. (gstack) |
| [`investigate`](./investigate/SKILL.md) | **investigate** | Systematic debugging with root cause investigation. (gstack) |
| [`playwright-cli`](./playwright-cli/SKILL.md) | **playwright-cli** | Automate browser interactions, test web pages and work with Playwright tests. |
| [`playwright-component-testing`](./playwright-component-testing/SKILL.md) | **playwright-component-testing** | Set up component testing with Playwright using a story gallery — scaffold stories and a gallery dev page driven by the built-in mount fixture, no dedicated component-testing runtime. Use when asked to test React or Vue components in isolation with Playwright, or to migrate off @playwright/experimental-ct-react / -vue. |
| [`playwright-trace`](./playwright-trace/SKILL.md) | **playwright-trace** | Inspect Playwright trace files from the command line — list actions, view requests, console, errors, snapshots and screenshots. |
| [`qa`](./qa/SKILL.md) | **qa** | Systematically QA test a web application and fix bugs found. (gstack) |

---

## Detailed Skill Overviews

### [`guard`](./guard/SKILL.md)

- **Skill Identifier:** `guard`
- **Path:** [`testing-qa/guard/`](./guard/)
- **Allowed Tools:** `- Bash`
- **Operational Summary:**
  Full safety mode: destructive command warnings + directory-scoped edits. (gstack)

### [`investigate`](./investigate/SKILL.md)

- **Skill Identifier:** `investigate`
- **Path:** [`testing-qa/investigate/`](./investigate/)
- **Allowed Tools:** `- Bash`
- **Operational Summary:**
  Systematic debugging with root cause investigation. (gstack)

### [`playwright-cli`](./playwright-cli/SKILL.md)

- **Skill Identifier:** `playwright-cli`
- **Path:** [`testing-qa/playwright-cli/`](./playwright-cli/)
- **Allowed Tools:** `Bash(playwright-cli:*) Bash(npx playwright:*) Bash(npx --no-install playwright:*)`
- **Operational Summary:**
  Automate browser interactions, test web pages and work with Playwright tests.

### [`playwright-component-testing`](./playwright-component-testing/SKILL.md)

- **Skill Identifier:** `playwright-component-testing`
- **Path:** [`testing-qa/playwright-component-testing/`](./playwright-component-testing/)
- **Operational Summary:**
  Set up component testing with Playwright using a story gallery — scaffold stories and a gallery dev page driven by the built-in mount fixture, no dedicated component-testing runtime. Use when asked to test React or Vue components in isolation with Playwright, or to migrate off @playwright/experimental-ct-react / -vue.

### [`playwright-trace`](./playwright-trace/SKILL.md)

- **Skill Identifier:** `playwright-trace`
- **Path:** [`testing-qa/playwright-trace/`](./playwright-trace/)
- **Allowed Tools:** `Bash(npx playwright trace:*)`
- **Operational Summary:**
  Inspect Playwright trace files from the command line — list actions, view requests, console, errors, snapshots and screenshots.

### [`qa`](./qa/SKILL.md)

- **Skill Identifier:** `qa`
- **Path:** [`testing-qa/qa/`](./qa/)
- **Allowed Tools:** `- Bash`
- **Operational Summary:**
  Systematically QA test a web application and fix bugs found. (gstack)

---

## Using these skills

Link a skill into your Gemini/Antigravity skills directory, or copy it into a Claude Code or GitHub Copilot project:

```bash
# Symlink a skill for Gemini CLI / Antigravity
ln -s ~/ai-agent-skills/testing-qa/investigate ~/.gemini/skills/investigate

# Copy a skill into Claude Code project skills
cp -r ~/ai-agent-skills/testing-qa/playwright-cli .claude/skills/
```
