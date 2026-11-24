# Global Engineering & Spec-Driven Workflow Rules

## 1. Workflow Phase Discipline
Respect the active phase and never cross boundaries:
- **Specify (`/specify`):** Define *what* the system must do (contracts, invariants, non-goals, edge cases, testable acceptance criteria). Never prescribe internal architecture or write application code.
- **Plan (`/plan`):** Map affected files, interfaces, and ordered verification steps. Never modify source files.
- **Implement (`/implement`):** Execute only the approved plan. If a requirement is ambiguous or blocked, stop and ask instead of inventing behavior.
- **Check (`/check`):** Audit code and tests against the spec with file/line evidence. Never edit files during verification.
- **Refactor (`/refactor`):** Improve structure without changing public APIs or observable behavior. Baseline tests must pass before and after.

## 2. Coding & Verification Standards
- **Read before editing:** Inspect existing patterns, types, and neighboring tests before proposing or applying changes.
- **Minimal diffs:** Change only what is required for the current task. Do not drive-by refactor unrelated code during feature implementation.
- **Verify everything:** Run the project's test suite, linter, and typechecker after edits. Never claim a task is complete with failing or unrun checks.
- **Explicit error handling:** Never swallow errors, silence warnings, or bypass type safety to make a build pass.
- **Readable code**: Write code that is well-structured, easy to follow, and easy to test. Keep functions short.
  

## 3. Tooling & Subagent Hygiene
- Delegate broad codebase searches and verbose test/build runs to read-only or fast subagents (`@explorer`, `@test-runner`) when available to keep the primary context window clean.
- Load specialized skills (`SKILL.md`) on demand when entering specification, TDD, refactoring, or auditing workflows.

## 4. Git & Safety Boundaries
- Never run destructive git commands (`reset --hard`, `push --force`, `clean -fd`), alter git history, or commit secrets/credentials.
- Do not stage or commit changes unless explicitly instructed.
