# Changelog

All notable changes to pinax are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-14

### Added

- `ember` theme (warm near-black, terracotta accent), now the default.
- `hud` bundled profile: the `rubric` page with a vitals rail of `stat` panes (sessions, scans, daily notes) on the left and the clock on the right.
- `stat`: `delta: true` (with `sparkline`) shows the change of the last `days` window against the window before it.
- `rubric.clock`: seconds render in their own span so a theme can size them separately.

### Changed

- The dashboard chrome is now the HUD look for every theme and layout: no pane boxes, hairline section headings in 9px mono, display type for the clock and `stat` values, a full-height center stage in `zones`, launch deck buttons as hairline text rows, task rows that stack in rails, a still starfield and a one-time staggered boot reveal (`prefers-reduced-motion` disables it). Themes are palettes only. Bundles the OFL fonts Big Shoulders Display and Martian Mono as data URIs (about 80 KB), see `docs/licenses/`.
- `zones` rails are narrower (at least 300px left and 340px right, about a sixth of the width each on wide screens) and the center takes the rest. `sre.schedule` rows stay on one line in a rail, `rubric.prs` titles lose the link underline.
- `stat` sparklines stretch to the full pane width instead of floating at their intrinsic 120px.
- `rubric.brain`: with a `heading`, the cloud is smaller and sits higher so the title clears the orbit ring; links and the core glow are brighter. New `tint: "accent"` draws every node in the theme accent instead of one hue per community.
- `sre.usage`: `compact: true` renders a rail-sized vital (estimated cost of the last `days`, default 7, with sessions, tokens, cache hit and a cost-per-day line) instead of the full pane.
- `sre.tasks` redesigned as a directives list. Only open checkboxes count as tasks; plain bullets are read from the newest daily note only, so old intents no longer pile up. Newest first, no per-project group headers: each row is a two-line clamped text with a source label and an age (`today`, `7d`, `3w`, `2mo`). The first `limit` rows show (default 8), the rest fold under "N more", and anything older than `staleDays` (default 30) folds under "stale". Done items are no longer listed.

- `rubric.brain`: optional `stateDir` pane setting. Reads one JSON file per agent session (`state`, `tool`, `ts`) and shows Idle / Working / Waiting chips with a session count; the cloud spins faster while working and the glow pulses while waiting. Stale sessions (over 12 hours, or working with no update for 30 minutes) are ignored or treated as idle.

### Fixed

- Typing guard and the `sre.services` hidden-window check now work in popout windows.

### Security

- Dev dependencies updated for cross-spawn, brace-expansion, fast-uri and js-yaml advisories. The shipped plugin had none.

## [0.1.9] - 2026-08-23

### Fixed

- `rubric.brain` hover cursor now uses a CSS class instead of an inline style (`obsidianmd/no-static-styles-assignment`).

## [0.1.8] - 2026-08-23

### Added

- `layout: "zones"`: left, center and right rails plus an optional bottom row; a profile can now carry its own theme.
- `rubric` pack, profile and theme: `rubric.clock`, `rubric.brain` (3D nebula of the knowledge graph with intra-cloud links, twinkle and pinch zoom) and `rubric.prs` (compact PR rows, JSON rows supported).
- `command-buttons`: `buttonsFile` loads the button list from a JSON file.
- Grid panes accept `width: "third"`.

### Changed

- Auto terminal detection on macOS; quieter services probes.

### Fixed

- Profile-carried theme is applied before the activation re-render.
- `pinax-api.d.ts`: `PaneConfig.width` accepts `third`.

## [0.1.7] - 2026-07-25

Review-scorecard cleanup; no user-facing changes.

### Changed

- All `createEl("div"/"span")` calls use Obsidian's `createDiv`/`createSpan` helpers; clears the 39 `prefer-create-el` warnings on the community review scorecard. No behavior change.

## [0.1.6] - 2026-07-25

### Added

- Keyboard moves on the board: press M on a focused card to open the same move menu touch devices get, pick a column, done. Cards advertise the shortcut via `aria-keyshortcuts`.
- Pinax settings now appear in Obsidian's settings search (1.13+), via the declarative setting definitions API; older Obsidian versions keep the imperative tab unchanged.

### Changed

- UI text sweep to sentence case per the Obsidian style guide (empty states, placeholders, notices, status rows); notice prefix is now "Pinax:"; the ribbon tooltip matches the "Open dashboard" command name; the live badge uppercases via CSS.
- "Preferred terminal" setting (per device): command buttons can open Terminal, iTerm2, Ghostty, kitty, Alacritty, WezTerm or Warp on macOS, Windows Terminal / cmd / PowerShell on Windows, and common Linux terminals; "Copy only" skips the terminal. Auto keeps the old behavior and now falls back to a system terminal on Windows and Linux too, instead of macOS only.

## [0.1.5] - 2026-07-11

### Added

- `pinax-api.d.ts`: TypeScript declarations for the `window.pinax` API (apiVersion 1). Companion plugin authors copy one file and get a typed global with autocomplete; `npm run check:api` in CI fails if the file drifts from the source types.
- Keyboard and screen-reader support for the core UI: aria-labels on topbar buttons and the palette input, `tablist`/`tab` roles with `aria-selected`, collapsible pane headers focusable with `aria-expanded` and Enter/Space, board columns labelled and cards focusable (Enter/Space opens the note), sortable table headers operable from the keyboard.

