# herdr-mods

Mods for the [Herdr](https://herdr.dev) desktop app, published to the
[Herdr gallery](https://herdr.dev/gallery/?type=mods). One repo can hold
several; each mod is one folder, laid out like `~/.config/herdr-app` itself:
`mods/<name>/` with the mod's files, a `RECIPE.md` brief another agent can
build from, a `preview.png`, and a `keys.json` snippet where the mod wants a
key of its own.

| Mod | What it does |
| --- | --- |
| [`better-picker`](better-picker/) | Telescope-style switcher and agent dashboard — Spaces tree and priority-sorted Agents view (`Tab`), fuzzy search, per-host New space actions, persistent pins on `1`–`9` slots plus Herdr native agent pins (`Ctrl+P`), inline rename and a live text preview. |
| [`wt`](wt/) | Worktree hub — list, open and create git worktrees (`n` shell worktree, `a` worktree + agent), with `.env`/`.worktreeinclude` seeding and setup running before the agent starts; re-run setup (`s`), remove via Herdr's dialog (`d`) and prune (`p`). |

## Better Picker previews

![Better Picker — Spaces switcher and agent triage](better-picker/preview.png)

![Better Picker — Agents dashboard](better-picker/preview-agents.png)

## Worktree hub preview

![Worktree hub — list, create form and setup terminal](wt/preview.png)

To install one, read its `RECIPE.md` and every file first, copy
`mods/<name>/` into `~/.config/herdr-app/mods/`, merge the `keys.json`
snippet into yours (ask before replacing a key you already use), and leave
the recipe and preview out. `herdr-app check mods/<name>` verifies it. Mods
aren't reviewed by Herdr — your agent reads every file before it adds one.

Repo topic: `herdr-mod`. Each mod shows up at
`herdr.dev/mods/<owner>/<repo>--<folder>` within the hour of pushing.

Working on a mod (including the mirror between this repo and the author's
`~/.dotfiles` stow setup)? Read [`AGENTS.md`](AGENTS.md) first.
