# Jump

A fast Telescope-style switcher for everything in Herdr: spaces, git
worktrees, tabs, agents and the programs, branches, folders and machines
they live on. The prompt is at the top, results are one flat filtered list,
and a preview pane shows context plus a text snapshot of the terminal.

![Jump](preview.png)

## What you see

A popup over the layout (`mod.json`: `kind: "popup"`, `at: "top"`,
`offset: 28`, `width: 0.92`, `height: 0.86`, `frame: "none"`). The mod paints
its own rounded 12 px panel, sized from `window.viewport_size()` (92% × 86%,
clamped to 760×460 … 1600×1100; 1120×700 when no window is readable). The
panel is returned inside a centering wrapper
(`h_flex().size_full().justify_center().items_start()`) so the `panelSize()`
cap stays centered on ultrawide displays instead of stretching to 92% of
a 3000+ px monitor or leaving an off-center box inside Herdr's frame.

**Surface styling**: one unified `t.background` surface (theme terminal/card
background) across prompt bar, list, preview and footer — separated only by
1 px `t.border` hairlines. Elevation comes from `shadow_2xl()` (drop shadow),
not a bright border (`t.border` outer 1 px border, never `t.input`). Avoid
mixing `t.popover` list with `t.background` preview and `t.chrome` footer
(it looks jumbled) and avoid `t.raised`/`t.input` boxes (light gray reads
heavy on a large popup).

- **Prompt bar**, 52 px at the top (`px(14).gap(10)`): 16 px search icon from
  `mods/workspace-chrome/search.svg` in `t.muted`, a clean inline single-line
  text input (`Jump to space, worktree, tab or agent…`, `14 px`, directly on
  `t.background` with no inner input box), and on the right a
  `results / total` count when searching (`total` is all destinations in
  Spaces mode; agents only in Agents mode) plus a segmented **Spaces / Agents
  switch** (`viewSwitchEl`, thin `border_1().border_color(t.border)` outline
  track with no fill, active segment `bg(t.selected)`):
  `Spaces N` (space count) and `Agents M` (agent count). Clicking a segment
  switches mode without moving focus out of the input (mouse-down and click
  stop propagation). A 6 px `t.blocked` dot appears on `Agents` whenever any
  agent has `status === "blocked"` (`needs you`), with a tooltip naming how
  many need you.
