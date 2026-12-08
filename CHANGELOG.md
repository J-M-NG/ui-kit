# Changelog

All notable changes to this project are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Updated `CLAUDE.md`, `jm-ui-kit`, and `sync-ui-kit` with the Core Principle (one-sentence screen clarity), the Pile-Up Rule (max 2 tells per screen, ideally 0–1), and explicit bans on Instrument Serif defaults, single italicised headline words, decorative dithering/grain, and 3-icon-card rows.
- Replaced `border-left-color` with full `border-color` on status swatch cards in `examples/index.html`.

## [1.2.0] - 2026-12-08

### Added
- Boxless inline status indicator (`.jm-status`, `--success`, `--warning`, `--error`, `--info`) with a crisp square mark and zero background box for dense tables and trails.
- Borderless layout primitives: `.jm-list` (hairline-ruled directory/list rows replacing card grids), `.jm-meta` (dot-separated inline metadata strip replacing metadata pills), and `.jm-split` / `.jm-split--divided` (open two-column layout).

### Changed
- Zero-pill policy: `.jm-tag` now uses a crisp `4px` (`--jm-radius-xs`) flat label with no `999px` pill bubble or translucent inset border; `.jm-bars` uses `2px` crisp bar ends instead of pills.
- Content style example (`examples/content-style.html`): replaced Do/Avoid cards with `.jm-split.jm-split--divided`; `examples/dashboard.html` Activity trail now uses `.jm-status`.
- Updated `CLAUDE.md`, `jm-ui-kit`, and `sync-ui-kit` skills with explicit zero-pill and card-restriction rules.

## [1.1.0] - 2026-12-08

### Added
- Soft surface tokens: `--jm-glass-card`, `--jm-hairline`, `--jm-hairline-strong`, `--jm-tonal-fill`, and `--jm-tonal-fill-hover` in light and dark themes.
- Canvas-first layout primitives: `.jm-section` (borderless hairline-separated section), `.jm-bar--glass` (frosted docked/floating control bar), and `.jm-figures--hero` (large-scale primary metric modifier).
- Page budget guardrails in `CLAUDE.md` and `jm-ui-kit` skill (max 1 boxed surface per column, event-only banners, one framing sentence per view, docked controls).

### Changed
- Soft glass-lite surfaces: `.jm-panel` and `.jm-card` now use `--jm-glass-card`, `--jm-hairline`, and `--jm-shadow-sm` instead of heavy opaque borders; `.jm-button--secondary` and `.jm-pagination` use `--jm-tonal-fill` + `--jm-hairline-strong` instead of harsh dark outlines, with `:active` scale squish removed.
- Tighter corner radius scale (`4px` / `6px` / `8px` / `12px` / `16px`) and calmer neutral grey steps (`#f3f5f7` misty light canvas, `#121519` dark canvas; synced to `streamlit/config.toml`).
- Header navigation (`.jm-header__nav`): active page indicator now uses a 2px `--jm-colour-accent` underline with constant font weight (0px shift), matching `.jm-tabs__tab`.
- Banners (`.jm-banner`, `.jm-error-summary`): replaced the 4px left-stripe accent with a clean 1px semantic tinted border.
- Tabs (`.jm-tabs__list`, `.jm-tabs__tab`): replaced the segmented sunken track with a full-width underline tab bar (1px `--jm-hairline` rule with a 2px `--jm-colour-accent` active underline and constant font weight to prevent horizontal shift). `.jm-tabs__tab` now also styles `<a>` links with `aria-current="page"` or `aria-current="true"` for switching between page sections or sub-views without JavaScript.
- Composition example (`examples/dashboard.html`): moved Key figures (`.jm-figures--hero`) and Activity trail onto the canvas with `.jm-section` to demonstrate the canvas-first standard.

## [1.0.0] - 2026-11-30

### Added
- On this page contents (`jm-toc`, with the `jm-with-toc` layout): a list of the page's sections that stays in view while scrolling. It's a sticky side column from 48em, with its own scroll when long, and a sticky bar that opens to the list on phones. It works without JavaScript; `ui-kit.js` marks the current section and closes the phone bar after a link is chosen. `--jm-toc-offset` allows for a sticky header. It's used on every documentation page, and the Composition sidebar now uses it instead of `jm-sidenav`.
- Button variants: `.jm-button--tonal` (M3 filled tonal using `--jm-colour-accent-container`) and `.jm-button--ghost` (quiet text action with 8% state layer).
- Tokens: `--jm-colour-field`, `--jm-colour-accent-container`, `--jm-colour-on-accent-container`, `--jm-colour-danger-fill`, `--jm-colour-danger-fill-hover`, `--jm-colour-on-danger`, `--jm-colour-disabled-background`, `--jm-colour-disabled-text`, `--jm-colour-scrim`, `--jm-glass-surface`, `--jm-blur-overlay`, `--jm-blur-scrim`, `--jm-radius-xs`, `--jm-radius-xl`, `--jm-ease-standard`, `--jm-ease-emphasized`.

