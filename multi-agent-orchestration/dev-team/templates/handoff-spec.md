# Handoff Specification Template

Use this structure when returning outputs from `product-spec`, `architect`, or
`api-designer`.

```markdown
## Summary
One-paragraph overview of the objective and scope.

## Requirements & Acceptance Criteria
- [ ] AC-1: Concrete, testable behavior.
- [ ] AC-2: Concrete, testable behavior.

## Non-Goals (Explicitly Out of Scope)
- Item that must not be implemented in this change.

## Architecture & Interfaces
- **Affected modules / files:** List exact paths and owning persona (`backend`, `frontend`, `database`, `mobile`, `ai-ml`, `devops`).
- **Contracts / schemas:** API endpoints, request/response payloads, database tables, or event formats.

## Risks & Edge Cases
| Risk / Edge Case | Severity | Mitigation |
| :--- | :--- | :--- |
| Example edge case | High | Required handling |

## Status
READY_FOR_BUILD | NEEDS_CLARIFICATION (list blocking questions)
```
