# Known Issues And Troubleshooting

This page summarizes current known issues. The source of truth is `docs/known-issues.md`; update that
file first, then reflect important user-facing changes here.

## High-Impact Known Issues

## Unsigned Installers

Windows and macOS installers are unsigned in the current release workflow. Treat produced binaries as
development artifacts until signing is configured and verified.

## No Independent Security Audit

The threat model is public, but an external security review has not happened yet.

## Agent Competence Not Independently Proven

Agent capability code has landed across the AI program, but measurement is still owed. Do not market
or document benchmark superiority without evidence.

## Platform Primary Target

Windows 11 receives the main testing attention. macOS and Linux builds exist but are not first-class
targets yet.

## `ELECTRON_RUN_AS_NODE`

Some shells can set `ELECTRON_RUN_AS_NODE=1`, causing Electron to run like Node instead of opening the
GUI. Use `pnpm dev`; the repo's dev script clears it.

## Turbo Version

The repo pins Turbo because newer versions have had Windows issues. Do not upgrade Turbo without a
full Windows gate run.

## Export Gaps

Agent memory and skills have no supported export path. Today they are effectively inert, but the gap
matters before those features become active.

## Where To Report

- Bugs: GitHub issues with a reproduction.
- Security: GitHub private vulnerability reporting or email; never a public issue.
- Platform reports: include OS, commit SHA, exact command, and logs.

## Sources

- `docs/known-issues.md`
- `SECURITY.md`
- `CONTRIBUTING.md`
