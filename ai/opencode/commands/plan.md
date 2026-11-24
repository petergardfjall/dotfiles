---
description: Produce a step-by-step implementation plan from an approved spec (no coding)
agent: build
---
Read the spec.md referenced in: $ARGUMENTS

Rules:
- **Do NOT write or edit source code.**
- Inspect affected modules, interfaces, and test files in the repository.
- Output an actionable implementation plan containing:
  1. **Affected Files** (create / modify / delete)
  2. **Data & Interface Changes** (types, schemas, API contracts)
  3. **Ordered Execution Steps** (small, verifiable increments)
  4. **Verification Strategy** (specific unit/integration tests per requirement)
- Save the plan next to the `spec.md` file given as argument.
