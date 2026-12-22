# 0.2.3

## Metadata

- Date: 2026-12-22

## Changes

- Security: `sanity` 6.24.0 → 6.28.2, `vitest` 3.2.7 → 4.1.12, and a refreshed
  lockfile. This also brings in patched versions of `tar`, `vite`, `tinypool`,
  `undici`, `dompurify`, `css-what` and `source-map-js`.
- Security: pnpm overrides for `esbuild`, `js-yaml`, `minimatch` and
  `smol-toml`, which upstream packages still pin to vulnerable versions.
- CI: pull requests are now also scanned for secrets (Betterleaks) and insecure
  code (Semgrep).

## Why

- Clears all open Dependabot alerts. They all concern development dependencies.
  The published package only depends on `leaflet` at runtime.

## Build and tests

- `pnpm audit`: no known vulnerabilities
- `pnpm check:changelog`, `pnpm typecheck`, `pnpm test`, `pnpm build`: OK
- Production build of the local Studio playground: OK