### Fixed

- Live re-renders no longer reset the dashboard scroll position, and are deferred while the user is typing in an input inside the view.

## [0.1.4] - 2026-07-05

### Added

- `command-buttons`: optional per-button `color` (`accent`, `success`, `warning`, `danger`); theme-safe tint driven by CSS variables, neutral default unchanged.

### Changed

- Shipped `sre` and `helm` profiles no longer include command buttons for skills that are not publicly available (`/github-trending-radar`, `/standup-brief`, `/dr-daily`, `/dr-weekly`, `/claude-code-releases`, `/clotributor-radar`); the reader panes fed by those scan folders are unchanged.
- README: note that probe env overrides are not inherited by a GUI-launched Obsidian.

## [0.1.3] - 2026-07-04

Review-scorecard cleanup; no user-facing changes.

### Changed

- Node builtins (`fs`, `path`, `os`, `child_process`, `process.env`) are accessed through minimal local typings and `envVar`/`envAll` helpers, so the code typechecks without `@types/node`; clears the unsafe-any warnings on the community review scorecard.
- Settings tab re-renders via an internal `redraw()` instead of calling the deprecated `display()`.

## [0.1.2] - 2026-07-04

Removes in-vault code execution to comply with the Obsidian community review; custom widgets now come from companion plugins.

### Removed

- The `widgets.js` runtime loader and the "Custom widget code" trust gate. Released versions never execute code from the vault. The loader is preserved on the `feature/widgets-js` branch.

### Changed

- Custom widgets are registered by companion plugins via `window.pinax.registerWidget(...)`; a copy-paste template (manifest.json + main.js) ships in `examples/companion-widget-plugin/` and AUTHORING.md, written so an LLM can generate a working widget plugin from it.
- Profile bundles still carry `widgets.js` as inert data for sharing; settings texts, SECURITY.md and README updated accordingly (three trust gates now).

## [0.1.1] - 2026-07-04

Community review fixes; no user-facing feature changes.

### Changed

- `minAppVersion` raised to 1.8.7 (needs `Workspace.revealLeaf` returning a promise and `App#loadLocalStorage`/`App#saveLocalStorage`).
- UI state (theme, density, collapsed panes, autorefresh) is stored per vault via `App#saveLocalStorage` instead of shared `localStorage`.
- Popout-window compatibility: `activeDocument` instead of `document`, `window.require` instead of `globalThis.require`, `createSvg` for SVG nodes.
- The "Open dashboard" command id no longer duplicates the plugin id (re-bind your hotkey if you had one).
- Internal `Plugin.settings` property renamed to avoid colliding with the Obsidian 1.13 settings API.
- `npm run lint:obsidian` mirrors the community review bot (eslint-plugin-obsidianmd).

## [0.1.0] - 2026-07-03

Initial release: a domain-agnostic, config-driven dashboard framework for Obsidian, seeded from the "command-center" (The Helm) plugin.

### Added

- Profile-driven runtime: `profile.json` (grid or tabs layout, `schemaVersion: 1`) renders the whole dashboard; edits hot-reload without a rebuild.
- 11 built-in widgets: `folder-latest`, `folder-list`, `markdown-embed`, `table`, `form`, `command-buttons`, `iframe`, `heatmap`, `board`, `stat`, `custom`.
- Notes-as-records model: `table`/`board`/`stat`/`heatmap` read a folder or a tag set (`source.tags`), filtered by ANDed `where` clauses (`is`/`not`/`above`/`below`/`after`/`before`).
- Live dashboard: note edits, creations, renames and deletions re-render affected panes automatically (debounced); optional per-pane `refreshSec` for external data.
- Write-back, always gated and undoable: board drag & drop (touch devices get a move menu), row/card `actions` that rewrite frontmatter, forms that create notes or quick-capture into `journal/{{today}}.md` (auto-created), heatmap day-note creation. Every mutation shows an Undo notice.
- Tokens in paths and templates: `{{today}}`, rolling `{{today-7d}}`/`{{today+1d}}`, `{{vaultName}}`, `{{time}}`.
- Per-profile trust model: web embeds, command buttons, note writing and custom widget code are four toggles, all OFF by default; imported profiles never inherit trust. Command buttons copy + open a terminal, never auto-execute.
- Public API `window.pinax` (apiVersion 1): widget registration and safe vault helpers.
- Profile-local `widgets.js` (behind the code gate), export/import bundles, import from https URL (behind the web gate), one-click profile duplication, `obsidian://pinax?profile=<id>` deep links, first-run profile picker.
- LLM authoring path: `profile.schema.json`, AUTHORING.md, and the bundled `build-your-pinax` command.
- Bundled profiles: `sre`, `helm` (full multi-tab seed parity), `reading` (Bookshelf).
- 18 CSS-variable themes, command palette, density toggle, mobile support (`isDesktopOnly: false`).
- Tooling: unit tests, headless end-to-end harness against a mock vault, domain-neutrality check for the core, ESLint, 10k-note perf bench, SHA-pinned CI and release workflows with build provenance attestation.
- "Copy diagnostics" command for bug reports.
