---
name: small-reviewable-commits
description: "Make commits a reviewer can actually read."
---

# Small Reviewable Commits

Make commits a reviewer can actually read.

## Workflow

1. One logical change per commit; split refactors from behavior changes.
2. Write the subject as an imperative summary under about 70 characters.
3. Explain why in the body when the diff cannot show it.
4. Run the relevant tests before committing, not after pushing.
5. Check the staged diff with git diff --cached before every commit.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never commit secrets, tokens, or private keys; if one lands in history, rotate it first and rewrite history second.
- Document what was actually done, with dates and versions, so results stay reproducible.
