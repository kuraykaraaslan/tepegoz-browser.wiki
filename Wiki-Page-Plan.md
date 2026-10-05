# Wiki Page Plan

## Documentation Plan

**Project type:** local-first agentic desktop browser, Electron application, companion static marketing site.

**Audience groups:** users, contributors, future maintainers, security reviewers, release/operators, and site/content maintainers.

**Sensitive information handling:** document configuration keys and credential flows, never real secrets. Link to source code and public docs for verification.

**Source repositories:**

- `tepegoz-browser` - product source of truth.
- `tepegoz-browser-website` - public website implementation and content transcription.

## Fill Order

1. **Overview and status pages** so readers understand what Tepegoz is, what works, and what is not proven.
2. **User-facing guides** for installing, first run, agent use, browser features, and privacy controls.
3. **Technical architecture pages** for contributors and future maintainers.
4. **Security and operations pages** for threat model, sensitive workflows, deployment, releases, and troubleshooting.
5. **Website/content-maintenance pages** for the separate marketing site.

## Proposed Pages

| Page | Audience | Purpose | Primary sources | Priority |
|---|---|---|---|---|
| `Home` | Everyone | Entry point and navigation into the wiki. | `README.md`, `docs/website/README.md` | P0 |
| `Project-Status` | Users, contributors | Honest status: works today, landed but unproven, not built, known caveats. | `README.md`, `docs/known-issues.md`, `phases/README.md` | P0 |
| `Product-Overview` | Users, contributors | What Tepegoz is, product principles, local-first model, supported platforms. | `README.md`, `docs/website/home.md`, `docs/website/features.md` | P0 |
| `Getting-Started` | Users, contributors | Requirements, install/build/run, provider-key setup, first launch expectations. | `README.md`, `apps/desktop/README.md`, `.env.example`, `CONTRIBUTING.md` | P0 |
| `Using-the-Agent` | Users | How the agent plans, perceives, acts, pauses for approval, and records runs. | `docs/website/how-it-works.md`, `docs/ai-transparency.md`, `packages/agent-runtime` | P1 |
| `Browser-Features` | Users | Tabs, omnibox, bookmarks, history, downloads, uploads, find-in-page, settings. | `README.md`, `packages/*-ui`, `apps/desktop/src/renderer` | P1 |
| `Extensions` | Users, contributors | First-party extensions, extension SDK, shipped vs proposed extension work. | `README.md`, `extensions/`, `phases/extensions/README.md`, website `/extensions` content | P1 |
| `Network-Privacy` | Users, security reviewers | Per-tab/per-group routing, VPN/Tor model, guarantees and non-guarantees. | `docs/network-privacy-guide.md`, `docs/threat-model.md`, Phase 5 docs | P1 |
| `Privacy-and-Data` | Users, maintainers | Local data, model-provider data flow, exports/backups, sync status. | `docs/data-and-backup.md`, `docs/ai-transparency.md`, `docs/website/privacy.md` | P1 |
| `Architecture-Overview` | Maintainers | L0-L10 architecture, module boundaries, data flow, source-of-truth pointers. | `docs/architecture.md`, `docs/package-map.md`, ADRs | P0 |
| `Package-Map` | Maintainers | Practical map of `apps/desktop`, `packages/*`, and `extensions/*`. | `docs/package-map.md`, `pnpm-workspace.yaml`, package manifests | P1 |
| `Security-Model` | Security reviewers, maintainers | Threat model, trust boundaries, policy kernel, HITL, egress, secret handling. | `docs/threat-model.md`, `SECURITY.md`, ADR-0006/0007/0024 | P0 |
| `AI-and-Model-Gateway` | Users, reviewers, maintainers | Providers, BYO-key posture, token ledger, local inference, AI Act notes. | `docs/ai-transparency.md`, `packages/model-gateway` | P1 |
| `MCP-and-Tools` | Maintainers, advanced users | MCP client status, ToolGateway, capability plane, policy enforcement. | `docs/architecture.md`, `docs/threat-model.md`, `packages/mcp-client`, `packages/capability-plane` | P2 |
| `Development-Guide` | Contributors | Local development flow, scripts, test gates, boundaries, i18n rules. | `CONTRIBUTING.md`, `docs/engineering-rules.md`, `package.json` | P0 |
| `Testing-and-Quality-Gates` | Contributors, maintainers | Typecheck/lint/test/build/e2e/eval/doc-link/coverage gates and when to run them. | `package.json`, `playwright*.config.ts`, `vitest.coverage.config.ts`, CI workflows | P1 |
| `Roadmap-and-Phases` | Contributors, product readers | Phase model, measurement-owed concept, active/frozen/not-started work. | `phases/README.md`, `phases/product/*`, `phases/ai-agent/README.md` | P1 |
| `Known-Issues-and-Troubleshooting` | Users, support | Known issues, common failures, workarounds, support/security reporting paths. | `docs/known-issues.md`, `SECURITY.md`, `CONTRIBUTING.md` | P0 |
| `Releases-and-Builds` | Users, operators | Unsigned/pre-release status, release process, installers, verification expectations. | `README.md`, `.github/workflows/release.yml`, `apps/desktop/electron-builder.yml` | P1 |
| `Website-Guide` | Site maintainers | Static Next website, content source model, KUI vendor bundle, build/deploy gates. | `tepegoz-browser-website/README.md`, `docs/website/README.md` | P1 |
| `Website-Content-Map` | Site/content maintainers | Public routes, content statuses, assets owed, translation structure. | `docs/website/*.md`, `modules/marketing/content/en/*` | P2 |
| `ADR-Index` | Maintainers | Curated reading order for major architecture decisions, without duplicating every ADR. | `docs/adr/README.md`, `docs/adr/*.md` | P2 |
| `Handover-Checklist` | Owner, maintainers | Final readiness list: docs, release, security audit, legal, assets, support boundaries. | `handover/`, `docs/known-issues.md`, documentation rules | P2 |

## Page Writing Rules

- Keep each wiki page as a guide or index, not a pasted copy of long repo documents.
- Link to the owning source file when a repo document is already the source of truth.
- State uncertainty explicitly: pre-release, unsigned builds, no independent security audit, and measurement-owed agent competence must remain visible.
- Separate user guidance from maintainer/security detail.
- Do not document real secrets, private keys, provider keys, or machine-specific credentials.

## First Fill Candidates

Recommended first content batch:

1. `Project-Status`
2. `Getting-Started`
3. `Architecture-Overview`
4. `Security-Model`
5. `Development-Guide`
6. `Known-Issues-and-Troubleshooting`
7. `Website-Guide`
