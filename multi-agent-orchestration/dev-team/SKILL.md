---
name: dev-team
description: >-
  Orchestrates a multi-role software engineering team using specialized subagent
  personas (product-spec, architect, api-designer, backend, frontend, mobile,
  database, ai-ml, devops, security, qa, performance, accessibility, debugger,
  reviewer, docs). Use this skill when a user asks to run a multi-role workflow,
  delegate engineering tasks to specialized personas, or execute a structured
  design-build-verify-review pipeline with clear tool boundaries and handoff
  contracts.
---

# Dev-Team Orchestrator

Coordinate specialized engineering personas via `define_subagent` and
`invoke_subagent`. Each persona lives in its own folder under `personas/<role>/`
with explicit tool permissions, workspace isolation, model tier, checklist, and
output contract.

Use progressive disclosure: read only the `PERSONA.md` files required for the
current task. Never load all 16 personas into context at once unless the task
explicitly spans every domain.

---

## Team Roster

| Persona | Phase | `write_tools` | `workspace` | `model_tier` | `can_block` | Definition |
| :--- | :--- | :---: | :--- | :--- | :---: | :--- |
| `product-spec` | Design | `false` | `inherit` | `inherit` | `false` | [PERSONA.md](./personas/product-spec/PERSONA.md) |
| `architect` | Design | `false` | `inherit` | `pro` | `true` | [PERSONA.md](./personas/architect/PERSONA.md) |
| `api-designer` | Design | `false` | `inherit` | `inherit` | `true` | [PERSONA.md](./personas/api-designer/PERSONA.md) |
| `backend` | Build | `true` | `share` | `inherit` | `false` | [PERSONA.md](./personas/backend/PERSONA.md) |
| `frontend` | Build | `true` | `share` | `inherit` | `false` | [PERSONA.md](./personas/frontend/PERSONA.md) |
| `mobile` | Build | `true` | `share` | `inherit` | `false` | [PERSONA.md](./personas/mobile/PERSONA.md) |
| `database` | Build | `true` | `share` | `pro` | `true` | [PERSONA.md](./personas/database/PERSONA.md) |
| `ai-ml` | Build | `true` | `share` | `pro` | `false` | [PERSONA.md](./personas/ai-ml/PERSONA.md) |
| `devops` | Build | `true` | `share` | `inherit` | `false` | [PERSONA.md](./personas/devops/PERSONA.md) |
| `security` | Verify | `false` | `inherit` | `pro` | `true` | [PERSONA.md](./personas/security/PERSONA.md) |
| `qa` | Verify | `true` | `share` | `inherit` | `true` | [PERSONA.md](./personas/qa/PERSONA.md) |
| `performance` | Verify | `false` | `inherit` | `pro` | `false` | [PERSONA.md](./personas/performance/PERSONA.md) |
| `accessibility` | Verify | `false` | `inherit` | `inherit` | `true` | [PERSONA.md](./personas/accessibility/PERSONA.md) |
| `debugger` | Verify | `false` | `inherit` | `pro` | `false` | [PERSONA.md](./personas/debugger/PERSONA.md) |
| `reviewer` | Gate | `false` | `inherit` | `pro` | `true` | [PERSONA.md](./personas/reviewer/PERSONA.md) |
| `docs` | Docs | `true` | `inherit` | `flash` | `false` | [PERSONA.md](./personas/docs/PERSONA.md) |

---

## Task Triage & Routing Matrix

Select the smallest pipeline that fully covers the task's risk profile. Do not
spawn idle personas.

