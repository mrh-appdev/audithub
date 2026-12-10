# Changelog

All notable changes to **PocketScope — Hubs & Flows** are documented in this file.

---

## [5.3.1] — 2026-12-09

### Added
- **Version Control (`v[significant].[major].[minor]`)**: Standardized build versioning (`APP_VER` / `APP_VERSION` = `v5.3.1`) across Settings, About & Legal, Demo Data, and Service Worker cache (`pocketscope-pwa-v5.3.1`).
- **Flows Markdown Import & Export**: Added `Import MD` (`importMarkdownToFlow`) and `Export Markdown (.md)` (`exportFlowToMarkdown`), plus `flow-example.md` sample walkthrough.
- **Flow Element Markdown Descriptions**: Added `Markdown Description` editor and live preview (`#dn-desc` / `#dn-desc-prev`) in the node inspector drawer, with `· MD` card indicator.
- **Individual Flow Backup**: Added `Individual Project Flow Only` backup/restore scope (`scope: 'flow'`) with optional AES-256-GCM encryption.
- **Copyright & Legal Notice**: Added `About & Legal` section in Settings and User Menu with warranty disclaimer and limitation of liability.

---

## [5.3.0] — 2026-12-09

### Added
- **Unified `/` Slash Commands in Notes**: Standardized inline shortcuts around `/` (`/task`, `/tag`, `/step`, `/note`, `/table`, `/callout`) with real-time filtering and element creation/linking.
- **Cross-Project `@` / `/note` Linking**: Link any note or action across all projects directly inside a note, with one-click navigation to the target note.
- **Note Undo & Redo**: Per-note DOM snapshot history stack (up to 50 states) with toolbar buttons and `Ctrl/Cmd+Z` / `Ctrl/Cmd+Y` / `Ctrl/Cmd+Shift+Z` shortcuts (zero `document.execCommand`).
- **Note Version History (`History`)**: Save named snapshots (`task.versions`) for audit sign-off, restore previous versions, or delete snapshots.
- **Rich Note Tables**: Interactive table toolbar supporting column & text row filtering, **Sticky Header**, **Sticky First Column**, `+ Row` / `- Row`, `+ Col` / `- Col`, **Row Color** / **Col Color**, and **CSV Export**.
- **Global Full-Text Search (`⌘K` & Hub Search)**: Searches across note bodies (`fields.notes` & stripped `richHtml`), titles, owners, tags, project codes, and flow steps, showing contextual body snippets in Quick Jump.
- **Recurring Tasks & Reminder Alerts**: Added `Daily`, `Weekly`, and `Monthly` recurrence (`#dt-rec`) with automatic next-occurrence scheduling on completion and `↻` card badges, plus optional browser `Notification` alerts in the Reminders panel.
- **Material 3 Day & Night Mode**: Full light and dark (`html[data-theme="dark"]`) theme tokens with topbar and user-menu toggles.
- **Japanese Enso & Hanko App Icon**: Redesigned SVG and PNG (`192x192`, `512x512`) app icons and topbar brand mark.
- **Last Data Edit Timestamp**: Added `#sl-last-edit` at the bottom of the Hub left sidebar with bottom clearance above the floating `+` button.

### Changed
- **Apple-Style Settings Map**: Replaced the Settings bento grid with a grouped left navigation map and inset detail canvas; removed duplicate Profile & Appearance entries, removed Appearance from Settings (kept in topbar/user menu), and moved Project Management exclusively into Hub.
- **Redesigned Hub Project Windows**: Upgraded `Manage Projects` (`#sl-proj-mgr`) to a Material 3 modal with status filters (`All`, `Active`, `Not Started`, `Closed`), inline editing, Stages, Backup, Open in Hub, and Delete; added `Not Started` to `New Project`.
- **Hub Sidebar & Cards**: Made Shortcuts and Tags collapsible, replaced "Top N" wording with a **Tag Cloud**, and applied Material 3 card styling to action rows.
- **Consistent Theme Red Delete/Remove Buttons**: Standardized `.btn-d`, `.fn-btn.danger`, and all inline remove/delete buttons to use `var(--red)`.
- **Service Worker**: Bumped cache version to `pocketscope-pwa-v3`.

### Removed
- Removed redundant inline checkbox button (`[data-act="task"]`) from the note toolbar (replaced by `/task` slash command and the Sub-tasks box).
- Removed Projects and Appearance sections from Settings.

---

## [5.2.0] — 2026-12-09

### Added
- **Full PWA Architecture**: Split into `index.html`, `manifest.webmanifest`, `sw.js`, and `icons/` for offline-first installable compliance.
- **Project Timeline & Summary Card**: Visual project milestone stages (`Engagement`, `Planning`, `Fieldwork`, `Reporting`, customizable in Settings) and linked Flows/Actions summary.
- **Shortcuts Section**: Pin up to 10 card notes in the Hub left sidebar for quick access.
- **Reading Comments System**: Anchored inline comments and threaded replies in a collapsible right column.
- **Bottom-Left Dock-Stack FAB**: Quick-create `Project` or `Card Note` from Hub.
- **Onboarding Wizard & Demo Mode**: Guided profile/PIN setup or one-click Demo Mode with a top demo banner.
- **AES-256-GCM Encrypted Backups**: Export/import full workspace or individual project backups with optional PIN encryption.

---

## [5.1.0] — 2026-12-09

### Added
- **Unified Hubs Workspace**: Merged All Notes and All Actions into a single Superlist-style 3-pane workspace with resizable detail panel (up to 50%).
- **Multi-Owner Chips & In-App Pickers**: Auto-split `;`-separated owners into chips; added in-app date, tag, and color popovers.
- **Sub-Tasks & Grouping**: Parent/child task grouping, due date & tags directly on sub-task rows, and grouping by Due Date, Status, Priority, or Project.
- **Recycle Bin**: Soft-delete and restore for projects, actions, notes, and flow elements.
- **Rich Text Enhancements**: Headings (`H1`–`H3`), numbered lists, font colors, highlights, clear formatting, cover images, and Markdown/Word/Print export.

---

## [5.0.0] — 2026-12-09

### Added
- Initial unified one-stop workspace combining **Hubs** (Actions & Notes), **Flows** (SVG process walkthrough designer with layers, snapshots, and follow-up linking), and local **IndexedDB** persistence.
