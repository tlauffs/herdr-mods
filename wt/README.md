# Worktree Hub (`wt`)

Keyboard-first worktree launcher and hub for the [Herdr](https://herdr.dev) desktop app, styled to match [`better-picker`](../better-picker/): one `t.background` surface with hairline dividers, unboxed inputs and accent key hints.

![Worktree hub — list, create form and setup terminal](preview.png)

Create a checkout to hack on yourself (`n`) or spin up a worktree + agent (`a`) where local env files are copied and setup runs **before** the agent starts.

## Keys

| Key | Action |
| --- | --- |
| `↵` / click | Open the checkout as a space, jump to its open space, or prune a prunable record |
| `n` | New worktree for you: branch + base → copy `.env` / `.worktreeinclude` files → setup runs, then shell opens |
| `a` | New worktree + agent: branch, base, agent (`opencode` default) and optional task → **setup runs first, agent starts only on exit 0** |
| `s` | Run setup on selected worktree (in a `setup` tab of its open space, or a new space) |
| `d` | Remove via Herdr's own remove dialog (dirty/unpushed/lock checks; branch kept) |
| `p` | `git worktree prune` stale checkout records |
| `↑↓` / `j` `k` | Move selection · `esc` close |

In the create form:
- `Tab` / `Shift+Tab` move between fields, `←` `→` change the focused `Base` or `Agent` option.
- `↵` creates from anywhere (in an input or on a selector).
- Back to list without closing: click `‹ list`, or press `q` while a `Base`/`Agent` selector is focused (`q` types normally inside text inputs).

## Setup and `.env` behavior (zero config by default)

- **Location & base:** checkouts go to Herdr's `worktrees.directory` (`~/.herdr/worktrees` default) as `<directory>/<repo>/<branch-slug>`. New branches start from local `main`/`master` by default, with `HEAD` and `origin/<default>` one click/arrow away; existing branches are checked out as-is.
- **Env files:** if the repo has `.worktreeinclude`, `wt` copies matching **gitignored** files from the main checkout. Without one, it copies `.env` and `.env.local` when gitignored. Existing files in the worktree are never overwritten. Git itself doesn't read `.worktreeinclude` — `wt` implements it (the same file Claude Code and Conductor use).
- **Dependencies:** when no custom `setup` is set and `node_modules` is missing, `wt` runs the lockfile install (`npm ci --prefer-offline --no-audit --no-fund` for npm, `pnpm install --frozen-lockfile --prefer-offline`, `yarn install --immutable`, `bun install --frozen-lockfile`).
- **Real terminal execution:** setup runs in a terminal tab in the new space — live streaming output, interactive prompts work, no modal `exec` timeouts, and herdr-core keeps it running if you close the window. Full output is saved to a log file. If setup fails, no agent starts and the tab lands in an interactive shell with a visible `Setup failed (exit N)` banner and log path above the prompt.
- **Local and remote spaces:** all git/copy/setup commands run on `space.machine`, and `space.new` receives an explicit `machine`.

## Optional per-repo `setup` (large backend scripts)

`~/.config/herdr-app/wt.json` is a personal local file (never committed into repos). Map a repo's **absolute main checkout path** (no `~`) to a command string or `{ "setup": "..." }` (strict JSON — no comments):

```json
{
  "repos": {
    "/home/tim/work/payments-api": { "setup": "./scripts/worktree-setup.sh" }
  }
}
```

`setup` replaces the default dependency install and runs inside the new worktree via `bash -c` (also what `s` runs). Because `setup` comes from your own local config, no trust prompts are needed.

## Install

Copy `mods/wt/` into `~/.config/herdr-app/mods/wt/` and merge `keys.json` entries into your `keys.json` (snippet suggests `ctrl-shift-g` → `mod.open:wt`; merge with consent, or bind `mod.open:wt` in `tmux-prefix` — author uses `Ctrl+B w`).

Verify with `herdr-app check mods/wt` (must print `check passed`, no warnings). Leave `RECIPE.md`, `README.md` and `preview.png` out of `mods/wt/`.

## Notes

- `d` delegates removal to Herdr's shipped `worktree` dialog: the branch survives and external resources (containers, databases) started by custom scripts are not torn down by `wt`.
- Windows checkout paths list/open/remove/prune and create checkouts, but skip `.env` copy and the `bash` setup runner.
