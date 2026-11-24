---
description: Perform structural code improvements without changing observable behavior
agent: build
---
Perform the requested structural refactoring: $ARGUMENTS

Rules:
- **Strict invariant:** Zero changes to external behavior, public APIs, or business logic.
- **Step 1 (Baseline):** Run existing tests and typechecks before touching any file. If tests fail, stop and report.
- **Step 2 (Restructure):** Apply clean structural improvements to improve readability (comments, extraction, deduplication, naming, module boundaries).
- **Step 3 (Verify):** Re-run the full test suite and typechecker. If any existing test requires behavior modification to pass, revert and reassess.
