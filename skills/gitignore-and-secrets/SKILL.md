---
name: gitignore-and-secrets
description: "Keep secrets and junk out of the repository."
---

# Gitignore and Secrets

Keep secrets and junk out of the repository.

## Workflow

1. Add .gitignore before the first commit: env files, keys, build output, editor junk.
2. Scan history with a secret scanner before making a repo public.
3. Rotate any leaked credential immediately; deleting the file is not enough.
4. Use example env files with placeholder values, never real ones.
5. Review git status before staging with add -A.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never commit secrets, tokens, or private keys; if one lands in history, rotate it first and rewrite history second.
- Document what was actually done, with dates and versions, so results stay reproducible.
