---
pr: 67
issues: []
date: 2026-12-17
branch: fix/security-2026-12-17
merge_commit: c778a64
author: lead-chief-of-staff (overnight run)
ids: []
areas: [package-lock.json]
type: security
status: merged
---

# Vite patch in test tooling

## Summary
Clears the one open `npm audit` advisory (critical, GHSA-p4f5-76q4-ffq7) within current major versions. No user-visible change.

## Context
Nightly security run. `vite` is only installed because `vitest` uses it; the app runs on Next.js. The advisory applies when a Vite dev server is exposed to the network, which no project script does.

## What changed
- `package-lock.json`: `vite` 8.3.8, `rolldown` and its platform binaries 1.2.18, `@oxc-project/types` 0.156.0. `package.json` is unchanged.

## Decisions and alternatives
- The fix ships in `rolldown` 1.2.17 and later, not in Vite's own code. Raising only the `vite` entry would clear the audit and leave the flaw installed, so both moved.
- Took 8.3.8 rather than 8.4.4 (what `npm audit fix` picks): a smaller change, and out for over a month instead of two days.
- Took `rolldown` 1.2.18 rather than 1.2.19, which adds a WebAssembly package and has nothing needed here.
- Patched only the affected lockfile entries: this machine's npm drops WebAssembly fallback packages when it rewrites the lockfile (see #63).
- `npm audit fix --force` was not used.

## Assumptions and open questions
None.

## Interfaces, data and configuration
Development dependency versions only. No schema, API or env changes.

## Verification
Fresh `npm ci`, then lint, typecheck, unit tests and the guard check pass. `npm audit` reports 0 and registry signatures verify. A production build was not run, since neither package is part of it.

## Known limitations and follow-ups
None.

## Risks and rollback
Only the unit-test runner is affected. Revert the merge commit and run `npm ci`.
