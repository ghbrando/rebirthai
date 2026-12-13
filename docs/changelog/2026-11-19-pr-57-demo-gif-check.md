---
pr: 57
issues: []
date: 2026-11-19
branch: ci/demo-gif-check
merge_commit: df9f7f7
author: Lead (agent)
ids: []
areas: [.github/workflows/checks.yml]
type: infra
status: merged
---

# Visible changes need a demo GIF to merge

## Summary
Every PR into `dev` that changes screen files now needs a demo GIF in its description, or the
`no-visible-change` label when nothing on screen changes. Before, this was a written rule only and
visible changes merged without GIFs.

## Context
Record written at release time (v0.2.0) from the PR description and diff; the PR merged without one.

## What changed
- `.github/workflows/checks.yml`: new step **Demo GIF for visible changes** inside the required
  `lint-typecheck-test` check, so it is enforced without a ruleset change.
- The workflow re-runs on `edited`, `labeled` and `unlabeled`, so adding the GIF or label clears it.
- Applies only to PRs into `dev`; promotion PRs into staging/main are unaffected.

## Decisions and alternatives
Put inside the existing required check rather than a new one, to avoid an owner ruleset change.
Reads only the PR event payload and the merge commit's changed files: no secrets.

## Assumptions and open questions
None.

## Interfaces, data and configuration
None (no app code, schema or settings change).

## Verification
The PR itself changed no screens and passed the step.

## Known limitations and follow-ups
None known.

## Risks and rollback
Low. Revert merge commit df9f7f7.

## Notes for future agents
If screen paths move (app/, components/), update the path filter in the step.

## Related
[PR #57](https://github.com/ghbrando/rebirthai/pull/57)
