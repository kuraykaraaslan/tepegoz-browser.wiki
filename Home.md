# Tepegoz Browser Wiki

Tepegoz is a local-first, security-first agentic browser: a desktop browser shell with an AI agent that
can plan, act on web pages, pause for human approval, and leave an audit trail.

This wiki is the public handbook. It summarizes the product, points to the source-of-truth files in
the repositories, and keeps the important caveats visible: Tepegoz is pre-release, unsigned, not
independently audited, and the agent's competence is still measurement-owed.

## Start Here

- [Project Status](Project-Status) - what works, what is unproven, what is not built.
- [Product Overview](Product-Overview) - what Tepegoz is and the principles behind it.
- [Getting Started](Getting-Started) - requirements, install, build, launch, and first-run notes.
- [Using the Agent](Using-the-Agent) - plan preview, tool use, approvals, budgets, and auditability.
- [Known Issues and Troubleshooting](Known-Issues-and-Troubleshooting) - common problems and current gaps.

## User Guides

- [Browser Features](Browser-Features) - browser shell, pages, downloads, uploads, bookmarks, tasks.
- [Privacy and Data](Privacy-and-Data) - local data, exports, backups, provider data flow.
- [Network Privacy](Network-Privacy) - per-tab and per-group VPN/Tor/SOCKS routing.
- [Releases and Builds](Releases-and-Builds) - build status, unsigned installers, release expectations.

## Developer and Security Guides

- [Architecture Overview](Architecture-Overview) - L0-L10 layers, packages, boundaries, data flow.
- [Security Model](Security-Model) - trust boundaries, policy kernel, HITL, egress, reporting.
- [Development Guide](Development-Guide) - setup, scripts, contribution rules, quality gates.
- [AI and Model Gateway](AI-and-Model-Gateway) - BYO-key providers, routing, token ledger, limits.

## Website and Content

- [Website Guide](Website-Guide) - static Next site, source-copy model, checks, deployment.
- [Website Content Map](Website-Content-Map) - public routes, statuses, assets, translations.

## Planning

- [Wiki Page Plan](Wiki-Page-Plan) - page backlog, audience map, and fill order.

## Source Repositories

- Product repo: https://github.com/kuraykaraaslan/tepegoz-browser
- Website repo: companion `tepegoz-browser-website` repository
