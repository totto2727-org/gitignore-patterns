# gitignore-patterns

Contributor and maintainer guidance for `@totto2727/gitignore-patterns`. Consumer setup belongs in [README.md](./README.md).

## Commands

Run from the repository root inside `nix develop`:

- `vp install --frozen-lockfile` — install locked dependencies (`vp install` after manifest changes; `pnpm-lock.yaml` only).
- `vp run check` / `vp run fix` — check or apply Vite+ formatting, lint, and source type checks.
- `vp run test` — run unit tests (`src/index.test.ts`) and real Git/Vite+ CLI integration tests (`tests/cli.test.ts`).
- `vp run build` — build ESM `dist/index.mjs` and `dist/index.d.mts` via `vp pack` (do not replace with `vp build`).
- `vp run ci` / `vp run --no-cache ci` — run checks, tests, and build.

## Architecture and constraints

- Public exports are `generateIgnorePatterns` and `GenerateIgnorePatternsOptions` (ESM-only, `exports` and `files` aligned to `dist/index.mjs` and `dist/index.d.mts`). Delegate Gitignore grammar to `ignore`.
- Emit escaped root-relative positive literals from a filesystem snapshot; do not flatten raw Gitignore rules. Never traverse `.git`, symlink roots, or symlinks; prune ignored directories. Preserve public errors for invalid, missing, and symlink roots.
- Keep Git and Vite+ as test-only integration dependencies, executed as real binaries (not mocked). Clean up temporary test trees and remove scratch consumers under `tmp/` before whole-project type checks.
- For export changes, verify by installing a packed archive into an isolated consumer with strict `NodeNext` resolution.

## Toolchain and publication

- Keep `minimumReleaseAge: 1440`, `minimumReleaseAgeStrict: true`, caret ranges, and official `vite@*`/`vitest@*` overrides in `pnpm-workspace.yaml`.
- Keep shared `totto2727-org/monorepo` CI and npm trusted-publishing actions on `@main`. Do not add Nix package/overlay outputs or publish locally.
- Publish only built artifacts (plus metadata, README, and license). Provenance: local `nikhilsnayak/effective-rsc` checkout at `bf3a9a119fd909276a4d78114aa3b29dcdef63ba` (`packages/gitignore-patterns`); do not claim a remote commit URL.
