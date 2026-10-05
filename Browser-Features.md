# Browser Features

Tepegoz is a browser first, not only a chat sidebar. The desktop app includes a real browser shell
with normal daily-driver surfaces plus agent-specific tooling.

## Browser Shell

- Tabs and tab strip.
- Omnibox with deterministic behavior and inline calculation.
- Back/forward navigation and history.
- Bookmarks, bookmarks bar, and bookmark manager.
- Native menus and context menus.
- Find-in-page.
- Settings surface.
- Private-window/profile-related work.
- Tray and hide-tabs modes.

## Transfer Surfaces

- Downloads manager with quarantine flow and risk state.
- Upload activity surface with redacted metadata.
- Combined transfer indicator for recent downloads and uploads.

## Automation Surfaces

- Agent panel and live console.
- Browser tools exposed through the capability plane.
- Saved tasks and scheduling primitives.
- Macro engine and macro extension.

## Extensions

The project has a first-party extension SDK and internal extensions, including agent, macros, popup
blocking, tasks, translate, typo, user-agent switching, and video/player-related work. Chrome MV3
compatibility is not a current promise.

## Sources

- `README.md`
- `docs/package-map.md`
- `packages/*-ui`
- `extensions/`
- `apps/desktop/src/renderer`
