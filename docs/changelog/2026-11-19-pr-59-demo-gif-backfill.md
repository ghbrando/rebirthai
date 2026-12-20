---
pr: 59
issues: []
date: 2026-11-19
branch: docs/backfill-demo-gifs
merge_commit: 95ce2f7
author: lead-chief-of-staff
ids: []
areas: [docs/changelog/assets/backfill]
type: docs
status: merged
---

# Demo GIFs for earlier visible changes

## Summary
Adds demo GIFs for the visible changes that merged before the demo-GIF rule (#39–#52, except #47).
Only image files; no screen changes.

## Context
#57 made GIFs required for visible changes; this covers the ones merged before it.

## What changed
- `docs/changelog/assets/backfill/pr-<n>.gif` for #39, #40, #41, #42, #43, #44, #45, #46, #48,
  #49, #50, #51, #52.

## Decisions and alternatives
- Recorded on current `dev` against the local test environment with fictional data, at phone width (390x844).
- Things a headless recording cannot show (native confirm box, install prompt, operator phone alert)
  are noted in the PR rather than faked.

## Assumptions and open questions
None.

## Interfaces, data and configuration
None.

## Verification
Each GIF was viewed before merging. See PR #59 for the per-change captions.

## Known limitations and follow-ups
The #52 recording uses a placeholder file of the right size and type, not a playable video.

## Risks and rollback
None (images only).

## Notes for future agents
Link these by commit (`8a568bd`) so the links never break.

## Related
[#57 demo GIF check](2026-11-19-pr-57-demo-gif-check.md)
