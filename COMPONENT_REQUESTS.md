# Component requests

When an adopting project needs UI that is not in the kit yet, log it here so the ui-kit backlog can pick it up. Vault context lives in `J-M-NG/obsidian-vault` at `01-Projects/ui-kit/` (especially `tasks.md` and this file’s twin note `component-requests.md`).

## How to add a row

1. Build a sensible interim pattern in the project using kit tokens and BEM-like `jm-` class names where possible.
2. Append a row below (newest first).
3. Mention the gap in the project session; if the vault is attached, add a matching line to `01-Projects/ui-kit/component-requests.md` or `tasks.md`.

| Date | Project | What is needed | Interim class / markup | Priority | Status |
|------|---------|----------------|------------------------|----------|--------|
| _YYYY-MM-DD_ | _project-name_ | _Short description of the missing pattern_ | _e.g. `.jm-project-timeline` on `<ol class="jm-trail">` with extra spacing_ | low / medium / high | open / done |
| 2026-12-09 | quorum | Interactive strategic payoff matrix table with row-select buttons | `.jm-payoff-matrix` on `<table class="jm-table">` with `.jm-payoff-matrix__pick` (`aria-pressed`) and `.jm-payoff-matrix__cell--selected` | medium | open |
| 2026-12-09 | quorum | Threshold-marked progress meter and macro gauge marker | `.jm-mandate-meter` (`.jm-mandate-meter__track`, `__fill`, `__floor` tick) and `.jm-macro-gauge__threshold` on `.jm-bars` | medium | open |
| 2026-12-09 | quorum | Selectable multi-option card-less checkbox lever grid with cap state | `.jm-encore-levers` + `.jm-encore-lever` (`data-selected`, `data-disabled` using explicit disabled tokens) | low | open |
| 2026-12-02 | portfolio | Horizontal progress/stage stepper | `.jm-stepper` on `<ol>` with `.jm-stepper__step` (`is-complete`, `is-current`, `is-future`), `.jm-stepper__dot`, `.jm-stepper__label`, `.jm-stepper__desc` | medium | open |
| 2026-12-02 | portfolio | Zero-JS mobile header disclosure menu and compact theme toggle | `<details class="jm-header__menu">` + `.jm-header__theme-btn` on `.jm-button--ghost` | medium | open |
| 2026-12-02 | jazz-code | Scrollable single-row header nav on mobile (`<560px`) with right-edge mask fade | `.jm-header__nav` (`flex-wrap: nowrap; overflow-x: auto; mask-image: linear-gradient(...)`, `44px` tap targets) | medium | interim |
| 2026-12-01 | jazz-code | Inline term definition popover (`.jm-popover` + dotted trigger) | `.jc-term-trigger` + `.jm-popover` (`role="tooltip"`, `.jm-popover__header`, `.jm-popover__body`, `.jm-popover__link`) | medium | open |
| 2026-12-01 | jazz-code | Interactive architecture schematic diagram container with toolbar and live inspector | `.jm-diagram` (`<figure class="jm-diagram">`, `.jm-diagram__toolbar`, `.jm-diagram__canvas`, `.jm-diagram__inspector`) | medium | open |
| 2026-11-24 | ui-kit v1 | Breadcrumbs, pagination, tabs, card, dialog | Shipped as `.jm-breadcrumbs`, `.jm-pagination`, `.jm-tabs`, `.jm-card`, `.jm-dialog` in v1.0.0 | medium | done |