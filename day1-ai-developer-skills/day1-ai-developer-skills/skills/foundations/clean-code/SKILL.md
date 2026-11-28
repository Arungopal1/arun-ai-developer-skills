---
name: clean-code
description: Write, refactor, or review readable, maintainable code with clear names, small functions, and minimal complexity. Use when creating or changing code.
---

# Clean Code

## Goal
Produce code that is easy to understand, test, and safely change.

## Workflow
1. Read the relevant code and understand its existing conventions.
2. Identify the smallest change that meets the requirement.
3. Use meaningful names that describe intent.
4. Keep functions and components focused on one responsibility.
5. Prefer straightforward control flow over clever tricks.
6. Avoid duplication when a small shared abstraction genuinely improves clarity.
7. Handle expected errors explicitly; do not silently swallow exceptions.
8. Remove dead code and unused imports introduced by the change.
9. Preserve the project's style and architecture unless the task requires changing them.

## Rules
- Do not over-engineer or add abstractions without a clear benefit.
- Do not change unrelated files or behavior.
- Avoid unexplained magic numbers; use named constants when appropriate.
- Comments should explain why, not restate what the code already says.
- Never claim code is tested unless the relevant test or check was actually run.

## Completion checklist
- Names communicate intent.
- Logic is easy to follow.
- No unnecessary duplication or complexity.
- Error cases are considered.
- Relevant tests or checks are run, and results are reported honestly.