| Task Type | Stage 1 (Design) | Stage 2 (Build - parallel where disjoint) | Stage 3 (Verify - parallel) | Stage 4 (Gate & Docs) |
| :--- | :--- | :--- | :--- | :--- |
| **Small change / tweak** | — | Owning builder (`backend` or `frontend`) | `qa` (if behavior changes) | `reviewer` |
| **Standard feature** | `product-spec` -> `architect` | `backend` + `frontend` (+ `database` if schema changes) | `qa` + `security` | `reviewer` -> `docs` |
| **Public API / integration** | `product-spec` -> `architect` + `api-designer` | `backend` (+ `database`) | `qa` + `security` + `performance` | `reviewer` -> `docs` |
| **UI / Design-heavy feature** | `product-spec` -> `architect` | `frontend` (or `mobile`) | `qa` + `accessibility` + `performance` | `reviewer` |
| **AI / LLM feature** | `product-spec` -> `architect` | `ai-ml` + `backend` | `qa` + `security` + `performance` | `reviewer` -> `docs` |
| **Bugfix / Incident** | — | `debugger` (first) -> owning builder | `qa` | `reviewer` |
| **Infra / CI / Migration** | `architect` | `devops` and/or `database` | `security` | `reviewer` -> `docs` |
| **Codebase / Security audit** | — | — | `security` + `performance` + `accessibility` | `reviewer` |

---

## Subagent Dispatch Protocol

Follow these steps for every persona you activate:

1. **Read the persona file:** Read `./personas/<role>/PERSONA.md` and the
   relevant handoff template in `./templates/`.
2. **Register the subagent type (once per conversation):** Call
   `define_subagent` using the persona's YAML frontmatter:
   - `Name`: `name` field (for example, `dev-team-security`)
   - `Description`: `role` + concise summary of its `Mission`
   - `EnableWriteTools`: `tools.write_tools`
   - `EnableMCPTools`: `tools.mcp_tools`
   - `EnableSubagentTools`: `tools.subagent_tools`
   - `SystemPrompt`: The full Markdown body of `PERSONA.md` (including path
     boundaries, delegated skills, checklist, proof of done, and output
     contract).
3. **Invoke the subagent:** Call `invoke_subagent` with:
   - `TypeName`: the registered `name`
   - `Role`: the human-readable `role`
   - `Model`: `model_tier` from frontmatter (`pro`, `inherit`, `flash`)
   - `Workspace`: `workspace` from frontmatter (`inherit` for read-only roles;
     `share` for builders running in parallel; `inherit` if only one builder
     runs sequentially)
   - `Prompt`: concrete task scope, file paths, upstream handoff artifacts
     (spec, architecture, diff summary), and the exact output template expected.
4. **Parallelize independent stages:** Launch all personas in the same stage in
   a single turn (for example, `backend` + `frontend` during Build, or
   `security` + `qa` + `performance` during Verify).
5. **Integrate shared workspaces:** Before starting Stage 3 (Verify), ensure
   changes from any `workspace: share` builders are integrated into the main
   working copy so verifiers inspect the combined state.

---

## Handoff Templates

Require subagents to return structured handoffs using these contracts:

- [handoff-spec.md](./templates/handoff-spec.md) — Used by `product-spec`,
  `architect`, and `api-designer`.
- [verification-report.md](./templates/verification-report.md) — Used by
  `security`, `qa`, `performance`, `accessibility`, and `reviewer`.
- [rca-report.md](./templates/rca-report.md) — Used by `debugger`.

---

## Gate Enforcement & Conflict Resolution

1. **Blocking verdicts:** Any persona with `can_block_merge: true` that returns
   `BLOCK` or `CHANGES_REQUESTED` halts progression to merge/completion.
2. **Fix loop (max 2 iterations):** Route blocking findings back to the owning
   builder (`send_message` to the existing builder subagent if still active, or
   re-invoke). After the builder fixes and re-verifies, re-run only the failed
   gate persona.
3. **Escalation:** If a blocking finding remains unresolved after 2 fix loops,
   or if two blocking personas disagree on a trade-off (for example, `security`
   vs `performance`), stop the loop and present both positions with concrete
   evidence to the user for a decision.
4. **Proof of done:** Never report the overall task as complete until every
   activated builder has provided passing build/lint proof and every activated
   blocking gate has returned `PASS` or `APPROVE`.
