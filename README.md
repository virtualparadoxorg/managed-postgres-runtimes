# managed-postgres-runtimes

Prebuilt PostgreSQL runtime bundles for [managed-postgres]. This repository hosts only
distribution artifacts — no source.

## Layout

One GitHub Release per PostgreSQL version + packaging revision, tagged `pg<version>-<revision>`
(e.g. `pg18.4-r1`). Adding a new version is additive; existing releases are never re-published.

Each release contains:

- `managed-postgres-runtime-pg<version>-<target>-<revision>.zip` — per-platform runtime bundle, for
  targets: `macos-x86_64`, `macos-aarch64`, `linux-x86_64-glibc`, `linux-aarch64-glibc`,
  `linux-x86_64-musl`, `linux-aarch64-musl`, `windows-x86_64`.
- `SHA256SUMS` — `<sha256>  <filename>` lines for every bundle.
- `manifest.json` — machine-readable index: `postgresVersion`, `bundleRevision`,
  `platforms[{ target, archiveFileName, sizeBytes, sha256 }]`.

## Verification

The `managed-postgres` library downloads the bundle for the detected platform and verifies its
SHA-256 against `SHA256SUMS` / `manifest.json` before extracting. (Detached Ed25519 signatures and a
pinned public key are planned for an additional, automatic tamper-evidence layer.)
