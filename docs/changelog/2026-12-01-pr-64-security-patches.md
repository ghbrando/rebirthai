---
pr: 64
issues: []
date: 2026-12-01
branch: fix/security-2026-12-01
merge_commit: 1f1824a
author: lead-chief-of-staff (overnight run)
ids: []
areas: [package-lock.json]
type: security
status: merged
---

# cross-spawn patch (command injection advisory)

## Summary
`cross-spawn` moves from 7.0.6 to 7.1.2 (same major), closing the critical advisory GHSA-ghv9-86vm-4v8m (command injection on Windows when spawning batch files). Dev tooling only (`eslint`, `shadcn` CLI); no user-visible change.

## Context
Nightly security run. `npm audit` found 1 critical and 3 moderate issues before this change and 3 moderate after.

## What changed
- `package-lock.json`: the `cross-spawn` entry only (version, tarball, integrity). Its dependencies are identical in 7.1.2. `package.json` is unchanged.

## Decisions and alternatives
- Patched the single lockfile entry instead of letting `npm audit fix` rewrite the lockfile: this machine's npm drops WebAssembly fallback packages and breaks `npm ci` in CI (see #63).
- `npm audit fix --force` was not used.

## Assumptions and open questions
- fflate (via `@vercel/og` → `satori`, 3 moderate advisories): npm's only fix is a breaking downgrade to `@vercel/og@1.0.1`. No upstream fix yet; not applied.

## Interfaces, data and configuration
Dependency versions only. No schema, API or env changes.

## Verification
Fresh `npm ci`, then lint, typecheck, unit tests and the guard check pass; `npm ls` shows `cross-spawn@7.1.2` everywhere.

## Known limitations and follow-ups
- Recheck fflate / `@vercel/og` in the next nightly run.
