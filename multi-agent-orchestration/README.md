# Multi-Agent Orchestration

Model routing across worker tiers, recursive task decomposition, and spec-driven planning.

Includes `dev-team` (16-persona software engineering orchestrator with tool boundaries and handoff contracts), `model-router` (authoritative Gemini routing matrix with Helium/Hydrogen/Neon/Carbon/Argon), `recursive-decomposition` for large multi-file synthesis, and `spec` for turning vague intent into executable specs.

## Skills (4)

| Skill | Description |
| :--- | :--- |
| [`dev-team`](./dev-team/SKILL.md) | Orchestrates a multi-role software engineering team using 16 specialized subagent personas (`product-spec`, `architect`, `api-designer`, `backend`, `frontend`, `mobile`, `database`, `ai-ml`, `devops`, `security`, `qa`, `performance`, `accessibility`, `debugger`, `reviewer`, `docs`) with clear tool boundaries and handoff contracts. |
| [`model-router`](./model-router/SKILL.md) | Routes tasks from a Gemini 4 Neon orchestrator to either direct execution or a `swarm` of workers pinned to the optimal Gemini model (Helium, Hydrogen, Neon, Carbon, Argon) and effort level (low, medium, high, xhigh)... |
| [`recursive-decomposition`](./recursive-decomposition/SKILL.md) | Decompose dense codebase-wide, multi-document, PDF, and aggregation work even when the input fits the context window, following Recursive Language Models (Zhang, Kraska, Khattab, 2025). Use when the user asks to analyse... |
| [`spec`](./spec/SKILL.md) | Turn vague intent into a precise, executable spec in five phases. (gstack) |

## Quick Install

Copy any skill directory into your agent's skills folder:

```bash
cp -r multi-agent-orchestration/<skill-name> ~/.gemini/config/skills/
```

For workspace-local usage, copy into `.agents/skills/` inside the target repository.

See the [root README](../README.md) for the full curated index and attribution.