- **Body**: the left column holds the scrollable result list and its footer;
  the preview pane fills the right column (42% of the panel width,
  320–700 px). The preview runs the full body height down to the panel's
  bottom edge. Rows are 30 px; section headers (`headerRowEl`) are uniformly
  `HEAD_H + 10` (36 px) tall and bottom-aligned with `pb(7)` so every section
  label (`Pinned`, `Recent`, `Spaces`, agent sections) has ~18 px of
  breathing room above it (including `Pinned` under the prompt hairline) and
  ~7 px below it, without adding divider lines. Machine dividers get `mt(8)`
  above their bottom hairline only when the previous row is not another
  header (`m.rows[i - 1].rowType !== "header"`) so the first machine header
  under `Spaces` keeps the same tight 7 px bottom spacing as `Pinned`. Selected row background with
  an accent left border (2 px), no selection bar on headers. Unselected `rowShell` left accent border is `t.background` so it
  blends invisibly into the unified surface (only the selected row shows the
  `t.accent` 2 px bar). Preview pane explicitly sets `bg(t.background)` and a
  left `t.border` hairline. Non-tree destination rows (search, Pinned, Recent) place the
  breadcrumb/path `sub` directly after the label (label `flex_none`
  max-w 60% at 13 px, then `sub` `flex_1` at 11.5 px in `t.muted`), and show
  a remote machine chip (`server.svg` + machine name in accent on
  `t.raised` via `machineChip`) on the right whenever `d.s.machine` is set
  (machine omitted from `sub` then so it isn't printed twice). Tree rows
  (`tree: true`) render `depth` thin vertical indent-guide hairlines before
  the row content: each guide is a `w(10)` column holding a 1 px `h_full()`
  bar colored `${t.foreground}24` (14% alpha of theme foreground, `#rrggbbaa`
  format), and `#jump-list` uses `gap(0)` so adjacent bars meet seamlessly.
  Alpha of foreground blends *lighter* on dark `t.background`, `t.hover` and
  `t.selected` alike — never use a solid raised/border token (`t.raised` is
  lighter than `t.background` but darker than `t.hover`/`t.selected`, so solid
  bars turn into dark trenches on hovered/selected rows). Bars use exact row
  height (no overhang into neighbor rows, so adjacent row backgrounds never
  overdraw bar ends). No `├─`/`└─` text connectors are used. Tree
  rows keep label, optional text-only `main`/`worktree` role label (no pill
  background) and right-side `sub` only on agents (program name). Repo group
  rows and space rows (when they have tabs) fold their children.
- **Footer**, 34 px under the left column only (`bg(t.background)` with a top
  `t.border` hairline): `↑↓ move · ↵ jump` (`↵ focus`
  in Agents mode) `· ⇥ agents` (`⇥ spaces` in Agents mode) `· ^r rename` (`^r
  rename tab` in Agents mode) `· ^p pin · ^d close tab · esc close`, plus
  `←→ fold` in Spaces browse (`!inAgents && !m.query`) and `1–9 pinned` in
  Spaces browse when pins exist. Feedback notes replace the hints briefly: `Pinned · 1`,
  `Unpinned`, `Closed tab`, pin errors, store write errors.

The picker has two modes (`this.viewMode`, `"spaces"` or `"agents"`). It always
opens in **Spaces** mode (`init` sets `this.viewMode = "spaces"`). `Tab` (with
no ctrl/alt/platform modifier; shift allowed) inside the picker calls
`setViewMode` to toggle modes, and clicking a prompt-bar segment switches to
that mode. Switching keeps the input focused and keeps the current query
(filtering the new mode's items), clears `selKey`/`pendingSelectKey`, selects
the top row in Agents mode (`preferTop = true`) and the active destination in
Spaces mode, and refreshes the preview snapshot.

**Spaces mode**, empty prompt, has these sections in order:

1. **Pinned** — resolved pins sorted by slot, each with a digit badge 1–9.
2. **Recent** — up to six resolved recent destinations, newest first,
   excluding anything already pinned; duplicate/unresolved keys are skipped.
3. **Spaces** — the full tree of spaces, tabs and agents; pins/recents are
   shortcuts and do not remove rows from this tree. **When at least one space
   is on a remote machine** (`s.machine` set), machine label/divider headers
   come first: `This computer` (monitor icon) for local spaces, then remote
   machines sorted by name (`server.svg`, name as typed in Herdr). Each is a
   non-selectable `rowType: "header"` row (`machineHeader: true`, 28 px with
   a bottom border) showing the label in semibold, a green `t.ansi2` dot for
   connected remote machines (dim dot plus `needs login` / `unreachable`
   text when `hc machine ls` reports a non-`connected` state), plus
   `N spaces` dim on the right. Machine headers cannot be selected, clicked
   or folded — Up/Down skip them and `←`/`→` do not act on them. Repo groups
   (`repo · N spaces`, folder icon, chevron) and lone spaces sit under their
   machine header. When every space is local, there are no machine headers
   and repo groups / lone spaces sit directly under `Spaces` as before. Repo
   groups start unfolded by default and toggle on Enter or click. Spaces are
   represented by a 9 px colored circle (`spaceDotEl` uses `size(9)` +
   `rounded_full()` in the space's color inside an 18 px centering slot so it
   aligns with other icons), except non-main worktree checkouts which use
   `branch.svg` in the space color. Main checkout spaces add quiet `main`
   text and non-main worktrees add quiet `worktree` text on the right (plain
   11 px text, not a background pill); lone/top-level spaces show just the dot
   and label (no `space` badge, no trailing branch `sub`). Every space's tabs
   are nested under it (terminal icon, tab label, status), including tabs
   that hold agents; agents nest under their tab with status glyph, label and
   program `sub` when it differs from the label. Hierarchy is shown by the
   vertical guide hairlines plus the tree `depth`. Every space row that has
   tabs shows a chevron in a reserved 12 px slot after the guides (all tree
   destination rows reserve the slot so icons align). Clicking a space chevron folds/unfolds just that space's
   tabs/agents without jumping; clicking elsewhere on a space row still
   jumps. Repo rows toggle on click or Enter. `←` collapses and `→` expands
   the selected repo or space row (browse mode, empty prompt only; on
   shortcut rows `←`/`→` do nothing). Fold state is view-instance state
   (`toggled` map for repos, `foldedSpaces` set for spaces) and resets on
   close.
There are **no action/create rows anywhere** (neither browse nor search):
jump is a pure switcher/dashboard. Creating tabs/spaces uses Herdr directly
(`ctrl-shift-n` → `space.new`, `ctrl-shift-t` → `tab.new`, `ctrl-shift-p` →
`app.palette`).

**Agents mode** (`this.viewMode === "agents"`) is an agent dashboard:

- With an empty prompt, agents (`data.dests` where `d.kind === "agent"`) are
  grouped into non-selectable `rowType: "header"` section headers (arrow keys
  skip them) in Herdr's priority order (`AGENT_RANK = { blocked: 4, done: 3,
  working: 2, idle: 1 }`, same ranking as the shipped `agents` sidebar):
  `Needs you · N` (`blocked`), `Done · N` (`done`), `Working · N`
  (`working`), `Idle · N` (`idle`). Empty sections are omitted. Within a
  section, Herdr-pinned agents (`isAgentPinned(a.agent)`) come first, then
  most recently changed (`a.agent.seq` descending), then label. Pinned
  agents stay **inside** their status sections (no separate `Pinned`
  section) so urgency grouping stays intact and no row keys are duplicated.
- Dashboard rows are normal agent `dest` rows with `agentDash: true` and
  `pinSlot: null`, so `jump()` (`agent.focus`), `^d` close-tab and the live
  terminal preview work unchanged. Unlike Spaces tree rows they render like
  flat rows (`!row.tree` branch): status glyph lead (never a pin box —
  `destRowEl` checks `row.agentDash` first and `pinSlot` is explicitly `null`
  because `resolvedPins` mutates `dest.pinSlot` onto shared `dest` objects),
  label, adjacent `sub` (`space › tab · program` in `t.muted`), remote
  `machineChip`, and on the right a `pin.svg` accent icon (11 px in a 14 px
  slot) when `isAgentPinned` plus time-in-state in a 36 px right-aligned
  `t.dim` slot (`agentDuration(since)`: `<1m`, `Nm`, `Nh`, `Nd` from
  `a.since`). `pollSnapshot` recomputes a 20 s bucket on its existing timer
  and calls `cx.notify()` when it rolls over in Agents mode so durations
  tick without a new timer.
- With a query, Agents mode scores **agent destinations only** (no spaces or
  tabs, no section headers) and sorts by score descending, then
  `AGENT_RANK` descending, then label. Rows also use `agentDash` styling.
- Selecting an agent shows the preview metadata (`working · 4m in state ·
  active`) plus its live 96-line terminal snapshot, so you can triage what
  an agent is doing or blocked on before pressing Enter to focus it.

In Spaces mode, typing switches to a flat search list: every destination (all
spaces, tabs and agents) scored against the query, sorted best-first, with no
section headers or machine grouping (machine headers stay browse-only so
they never push a weaker local match above a stronger remote one; typing
machine name still narrows to it via the `machine` search field). Arrow keys
wrap across all selectable rows, including nested tabs and agents (and never
on header/divider rows). `Enter` on a repo row toggles its fold; on a
space/tab/agent destination jumps and closes. Clicking a row does the same
(except a space row's chevron, which only folds).

## How it behaves

- **Search fields**: for spaces/worktrees — label, space name, breadcrumb
  (`repo › branch`), branch, repo group name, space folder, live pane cwd,
  `~`-folded folder, machine, `space`/`worktree space`, `main checkout`.
  For tabs — label (`1 · fish` for unnamed numeric tabs, the tab name for
  named tabs), tab name, running program/mod, breadcrumb, space name,
  branch, folders, machine. For agents — cleaned title, raw title, program,
  app, tab name, location breadcrumb, space fields, machine, status and its
  word (`working`, `needs you`, `finished`, `idle`). Multi-word queries match
  tokens independently across fields.
- **Scoring**: exact match 1000, prefix match `820 - length`, substring
  (`560 + boundary bonus - position penalty - length`) or a fuzzy
  subsequence score with adjacency bonuses and gap/leading penalties (drops
  below 10). Field weights: label 2.2, space/tab name 1.9, program 1.6–1.7,
  branch/crumb 1.4–1.5, group/space 1.3–1.4, folders 0.9–1.0, machine 0.8,
  status/markers 0.7–0.8. Search boosts pinned +260, recent +40, active +20.
  Ties sort by label.
- **Selection**: tracked by unique row key (`selKey`) rather than a
  bare index, so async store/repo/machine loads and changing rows preserve
  the selection. Shortcut rows use `pin:<slot>:<dest key>` and
  `recent:<dest key>`, distinct from the destination key in the Spaces tree
  and flat search; tree rows suppress the pin badge. On open it prefers the
  exact focused agent/tab, then the active space row. Typing selects the top
  result (`preferTop`); clearing returns to the active destination. Changing
  query clears `selKey`.
- **Pins**: `ctrl+p` is mode-dependent. In **Spaces mode** it toggles the
  selected destination's **jump slot pin** in `jump.json`: new pins take the
  lowest free slot 1–9; existing pins keep their slot; unpin frees it. A
  single digit `1`–`9` typed while the prompt is empty (Spaces mode only —
  the `change` handler checks `this.viewMode !== "agents"`) immediately jumps
  to that slot if the pin resolves; otherwise it filters as normal text. In
  **Agents mode**, `ctrl+p` toggles **Herdr's native agent pin** via
  `run("terminal.pin", { terminal: a.address, pinned: want })` (same pin as
  the `agents` sidebar, synced across Herdr clients, never written to
  `jump.json`) and shows an `Agent pinned` / `Agent unpinned` note. Digits
  `1`–`9` always type into the agent filter in Agents mode (no slot-jump).
  `isAgentPinned(a)` consults `pendingAgentPins` (map of `address → want`)
  first so rapid `^p` presses and sorting use the intended state immediately
  while core echoes `a.pinned`; once `Boolean(a.pinned) === want` the pending
  entry is deleted. Pins and recents persist in
  `~/.config/herdr-app/jump.json` (`appHome()/jump.json`), schema:
  `{"pins":[{"slot":1,"key":"space:<id>","kind":"space","label":"..."}],"recents":["space:<id>", ...]}`.
  Dest keys are `space:<space id>`, `tab:<tab id>`, `agent:<agent address>`.
  Loading keeps the first valid pin per slot and per key, validates integer
  slots 1–9 and string keys, and normalizes recents to unique strings capped
  at the 12-entry history.
- **Recents**: jumping records the destination key at the front, de-dupes
  and keeps the latest 12; browse shows the first six that resolve and are
  not pinned. Recents/pins for closed
  destinations simply stay hidden; stale entries remain in the file.
- **Jumping**: awaits the store write before closing (so the recent write is
  not cancelled with the overlay), then runs `space.select {id}`,
  `tab.select {id}` or `agent.focus {terminal}`.
- **Inline rename**: `ctrl+r` renames **inline in the open picker** — jump
  never closes for a rename. `renameSelected` sets
  `this.renaming = { key, kind: "space" | "tab", id, start }`: `space` rows
  edit the space (`s.name` / `space.rename`), `tab` rows edit the tab
  (`tab.name` / `tab.rename`), and `agent` rows edit the tab containing the
  agent (`dest.agent.tab`; footer says `^r rename tab` in Agents mode).
  Repo/header rows show a note instead. `destRowEl` swaps that row's label
  for `renameInputEl` — a 24 px accent-bordered `Input.new(this.renameInput)`
  box whose mouse-down and click stop propagation so cursor clicks don't
  activate the row. Pre-fill keeps the **current name with the cursor at the
  end, nothing selected** (`set_selected_range({ start: len, end: len })`
  after `set_value` and `focus`), so typing appends rather than deleting the
  existing name.
  - **Save**: `Enter` (`renameInput.on("submit")`) or `Tab` (`key()` calls
    `commitRename`) runs `space.rename` / `tab.rename` with `{ id, name }`
    (trimmed). Unchanged text (`value === start`) runs nothing. Empty string
    passes `name: ""`, which Herdr resets to its default (folder-based space
    name / tab number). Picker stays open, `selKey` keeps the row selected
    (id-based keys don't change on rename), footer shows a brief
    `Renamed to …` / `Reset to default name` note (cleared by next move), and
    focus returns to the prompt input via `refocusPrompt`
    (`cx.timer.after(16, ...)`).
  - **Cancel without closing**: `ctrl+r` again cancels (`cancelRename`,
    clears `renaming` and refocuses prompt). Clicking outside the inline
    input blurs it; the `blur` handler clears `renaming`, records
    `renameBlurAt` and calls `cx.notify()` without moving focus, and row
    `onActivate` ignores clicks for 150 ms after `renameBlurAt` so the click
    that dismissed the editor never jumps.
  - **Escape caveat**: Herdr closes `popup` overlays on `Escape` at host
    level regardless of `cx.stop_propagation()` in bubble `on_key_down`
    (same reason main search Escape closes immediately), so `Escape` while
    inline renaming still closes the picker — use `^r` to cancel and stay in
    the picker. While `this.renaming` is set the footer switches to
    `↵ save · ^r cancel · Renaming space/tab` plus `Tab saves · Empty resets
    · Esc closes picker`.
- **Close tab**: `ctrl+d` on a tab or agent row runs
  `tab.close {id, confirmed: true}` and keeps the picker open; focus is
  returned to the prompt after 150 ms. On any other row it shows a note
  instead. The list updates live as the tab disappears.
- **Preview**: metadata for the selected row — repo name/count/checkouts and
  machine on repo rows, space/worktree/tab/agent fields
  (with `Machine` showing the machine name or `This computer`), space
  tabs/agents lists, terminal address, folder, branch, panes. Machine
  headers are never selected, so they have no preview state. Below a divider
  it shows terminal text: `terminalRows(terminal, start, 96)` from the end
  of retained history (clamped to the API's 128-row limit), stripping CSI
  escapes and rendering up to `SNAP_LINES` (96) lines in the theme font.
  The snapshot container is `flex_1` with `justify_end()` so the newest
  lines sit at the bottom and fill the preview down to the bottom padding;
  if no attached view returns rows, `hc read <terminal> --lines 96` runs
  asynchronously.
  Snapshots refresh on selection changes and live every 300 ms while the
  picker is open (a `cx.timer.every` poll; attached-view reads are
  synchronous and only trigger a re-render when lines change, otherwise the
  `hc read` fallback is throttled to once per 700 ms with one read in
  flight). For spaces it picks the active tab's focused/first terminal; for
  tabs the focused or first terminal; for agents the agent address. There is
  no live terminal embed.
- **`Tab` switches `Spaces ↔ Agents`** in `key()` before other handling
  (`k === "tab" && !m.control && !m.alt && !m.platform`); calls
  `cx.stop_propagation()` so focus never leaves the prompt input. `←`/`→`
  folding is guarded by `this.viewMode !== "agents"`.
- **Escape** closes immediately (also the app's default overlay behavior);
  the footer always says `esc close`. That matches Telescope rather than
  trying a clear-then-close two-stage escape. Arrow keys are the navigation
  keys; `j`/`k` type into the filter like any other letter.

## Built from

- `mods/jump/main.js` (~1550 lines, a `View` subclass), `mods/jump/mod.json`
  and `keys.json` (`global.ctrl-shift-k` → `mod.open:jump`).
- Imports: `View`, `div`, `svg` from `gpui-kit`; `v_flex`, `h_flex`,
  `InputState`, `Input`, `ScrollHandle` from `gpui-base`; `spaces`, `panes`,
  `agents`, `run`, `props`, `closeOverlay`, `readTextFile`, `writeTextFile`,
  `appHome`, `home`, `exec`, `hc`, `checking`, `theme`, `settings`, `shared`,
  `setShared`, `terminalRows` from `herdr`. Uses the global
  `window.viewport_size()` with a check-mode fallback.
- Repo/worktree grouping: for each space, read its first pane cwd (falling
  back to `space.folder`), normalize backslashes, run
  `git rev-parse --path-format=absolute --git-common-dir --show-toplevel`
  with `cwd` and `{on: space.machine, timeout: 8_000}`. Treat the first two
  non-empty lines as common dir and top. If the common dir ends in `/.git`,
  strip those 5 chars; otherwise it is a bare repo path (typically
  `<project>/.bare`). Repo name is the last path segment, or its parent for
  `.bare`. Group key is `${machine}::${main}` so same-named repos on
  different machines stay separate; the main checkout is the member whose
  top equals the common path. Reload signature includes space id, folder,
  live pane cwd and branch.
- Terminal snapshots: `terminalRows`/`hc read`, as above.
- Storage: `readTextFile(appHome() + "/jump.json")` in `init`;
  `writeTextFile(path, text, old)` for saves, retried up to 3 times on a
  stale read and serialized through one promise queue so rapid pin toggles
  land in order. `jump` awaits that write before closing. Nothing else is
  read or written.
- Shared state/assets: `shared("space.colors")`/`setShared` keep the same
  per-space colors as the sidebar and picker; `theme()` for colors;
  `settings().font_family` for the snapshot; shipped `mods/workspace-chrome`
  SVGs (`search.svg`, `branch.svg`, `terminal.svg`, `folder.svg`,
  `monitor.svg`, `server.svg`, `pin.svg`, `chevron-down.svg`,
  `chevron-right.svg`).
- App commands: `space.select`, `tab.select`, `agent.focus`, `tab.close`,
  `space.rename`, `tab.rename`, `terminal.pin`, plus overlay open/close.
  Programs: `git rev-parse`, `hc machine ls --json`, `hc read`.
- Disclosure: no network. Runs only the git and `hc` commands listed above;
  reads/writes only `~/.config/herdr-app/jump.json`; references the shipped
  `workspace-chrome` SVG icons and shared `space.colors`. No other mods,
  files or art.

## Watch out

- The input's `change` event fires once with an empty value on open. Guard
  `if (val === this.query) return` before resetting selection or the initial
  active-row choice is lost and the first repo row takes over.
- The root key handler and the text input share the keyboard: while the
  prompt is focused, typing goes to `InputState`, while ↑/↓, Escape and
  ctrl shortcuts are caught on the panel's `on_key_down` path (the input
  itself was observed to consume Escape, so the footer says close).
- A single digit is only a pin shortcut while the prompt was empty. Use the
  previous query value to decide, and suppress `change` while clearing the
  input before jumping; otherwise the next keystroke can re-enter the digit.
- Persist and `close()` cannot run back-to-back in one task: closing the
  popup cancels its tasks. Await the save (which retries on expected-content
  conflicts) and then close and issue the app command.
- Selection is keyed, not indexed. Async `loadStore`, repo and machine
  reads can re-order rows; `pendingSelectKey` holds an explicit target
  through a mutation (pin toggle, repo/space fold), while `selKey` holds the
  user's row across data refreshes. Row keys must be unique across every
  visible section: the same destination appears in Pinned/Recent and the
  Spaces tree, so shortcut rows use `pin:`/`recent:` prefixes (pins show
  their slot there only; tree rows pass `pinSlot: null`). Reusing the bare
  destination key makes `findIndex` resolve to the first duplicate and Down
  bounces between rows after wrapping past the bottom.
- Repo groups and spaces default to unfolded (`isExpanded` returns true
  unless toggled; `isSpaceExpanded` is `!foldedSpaces.has(s.id)`). Repo
  groups count all members (`g.spaces.length`); pins/recents are shortcuts
  and never hide rows from the Spaces tree. `setGroupExpanded` and
  `setSpaceExpanded` set `pendingSelectKey` to `repo:<g.key>` or
  `space:<id>` and `reveal = true` so folding keeps focus on the parent row
  rather than a vanished child. Machine headers are `rowType: "header"` with
  `machineHeader: true` and a unique `header:machine:…` key, so `model()`'s
  `rowType !== "header"` filter excludes them from `selectable` and they
  never receive selection, Enter, click or `←`/`→`. `machineRecords` holds
  `hc machine ls --json` records keyed by `name` (non-temporary) for the
  status dot/label (no `this.machines` action list exists). `←`/`→` are
  handled in `key()` only when
  `this.query` is empty, so they never steal cursor movement in a filter.
  Tree rows carry `depth`, `tree: true`, `hasKids`, `folded`, `badge`
  (`"main"`/`"worktree"` or `null`) and `sub` (agent program only).
  `rowShell` uses fixed `px(10)` and prepends `depth` guide elements
  (`h_flex().w(10).h_full().flex_none().items_start().justify_center().child(
  div().w(1).h_full().bg(`${t.foreground}24`))`) via `.children(guides)` so
  child `.child(...)` calls append after the guides; flat rows have `tree`
  unset and get zero guide slots. `#jump-list` has `gap(0)` (not `gap(2)`)
  because 2 px list gaps slice continuous guide hairlines between rows. `addSpace(s,
  depth)` and `addRepoGroup(g, depth)` pass depth down without building
  connector strings. Keep `previewPane` helpers (`meta`, `statusLine`, `title`,
  `dim`, `section`, `listLine`) declared at the top of `previewPane` outside
  `else if (dest)` — a branch calling a block-scoped helper throws only when
  that row type is selected (`This view cannot be rendered`), which
  `herdr-app check` cannot catch.
- `--path-format=absolute` needs git 2.31+. A bare repo's common dir does
  not end in `/.git`, so do not require that suffix; only strip it when
  present. Normalize Windows backslashes before comparisons and `~`
  folding. A failed/unreachable remote git read just leaves that space
  standalone.
- Never move focus synchronously inside `on_key_down` for the same chord
  (`ctrl+r`): changing focus mid-key-dispatch lets the keystroke be typed
  into the newly focused input or re-enters handlers. `refocusPrompt` defers
  `this.input.focus()` with `cx.timer.after(16, ...)` after `renaming` is
  cleared, and `key()` handles `ctrl+r` in one place with a 150 ms
  `renameToggleAt` debounce before the `this.renaming` guard.
- `terminalRows` returns null without an attached view and reads are not
  subscribed to output; fall back to `hc read` and poll with a timer
  (`cx.timer.every(300, …)`, guarded by `checking()` so check mode has no
  stranded timer). Only notify when the cleaned lines changed. Reading 96
  rows (<=128) fills the full-height bottom-anchored preview; never request
  more than 128.
- The panel is drawn inside `frame: "none"`; use `window.viewport_size()`
  (with try/catch for check mode, `panelSize()`) for the inner panel `w/h`
  inside the centering `size_full()` wrapper rather than `size_full()` on
  the panel itself — `size_full()` inside Herdr's `0.92` box fills the whole
  92% container (huge on ultrawide) and native Herdr `frame` adds its own
  ~10 px inner chrome ring. Keep one unified `t.background` surface inside,
  `t.border` 1 px outer border and `shadow_2xl()` for elevation.
- Parser/UI labels: unnamed worktrees show branch or folder basename;
  unnamed numeric tabs show `<n> · <program>` so multiple tabs are
  distinguishable; main checkout gets `main checkout` in fields/preview.
- Checking mode reports no warnings: the 300 ms focus timer is only scheduled
  outside `checking()`, and the ctrl+d refocus timer is only armed from a key
  handler.