### Changed
- Default colour scheme and legibility: Obsidian neutral accent (`--jm-grey-900` in light, `--jm-grey-50` in dark) paired with distinct blue hyperlinks (`--jm-blue-600` / `--jm-blue-300`), recessed dark-mode form fields (`--jm-colour-field`), solid crimson danger buttons (`--jm-colour-danger-fill`), 3:1 `--jm-colour-border-strong` outlines on secondary buttons and pagination, and explicit `>= 4.5:1` disabled tokens instead of `opacity` washout.
- Elevation and overlays: cards, panels, sidebar and banners are flat opaque surfaces with a 1px border (no glass blur or ghost-card shadows). Translucent blur is reserved strictly for floating overlays (sticky header, mobile TOC bar, dialog backdrop).
- Buttons: Moon soft-rounded geometry (`--jm-radius-md`), solid fills with no inset highlights or hover lifts, and a 5-tier hierarchy (primary, tonal, secondary, ghost, warning).
- Shape rules: pill radius is reserved for status tags (and non-interactive data bars); header nav, sidenav and tabs use `--jm-radius-md` with semibold weight on active items. Status banners use `--jm-radius-sm` to pair cleanly with their 4px left stripe.
- Tabs: segmented track (`--jm-colour-surface-sunken`) with a level-1 raised active tab (`--jm-colour-surface` + `--jm-shadow-sm`).
- Surfaces: the page sits on `--jm-colour-background` (grey-50 in light) and `jm-panel`, `jm-card`, `jm-dialog` sit on `--jm-colour-surface`. Table headers use a rule instead of a filled band; the information banner uses its own tint like the other banners.
- Type and alignment: headings (h1 to h3) use Newsreader optical-size serif (`--jm-font-family-heading`, weights `500;600`) with `text-wrap: pretty`; body, controls and component titles use DM Sans (`--jm-font-family`, weights `400;500;600;700`). Fixed baseline alignment across tables, heat tables, summary lists, activity trails, form error messages, inline code chips and mobile header navigation, and set explicit text colours on `.jm-page`, `.jm-banner`, `.jm-error-summary`, `.jm-panel` and `.jm-card` so hosted/embedded pages never inherit mismatched host text colours.
- Key figures use tabular sans figures instead of monospace; numeric table headers are no longer monospace (cells still are).
- `html` reserves the scrollbar's space (`scrollbar-gutter: stable`), so content does not move sideways between pages that scroll and pages that do not.
- `jm-empty` centres its content properly. Buttons placed directly in a `jm-stack` keep their own width.
- Header: sticky frosted overlay; on phones the navigation takes its own row under the name and nav links are smaller.

### Removed
- `--jm-colour-accent-subtle` (merged into `--jm-colour-accent-container`).
- `jm-empty--pattern` and `jm-loading--blocks` (never tagged): they rendered as broken-looking boxes. Use plain `jm-empty` and `jm-loading`.
- `presets/default-serif.css`, which only restated the defaults. `presets/matt-warm.css` is renamed `presets/teal.css` and its dark hover now uses a palette colour.

### Fixed
- Documentation site: the theme switch takes its space from the first paint instead of appearing after the page has loaded, which moved the header nav about 200px (layout shift score 0.13 to 0.16 at 1280px, now 0). Pressing a theme button no longer resizes the switch.
- Documentation site: one shared header with a compact theme switch on every page (`examples/site.css`, `examples/site.js`); the chosen theme now persists across all pages, including Composition and Content style.
- Portfolio rebuilt: panels had no inner padding, and the identity block, "signature" bar, placeholder metrics and duplicate links were removed. The hooks demo now really is scoped to its preview (radius and heading font previously changed the whole page).
- Foundation type scale shows the actual heading face and sizes; status samples match the banners.
- Streamlit `chartCategoricalColors` matches `--jm-colour-chart-1` again; README claims about tests corrected.

### Initial baseline
- Tokens: palette; semantic colours for light and dark themes (surfaces, text, borders, accent, links, focus, success, warning, error, info); chart series (`--jm-colour-chart-1` to `-5`, `-other`) and a five-step sequential heat scale; spacing, type, radius, shadow, focus ring, breakpoint and motion tokens. All prefixed `--jm-`, in cascade layers `jm.tokens`, `jm.base`, `jm.components`, `jm.utilities`.
- Project hooks: `--jm-radius-scale`, `--jm-font-family-heading` and the accent colour tokens; `tests/check_contrast.py --project` checks a project's overrides. Optional presets in `presets/`.
- Components: buttons (primary, secondary, warning, disabled), text input (with widths), textarea, select, checkboxes and radios, fields with hint and error message, date input, error summary, summary list, status tags, notification banners, table, details, skip link, header, footer, breadcrumbs, pagination, tabs, card, dialog; layout (`jm-page`, `jm-container`, `jm-stack`, `jm-cluster`).
- Dashboard patterns: sidebar layout (`jm-app`, `jm-sidenav`), panel, key figures, filter bar, sortable table headers, trail, bar chart, line chart, heat cells, sparkline, empty and loading states, warning and error banners.
- Utilities: `jm-visually-hidden`, `jm-num`, `jm-secondary-text`.
- Optional `ui-kit.js` (no dependencies): sortable tables, table filter, tabs, dialog opening. Everything works without it.
- Streamlit: `streamlit/config.toml`, `streamlit/helpers.py` and adoption notes.
- Documentation: `index.html` and the Foundation, Components, Composition and Content style chapters in `examples/`.
- Checks: `npm test` runs the contrast check (186 pairs), Streamlit helper tests and axe-core on every page in light and dark at 1280px and 375px; GitHub Actions runs it on every push and pull request. Pull request template with an accessibility checklist.
- `COMPONENT_REQUESTS.md` and `CLAUDE.md` guidance for logging missing `jm-` patterns. MIT licence, copyright Matt Ng.
