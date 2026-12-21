---
name: git-history-recovery
description: "Recover lost work calmly with reflog and friends."
---

# Git History Recovery

Recover lost work calmly with reflog and friends.

## Workflow

1. Stop and check git reflog before panicking or re-cloning.
2. Create a rescue branch at the commit you want to keep before experimenting.
3. Use git stash list and git fsck --lost-found for dangling work.
4. Prefer revert over reset on shared branches.
5. Verify the recovered tree builds before deleting anything else.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never commit secrets, tokens, or private keys; if one lands in history, rotate it first and rewrite history second.
- Document what was actually done, with dates and versions, so results stay reproducible.
