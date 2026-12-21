---
name: release-tagging-changelog
description: "Tag releases users can trust and trace."
---

# Release Tagging and Changelog

Tag releases users can trust and trace.

## Workflow

1. Use semantic versioning and tag the exact commit that shipped.
2. Write changelog entries for users: added, changed, fixed, removed.
3. Link each release to its changelog section and artifacts.
4. Never move a published tag; ship a new patch version instead.
5. Test the tagged build, not just the branch.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never commit secrets, tokens, or private keys; if one lands in history, rotate it first and rewrite history second.
- Document what was actually done, with dates and versions, so results stay reproducible.
