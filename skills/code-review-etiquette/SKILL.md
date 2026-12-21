---
name: code-review-etiquette
description: "Review code firmly and kindly."
---

# Code Review Etiquette

Review code firmly and kindly.

## Workflow

1. Review the code, not the author; ask questions before demanding changes.
2. Separate blocking issues from nits and label them as such.
3. Suggest concrete alternatives with small examples.
4. Approve promptly when it is good enough; perfect is the enemy of merged.
5. Thank contributors, especially first-timers, by name.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never commit secrets, tokens, or private keys; if one lands in history, rotate it first and rewrite history second.
- Document what was actually done, with dates and versions, so results stay reproducible.
