---
name: merge-conflict-resolution
description: "Resolve conflicts by understanding both sides."
---

# Merge Conflict Resolution

Resolve conflicts by understanding both sides.

## Workflow

1. Read both versions and the commit messages before choosing lines.
2. Resolve one file at a time and run tests after each logical group.
3. Never blindly take ours or theirs for a whole file without reading it.
4. Check for duplicated or dropped code after resolving.
5. Commit the resolution with a note on any non-obvious choice.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never commit secrets, tokens, or private keys; if one lands in history, rotate it first and rewrite history second.
- Document what was actually done, with dates and versions, so results stay reproducible.
