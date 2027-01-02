# AGENTS.md — working in herdr-mods

Mods for the [Herdr](https://herdr.dev) desktop app, published to the Herdr gallery.
For Herdr's `View` contract, `mod.json` options, built-in APIs and lifecycle rules,
read Herdr's own guide `~/.config/herdr-app/AGENTS.md` and `herdr.d.ts` (Herdr
regenerates both on start — read them, never edit them). Per-mod specs live in each
recipe's `RECIPE.md`.

## Repo layout and install contract

Each top-level folder is one recipe:

- `mods/<name>/` — **everything** the mod needs at runtime (`mod.json`, `main.js`,
  and optional sibling `./` modules, `link.js`, icons or scripts).
- `RECIPE.md` (spec/brief), `preview*.png`, `README.md` — gallery/recipe docs,
  **not installed**.
- `keys.json` — snippet to **merge** into the user's `keys.json` with consent
  (never overwrite existing bindings unasked), not copy over.

Do not commit `*.d.ts`, `jsconfig.json` or `tsconfig.json` (already in `.gitignore`).
Assets in code are referenced from `appHome` (`mods/workspace-chrome/<icon>.svg` for
shipped icons, `mods/<name>/<icon>.svg` for bundled ones — verify shipped SVGs
exist). Install runs no build step, so any third-party code must already live
inside `mods/<name>/` (vendored/bundled there).

Recipes:

- `better-picker/` — Spaces/Agents switcher. Intentionally one self-contained
  `main.js` per its `RECIPE.md`. Its internal row model and UI gotchas (`rowType`,
  `selKey`, `previewPane`, inline rename focus handling) are documented in
  `better-picker/RECIPE.md` `Watch out` — read that before editing it.
- `wt/` — Worktree hub, also single-file `main.js` per its `RECIPE.md`.

When editing either mod, keep its single-file shape or update its `RECIPE.md`
(`Built from` / `Done when`) and `README.md` in the same change.

## Non-obvious Herdr gotchas (verified here)

- **Relative ES imports must resolve inside the mod's own canonical folder.**
  `./lib.js` inside the same folder works **even when `mods/<name>` is a stow folder
  symlink** into `.dotfiles`. What fails: `../other/x.js` escaping the mod folder,
  or a `./lib.js` that is an individual symlink to outside the folder. Run sibling
  shell scripts by `${HERDR_APP_HOME}/mods/<name>/script.sh` path (works via folder
  symlinks).
- **Popups and closing:** Herdr intercepts `Escape` on `kind: "popup"` overlays at
  host level (mod key handlers never see it; `dialog`s do). Closing an overlay
  cancels its tasks — either await saves *before* `close()`, or call `close()` then
  `run(...)` synchronously in the same tick (never un-awaited `cx.spawn` after).
- **`space.new` `machine`:** always pass `machine` explicitly (`""` local, `"<name>"`
  remote) — omitted `machine` defaults to the focused space's machine for keys
  and clicks. Filter `hc machine ls --json` entries with `!m.temporary`.
- **Hot reload:** saving a mod's `main.js` reloads live copies in place and (for
  `better-picker`) dismisses its open popup. Batch edits; don't repeatedly save
  while the user is using it.

## Mirror with `~/.dotfiles` (live stow setup)

Live mods for `better-picker` and `wt` are folder-symlinked from `.dotfiles`:
`~/.config/herdr-app/mods/<name>` → `~/.dotfiles/herdr-app/.config/herdr-app/mods/<name>`.
So **edit `.dotfiles` first**, then mirror `main.js` and `mod.json` byte-for-byte
into this repo and verify with `cmp`:

```sh
cp ~/.dotfiles/herdr-app/.config/herdr-app/mods/better-picker/{main.js,mod.json} \
   ~/Projects/herdr-mods/better-picker/mods/better-picker/
```

(`wt` maps `mods/wt/` ↔ `wt/mods/wt/` the same way. `tmux-prefix` and `copy-mode`
are upstream mods stowed in `.dotfiles`, not published here.)

Other rules:

- **Never run `stow -D herdr-app` or delete stowed `keys.json`** — Herdr regenerates
  default `keys.json` when missing. Plain `stow herdr-app` from `~/.dotfiles` is
  safe for adding links.
- **Sync docs in both repos** on behavior/footprint changes: this repo's
  `RECIPE.md` (including `Done when` — no stale assertions) and `README.md`, plus
  `.dotfiles` `herdr-app/.config/herdr-app/AGENTS.local.md` (mod bullets and
  Disclosure).
- **Commit and push when asked to publish/push**, staging only your intended
  files (never sweep unrelated working-tree edits): `herdr-mods` on `main`
  (`<recipe>: ...`), `.dotfiles` on `master` (`herdr-app: ...` for `herdr-app/`).

## Code style & change discipline

- Follow best practices; keep changes simple and minimal — smallest clean diff,
  matching surrounding style. No drive-by refactors or mass reformatting.
- No unnecessary comments (comment only non-obvious constraints or *why*); delete
  or update stale comments.
- Don't over-abstract without a good reason — no wrappers/options for one caller
  or hypothetical futures; reuse existing constants and helpers.
- Keep code clean: clear names, small focused functions, no dead code, debug
  prints or leftover scratch files.

## Verifying a change

```sh
node --input-type=module --check < <recipe>/mods/<name>/main.js
herdr-app check <mod folder>   # must print "check passed" with zero warnings
```

- Also run a clean-room `herdr-app check` copying the recipe's `mods/<name>/` files
  into a fresh temporary `HERDR_APP_HOME` (with shipped `workspace-chrome` if
  referenced) so nothing depends on old `jump.json` or `space.colors`.
- For logic/model changes, unit-test the real `main.js` against stubbed
  `gpui`/`herdr` functions (row sets, selection keys, `run` calls, render branches
  beyond initial selection — `check` only renders initial state).
- If testing in a live Herdr window, use an **isolated** instance (own
  `HERDR_APP_HOME`, `HC_SESSION`, `XDG_STATE_HOME` under `/tmp`) and tile its
  window next to the user's live Herdr on the same visible workspace so the
  user can still see their chat/work while you test. Never use a Hyprland
  special workspace or fullscreen/covering placement for the test window.
  Afterward stop that window and `hc server stop` every `HC_SESSION` you
  started. Never create popups/spaces in the user's live window unasked, or
  stop the user's `herdr-app` or default `herdr-core`.
- Sanity checks: `herdr-app status` (`errors` should be `[]`), `herdr-app ls`,
  `herdr-app commands` (`herdr-app` drives the window, `hc` manages core terminals).
