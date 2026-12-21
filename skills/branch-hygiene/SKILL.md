---
name: branch-hygiene
description: "Keep branches short-lived and easy to merge."
---

# Branch Hygiene

Keep branches short-lived and easy to merge.

## Workflow

1. Branch from an up-to-date main and name it for the change, not the person.
2. Rebase or merge main in regularly so conflicts stay small.
3. Delete merged branches locally and remotely.
4. Keep one topic per branch; unrelated fixes get their own branch.
5. Push early so work is backed up and visible.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never commit secrets, tokens, or private keys; if one lands in history, rotate it first and rewrite history second.
- Document what was actually done, with dates and versions, so results stay reproducible.
