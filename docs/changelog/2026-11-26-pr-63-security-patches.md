---
pr: 63
issues: []
date: 2026-11-26
branch: fix/security-2026-11-26
merge_commit: 9af87d1
author: lead-chief-of-staff (overnight run)
ids: []
areas: [package-lock.json]
type: security
status: merged
---

# shadcn CLI patch (minimatch advisory)

## Summary
The `shadcn` CLI moves from 4.23.0 to 4.23.1 (patch, same major), which pulls a fixed `minimatch` through `ts-morph`. Closes 4 of the 7 moderate advisories. Dev tooling only; no user-visible change.

## Context
Nightly security run. `npm audit` found 7 moderate issues before this change and 3 after.

## What changed
- `package-lock.json`: `shadcn` 4.23.1, `ts-morph` 28.0.0 and `@ts-morph/common` 0.29.1 (transitive, required by the shadcn patch), nested `minimatch` 11.0.9. `package.json` is unchanged.
- Lockfile regenerated on Linux with the CI toolchain (Node 24): running `npm audit fix` with other npm versions dropped WebAssembly fallback packages and broke `npm ci` in CI.

## Decisions and alternatives
- `npm audit fix --force` was not used.

## Assumptions and open questions
- fflate (via `@vercel/og` → `satori`, 3 advisories): npm's only fix is a breaking downgrade to `@vercel/og@1.0.1`. Still waiting for upstream; not applied.

## Interfaces, data and configuration
Dependency versions only. No schema, API or env changes.

## Verification
Fresh `npm ci` on Linux (Node 24, as in CI) and on Windows, then lint, typecheck and unit tests all pass.

## Known limitations and follow-ups
- Recheck fflate / `@vercel/og` in the next nightly run.
