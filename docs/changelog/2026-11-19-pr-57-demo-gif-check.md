---
pr: 57
issues: []
date: 2026-11-19
branch: ci/demo-gif-check
merge_commit: df9f7f7
author: lead-chief-of-staff
ids: []
areas: [.github/workflows/checks.yml]
type: infra
status: merged
---

# Visible changes need a demo GIF to merge

## Summary
Every PR into `dev` that changes screen files must now carry a demo GIF in its description, or the
`no-visible-change` label when nothing on screen changes. Before, this was a written rule only and
PRs with visible changes merged without GIFs.

## Context
The owner approves by watching changes work (pr-demo skill). Several visible PRs (#39–#52) merged
without a GIF; #59 backfilled them.

## What changed
- `.github/workflows/checks.yml`: new step **Demo GIF for visible changes** inside the required
  `lint-typecheck-test` job, so it is enforced without a ruleset change.
- The workflow re-runs on `edited`, `labeled` and `unlabeled`, so adding the GIF clears the failure.

## Decisions and alternatives
- A step in the existing required job rather than a new required check: no ruleset edit (owner-only on the Mac).
- Only PRs into `dev`; promotion PRs into `staging`/`main` are unaffected.

## Assumptions and open questions
None.

## Interfaces, data and configuration
Label `no-visible-change`. No secrets: reads the PR body and labels from the event and diffs the merge commit against its base parent.

## Verification
The PR itself changed no screens and passed the step. No screens change, so no GIF.

## Known limitations and follow-ups
"Screen files" is a path heuristic; a visible change outside those paths is not caught.

## Risks and rollback
A false failure blocks a merge; add the label or revert the step.

## Notes for future agents
If screen folders move, update the path list in the step.

## Related
[#59 GIF backfill](2026-11-19-pr-59-demo-gif-backfill.md)
