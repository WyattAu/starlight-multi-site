# PATTERN_ADOPTION

CLI tool and shared config factory for managing multiple Starlight
documentation sites from a single monorepo.

| Pattern | Status | Evidence |
|---|---|---|
| T1 | adopted | src/config/site-schema.ts:3 (zod schemas; site TOML config is parsed into typed values at the boundary, errors reported once) |

Config merging and deploy orchestration (src/config/merge.ts:1,
src/deploy/cloudflare.ts:1) are ordinary subroutines; no resilience,
sync, or testing pattern from the canon applies yet.
