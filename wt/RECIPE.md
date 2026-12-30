# Worktree hub

A keyboard-first dialog over the git worktrees of the repository you are
looking at. It lists every checkout — the main one first, then the most
recently committed — marks which ones a space already shows and which records
are stale, and puts new, remove and prune one keystroke away. Creating and
removing run through Herdr's own worktree dialogs, so their branch checks and
dirty/unpushed/lock warnings are the same ones you get from the menu.

![Worktree hub](preview.png)

## What you see

A centered dialog, 560 × 440 px (`mod.json` declares it as a `dialog`
overlay), popover background, 16 px padding, in three bands top to bottom:

- **Header.** Left: "Worktrees of *repo*", semibold, theme foreground, 13 px.
  Right: a count — "*n* checkout*s* · *p* prunable" — dim, 11 px. While the
  list loads, the body is a single muted "…".
- **Row list**, scrollable, 44 px per row, 10 px side padding, 7 px radius.
  Two lines per row: the branch name (foreground, truncated to fit) with
  inline badges — "main checkout" (dim), "open" (accent; a space already
  shows this checkout), "prunable" (blocked color; the folder is gone),
  "locked" or "locked: *reason*" (muted) — and under it the checkout's path
  with your home folded to `~`, dim, 11.5 px, truncated. The selected row
  carries the selected background; the others take the hover background under
  the pointer; every row shows the pointer cursor. An empty repo reads "No
  checkouts.". Outside git the body is one muted line: "*path* is not in a
  git repository.", or "No focused pane — focus one inside a repository
  first." A failed git call shows its message in the blocked color.
- **Footer**, right-aligned, dim, 11 px. At rest it lists the keys:
  "↑↓ jk choose · ↵ open · n new · d remove · p prune · esc close". While a
  prune runs it becomes a spinning braille cursor (⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏) and
  "pruning…".

## How it behaves

The mod takes no props: it opens with `mod.open {name: "wt"}` — from a key
binding, the command palette, or an agent — and finds its own subject. At
init it reads the focused pane's space and folder (`focused()`), resolves
which machine that space lives on, and on a remote machine fetches that
machine's `$HOME` (`sh -c 'printf %s "$HOME"'`, falling back to
`powershell.exe -NoProfile -Command "[Console]::Write($HOME)"`) so paths can
fold to `~`. It then asks git for the repo's main checkout and every linked
worktree, sorts main first and the rest by last commit, and renders. The
keyboard stays on the dialog from the first frame (`focus_handle()` in
`init`).

Keys, all handled inside the dialog — the root swallows every key
(`stop_propagation`):

- **esc** or **q** — close.
- **↓ / j**, **↑ / k** — move the selection, wrapping at both ends.
- **↵**, or a click on a row — open the selected checkout. If a space already
  shows it, select that space; otherwise open a new space in the checkout's
  folder. The hub closes first. A prunable row cannot be opened; ↵ on it
  prunes instead.
- **n** — open the shipped `worktree` mod's new-worktree dialog (440 × 260),
  aimed at the focused space (or the focused folder when no space is known).
- **d** — open the shipped worktree mod's remove dialog for the selected
  checkout, passing its space when one shows it. The main checkout and
  prunable rows are refused with an inline message instead of a dialog.
- **p** — run `git worktree prune` (60 s timeout) with the spinner showing,
  then re-read the list; stale records — folders deleted outside Herdr —
  disappear and the selection clamps to the last row.

What moves: the selection, the spinner, and the list itself (a prune
re-sorts). The hub never edits a worktree itself — creation, removal and
their safety checks all happen in Herdr's own dialogs, opened the way the
menu mod opens them.

## Built from

- `mods/wt/main.js` (a `View` subclass, 270 lines) and `mods/wt/mod.json`
  (`place: "none"`, `title: "Worktrees"`, overlay `kind: "dialog"`,
  560 × 440).
- Imports: `View`, `div` from `gpui-kit`; `v_flex`, `h_flex`, `Scrollbar`
  from `gpui-base`; `run`, `props`, `closeOverlay`, `openOverlay`, `theme`,
  `spaces`, `panes`, `exec`, `home`, `focused` from `herdr`. No props at all.
- App commands: `space.select {id}`, `space.new {folder, machine}`,
  `closeOverlay`, and
  `openOverlay {mod: "worktree", kind: "dialog", width: 440, height: 260,
  props}` — the same call the menu mod makes — with props
  `{space | folder, machine, action: "new" | "remove"}` (remove adds `{space}`
  when the checkout's space is known).
- Programs run, all on the machine hosting the focused space:
  `git rev-parse --show-toplevel`,
  `git rev-parse --path-format=absolute --git-common-dir`,
  `git worktree list --porcelain`,
  `git for-each-ref --format=%(refname:short)%09%(committerdate:unix) refs/heads`,
  `git worktree prune`; plus `sh` / `powershell.exe` for a remote `$HOME`.
  No network. No files written. Nothing read outside git's own output.
- Shipped mods used: `worktree` (its dialogs only). No other mod, no assets,
  no art — every color comes from `theme()`.

## Watch out

- `mod.open` takes no props, so the mod must find its own repo. A fresh build
  that waits for props sits empty forever.
- Prunable records are deliberately kept — Herdr's own lists hide them —
  because that is what makes "prune" reachable. A build that filters them out
  loses the hub's point. Rows keep `prunable`, `locked`, `detached` flags
  from the porcelain output.
- The main checkout is the checkout whose `--git-common-dir` ends in `/.git`
  (strip it to get the main path); a bare repo hidden beside its worktrees
  (`<project>/.bare`) has no `/.git` suffix, and the repo is named after the
  parent folder. `linked` is true when the folder is not the main checkout.
- Sorting uses `for-each-ref` commit dates; detached or branchless rows get
  date 0 and sort last. Main is always first regardless.
- Backslashes: Windows paths are normalized (`\` → `/`) before comparing,
  space-matching and folding to `~`. A space "shows" a checkout when its
  first terminal's live folder is inside it and not inside any deeper
  checkout of the same repo (deepest wins).
- `d` on the main checkout or a prunable row shows an inline error, never a
  dialog — the dialogs would refuse it anyway; the hub says so faster.
- The hub closes before opening any dialog (one dialog at a time), and those
  dialogs get 440 × 260 — the menu mod's size for those actions.
- Needs a git from 2021 onward (2.31+) for
  `rev-parse --path-format=absolute`; older gits land in the error path with
  git's own message. Tested on git 2.56.
- On a remote machine, if neither `sh` nor `powershell.exe` can report
  `$HOME`, the mod shows "Could not find the remote home folder." rather
  than guessing.

## Done when

- `herdr-app check mods/wt` passes.
- With a pane focused inside a git repo, `mod.open:wt` (or your bound key)
  lists that repo's checkouts: main first, then by most recent commit; a
  checkout a space shows carries the accent "open" badge; a deleted folder's
  record shows "prunable".
- ↵ on an unopened checkout opens it as a space; ↵ on an open one jumps to
  its space; the hub closes either way.
- n opens the new-worktree dialog; a worktree created there appears in the
  hub the next time it is opened.
- d on a linked worktree opens the remove dialog; confirming closes its space
  and removes the checkout (the branch survives). d on the main checkout or a
  prunable row shows the refusal inline.
- p drops every prunable record and re-sorts the list.
- Outside a repo the body reads "… is not in a git repository." in the muted
  color, and esc/q closes from every state.
