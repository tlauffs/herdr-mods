# Better Picker

An improved `Ctrl+Shift+K` popup to jump between spaces, worktrees, tabs and agents in [Herdr](https://herdr.dev) — plus an agent triage dashboard with a live text preview.

![Better Picker — Spaces switcher](preview.png)

## Why

Herdr's default switcher gets you to a space or tab, but when you are juggling several worktrees and coding agents (Pi, OpenCode, Claude Code, …) across local and remote machines, what you usually want to know is: **which agent needs me right now, and what is it stuck on?**

Better Picker has two views under one key:

- **Spaces** — a tree of spaces, git worktrees (`main` / `worktree` badges), tabs and nested agents grouped by repo, with `1–9` pin slots, recents, remote machine dividers, foldable groups and an **Actions** section for creating a new space on any host.
- **Agents** — a triage view sorted by Herdr's real agent statuses (`Needs you` → `Working` → `Done` → `Idle`), with native Herdr agent pins, time-in-state and machine chips for remote agents.

The preview pane on the right shows metadata plus a live-updating terminal text snapshot so you can read what an agent is doing or which permission prompt it is waiting on *before* jumping over.

![Better Picker — Agents dashboard](preview-agents.png)

## Binds inside the picker

- `↑` `↓` — move and wrap (headers and machine labels are skipped)
- `Enter` — jump and close; fold on a repo group; on an Actions row create a space on that host and close
- `Tab` — switch Spaces ↔ Agents (keeps prompt focus and your filter text)
- `←` `→` — fold / unfold a repo group or space row
- `1`–`9` — on an empty prompt in Spaces view, jump straight to that pinned slot
- `Ctrl+P` — pin: persistent `1–9` slot pins in Spaces (closing/deleting a pinned target removes its pin and frees its slot), Herdr's native agent pins in Agents (same pins as Herdr's sidebar)
- `Ctrl+R` — rename space or tab inline without closing (cursor starts at end of current name; `Enter`/`Tab` saves, `Ctrl+R` again cancels)
- `Ctrl+D` — close the selected tab and stay in the picker
- Typing — fuzzy multi-field filter across names, branches, folders, programs, machines and status words (`needs you`, etc.)

## Creating a space on any host

- Open the picker in **Spaces** view: the **Actions** section at the bottom lists **New space** (`This computer`) plus **New space on `<host>`** for every known non-temporary machine — including hosts that don't have any open spaces yet. Select one and press `Enter` (or click it): the picker closes and Herdr creates and focuses the new space on that host with its default shell.
- **Quick filter**: type `new <host>` (for example `new hetzner` or `new local`) — action rows join search results only when your query includes `new`, `create`, `add` or `+…`, so ordinary `space` or host searches stay clean. The `results / total` counter always counts destinations only.
- **Machine headers**: when remote spaces exist, each connected machine divider (`This computer` and remote hosts) also has a small `+` button on the right that creates a space on that host straight away.
- Creation calls Herdr's `space.new { machine }` explicitly for the chosen machine (`""` for This computer), so a space for a remote host never lands on your focused machine by accident. Start folder follows Herdr's default (focused terminal's folder when on the same machine, otherwise that machine's home).

## Install

**With your agent** — paste this prompt:

```text
Read ~/.config/herdr-app/AGENTS.md, then add this mod: https://github.com/tlauffs/herdr-mods/tree/main/better-picker
```

**Manual**

1. Copy `mods/better-picker/` into `~/.config/herdr-app/mods/better-picker/`.
2. Merge `keys.json` into `~/.config/herdr-app/keys.json` (asks Herdr to bind `ctrl-shift-k` → `mod.open:better-picker`; note Herdr's default `ctrl-shift-k` opens the built-in `picker`, so change the key in `keys.json` first if you want to keep both).
3. Run `herdr-app check ~/.config/herdr-app/mods/better-picker` (should pass with no warnings). Herdr reloads mods and keys live.

Want a different key or a tmux-prefix style leader binding? Point any `keys.json` entry at `mod.open:better-picker`.

You can also open it from scripts or other mods straight into a view:

```js
openOverlay({ mod: "better-picker", kind: "popup", props: { mode: "agents" } });
// optional props.select picks an initial row key, e.g. "space:<id>" or "agent:<address>"
```

## What it runs and writes

Not reviewed by Herdr. Full brief is in [`RECIPE.md`](RECIPE.md). In short:

- Runs `git rev-parse --path-format=absolute --git-common-dir --show-toplevel` per space (locally and on a space's machine, 8s timeout) to detect repo groups and worktrees. Requires git 2.31+; spaces where git is unavailable simply appear as ungrouped spaces. Needs no git to jump.
- Calls `hc machine ls --json` for machine connection state and `hc read` as a fallback when `terminalRows()` has no attached view.
- Runs Herdr's `space.new { machine }` command only when you activate a New space action row or click a machine header `+` button.
- Writes `jump.json` in Herdr's app home (`~/.config/herdr-app/jump.json`) for slot pins and recents (store filename kept from the project's original `jump` working title).
- Uses Herdr's shared `space.colors` key (same palette as the sidebar and shipped `picker`) and the shipped `workspace-chrome` SVG icons. No network access, no bundled dependencies.
