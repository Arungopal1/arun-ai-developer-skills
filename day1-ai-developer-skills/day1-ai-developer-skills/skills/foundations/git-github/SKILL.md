---
name: git-github
description: Safely manage Git changes, branches, commits, and GitHub collaboration. Use when preparing, reviewing, or publishing code changes.
---

# Git and GitHub Workflow

## Goal
Keep project history clear and protect existing work.

## Workflow
1. Check the current branch and working tree before changing anything.
2. Inspect existing changes; never overwrite user work.
3. Create or use an appropriate feature branch when requested or when the project workflow expects it.
4. Make focused changes.
5. Review the diff for accidental files, secrets, generated output, and unrelated edits.
6. Run relevant tests or checks.
7. Write a concise commit message describing the change.
8. Push only when the user asks or the established task clearly authorizes it.
9. Report the branch, commit, push status, and any checks accurately.

## Rules
- Never commit secrets, tokens, private keys, or `.env` files.
- Never use destructive commands such as hard reset, force push, or deleting branches without explicit approval.
- Do not amend or rewrite published history unless explicitly requested.
- Do not claim a push or pull request succeeded unless the tool confirms it.

## Completion checklist
- User changes are preserved.
- Diff is reviewed.
- No secrets are included.
- Tests/checks and commit/push status are reported truthfully.
