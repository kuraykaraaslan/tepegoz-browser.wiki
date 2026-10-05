# Website Content Map

Website copy starts in `tepegoz-browser/docs/website/` and is transcribed into content modules in
`tepegoz-browser-website/modules/marketing/content`.

## Routes

| Route | Source file | General status |
|---|---|---|
| `/` | `home.md` | Needs assets |
| `/how-it-works` | `how-it-works.md` | Needs assets |
| `/features` | `features.md` | Ready |
| `/security` | `security.md` | Ready |
| `/privacy` | `privacy.md` | Ready |
| `/download` | `download.md` | Ready, but release truth must stay current |
| `/open-source` | `open-source.md` | Ready |
| `/story` | `story.md` | Ready |
| `/roadmap` | `roadmap.md` | Ready |
| `/legal/privacy` | `legal-privacy-policy.md` | Draft legal |
| `/legal/terms` | `legal-terms.md` | Draft legal |
| `/legal/license` | `legal-license.md` | Ready |
| `/extensions` | `extensions.md` | Needs assets |
| `/network-privacy` | `network-privacy.md` | Needs assets |
| `/compare` | `compare.md` | Ready |
| `/turkey` | `turkey.md` | Ready |
| `/help` | `help.md` | Needs assets |
| `/blog` | `blog.md` | Ready |
| `/releases` | `release-notes.md` | Ready empty-state |

## Content Rules

- English is the source.
- Turkish is first-class, but translated from the source copy.
- `[BUILD NOTE]` and `[CLAIM]` markers must not render.
- Pages marked `needs-assets` must show visible asset gaps.
- Draft legal pages must stay visibly draft and should not be treated as legal advice.
- No third-party analytics or tracking scripts.
- WCAG 2.2 AA remains the target.

## Asset Gaps

Known asset gaps include:

- home page chaptered recording,
- how-it-works trust-boundary diagram,
- extensions screenshots,
- network-privacy routing diagram,
- help page walkthrough screenshots.

## Sources

- `docs/website/README.md`
- `docs/website/*.md`
- `modules/marketing/content/en/*.ts`
- `modules/marketing/media/`
