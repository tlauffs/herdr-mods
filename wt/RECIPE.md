# Worktree hub (`wt`)

A keyboard-first hub over the git worktrees of the repository you are looking
at, styled like `better-picker` (one `t.background` surface, `t.border` hairlines,
unboxed inputs and accent-semibold key hints — no `t.popover` gray cards or boxed
pills). It lists checkouts with open/dirty/locked/prunable badges, opens or jumps
to them, creates new worktrees for you or for an agent (env files copied, setup
run first, agent only after setup exits 0), re-runs setup on existing worktrees,
and opens Herdr's own remove dialog and `git worktree prune`.

![Worktree hub — list, create form and setup terminal](preview.png)

## What you see

Overlay declared in `mod.json`: `place: "none"`, `title: "Worktrees"`, and
`overlay: { "kind": "popup", "at": "top", "offset": 64, "width": 660, "height": 490, "frame": "none" }`.
`frame: "none"` drops Herdr's chrome so the mod draws its own centered card: a
`640 × 460` panel (`rounded(12)`, `overflow_hidden`, `shadow_2xl`, `bg(t.background)`,
1 px border in `t.border`, base text size 13 px) inside a `size_full()` centered
flex wrapper (10 px margin around the card so its shadow isn't clipped). Two
modes fill that card edge-to-edge so hairlines span full width: the checkout
list and the create form.

### List mode

- **Header band** (`h(44)`, `px(14)`, `border_b_1` in `t.border`): a dim
  `branch.svg` icon, semibold foreground "Worktrees", muted `repo.name`, and on
  the right a dim 11 px count ("*n* checkout*s*[ · *p* prunable]").
- **Body.** `gap(0)` checkout rows, each with a 2 px left border in `t.accent`
  when selected (`t.background` when not, so text never shifts), `t.selected`
  background when selected and `t.hover` on hover, `px(12) py(7)`:
  - Line 1: muted/dim `branch.svg` (11 px), branch name (`font_medium`,
    foreground; fallback "detached" / "unknown"), then quiet text badges on the
    right — "main" (dim), "open" (accent; a space shows this checkout), "dirty"
    (muted), "prunable" (blocked color), "locked" / "locked: *reason*" (dim).
  - Line 2: path with home folded to `~`, indented to align under the branch
    name (`pl(19)`), `text_size(11)` muted.
  - Empty list body reads "No checkouts.". Loading body reads "Loading…" (dim).
    Outside git, a centered muted message reads "*path* is not in a git
    repository." or "No focused pane — focus one inside a repository first.".
- **Message / error lines** sit just above the footer when non-empty: errors in
  `t.blocked` (`text_size(11.5)`), notices (`s` with nothing to run) in `t.muted`.
- **Footer band** (`h(36)`, `px(12)`, `gap(12)`, `border_t_1` in `t.border`):
  `better-picker`-style key hints (`hint(t, key, label)` — accent semibold key +
  dim label): `↑↓ move · ↵ open · n new · a agent · s setup · d remove · p prune`
  on the left (separate hint items, not a `·` string) and `esc close` on the
  right. While busy, the band shows the braille spinner (`frames(FRAMES, 90)`)
  and busy label ("pruning…", "preparing setup…") instead.

### Create form (`n` or `a`)

- **Header band** (same 44 px hairline style): accent `plus.svg` icon, semibold
  "New worktree" (`n`) or "New worktree + agent" (`a`), repo name muted on right.
- **Branch section** (`px(14) pt(10) pb(9)`, bottom hairline):
  - Micro-label "BRANCH" (`text_size(10.5).font_semibold()`, accent when `branch`
    is the current field, dim otherwise).
  - Unboxed `Input` (`h(24)`, `w_full`, `text_size(14)`, foreground — no box
    border or background fill), placeholder "branch name".
  - Path preview row with a dim `folder.svg` (11 px) and muted path
    `<worktrees.directory>/<repo>/<slug(branch)>` updated live on each change
    (uses `branch` for slug preview while input is empty).
- **Base / Agent row** (bottom hairline; `a` splits into two equal columns with
  a vertical `border_l_1` hairline between them):
  - Left: micro-label "BASE" (accent when `field === "base"`), then an inline
    borderless chevron selector (`‹ value ›` — chevrons accent when active else
    muted, value `font_medium` foreground) with a small dim right-aligned
    "base ref" tag. Clicking it focuses the field and cycles +1.
  - Right (`a` only): micro-label "AGENT", chevron selector with agent display
    name and dim "installed" tag, same click behavior.
- **Task section** (`a` only, bottom hairline): micro-label "TASK (OPTIONAL)"
  (accent when `prompt` is current) and unboxed `Input` (placeholder "first
  message for the agent (optional)").
- Flexible spacer, then either the inline error (`t.blocked`) or a one-line dim
  explanation: for `a` "Env files copy first; the agent starts after setup
  exits 0. Existing branches check out as-is."; for `n` "Env files copy first;
  setup runs in Tab 1 before your shell. Existing branches check out as-is.".
- **Footer band**: left key hints — when a selector (`base`/`agent`) is current:
  `⇥ next field`, `←→ change`, `↵ create`; when an input is current: `⇥ next
  field`, `↵ create`. Right: clickable muted "‹ list" (`id="wt-back"`, returns to
  list mode when not busy) and `hint(esc, "close")`. Busy replaces hints with
  spinner and "creating worktree…" / "copying local files…".

## How it behaves

Opens with `mod.open {name: "wt"}` (no props). At init it reads `focused()`
space and cwd, resolves `space.machine` (`null` locally), fetches remote `$HOME`
on remote machines (`sh -c 'printf %s "$HOME"'`, fallback `powershell.exe
-NoProfile -Command "[Console]::Write($HOME)"`) and loads:

- `git worktree list --porcelain` plus `git for-each-ref` commit dates for
  sorting (main first, then most recently committed branch). Prunable rows are
  kept and flagged. `dirty` is read per non-prunable checkout with
  `git --no-optional-locks -c core.fsmonitor=false status --porcelain` (10 s
  timeout, parallel; failures read as clean; prunable rows are not queried).
- `bases` — `[localMain || "HEAD", "HEAD", remoteRef]` deduplicated. `localMain`
  is the first existing local branch among `origin/HEAD`'s short branch name,
  `main`, `master`; `remoteRef` is `origin/HEAD` when it exists (e.g.
  `["main", "HEAD", "origin/main"]`).
- `agents` — `knownAgents({ on })` filtered to `installed !== false` with a
  non-empty `run` argv, deduplicated by key, sorted with `opencode` first (rest
  keep `knownAgents` order). Falls back to `[OpenCode, Pi]` if the check rejects
  or returns nothing.
- `customSetup` — `wt.json` rule (below).
- `root` — `worktrees.directory` from `settings.json` (same resolution as
  Herdr's shipped `worktree` mod: default `~/.herdr/worktrees`, `~` expanded to
  that machine's `$HOME`, must be absolute or start with `~/`).

All `exec` and `git` calls run with `{ on: space.machine }` so worktrees on a
remote space are created, copied and inspected on that machine. `wt.json`,
`settings.json` and `.worktreeinclude` file reads use `readTextFile` (`on` for
`.worktreeinclude`, local app home for `wt.json` and `settings.json`). In
`checking()` init runs no `cx.spawn` and `focusField` schedules no timers.

### List keys

- **esc / q** — close (`dismiss()` sets `leaving` before `closeOverlay`). On
  `kind: "popup"` Herdr also closes the top popup at host level on Esc.
- **↓ / j**, **↑ / k** — move selection, wrapping (also while busy).
- **↵** or row click — prunable row: run prune. Otherwise close and synchronously
  `space.select {id}` the space already showing it, or `space.new {folder, machine}`
  (`machine` always passed explicitly: `""` local, machine name remote). A
  space "shows" a checkout when its first terminal's live cwd is inside it and
  inside no deeper checkout of the same repo.
- **n** — open create form (`kind = "n"`). Outside git, inline error instead.
- **a** — open create form (`kind = "a"`).
- **s** — run setup on selected worktree (see Setup below).
- **d** — main checkout → inline "That's the main checkout — it can't be
  removed."; prunable → "Stale record — press p to prune it." Otherwise close
  and synchronously call `openOverlay({ mod: "worktree", kind: "dialog",
  width: 440, height: 260, props: { folder, machine, action: "remove",
  ...(space ? { space } : {}) } })`.
- **p** — `git worktree prune` (60 s timeout) with spinner, then reload list
  (clamps selection to last row). Failures show inline and clear busy.

List action keys (`↵`, `n`, `a`, `s`, `d`, `p`) are ignored while busy and while
`closed`/`leaving`. Only handled keys call `stop_propagation`.

### Create form keys

- **tab** / **shift-tab** — next / previous field in order
  (`branch → base` for `n`; `branch → base → agent → prompt` for `a`), deferred
  focus after 16 ms (callback guards `checking()`, `closed`, `leaving`, `mode`,
  `field`).
- Clicking into an `Input` fires its `focus` event and sets `field` to match, so
  micro-label accent and Tab order follow the field you're in.
- When `branch` or `prompt` is current: keys go to the `Input` (typing `q` types
  `q`; `↵` fires `input.on("submit")` which submits the form). Only `esc` and
  `tab` are intercepted by the form.
- When `base` or `agent` is current (root focus handle): `←`/`→` (or `space`)
  cycle option, `↑`/`↓` move between fields, `q` returns to list mode, `↵`
  submits. `q` is only bound as back-to-list on selector fields, never on
  inputs.
- **esc** — closes the overlay (single-stage; never build an Esc back flow on
  popups). "‹ list" button returns to list mode without closing the dialog.

### Creation and setup pipeline

Submit validates (not busy/leaving, branch non-empty, no whitespace, branch not
already checked out in `list`), then spawns an async task **keeping `wt` open**
until all pre-open steps finish:

1. Path is `<root>/<repo.name>/<slug(branch)>` (`slug` replaces non-letter/digit
   runs with `-` after NFC normalization, hashes symbol-only names).
2. Existing local branch (`show-ref --verify --quiet refs/heads/<branch>`) →
   `git worktree add <path> <branch>`; otherwise
   `git worktree add -b <branch> <path> <base>`. Cwd is `repo.main`, `on` is
   `space.machine`, 600 s timeout. Non-zero exit puts its stderr into the inline
   form error and returns to the form (hub stays open, busy cleared).
3. Copy local files (Unix checkout paths only, best-effort via `.catch`):
   - If `<main>/.worktreeinclude` exists: candidates from
     `git ls-files --others --ignored -z --exclude-from=.worktreeinclude --` in
     main (deduplicated, up to 200 paths, newline-containing paths dropped).
   - Otherwise candidates are `.env` and `.env.local`.
   - Candidates are filtered one by one with `git check-ignore -q -- <rel>` so
     **only files git already ignores** are ever copied.
   - One `sh -c` loop on `on` copies each existing source file into the
     worktree, creating parent dirs (`mkdir -p`) and never overwriting an
     existing target (`[ -e ]` source and `[ ! -e ] && [ ! -L ]` target, `cp -P`
     preserving symlinks). Paths travel in `"$@"`.
4. Setup command:
   - `customSetup` (from `wt.json`) when set; otherwise `defaultInstall`:
     checks for lockfiles and `node_modules` in one `sh -c` in the worktree
     (script ends with `exit 0`). Returns `""` if `node_modules` exists; else
     `pnpm install --frozen-lockfile --prefer-offline` (`pnpm-lock.yaml`),
     `bun install --frozen-lockfile` (`bun.lock` / `bun.lockb`),
     `yarn install --immutable` (`yarn.lock`),
     `npm ci --prefer-offline --no-audit --no-fund` (`package-lock.json` or
     `npm-shrinkwrap.json`), else `""`.
5. Open the space — only after steps 2–4 have all settled. Set `leaving = true`,
   call `closeOverlay(props().overlay)` and then `run("space.new", args)`
   synchronously in the same tick. `args` always includes `folder: path` and
   explicit `machine: this.on ?? ""`:

   - **`n`:** no `setupCmd` → plain `space.new` (default shell). With `setupCmd`
     (Unix paths) → `argv: ["bash", "-c", RUN_SETUP, "wt-run", setupCmd]` so setup
     runs in Tab 1 and then drops to an interactive shell with the status
     banner. No `task`.
   - **`a`:** `prompt` is empty if task is empty, else
     `"You are working in a git worktree on branch \`<branch>\` (<path>). Keep
     your edits inside this worktree.\n\n<task>"`.
     - `setupCmd` empty → Herdr native launch: `argv: agent.run` plus
       `task: prompt` only when `prompt` non-empty.
     - `setupCmd` non-empty and Unix checkout →
       `argv: ["bash", "-c", RUN_SETUP, "wt-run", setupCmd, ...agentPromptArgv(agent, prompt)]`
       and **no `task`**. `agentPromptArgv` appends `--prompt <prompt>` for
       `opencode` (key or binary name; `--prompt` auto-submits on OpenCode 2.6.7
       whereas positional arg is a directory), `-- <prompt>` for `pi`, or
       `<prompt>` positionally for other agents. Empty prompt → `agent.run`.

`RUN_SETUP` (`bash`) behavior:

- `setup="$1"; shift` — setup is `$1`, agent argv is remaining `"$@"` (passed
  verbatim to `exec "$@"`). Setup runs via `bash -c "$setup"` so it cannot
  change the runner's cwd.
- Setup streams live and is saved with `set -o pipefail; bash -c "$setup" 2>&1 |
  tee "$log"` to `mktemp "${TMPDIR:-/tmp}/herdr-wt-setup.XXXXXX.log"`; `code=$?`
  is the setup's real exit code because of `pipefail`.
- On `code != 0`: calls `finish_shell` with `"Setup failed (exit N)."` and
  `"Full log: <log> — fix and re-run setup, or start the agent yourself."`.
  **Agent is never exec'd.**
- On success with agent args: `exec "$@"` replaces the runner with the agent in
  the same terminal.
- On success with no agent args: `finish_shell` with `"Setup finished."` and
  `"Worktree ready. Full setup log: <log>"`.
- `finish_shell` execs `fish -i -C 'printf "\n%s\n%s\n\n" "$WT_LINE1" "$WT_LINE2"'`
  (env `WT_LINE1`/`WT_LINE2` via `env`) when `fish` is on PATH, else prints the
  lines and execs `"${SHELL:-bash}" -i`. Fish configs often run `clear` on
  startup (wiping scrollback); fish runs `-C` after config, so the status and
  log path survive right above the prompt. Because `finish_shell` execs, Herdr's
  outer `"$@"; exec "$0" -i` wrapper never resumes to start another shell.

### Re-run setup (`s`)

`runSetup` computes `customSetup || defaultInstall(c.path, on)`. When empty (or
Windows checkout path) it stays open with a muted `notice`. Otherwise (Unix
paths) it closes `wt` and runs synchronously: `tab.new {name: "setup", space,
folder: c.path, argv}` in the space already showing that checkout, or
`space.new {folder: c.path, machine: on ?? "", argv}` if none shows it, where
`argv = ["bash", "-c", RUN_SETUP, "wt-run", setupCmd]` (no agent args — drops to
an interactive shell with the status banner after setup). Because
`defaultInstall` skips lockfile install when `node_modules` exists, `s` on an
already-installed repo with no `wt.json` setup reports nothing to run rather
than re-running `npm ci`.

### Personal `wt.json` (optional)

At `<appHome>/wt.json` (stowed from dotfiles for the author):

```json
{
  "repos": {
    "/home/tim/work/payments-api": { "setup": "./scripts/setup-dev.sh" }
  }
}
```

Keys are matched case-insensitively against normalized (forward slashes, no
trailing slash) `repo.main` — the main checkout path — so the entry also
applies when `wt` is opened from a linked worktree of that repo. Values may be
`{ "setup": "..." }` or a plain command string. Commands come from your own
local config and run via `bash -c` inside the new worktree; keep it strict JSON
(no comments) and note `~` is not expanded in keys.

## Built from

- `mods/wt/main.js` — one self-contained file (`export default class Wt extends
  View`, no named exports) and `mods/wt/mod.json` (`kind: "popup"`, `frame:
  "none"`, 660 × 490 at top offset 64; mod draws the 640 × 460 card).
- Imports: `View`, `div`, `svg` from `gpui-kit`; `v_flex`, `h_flex`, `InputState`,
  `Input`, `Scrollbar` from `gpui-base`; `run`, `props`, `closeOverlay`,
  `openOverlay`, `theme`, `spaces`, `panes`, `exec`, `home`, `focused`,
  `checking`, `appHome`, `readTextFile`, `knownAgents` from `herdr`.
- Shipped icons referenced relative to `appHome` (verified in
  `mods/workspace-chrome/`): `branch.svg`, `plus.svg`, `folder.svg`.
- App commands: `space.select {id}`, `space.new {folder, machine, argv?, task?}`,
  `tab.new {name, space, folder, argv}`, `closeOverlay` and
  `openOverlay({ mod: "worktree", ... })` for remove.
- Programs run via `exec` on the space's machine: `git` (`rev-parse`,
  `worktree list --porcelain`, `worktree add`, `worktree prune`, `for-each-ref`,
  `status --porcelain` with `--no-optional-locks -c core.fsmonitor=false`,
  `symbolic-ref`, `show-ref`, `ls-files`, `check-ignore`), `sh` (remote `$HOME`,
  lockfile detection, file copy loop) and `bash` (setup runner in terminal
  argv); `powershell.exe` only as fallback for remote `$HOME` when `sh` fails.
- Files read: `settings.json` and `wt.json` in app home, `.worktreeinclude` in
  main checkout. No store files written by `wt` itself (setup logs and copies
  are written by shell processes on target machines). No network, no daemons.

## Watch out

- **`mod.open` takes no props.** Hub finds its subject from `focused()` at
  init. `create` mode is internal state in the same card.
- **Never run `space.new` / `tab.new` inside a task after `closeOverlay`.**
  Closing cancels pending `cx.spawn` tasks. All creation and env copying is
  awaited while `wt` is still open, then `leaving = true`, `closeOverlay` and
  `run(...)` run synchronously in one tick.
- **Popups close on Esc at host level.** `kind: "popup"` means Esc closes the
  whole overlay — never build Esc back-to-list steps. Back-to-list is the
  `‹ list` click target or `q` on selector fields.
- **Styling matches `better-picker`.** Keep `bg(t.background)` + `t.border`
  hairlines on `frame: "none"` — painting `t.popover` inside Herdr's default
  dialog chrome produced the gray double-card look this replaced.
- **Setup failure must leave logs visible.** Interactive `fish` here runs
  `clear` (wiping scrollback) on startup — a plain drop to shell after `exec`ing
  a fresh shell erases failed setup output. `RUN_SETUP` tees to a log file and
  execs `fish -i -C` with its banner so it appears after `clear` above the
  prompt. Do not simplify back to plain exit-to-shell.
- **Prompt on argv, not `task`, when chaining after setup.** Herdr's `task`
  types a first message into the launched program — with setup first it would
  go to the wrong place. `opencode` uses `--prompt` (verified auto-submit on
  v2.6.7); `pi` uses messages after `--` (never `pi -p`, which is print mode).
- **`defaultInstall` shell script must end with `exit 0`** — its last check is
  `[ -d node_modules ] && ...`, which exits 1 on a fresh worktree without
  `node_modules` and would otherwise suppress every lockfile install.
- **Windows checkouts:** `n`/`a` create worktrees and open spaces (agents via
  native `argv`/`task`), but `.env` copy and `bash` setup runners are skipped on
  `C:/...`-style paths; list/open/`d`/`p` work as before.
- **Pressing Esc mid-create** closes the dialog and cancels its pending task;
  if `git worktree add` already completed, the checkout stays on disk and
  appears next time the hub opens.
- **No teardown hooks or branch deletion.** `d` uses Herdr's shipped remove
  dialog: warns on dirty/submodule unpushed work, closes the space and runs
  `git worktree remove` — the branch stays and external Docker/DB resources are
  not torn down by `wt`.
- Git 2.31+ needed for `rev-parse --path-format=absolute`. `.bare` sibling
  repos take their project name from the parent folder.

## Done when

- `herdr-app check mods/wt` passes with zero warnings, including clean-room
  (`main.js` and `mod.json` only in a fresh `HERDR_APP_HOME`) and the create-form
  state variants (`n` branch, `a` agent/prompt, busy and error states).
- `n` opens the create form in `branch` focus; typing `q` in the branch input
  does not close or leave the form; `↵` with empty branch shows inline error and
  stays open. `‹ list` click returns to list without closing.
- Creating `n` with branch `feat/login` and base `main` in a repo with gitignored
  `.env` and `package-lock.json` creates `<worktrees.directory>/<repo>/feat-login`
  from `main`, copies `.env` (not `.env.local` when not gitignored), and opens a
  space whose Tab 1 runs `npm ci --prefer-offline --no-audit --no-fund` then lands
  in an interactive shell at that checkout with "Setup finished." above the prompt.
- Creating `a` in a repo with a `wt.json` `setup` runs that script in Tab 1; the
  agent starts only after it exits 0 (`opencode` via `--prompt` with preamble +
  task). A failing `setup` never starts the agent and leaves an interactive
  shell showing "Setup failed (exit N)" and the saved log path above the prompt.
- `a` with no `wt.json` setup and no lockfile opens `space.new` with `agent.run`
  and native `task` (and omits `task` when prompt is empty).
- List shows `dirty` on modified checkouts and `open` on checkouts with a space;
  `s` on an unprovisioned checkout with configured setup opens a `setup` tab (or
  space) running it; `s` with nothing to run shows a muted notice.
- `d` on main or prunable shows inline refusal; `d` on a linked worktree opens
  Herdr's remove dialog; `p` prunes and reloads; Esc closes the overlay.
