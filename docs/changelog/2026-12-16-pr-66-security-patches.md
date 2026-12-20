---
pr: 66
issues: []
date: 2026-12-16
branch: fix/security-2026-12-16
merge_commit: 094c761
author: lead-chief-of-staff (overnight run)
ids: []
areas: [package-lock.json]
type: security
status: merged
---

# Preview-image library, minimatch and semver patches

## Summary
Clears all 5 open `npm audit` advisories (1 low, 4 moderate) within current major versions, including the `fflate` one left open in #63 and #64. No user-visible change.

## Context
Nightly security run. `@vercel/og` 1.1.0, published the same day, is the first release that brings in a fixed `fflate` without a downgrade.

## What changed
- `package-lock.json`: `@vercel/og` 1.1.0, `satori` 0.65.0, `fflate` 0.7.5, nested `minimatch` 11.0.13, `semver` 6.3.2 and 7.8.6. Removed `css-box-shadow`, `harfbuzzjs` and `yoga-layout`, which `satori` no longer needs. `package.json` is unchanged.

## Decisions and alternatives
- Took `@vercel/og` 1.1.0 although it was only hours old; the alternative was leaving 3 moderate advisories open until the next run. Registry signature valid, same publisher account as 1.0.3.
- Patched only the affected lockfile entries: this machine's npm drops WebAssembly fallback packages when it rewrites the lockfile (see #63).
- `npm audit fix --force` was not used.

## Assumptions and open questions
None.

## Interfaces, data and configuration
Dependency versions only. No schema, API or env changes.

## Verification
Fresh `npm ci`, then lint, typecheck, unit tests, the guard check and a production build pass. `npm audit` reports 0. The name-only `/api/og` image is byte-identical before and after.

## Known limitations and follow-ups
- `/api/og` fails when a title is passed, with both the old and new versions: #65.

## Risks and rollback
Link-preview images are the only runtime use of `@vercel/og`. Revert the merge commit and run `npm ci`.
