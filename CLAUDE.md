# Repo Guide

This repo contains two things:

- **The Notes app** (`src/`, `src-tauri/`) — a Tauri desktop editor. See
  root [`PRODUCT.md`](./PRODUCT.md) for product context.
- **The marketing site** (`site/`) — an Astro site with its own
  [`CLAUDE.md`](./site/CLAUDE.md) (symlinked from `site/AGENTS.md`) for
  site-specific dev instructions (background dev server, Astro docs
  links). See [`site/PRODUCT.md`](./site/PRODUCT.md) for site context.

## Development (app)

```sh
pnpm install
pnpm tauri dev
```

Build: `pnpm tauri build`. See root [`README.md`](./README.md) for more.

## Docs

[`docs/`](./docs/) at the repo root tracks context that spans both the app
and the site, and doesn't belong in commit messages or `PRODUCT.md`:

- [`docs/HISTORY.md`](./docs/HISTORY.md) — dated log of notable work
  (features, fixes with a non-obvious cause, decisions). Add an entry
  after any change worth remembering the "why" of. Tag entries `[app]`,
  `[site]`, or both.
- [`docs/ENHANCEMENTS.md`](./docs/ENHANCEMENTS.md) — backlog of deferred
  ideas. When you defer something instead of doing it now, write it here
  rather than letting it live only in chat — move it to "Done" (linking
  the `HISTORY.md` entry) once it ships.
- [`docs/RELEASING.md`](./docs/RELEASING.md) — how to branch, cut a
  release (`pnpm release`, or `pnpm release <x.y.z>`) and keep the in-app updater working.

`docs/` is an Open Knowledge Format (OKF) v0.3 bundle: start at
[`docs/index.md`](./docs/index.md). New pages need `type`, `title` and
`description` frontmatter and an entry in the index.

User-visible app changes also get a line under `[Unreleased]` in
[`CHANGELOG.md`](./CHANGELOG.md), in the same PR. It becomes the release
notes and what the in-app updater shows. `pnpm release` dates the section,
so the CHANGELOG is also the record of what shipped when; the GitHub
releases hold the assets.

Keep these updated as you work rather than batching it at the end of a
session — it's cheap to add a line while the context is fresh, expensive
to reconstruct later.

## Design system (app)

The app's design system lives in a claude.ai artifact, not in this repo:
[Notes design system](https://claude.ai/artifact/QDL6zRFBoWW2hsvdQrwdjr).
It's built from the app's code: tokens from `src/themes.ts` and
`src/styles.css`, component styles copied from `src/styles.css`, and
components from the files listed in its `tokens.json` `meta.components`.
Read its `project/README.md` before designing new UI.

When a change touches theme colours, `src/styles.css` or a component's
markup, re-sync it in the same session, the way you'd add a CHANGELOG line:

- Theme colours: read its `project/tokens.json` into a scratch folder, run
  `pnpm design-tokens <that file>`, write usage notes for any token it
  reports as added, and publish the file back. `--check` only reports
  whether it's out of date.
- Styles: apply the same edit to its `project/components/bundle.css`
  (same selectors as `src/styles.css`).
- Behaviour or rules: update the affected `components/<Name>/README.md` and
  the brand book (`project/README.md`).
- New screenshots (`pnpm screenshots`): upload them as assets and update the
  Screenshots group in `project/design-system.json`, which goes last.

Publishing needs the user's claude.ai login, so this can't run in CI.
