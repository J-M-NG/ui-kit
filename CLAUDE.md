# UI kit

Framework-free house style: one CSS file of design tokens and components, HTML examples, optional dependency-free JavaScript and a Streamlit theme. No build step; projects copy tagged files.

## Project memory
Long-term memory for this project lives in the `J-M-NG/obsidian-vault` repository at
`01-Projects/ui-kit/`. If that repository is attached to the session:
- Read its `CLAUDE.md`, then `01-Projects/ui-kit/README.md`, `tasks.md`, `tech.md` and recent `log.md` entries before starting.
- At the end of the session, update `log.md`, `tasks.md` and `decisions.md` there, then commit and push the vault.
If it is not attached, ask whether to attach it.

## Missing kit components
When building a UI and no `jm-` class exists in `ui-kit.css`:
1. Implement a sensible one-off in the project using kit tokens and BEM-like `jm-` naming where possible.
2. Append a row to [COMPONENT_REQUESTS.md](COMPONENT_REQUESTS.md) (date, project, need, interim markup, priority, status).
3. For backlog context, use the vault at `01-Projects/ui-kit/` in `J-M-NG/obsidian-vault` (`tasks.md`, `component-requests.md`).

## Naming
Follow the Naming section of the vault's `CLAUDE.md`: branches `ui-kit/<type>-<short-description>`, commits and pull request titles start with `ui-kit:`.

## Anti-slop & page budget rules
Standing design constraints for all edits to this kit and adopting projects:
- **Canvas-first layout (max 1 boxed surface layer per column):** Let headings, underline tabs, key figures (`.jm-figures`), and prose sit directly on the canvas separated by `.jm-section` hairlines. Reserve `.jm-panel` and `.jm-card` for primary interactive stages or focused groups; never nest cards or panels.
- **Event-only banners:** Never render a banner for a nominal/idle state ("No rule breaks on this step"). Only show `.jm-banner` when a real alert or state change occurs, using clean 1px tinted borders (no 4px left-stripe tell on banners).
- **One framing sentence per view:** Do not repeat the same explanation across an intro subtitle, card subtitles, and a callout strip; put secondary detail behind `<details class="jm-details">` or an inline popover.
- **Docked controls:** Keep playback, filter, or toolbar controls attached to the stage or table they operate on (`.jm-bar--glass`), on a clean single row without ragged wrapping.
- **Soft surfaces & intentional glass:** Prefer `--jm-glass-card`, `--jm-hairline`, and `--jm-tonal-fill` over harsh wireframe outlines. Reserve `backdrop-filter` blur for floating or docked chrome (sticky header, mobile TOC bar, `.jm-bar--glass`, popovers, dialog scrim); never blur static text cards.
- **No decorative slop:** No radial-gradient or ambient glow page backgrounds, no gradient buttons, no inset top highlights, no `translateY` hover lifts or `:active` scale squish, no indigo/violet or beige defaults, no uppercase tracked eyebrow labels, no em-dashes in UI copy or docs, no invented display stats or marketing filler, no emoji as UI icons.
- **Shape & nav consistency:** Pill radius is for status tags only (plus non-interactive data bars). Both `.jm-header__nav` and `.jm-tabs__tab` use a 2px `--jm-colour-accent` underline with constant font weight (0px horizontal shift).
