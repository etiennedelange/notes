---
type: Architecture
title: App architecture
description: How the Notes app is put together - the front end modules, the Rust commands, the consent model, saving, and session state.
tags: [app, tauri, rust, codemirror]
generated: { by: "claude-code/2.1.358", at: "2026-12-30T07:26:51Z" }
---

# App architecture

The [README](../README.md#how-it-works) has the overview: a Tauri 2 webview
running CodeMirror 6, over a Rust backend split into a thin shell and a
Tauri-free core. This page is the map for changing the code. The marketing
site is separate; see [its README](../site/README.md).

## Layers

| Layer | Where | Job |
| --- | --- | --- |
| Front end | `src/` | UI and editor, in plain TypeScript with no UI framework |
| IPC wrappers | `src/fs.ts` | One typed function per file, dialog and session command |
| Tauri shell | `src-tauri/src/lib.rs` | Commands, native dialogs, the granted-paths store, drag-and-drop |
| Updater | `src-tauri/src/update.rs`, `src/update.ts` | Check, download and install, as separate commands |
| Core | `src-tauri/core/src/lib.rs` (`notes-core`) | File access, access checks, atomic saves, folder walk, session file |

## Front end

`src/main.ts` creates one `App` (`src/app.ts`), which holds the tabs, open
folder, theme and zoom, and handles saving, reloading and shortcuts. The
other modules render from it or are small helpers:

- **Window parts:** `sidebar.ts`, `tabs.ts`, `statusbar.ts`, `titlebar.ts`,
  `commandPalette.ts`.
- **Popups:** `modal.ts`, `contextMenu.ts` (used by `editorMenu.ts` and
  `sidebarMenu.ts`), `toast.ts`.
- **Editor:** `editor.ts` builds each tab's CodeMirror state;
  `themes.ts` holds the colours of all four themes; `pasteCode.ts` handles
  pasted code; `codeBlockBackground.ts` marks fenced lines.
- **Pure logic:** `fuzzy.ts`, `pathutil.ts`, `lineEndings.ts`, `textDiff.ts`,
  `docStats.ts`.

The sidebar, tabs and palette build HTML strings, so file names and paths
must go through `escapeHtml` (`src/html.ts`).

The window starts hidden, and `main.ts` shows it after the theme is applied,
or if startup fails.

## File access

`ConsentedPaths` in the shell holds the paths granted in this run. The file
commands check it before touching the disk. Grants are made only in Rust:

- by the native dialogs, which run in Rust for this reason;
- by the drop handler, which then sends the webview `notes://drop`;
- by `load_state`, for remembered paths that still exist.

No command lets the webview add a path. `save_state` drops paths that were
not granted, so a compromised webview cannot plant one for the next launch.

Notes are `.txt`, `.md`, `.markdown` and `.json` files (`is_notable_file`).
The core refuses to write anything else.

`security.freezePrototype` is on in `tauri.conf.json`. A plugin in
`vite.config.ts` patches `@codemirror/legacy-modes` to work with it.

## Saving and reloading

- A save goes through `write_atomic`, which follows symlinks and keeps the
  file's permissions. A tab with no changes is not written.
- Before a save, the app compares the file's modified time. If it changed
  outside Notes, the user chooses to cancel, reload or overwrite.
- When the window regains focus, the folder tree is read again and changed
  files are reloaded in tabs without unsaved edits. Nothing watches the disk.
- The editor works with `\n`; each tab remembers its file's line endings and
  a save restores them.
- Quitting and updating both go through `prepareToExit`, which asks about
  unsaved tabs and then saves the session.

## Session state

The session (theme, zoom, folder, tabs, recent files, window position) is
`state.json` in the app's config directory. `AppStateDto` in the core and
`PersistedState` in `src/fs.ts` describe the same fields, so change them
together. An unreadable file is renamed to `.bak` and the app starts fresh.

## Running without Tauri

`scripts/screenshots/mock.js` stands in for the Rust backend in
`pnpm mock:web`, `pnpm screenshots` and the end-to-end tests (`e2e/`). A new
command the UI depends on needs an answer there too.

## CI

| Workflow | Job |
| --- | --- |
| `ci.yml` | Front end: format, lint, types, build, unit, script and end-to-end tests |
| `rust.yml` | Clippy, and the Rust tests in debug and release |
| `release.yml`, `cut-release.yml`, `release-cache.yml` | See [Branches and releases](RELEASING.md) |
| `site-rebuild.yml` | Rebuilds the site when a release is published |
| `audit.yml`, `zizmor.yml` | Dependency and workflow checks |
