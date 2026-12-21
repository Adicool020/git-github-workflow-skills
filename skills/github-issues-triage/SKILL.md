---
name: github-issues-triage
description: "Triage issues so maintainers and reporters both win."
---

# GitHub Issues Triage

Triage issues so maintainers and reporters both win.

## Workflow

1. Reproduce first, then label: bug, enhancement, question, duplicate.
2. Ask for version, steps, expected versus actual in one polite template.
3. Link duplicates instead of closing silently.
4. Mark good first issues only when they truly are self-contained.
5. Close with a reason and a pointer, never just silence.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never commit secrets, tokens, or private keys; if one lands in history, rotate it first and rewrite history second.
- Document what was actually done, with dates and versions, so results stay reproducible.
