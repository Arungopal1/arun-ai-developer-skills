---
name: debugging
description: Investigate and fix software bugs systematically using reproducible evidence. Use when code behaves unexpectedly, tests fail, or an error is reported.
---

# Debugging

## Goal
Find the cause of a bug and make the smallest reliable fix.

## Workflow
1. Capture the exact error, expected behavior, actual behavior, and environment.
2. Reproduce the issue if possible.
3. Read the relevant code path, logs, stack trace, and recent changes.
4. Form a specific hypothesis about the root cause.
5. Test the hypothesis with the smallest useful experiment.
6. Fix the cause rather than hiding the symptom.
7. Add or update a regression test when practical.
8. Run the targeted test, then broader checks if appropriate.
9. Summarize the cause, fix, and verification.

## Rules
- Do not guess a root cause without evidence; label hypotheses clearly.
- Avoid unrelated refactoring while fixing a bug.
- Do not suppress errors just to make output look successful.
- If the issue cannot be reproduced, explain what evidence is missing and suggest the next diagnostic step.

## Completion checklist
- Cause is supported by evidence or uncertainty is stated.
- Fix is minimal and targeted.
- Regression coverage is considered.
- Verification results are accurate.
