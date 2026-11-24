---
name: Spec Reviewing
description:
  Review a spec.md with the intent of clarifying scope and removing ambiguity
---

## Workflow

The `spec.md` is intended to capture the _what_ more than the _how_.

The _how_ part will be outlined in a later plan stage, often manifested in a
separate `plan.md` file.

For some tasks, for example ones that involve a technical refactoring, it is
inevitable that technical or even implementation aspects are present in a
`spec.md`, but the overall purpose is for it to be conceptual.

A `spec.md` normally follows a structure like:

- **Goals**
- **Background** (optional)
- **Non-Goals** (optional)
- **Functional Requirements**
- **Edge Cases & Error Handling** (optional)
- **Acceptance Criteria**

1. Read the `spec.md` file that describes the work to be performed.
2. If necessary, explore the code base to understand existing structure (such as
   domain models and interfaces) and constraints.
3. Propose areas where the `spec.md` could benefit from clarifications. For
   example when
   - The spec lacks context important to understand the motivation for the task.
   - The spec contains contradictory or ambiguos information.
4. List _Open Questions_ when things are unclear.
5. Be concise.
