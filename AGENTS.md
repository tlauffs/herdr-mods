# AGENTS.md — working in herdr-mods

Mods for the [Herdr](https://herdr.dev) desktop app (`herdr-app`), published to the
Herdr gallery. This file covers what is specific to **this repo** and its mirror
into the author's `~/.dotfiles`. For Herdr's full mod API and `View` contract,
always read Herdr's own guide at `~/.config/herdr-app/AGENTS.md` and
`~/.config/herdr-app/herdr.d.ts` — Herdr overwrites those files on start, so never
edit them.

## Repo layout and install contract

One top-level folder per recipe:

```text
<recipe>/
  RECIPE.md                  # spec / build brief for this recipe (not installed)
  preview.png (+ extras)     # gallery images (not installed)
  keys.json                  # keybinding snippet to MERGE (not copied over)
  README.md                  # human landing page for the gallery
  mods/<name>/
    mod.json                 # mod manifest (required)
    main.js                  # View entry point (unless link-only mod)
    …                        # optional sibling *.js modules, link.js, icons, scripts
```

`mods/<name>/` holds whatever files that mod needs (Herdr's mod format supports
`main.js`, `link.js`, relative `./` modules and bundled assets). On install a
person (or agent) reads `RECIPE.md` and every file, copies **only** `mods/<name>/`
into `~/.config/herdr-app/mods/<name>/`, merges `keys.json` entries with consent
(asking before replacing an existing binding — Herdr binds `ctrl-shift-k` to its
shipped `picker` by default), and leaves `RECIPE.md`, `preview*.png` and
`README.md` behind.

Do not commit `*.d.ts`, `jsconfig.json` or `tsconfig.json` — `.gitignore` excludes
them because Herdr generates them per machine.

Current recipes:

- `better-picker/` — Spaces/Agents switcher (`mods/better-picker`). Its
  `RECIPE.md` intentionally builds it as **one self-contained `main.js`**. That is
  a choice for this recipe, not a rule for other mods — when editing it, either
  keep it self-contained or update `RECIPE.md` (`Built from` and `Done when`)
  and `README.md` together. Its `RECIPE.md` `Watch out` section documents its
  internal row model (`rowType`, `selKey`, `previewPane`, etc.) — those are this
  mod's own conventions, not Herdr APIs.
- `wt/` — WIP worktree hub (`mods/wt`), also single-file `main.js` per its
  `RECIPE.md`. Delegates new/open/remove worktree dialogs to Herdr's shipped
  `worktree` mod.

## Verified Herdr mod facts (and where they bite)

- **Relative ES imports stay inside the mod's own folder (canonicalized).**
  Herdr's module sandbox root is the mod folder itself (its `realpath`), not all
  of `appHome` and not the parent `mods/` directory. Verified in both
  `herdr-app check` and a live window:
  - `./lib.js` or `./sub/helper.js` inside the same folder **works** — including
    when `mods/<name>` itself is a folder symlink into `.dotfiles` (Stow), because
    the resolved file is still inside the canonical mod folder.
  - `../other-mod/x.js` **fails** even though the target is inside `appHome`, and
    `./lib.js` **fails** if `lib.js` is an individual file symlink to a file
    outside the mod folder. Both report
    ``module `./lib.js` resolves outside the application directory `<mod folder>` ``.
  - Entry `main.js` being a file symlink pointing outside the folder makes `./…`
    resolve against `mods/<name>/` (and fail with `cannot resolve module` if not
    there).
  - Non-JS sibling files (like `copy-mode.sh`) are not ES imports — run them via
    a shell path string such as `"${HERDR_APP_HOME}/mods/<name>/script.sh"`, which
    works fine through folder symlinks.
- **Imports and dependencies.** Built-ins: `gpui-kit`, `gpui-base`, `herdr` (plus
  `gpui` alias and `fs/promises` per Herdr's `AGENTS.md`; `fetch` is available).
  Installing a recipe runs no `npm` or bundler — any third-party code must already
  be inside `mods/<name>/` (vendored/bundled there), never assumed from a global
  install.
- **Assets are referenced relative to `appHome`.** Shipped icons live at
  `mods/workspace-chrome/<icon>.svg` (verify each icon you reference exists);
  bundled icons at `mods/<name>/<icon>.svg`. Never reference paths inside
  `RECIPE.md`'s folder outside `mods/<name>/` — they are not installed.
- **`mod.json` and overlays are flexible.** `place: "none"` keeps a mod out of
  default layout docking. `overlay` (`kind: "popup" | "dialog"`, `at`, `offset`,
  `width`, `height`, `frame`) is optional in `mod.json` — callers can also pass
  `kind`/`width`/`height` via `openOverlay`. `frame: "none"` means Herdr draws no
  chrome/background and the mod paints its own (`better-picker` does this plus a
  `panelSize()` cap — that's its design, not a requirement for other popups).
- **`View` and script lifecycle (from Herdr's `AGENTS.md`).**
  - `init(props, cx)` runs once per copy; `render(cx)` reruns on `cx.notify()` and
    Herdr live-data changes (`spaces()`, `agents()`, `panes()`, theme, shared
    state) — don't poll those yourself.
  - Module top-level code runs once per source version and is **shared across
    copies**, and re-runs when a saved file fails to load. Keep instance state and
    side effects in `init`, not module scope.
  - Never store `cx` from one callback to use in another; use each callback's
    own `cx`. Use `cx.timer` and `cx.spawn`, not `setTimeout`/`setInterval` or
    top-level `await`.
  - `close(cx)` is Herdr's lifecycle hook when a view/overlay closes (~250 ms
    cleanup budget, earlier tasks cancelled — don't await earlier work there).
    If you also name your own method `close()`, make it idempotent.
  - Animate natively (`.frames(...)`, `svg(...).spin(...)`), not timer `cx.notify()`
    loops — every mod redraw redraws the whole window. Use `theme()` colors.
- **Check mode (`checking()`).** `herdr-app check` runs `init()` for real (`exec`,
  `hc` and `writeTextFile` still run and warn). Keep timers, process calls, store
  loads and file writes behind `if (!checking())` and early-return in timer
  callbacks. Checks must pass with **zero warnings**.
  `check` only renders the initial selection/state, so logic branches not
  selected initially need unit tests or live verification. Keep helper functions
  called from several branches outside `if` blocks (block-scoped `const` inside
  one branch throws `ReferenceError` only when another branch calls it).
- **Popups, `Escape`, tasks and focus (empirical on this Herdr build).**
  - On `kind: "popup"` overlays Herdr intercepts `Escape` at host level before
    mod key handlers (dialogs like `prompt` do receive `escape`). Don't design
    two-stage `Esc` flows for popups; use a Ctrl chord to cancel inline modes.
  - Closing an overlay cancels its pending tasks. Either `await` async saves
    *before* closing, or call `close()` and then `run(...)` **synchronously** in
    the same tick — never fire an un-awaited `cx.spawn` after `close()`.
  - Refocusing an input synchronously inside `on_key_down` can leak the keystroke
    or race blur handlers; clear state, `cx.notify()`, and defer focus with
    `cx.timer.after(16, ...)` guarded by `!this.closed`, with blur handlers
    checking current state.
- **Commands, machines and files.**
  - `run(name, args)` returns `null` immediately (fire-and-forget). `space.new`
    shows and focuses the new space itself unless `focus: false`. Guard actions
    that shouldn't run twice with a flag (e.g. `this.leaving`).
  - Always pass `machine` explicitly to `space.new` (`""` = this computer,
    `"<name>"` = that host): omitted `machine` defaults to the focused space's
    machine for keys and clicks, which surprises people on remote spaces.
    Filter `hc machine ls --json` entries with `!m.temporary`; `machines()` lists
    layout machines (`name: null` for local) even when they have no open spaces.
    Remote space/tab ids are prefixed `<machine>/`; `SpaceInfo.machine` is `null`
    locally.
  - `writeTextFile(path, text, expected)` is compare-and-swap (`expected` = prior
    content or `null`) and rejects on conflict. For shared JSON stores serialize
    writes in a module-level promise queue and retry a few times on conflict.
  - `fs/promises` is available (`import * as fs from "fs/promises"`, read in home,
    write under `appHome`), but prefer `herdr`'s `readTextFile`/`writeTextFile`
    for CAS-safe JSON.

## Mirror with `~/.dotfiles` (stowed live setup)

This repo publishes recipes; the author's live Herdr setup is GNU Stow from
`/home/tim/.dotfiles` (branch `master`, `git@github.com:tlauffs/.dotfiles.git`):

- `~/.dotfiles/herdr-app/.config/herdr-app/mods/better-picker/` is symlinked as a
  whole folder to `~/.config/herdr-app/mods/better-picker` (same for `wt`).
  `keys.json` and `AGENTS.local.md` are also file symlinks into `.dotfiles`.
- **Live `better-picker` `main.js` is the file in `.dotfiles`.** Edit `main.js` /
  `mod.json` there first, then mirror byte-for-byte into this repo:
  ```sh
  cp ~/.dotfiles/herdr-app/.config/herdr-app/mods/better-picker/{main.js,mod.json} \
     ~/Projects/herdr-mods/better-picker/mods/better-picker/
  cmp ~/.dotfiles/herdr-app/.config/herdr-app/mods/better-picker/main.js \
      ~/Projects/herdr-mods/better-picker/mods/better-picker/main.js
  ```
  (`wt` mirrors the same way between `mods/wt/` and `wt/mods/wt/`.) Other mods in
  `.dotfiles` (`tmux-prefix`, `copy-mode`) are upstream third-party mods stowed
  locally, not published from this repo.
- **Saving `main.js` hot-reloads live copies.** Herdr reloads every copy in place
  on source save and stops old tasks/timers; for `better-picker` that dismisses
  its open popup. Don't repeatedly save live files while the user is using the
  picker, and never open popups, switch spaces or create test spaces in the
  user's live window unless they asked.
- **Never unlink stowed `keys.json` or run `stow -D herdr-app`.** Herdr regenerates
  default `keys.json` if it goes missing. Plain `stow herdr-app` from
  `~/.dotfiles` is safe when adding new links (it skips correct existing ones).
- **Keep docs in sync in both places** when behavior or footprint changes:
  `herdr-mods/<recipe>/RECIPE.md` (`What you see`, `How it behaves`, `Built from`,
  `Watch out`, `Done when` — never leave assertions the code contradicts),
  `herdr-mods/<recipe>/README.md` (and root `README.md` if summary changes), and
  `.dotfiles` `herdr-app/.config/herdr-app/AGENTS.local.md` (the mod's bullets
  and Disclosure paragraph).
- **Commit and push when the user asks to publish/push**:
  - `herdr-mods`: branch `main`, prefix `<recipe>: ...` (e.g. `better-picker: ...`).
  - `.dotfiles`: branch `master`, prefix `herdr-app: ...` for `herdr-app/` changes
    (otherwise match area prefixes in `git log`, e.g. `<area>: ...`).
  - Check `git status` / `git diff` first; stage only your intended files.

## Code style & change discipline

- **Follow best practices, keep changes simple and minimal.** Smallest clean diff
  that solves the request. Match surrounding naming, formatting, idioms and
  structure. No drive-by refactors or mass reformatting.
- **No unnecessary comments.** Don't narrate self-explanatory code. Comment only
  non-obvious invariants, Herdr host quirks, or *why* an order/guard matters, and
  delete/update comments that would become stale.
- **Don't over-abstract without a good reason.** No wrappers, base classes or
  options for a single caller or a hypothetical future need. Extract helpers
  only to remove real duplication or make dense logic clearer.
- **Keep the code clean.** Clear specific names, small focused functions, no dead
  code, unused fields, debug prints or leftover scratch files. Reuse existing
  constants/helpers in the file rather than duplicating them. Handle expected
  failures (`git` not a repo, offline machine, missing file) quietly with
  `try/catch` or result checks.

## Verifying a change

```sh
node --input-type=module --check < <recipe>/mods/<name>/main.js
herdr-app check ~/.config/herdr-app/mods/<name>   # must print "check passed", no warnings
```

Also run a clean-room `herdr-app check` on a copy of the mod's runtime files in a
fresh temporary `HERDR_APP_HOME` (copy everything the recipe puts in `mods/<name>/`
— for `better-picker` that is `main.js` and `mod.json` — plus shipped
`mods/workspace-chrome` if referenced), so nothing depends on prior `jump.json`,
`space.colors` or generated editor files.

For logic/model changes, run headless Node tests executing the real `main.js`
against stubbed `gpui`/`herdr` functions (assert row sets, search ranking,
selection keys, `run` calls and render branches). If live UI testing is needed,
use an **isolated** Herdr instance (own `HERDR_APP_HOME`, `HC_SESSION` and
`XDG_STATE_HOME` under `/tmp`, window moved immediately to a separate hidden
workspace via `hl.dsp.window.move`) and stop its window and `hc server stop`
every `HC_SESSION` you started afterward. Never stop the user's `herdr-app` or
default `herdr-core`.

Useful read-only commands: `herdr-app status` (`overlays`, `errors` — should stay
`[]`), `herdr-app ls` (spaces/tabs/terminals with ids), `herdr-app commands`
(exact command arguments). `herdr-app` drives the window; `hc` manages core
terminals/agents.
