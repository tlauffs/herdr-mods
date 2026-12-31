# AGENTS.md — working in herdr-mods

Mods for the [Herdr](https://herdr.dev) desktop app (`herdr-app`), published to the
Herdr gallery. This file explains how the repo is laid out, how mods run inside
Herdr, and how this repo mirrors the author's `~/.dotfiles` setup.

## Repo layout

One top-level folder per recipe. Each recipe folder is laid out like
`~/.config/herdr-app` itself so installing it is a copy:

```text
<recipe>/
  RECIPE.md                  # executable spec / build brief (not copied on install)
  preview.png (+ extras)     # gallery/preview images (not copied on install)
  keys.json                  # keybinding snippet to MERGE (not copied verbatim)
  README.md                  # human landing page for the gallery
  mods/<name>/
    mod.json                 # mod manifest (place, overlay, etc.)
    main.js                  # the whole mod, one self-contained file
```

Current recipes:

- `better-picker/` — Spaces/Agents switcher and agent dashboard (`mods/better-picker`).
- `wt/` — WIP worktree hub (`mods/wt`), delegates new/open/remove dialogs to the shipped `worktree` mod.

On install, a person (or agent) copies **only** `mods/<name>/` into
`~/.config/herdr-app/mods/<name>/` and merges `keys.json` entries into
`~/.config/herdr-app/keys.json` (asking before replacing an existing binding).
Never put `RECIPE.md` or `preview.png` into `mods/<name>/`.

Do **not** commit `gpui-kit.d.ts`, `herdr.d.ts`, `jsconfig.json` or `tsconfig.json`
into `herdr-mods` — Herdr generates them per machine and this repo keeps mod
folders to runtime files only.

## Herdr mod runtime rules that bite

Read `~/.config/herdr-app/AGENTS.md` (Herdr's own guide) and `herdr.d.ts` when you
need exact APIs. Hard-won rules specific to writing mods here:

- **Single-file `main.js`, no relative imports.** Mods in this repo use one
  `View` subclass (`init(_props, cx)`, `render(cx)`) and import only from
  `gpui-kit`, `gpui-base` and `herdr`. Relative imports (`./lib.js`) break when
  mods are symlinked outside their folder (Herdr rejects paths resolving
  outside the app directory) and break the recipe's one-copy install.
- **Assets are resolved from `~/.config/herdr-app`, not the repo.** Reference
  shipped icons as `mods/workspace-chrome/<icon>.svg` (e.g. `plus.svg`,
  `search.svg`, `server.svg`, `monitor.svg`, `branch.svg`, `terminal.svg`,
  `folder.svg`, `pin.svg`, `chevron-down.svg`, `chevron-right.svg`) and verify
  each one exists on disk before committing.
- **`mod.json` overlay shape.** Popups set `place: "none"` and an `overlay`
  object (`kind: "popup"`, `at`, `offset`, `width`, `height`, `frame`). With
  `frame: "none"` Herdr still sizes the overlay container to `width`/`height` —
  draw your own centered, width/height-capped panel inside a `size_full()`
  wrapper rather than stretching one surface edge-to-edge.
- **Check mode (`checking()`).** `herdr-app check` runs `init()` and renders
  once. Guard timers (`cx.timer.every`/`after`), `hc`, `exec`, `loadStore` and
  `loadMachines`/`loadRepos` behind `if (!checking())` (and early-return in timer
  callbacks). Check output must say `check passed` with **zero warnings**.
- **Check mode only renders the initial selection.** A crash in an unselected
  branch (e.g. `previewPane` for an action row) passes `herdr-app check` and
  fails live with `This view cannot be rendered`. Test every row/preview branch
  (unit harness or live) and keep `previewPane` helper functions (`title`,
  `dim`, `section`, `meta`, `statusLine`, `listLine`) declared at the top of the
  method, never inside an `if` branch.
- **Popups and `Escape`.** Herdr intercepts `Escape` on popups at host level —
  your `on_key_down` never sees it. Never build two-stage `Esc` flows; use a
  Ctrl chord to cancel an inline mode.
- **Closing cancels overlay tasks.** Closing an overlay cancels its `cx.spawn`
  tasks. Never kick off `run(...)`/`writeTextFile(...)` inside an un-awaited
  `cx.spawn` after `close()`. Either await async work (like saving `jump.json`)
  *before* `close()`, or call `close()` and then `run(...)` synchronously in
  the same tick.
- **Focus inside key handlers.** Don't call `input.focus()` synchronously inside
  `on_key_down` for keys that also type characters — clear state, `cx.notify()`
  and defer refocus with `cx.timer.after(16, ...)` guarded by `!this.closed`.
  Guard `InputState` `blur` handlers so programmatic refocus doesn't cancel
  your own state transitions.
- **Row model invariants (pickers).** Give every row a globally unique `key`
  across sections (`pin:…`, `recent:…`, `action:…`, `space:…`) — rows with
  duplicate keys make `findIndex` bounce selection. Filter selectable rows
  with `r.rowType !== "header"`; machine dividers must be `rowType: "header"`.
  Track selection by key (`selKey`/`pendingSelectKey`), not bare array index,
  because async loads reorder rows.
- **`space.new` and machines.** Always pass `machine` explicitly
  (`machine: ""` = this computer, `machine: "<name>"` = that host). Omitting
  `machine` defaults to the focused space's machine for keys/clicks, which
  surprises anyone creating a local space while a remote space is active.
  Filter `hc machine ls --json` results with `!m.temporary`, and use
  `machines()` (`{ name, layout }`, local is `name: null`) and `s.machine` to
  include hosts that have no open spaces yet. Remote space/tab ids are prefixed
  `<machine>/`; `SpaceInfo.machine` is `null` locally.
- **`run(...)` is fire-and-forget.** It returns `null` immediately; `space.new`
  creates and focuses the new space itself. For double-activation safety guard
  on a boolean such as `this.leaving` before closing and running. Destructive
  or terminal-closing commands from scripts need explicit ids
  (`herdr-app do space.close --id <id> --confirmed true`).
- **CAS file writes.** Use `writeTextFile(path, text, oldText)` with a serialized
  promise queue and a few retries on stale-read conflicts (see `saveStoreText`
  in `better-picker/mods/better-picker/main.js`).
- **Herdr's `AGENTS.md` is regenerated.** Never put personal or repo notes in
  `~/.config/herdr-app/AGENTS.md` — Herdr overwrites it. Personal machine notes
  belong in `~/.config/herdr-app/AGENTS.local.md` (stowed from `.dotfiles`).

## Mirror with `~/.dotfiles` (stowed live setup)

The author runs these mods live via GNU Stow from a second repo:

- **Publish repo**: `~/Projects/herdr-mods` (this repo, branch `main`, remote
  `git@github.com:tlauffs/herdr-mods.git`). Each mod pushes to the Herdr gallery
  within the hour.
- **Dotfiles repo**: `/home/tim/.dotfiles` (branch `master`, remote
  `git@github.com:tlauffs/.dotfiles.git`). Package `herdr-app/` stows to
  `~/.config/herdr-app/`:
  - `herdr-app/.config/herdr-app/keys.json` → `~/.config/herdr-app/keys.json` (file symlink)
  - `herdr-app/.config/herdr-app/AGENTS.local.md` → `~/.config/herdr-app/AGENTS.local.md` (file symlink)
  - `herdr-app/.config/herdr-app/mods/better-picker/` → `~/.config/herdr-app/mods/better-picker` (folder symlink)
  - Same folder-symlink setup for `mods/wt` and `mods/tmux-prefix`.

Consequences:

1. **The live file Herdr runs for `better-picker` is the one in `.dotfiles`**, not
   this repo — `~/.config/herdr-app/mods/better-picker` points straight into
   `.dotfiles`. Edit `main.js` / `mod.json` in `.dotfiles` first, then mirror
   byte-for-byte here:
   ```sh
   cp ~/.dotfiles/herdr-app/.config/herdr-app/mods/better-picker/{main.js,mod.json} \
      ~/Projects/herdr-mods/better-picker/mods/better-picker/
   cmp ~/.dotfiles/herdr-app/.config/herdr-app/mods/better-picker/main.js \
       ~/Projects/herdr-mods/better-picker/mods/better-picker/main.js
   ```
   `wt` is mirrored the same way (`mods/wt/{main.js,mod.json}` ↔ `wt/mods/wt/`).
   `tmux-prefix` and `copy-mode` live only in `.dotfiles`.
2. **Saving `main.js` hot-reloads the mod in the user's running Herdr window** and
   dismisses that mod's open popup. Don't repeatedly edit-and-save live files
   while the user is typing in the picker — batch edits, and never open popups,
   switch spaces or create spaces in the user's window to test unless they asked.
3. **Never unlink or delete stowed `keys.json`.** Herdr regenerates default
   `keys.json` if the file is missing. Never run bare `stow -D herdr-app` (it
   unlinks `keys.json` too). Herdr writes `gpui-kit.d.ts` / `jsconfig.json` through
   the symlinks into `.dotfiles`; `.dotfiles/.gitignore` ignores them — leave them
   untracked.
4. **Keep docs in sync in both places** when behavior or footprint changes:
   - `herdr-mods/<recipe>/RECIPE.md` — `What you see`, `How it behaves`,
     `Built from`, `Watch out` and `Done when` (it must never assert behavior
     the code no longer has — e.g. old "no action rows" assertions).
   - `herdr-mods/<recipe>/README.md` (and root `README.md` table if summary changes).
   - `.dotfiles` `herdr-app/.config/herdr-app/AGENTS.local.md` — the mod's bullet
     list **and** its Disclosure paragraph.
5. **Commit and push both repos** when the user asks to publish/push:
   - `herdr-mods`: branch `main`, commit prefix `<recipe>: ...` (e.g. `better-picker: ...`).
   - `.dotfiles`: branch `master`, commit prefix `herdr-app: ...`.
   - Check `git status` / `git diff` first and stage only the files for your
     change; never sweep unrelated user edits into a commit.

## Code style & change discipline

- **Follow best practices, keep changes simple and minimal.** Make the smallest
  change that cleanly solves the request. Match the surrounding code's naming,
  formatting, idioms and section layout. No drive-by refactors, mass
  reformatting or unrelated cleanups in feature/fix commits.
- **No unnecessary comments.** Don't narrate what the code obviously does. Add a
  short comment only where it explains a non-obvious invariant, a Herdr host
  quirk, or *why* an ordering/guard is required (see `Watch out` in
  `better-picker/RECIPE.md` for examples worth documenting). Delete or update
  comments that describe old behavior.
- **Don't over-abstract without a good reason.** No wrappers, base classes,
  option objects or config constants for a single caller or a hypothetical
  future feature. Extract a helper only when it removes real duplication or
  makes a dense block clearly easier to read; otherwise inline it.
- **Keep the code clean.** Clear, specific names; small focused methods; no dead
  code, unused fields, debug prints or leftover scratch/test files in the repo.
  Reuse existing constants and helpers (e.g. `machineStateInfo`, `machineChip`,
  `rowShell`) rather than duplicating them with slight variations. Handle
  failure paths quietly and gracefully (`try/catch` around `exec`/`hc`/file IO
  where Herdr already toasts failures).

## Verifying a change

Run these before committing (adjust paths for `<recipe>`):

```sh
node --input-type=module --check < <recipe>/mods/<name>/main.js
herdr-app check ~/.config/herdr-app/mods/<name>   # expect: check passed, no warnings
```

Also do the clean-room check from `RECIPE.md` (`Done when`): copy only `main.js`
and `mod.json` into a temp mod folder under a fresh temporary `HERDR_APP_HOME`
(with shipped `mods/workspace-chrome` present) and run `herdr-app check` there
so you know nothing depends on prior `jump.json` or editor files.

For logic/model changes, prefer a headless Node test that runs the real
`main.js` against stubbed `gpui`/`herdr` functions (strip imports in a `vm`
context or import maps) and asserts row sets, search ranking, selection keys and
`run` calls. If you test in a live Herdr window, use an **isolated** instance
(own `HERDR_APP_HOME`, `HC_SESSION` and `XDG_STATE_HOME` under `/tmp`, window
parked on a separate workspace — never the user's active workspace) and stop
its window and `hc server stop` every `HC_SESSION` core you started afterward.

Other useful commands (read-only or explicit):

- `herdr-app status` — open overlays and `errors` (should stay `[]`).
- `herdr-app ls` — spaces/tabs/terminals with ids (`machine` is `null` locally).
- `herdr-app commands` — exact command arguments (`space.new` args: `name`,
  `folder`, `tab`, `argv`, `task`, `machine`, `focus`).
- `hc` vs `herdr-app`: `hc` manages core terminals/agents; `herdr-app` drives the
  window, spaces, tabs and layouts. Never stop, signal or restart the user's
  running `herdr-app` or default `herdr-core`.
