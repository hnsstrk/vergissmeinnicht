# Changelog

All notable changes to Vergissmeinnicht are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project follows a loose [Semantic Versioning](https://semver.org/) scheme.
Releases before 0.2.4 are recorded only as Git tags and GitHub Releases.

## [Unreleased]

### Changed
- Dependency tree: only open prerequisites form groups. Completed
  prerequisites no longer block (as in `task blocked`), so they no longer
  appear as struck-through header rows, and the "see above" rows they caused
  are gone; their dependent tasks stay in their normal place in the list.
- Dependency tree: calmer look — a plain gray chevron instead of the filled
  blue circle, and reference rows in a smaller font with a small arrow towards
  the full row instead of the words "see above" / "see below".

### Fixed
- Dependency tree: the accent bar along a group no longer drifts to the right
  by the sidebar's width (it could cut through task titles); bars now run
  without gaps past short reference rows.

### Security
- Updated Rust dependencies to fix 19 RustSec advisories reported by
  `cargo audit`: `ctutils` (RUSTSEC-2026-0385), `libsqlite3-sys` / bundled
  SQLite (RUSTSEC-2026-0459), `quinn-proto` (RUSTSEC-2026-0338, -0339, -0340,
  -0341, -0342, -0523, -0524), `quinn-udp` (RUSTSEC-2026-0538), `rustls`
  (RUSTSEC-2026-0346, -0347, -0348, -0349), `rustls-webpki`
  (RUSTSEC-2026-0382), `webpki-roots` (RUSTSEC-2026-0381), `serde_json`
  (RUSTSEC-2026-0649, -0650) and `url` (RUSTSEC-2026-0592). The unsoundness
  warnings for `lru` (RUSTSEC-2026-0253), `rustix` (RUSTSEC-2026-0486) and
  `tokio` (RUSTSEC-2026-0386) are fixed as well.
- The SQLite fix required updating TaskChampion from 3.0.1 to 3.2.0. The
  on-disk replica schema is unchanged and the sync protocol stays compatible.

## [0.4.0] - 2026-10-03

### Added
- Dependency tree view: optional display mode (*Show dependencies as tree* in
  the sort menu and the View menu, off by default) that arranges tasks along
  Taskwarrior's native `depends` — the prerequisite (what has to be done first)
  on top, the tasks that depend on it indented evenly below, with a circled
  chevron to expand/collapse and a subtle accent-colored bar along each group.
  A task that depends on several others appears once in full and as "see above"
  / "see below" reference rows elsewhere; dependency cycles are flagged.
  Prerequisites not visible in the current view appear as a header row above
  their dependent tasks: pending ones as a grayed "not in this view" row,
  completed ones struck through and dimmed (even when completed tasks are
  hidden). Tooltips explain the rows. Branches collapse and expand, with the ←
  / → keys like in Finder. Pure presentation: no data is written.
- Dependencies by drag & drop: drag task B onto task A to make B depend on A
  (in the flat list and in the tree; multi-selection works; cycles are
  rejected; a hint is shown while dragging).
- Adding and removing dependencies can be undone with ⌘Z / ⇧⌘Z.
- Urgency sort: new sort order "Urgency", computed with Taskwarrior's default
  urgency coefficients (highest first, like `task next`). While sorted by
  urgency, each row shows an urgency chip and the detail view shows the value
  read-only. Custom `.taskrc` coefficients are not read (sandbox).

### Changed
- Adding a dependency in the detail view now uses a search popover (by #ID,
  title, or project; ↑/↓/↩/Esc; open tasks only, no cycles) instead of a
  dropdown, and dependencies are listed with their `#ID`.

## [0.3.1] - 2026-09-29

### Fixed
- Crash on macOS 27 (#34) when opening a sidebar view whose forecast preview is set
  to "Agenda" (e.g. Today): the agenda measured its own height and resized
  itself, which AppKit aborted as an endless layout loop. The agenda and the
  compact forecast strip (same pattern) now pick their height purely in layout
  (content height up to the cap, scrolling above).

### Security
- Updated `rustls` to 0.23.45 (RUSTSEC-2026-0285, TLS 1.3 handshake
  validation), used by the sync connection.

## [0.3.0] - 2026-07-02

### Added
- Bulk editing in the detail column (#33 follow-up): with multiple tasks
  selected, the column shows an edit form for project, tags, due, scheduled,
  and priority following the macOS "Multiple Values" convention — a field
  whose value is identical across the selection shows that value, mixed
  fields stay empty with a grayed "Multiple Values" placeholder, and editing
  a field applies the new value to every selected task. The task title is
  deliberately not bulk-editable.

## [0.2.7] - 2026-07-02

### Added
- Mail-style detail column (#33): an optional third column to the right of the
  task list shows the selected task inline — same editor as the detail window.
  Toggle it via the toolbar button, *View ▸ Show Detail Column*, or ⌥⌘0 (also
  listed in the shortcut help, ⌘?); the state persists across launches. With no
  selection the column shows a hint; with multiple tasks selected it lists all
  selected tasks with full titles, project, and due date, plus bulk actions
  (mark done, delete). Double-click still opens the separate detail window;
  the two-column layout remains the default.

## [0.2.6] - 2026-06-12

### Added
- The agenda preview above the task list shows an explicit empty state when no
  task falls within the configured window ("Keine Aufgaben bis ‹Datum›"),
  including the next upcoming due/scheduled date beyond the window. Previously
  the preview collapsed invisibly and was indistinguishable from a defect.

### Fixed
- Dates across the app (forecast preview, calendar, task row chips, detail
  timestamps, backup list) now follow the language chosen in the settings.
  Previously an explicit language choice only switched the strings while the
  date order and punctuation kept following the macOS region, producing mixed
  output such as "28. June" in the English UI. With "System" nothing changes.
- App bundles are ad-hoc code-signed again, so the app-sandbox entitlement is
  embedded. Release zips and locally installed builds were previously produced
  with code signing disabled and ran *without* the sandbox, reading and writing
  `~/Library/Application Support/vergissmeinnicht/` and
  `~/Library/Preferences/` instead of the documented container paths (#30).
  If you used an earlier release zip and the app starts with stale or missing
  tasks after updating, copy your replica into the container (or re-sync from
  your sync server):
  ```sh
  mkdir -p ~/Library/Containers/de.hnsstrk.vergissmeinnicht/Data/Library/Application\ Support/vergissmeinnicht
  cp -R ~/Library/Application\ Support/vergissmeinnicht/replica \
    ~/Library/Containers/de.hnsstrk.vergissmeinnicht/Data/Library/Application\ Support/vergissmeinnicht/
  ```

## [0.2.5] - 2026-06-10

### Fixed
- The pending-changes dot on the sync toolbar button no longer shows when no
  sync server is configured. Without credentials every operation stays
  "unsynced" forever, so the dot was permanently on and carried no
  information (#29).
- Removing sync credentials from the Keychain no longer fails silently — a
  failed delete now surfaces as an error.
- The app test target was missing its generated Info.plist, which broke
  `xcodebuild test` entirely.

### Added
- The sync server URL is validated up front (scheme + host) and rejected with
  a clear error message instead of failing deep inside the sync stack.
- New unit tests: sidebar filter semantics (app target) and
  timestamp/UUID/URL helpers (Rust core).
- CI hardening: a `cargo clippy -D warnings` gate and a RustSec `cargo audit`
  dependency-audit job; the release workflow now runs the Rust and Swift test
  suites before building.

### Changed
- Refreshed README screenshots: fully English demo dataset, plus a new
  month-calendar screenshot.

## [0.2.4] - 2026-06-04

### Added
- **Calendar month view** (View ▸ Calendar, ⇧⌘K): tasks rendered on a monthly grid — `scheduled`→`due` spans as multi-day bars ("duration"), due dates as markers, recurrences as repeated markers, with a per-day agenda popover. Mirrors Taskwarrior's own `task calendar`.
- **Forecast above the task list**, configurable **per sidebar perspective** in a dedicated Settings tab "Vorschau": display mode (off / compact / agenda), range (3 days up to 4 weeks), tasks-per-day cap, and ISO calendar-week (KW) labels. Compact mode is an ISO-week-aligned mini-month grid; agenda groups by day with project subtitles. Forecast height is dynamic.
- **Task dependencies** (`depends`): editable in the detail view, plus **Blocked / Blocking / Unblocked** reports in the menu (native Taskwarrior `+BLOCKED`/`+BLOCKING`/`+UNBLOCKED`).
- **Dotted project hierarchy** in the sidebar as a collapsible tree, with prefix-match filtering (`project:Parent` includes subprojects) and a Settings toggle.
- **App-target test suite** (parsers, view-model filters, AppContainer integration, calendar bucketing) wired into CI.
- **Architecture docs** (`docs/architecture.md`): container hierarchy, `u32` working-set ID, replica lifecycle.

### Changed
- **Today** now also includes due-less tasks `scheduled` for today.
- **Batch operations** report partial failures ("N of M failed") for all multi-selection actions, not just rename.
- Internal: RootView refactored (bulk actions and toolbar extracted into their own types).

### Not planned
- System-wide global hotkey and manual `sort_order` reordering were declined as out of scope — they are not native Taskwarrior concepts. Ordering in Taskwarrior is driven by urgency.

[0.2.5]: https://github.com/hnsstrk/vergissmeinnicht/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/hnsstrk/vergissmeinnicht/compare/v0.2.3...v0.2.4
