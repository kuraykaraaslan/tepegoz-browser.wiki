# Releases And Builds

Tepegoz is pre-release. Build outputs exist, but the project does not yet have a stable signed release
channel.

## Current Release Posture

- Builds can be produced for desktop platforms.
- Installers are currently unsigned.
- macOS notarization is not configured.
- Windows signing is not configured.
- No independent security audit has been completed.
- The release/update channel should not be treated as production-ready.

## Local Build

```sh
pnpm install --frozen-lockfile
pnpm exec turbo run typecheck lint test build
```

The full gate should pass before a build is considered meaningful.

## Desktop Packaging

Packaging is controlled by the desktop app configuration under `apps/desktop`, including
`electron-builder.yml`. The release workflow is under `.github/workflows`.

## Before A Real Release

Required release-readiness items include:

- signed Windows installer,
- Apple Developer ID signing and notarization,
- verified release workflow,
- security review or explicitly documented release risk,
- current known-issues review,
- release notes,
- source archive and license/third-party notice review.

## Sources

- `README.md`
- `docs/known-issues.md`
- `apps/desktop/electron-builder.yml`
- `.github/workflows/release.yml`
- `docs/release-notes-template.md`
