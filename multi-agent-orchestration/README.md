# Multi-Agent Orchestration

Model routing across worker tiers, recursive task decomposition, and spec-driven planning.

Includes `model-router` (authoritative Gemini routing matrix with Helium/Hydrogen/Neon/Carbon/Argon), `recursive-decomposition` for large multi-file synthesis, and `spec` for turning vague intent into executable specs.

## Skills (3)

| Skill | Description |
| :--- | :--- |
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
