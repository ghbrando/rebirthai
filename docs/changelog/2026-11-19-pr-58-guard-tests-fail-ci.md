---
pr: 58
issues: []
date: 2026-11-19
branch: ci/workflow-sync
merge_commit: d6d0e69
author: lead-chief-of-staff
ids: []
areas: [.claude/hooks/guard.check.mjs]
type: infra
status: merged
---

# Guard tests fail CI when a case is wrong

## Summary
`guard.check.mjs` printed wrong cases but always exited 0, so the CI step could never fail. It now
exits 1 when any case is wrong. No user-visible change.

## Context
The agent guardrail (#24, #32) blocks pushes to `staging`/`main` and reading secret files; its test
cases run in CI (#56).

## What changed
- `.claude/hooks/guard.check.mjs`: non-zero exit when any case fails.

## Decisions and alternatives
None beyond the fix.

## Assumptions and open questions
None.

## Interfaces, data and configuration
None.

## Verification
An older guard fails the check; the current guard passes all 29 cases.

## Known limitations and follow-ups
None.

## Risks and rollback
A real guard regression now blocks merges, which is the intent. Revert the file to undo.

## Notes for future agents
Add a case here whenever the guard's rules change.

## Related
[#56 agent roles](2026-11-17-pr-56-agent-roles.md), [#32 review findings](2026-10-27-pr-32-review-findings.md)
