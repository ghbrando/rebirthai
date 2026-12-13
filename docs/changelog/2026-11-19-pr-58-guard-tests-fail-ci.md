---
pr: 58
issues: []
date: 2026-11-19
branch: ci/workflow-sync
merge_commit: d6d0e69
author: Lead (agent)
ids: []
areas: [.claude/hooks/guard.check.mjs]
type: infra
status: merged
---

# Guard tests now fail CI when a case is wrong

## Summary
The agent safety guard's test script printed wrong cases but always exited successfully, so CI
could never fail on it. It now exits with an error when any case is wrong.

## Context
Record written at release time (v0.2.0) from the PR description and diff; the PR merged without one.

## What changed
- `.claude/hooks/guard.check.mjs`: exit code 1 when any case mismatches.

## Decisions and alternatives
None beyond the fix.

## Assumptions and open questions
None.

## Interfaces, data and configuration
None.

## Verification
Verified in the PR: an older guard fails the script; the current guard passes all its cases.

## Known limitations and follow-ups
None known.

## Risks and rollback
Low. Revert merge commit d6d0e69.

## Notes for future agents
Add a case to `guard.check.mjs` whenever the guard learns a new rule.

## Related
[PR #58](https://github.com/ghbrando/rebirthai/pull/58)
