# Verification & Gate Report Template

Use this structure when returning outputs from `security`, `qa`, `performance`,
`accessibility`, or `reviewer`.

```markdown
## Verdict
PASS | APPROVE | CHANGES_REQUESTED | BLOCK

## Scope Audited
- Files / commits / endpoints / viewports inspected.

## Verification Commands & Evidence
- Command: `<exact command executed>`
- Result: `<exit code and key output summary>`

## Findings
| ID | Severity | Location | Issue | Required Fix |
| :--- | :--- | :--- | :--- | :--- |
| F-1 | Critical / High / Medium / Low | `path/to/file:line` | Concrete defect or risk | Specific remediation |

*(If no findings, state "No blocking or non-blocking findings.")*

## Blocking Items
- List IDs (e.g., `F-1`) that must be resolved before merge. Empty if verdict is `PASS` or `APPROVE`.
```
