# Root-Cause Analysis (RCA) Template

Use this structure when returning outputs from `debugger`.

```markdown
## Incident Summary
Concise description of the observed failure vs. expected behavior.

## Reproduction Steps
1. Exact command, input, or UI action.
2. Observed error message / stack trace / status code.

## Root Cause
- **Primary defect:** Exact file, symbol, and line range causing the failure.
- **Mechanism:** Step-by-step explanation of why the failure occurs.
- **Evidence:** Logs, stack traces, or git commit that confirms the cause.

## Recommended Minimal Fix
- Owning persona: `backend` | `frontend` | `database` | `mobile` | `ai-ml` | `devops`
- Exact change needed (surgical, minimal blast radius).
- Regression test case required for `qa`.
```
