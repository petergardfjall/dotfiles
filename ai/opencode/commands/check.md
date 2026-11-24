---
description: Verify implementation against the spec and list gaps (no edits)
agent: plan
---
Verify the current implementation against the spec.md and plan.md referenced in: $ARGUMENTS

Rules:
- **Do NOT modify any files.**
- Read the spec, the plan, and all modified/added source and test files.
- Run the test suite and typechecker to confirm runtime behavior.
- Output a structured gap report:
  - **Requirement Coverage Matrix** (Spec Requirement -> Status: Pass / Partial / Missing)
  - **Missing Edge Cases or Tests**
  - **Scope Drift** (code changes outside the plan)
