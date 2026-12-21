---
name: pull-request-writing
description: "Write pull requests reviewers can approve with confidence."
---

# Pull Request Writing

Write pull requests reviewers can approve with confidence.

## Workflow

1. Lead with what changed and why, then how it was tested.
2. Link the issue or context the change answers.
3. Call out risky areas and what you deliberately did not change.
4. Add screenshots or output for user-visible changes.
5. Keep the diff small; split anything a reviewer cannot hold in their head.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never commit secrets, tokens, or private keys; if one lands in history, rotate it first and rewrite history second.
- Document what was actually done, with dates and versions, so results stay reproducible.
