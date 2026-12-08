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
- **Design with a point of view:** Every screen must answer in one sentence: what is this for, who is it for, and what should the user do next and why. If the answer is vague, fix content and hierarchy first; no polish or icons will save it.
- **The Pile-Up Rule (max 2 tells per screen, ideally 0–1):** None of these tells are fatal alone, but stacking them screams AI. If 3 or more appear on one screen, stop and redesign the layout, copy, or visual system instead of tweaking colours. Vary layouts across screens in the same product.
- **Canvas-first layout (0–1 boxed surfaces per screen):** Let headings, underline tabs, key figures (`.jm-figures`), ruled lists (`.jm-list`), splits (`.jm-split`), and prose sit directly on the canvas separated by `.jm-section` hairlines. Reserve `.jm-panel` and `.jm-card` strictly for a primary interactive stage (simulation/chart canvas) or floating overlay; never wrap prose, tables, KPI rows, link lists, filter bars, or Do/Avoid pairs in cards, and never nest cards or panels. Never default to 3 icon cards in a row; show features in context (tables, workflows, lists, or varied formats).
- **Zero pill bubbles:** Never use `999px` pills for status tags, filter chips, or metadata. Use flat `4px` `.jm-tag` sparingly for high-signal states, boxless `.jm-status` in dense tables and trails, `.jm-meta` for plain dot-separated metadata, and `.jm-tabs__list` underline bars for filter/segment switching.
- **Event-only banners:** Never render a banner for a nominal/idle state ("No rule breaks on this step"). Only show `.jm-banner` when a real alert or state change occurs, using clean 1px tinted borders (no coloured left-border callouts).
- **One framing sentence per view:** Do not repeat the same explanation across an intro subtitle, card subtitles, and a callout strip; put secondary detail behind `<details class="jm-details">` or an inline popover.
- **Docked controls:** Keep playback, filter, or toolbar controls attached to the stage or table they operate on (`.jm-bar--glass`), on a clean single row without ragged wrapping.
- **Soft surfaces & intentional glass:** Prefer `--jm-glass-card`, `--jm-hairline`, and `--jm-tonal-fill` over harsh wireframe outlines. Reserve `backdrop-filter` blur for floating or docked chrome (sticky header, mobile TOC bar, `.jm-bar--glass`, popovers, dialog scrim); never blur static text cards.
- **60-30-10 colour budget:** 60% open neutral base (`--jm-colour-background`), 30% supporting tones (`--jm-glass-card`, `--jm-tonal-fill`, `--jm-hairline`, `--jm-colour-text-secondary`), 10% accent (`--jm-colour-accent`) strictly for primary actions, active nav/tab underlines, focus rings, and key data highlights; never tint cards or inactive controls with accent washes.
- **Typography discipline:** Use the kit's Newsreader + DM Sans (or the brand's actual typeface / a single system stack); never default to Instrument Serif, and never exceed 1 display face + 1 text face. Write headlines strong enough without a single italicised word for decoration. Use eyebrows sparingly (maximum 1 per screen, usually 0).
- **No decorative slop:** No radial-gradient or ambient glow backgrounds behind heroes, no dithering or grain textures applied as decoration, no gradient buttons, no inset top highlights, no `translateY` hover lifts or `:active` scale squish, no indigo/violet or cream/beige (`#F4F1EA`) defaults, no decorative `01`/`02`/`03` step numbers (only number genuinely sequential steps), no em-dashes in UI copy or docs, no invented display stats or marketing filler, no emoji as UI icons.
- **Nav consistency:** Both `.jm-header__nav` and `.jm-tabs__tab` use a 2px `--jm-colour-accent` underline with constant font weight (0px horizontal shift).
