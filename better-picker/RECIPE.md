# Better Picker

A Telescope-style fuzzy switcher and agent dashboard for Herdr: jump between spaces, worktrees and tabs or switch to an Agents view on Tab, with 1–9 quick jump pins, per-host New space actions, live terminal preview and inline rename.

![Better Picker](preview.png)

## What you see

- **Window**: a popup at the top of the layout, 28 px below its top edge,
  sized 92% × 86% of the viewport. The mod draws its own 12 px rounded panel
  (`frame: "none"`) whose width and height are the viewport's 92% × 86%
  clamped to 760×460 … 1600×1100 (fallback 1120×700 when viewport size cannot
  be read), horizontally centered. One unified theme `background` surface
  (the terminal/card background color) covers prompt bar, list, preview and
  footer; regions are separated only by 1 px theme `border` hairlines.
  Elevation comes from a large drop shadow (`shadow_2xl`), with a subtle 1 px
  `border` outer outline — never a bright `input` border or mixed
  `popover`/`chrome` panels.
- **Prompt bar** (52 px, 14 px horizontal padding): a 16 px search icon from
  `mods/workspace-chrome/search.svg` in `muted` color, a clean inline text
  input (`Jump to space, worktree, tab or agent…`, 14 px, no inner box), and
  on the right:
  - when the prompt is non-empty, a dim `results / total` count (`total` is
    all destinations in Spaces mode, agents only in Agents mode; action rows
    never count toward either number);
  - a segmented **Spaces / Agents** switch: two small pills `Spaces N` and
    `Agents M` (N = space count, M = agent count) inside a thin `border`
    outline track, active segment filled with `selected` and semibold. A 6 px
    red `blocked` dot appears on `Agents` when any agent has status `blocked`
    (tooltip: how many need you).
- **Result list and footer** on the left, **preview pane** on the right
  (42% of panel width, clamped to 320–700 px, full body height down to the
  panel's bottom edge, separated by a 1 px `border` left hairline).
  - **Rows**: 30 px tall, no gap between rows. The selected row has `selected`
    background and a 2 px `accent` left bar (unselected rows' left border
    matches the panel surface); hovered rows get `hover` background.
    Section labels are uppercase, 10.5 px semibold in `dim`, uniformly 36 px
    tall, bottom-aligned with 7 px bottom padding so every label (including
    the top `Pinned` label) has ~18 px of breathing room above it and ~7 px
    below it. Machine labels are 28 px tall with a bottom `border` hairline
    and an 8 px top margin only when the previous row is not another header.
  - **Tree rows**: indentation is drawn as `depth` thin vertical guide
    hairlines (10 px per level, each a 1 px full-row-height line in 14%-alpha
    theme foreground `#rrggbbaa`), never text connectors like `├─`. No ASCII
    pipe ladders.
    - Spaces have a small 9 px round dot in their space color inside an 18 px
      icon slot — except non-main worktree checkouts, which show a `branch`
      icon in their space color. Main checkouts show plain `main` text on
      the right and non-main worktrees plain `worktree` text (11 px semibold
      `accent` for `worktree`, `dim` for `main`, no pill background).
      Lone/top-level spaces show only the dot and label.
    - Repo groups show a small chevron, a `folder` icon, bold repo name and
      dim `repo · N spaces` on the right, with a small accent dot when active.
    - Space rows that have tabs show a small chevron (`chevron-down` expanded,
      `chevron-right` folded) in a reserved 12 px slot before their dot/icon
      (all tree rows reserve that slot so icons align vertically).
    - Tabs show a `terminal` icon, label and status glyph on the right; agents
      under tabs show their status glyph on the left, title and program name.
  - **Flat rows** (search results, `Pinned`, `Recent`): lead icon (`1`–`9`
    slot badge on pinned shortcut rows only, space dot/branch, `terminal`
    icon, or agent status glyph), then label (13 px, max 60% width) immediately
    followed by adjacent brighter breadcrumb/path text (11.5 px `muted`),
    then on the right a remote machine chip (`server.svg` + machine name in
    `accent` text on a `raised` pill, shown whenever the destination's space
    is remote — the machine name is omitted from the path text then so it
    isn't printed twice).
  - **Agents dashboard rows** (Agents mode): status glyph lead (never a slot
    badge), label, adjacent `space › tab · program` path, remote machine chip
    if remote, a small accent `pin.svg` icon if the agent is Herdr-pinned, and
    time-in-state right-aligned in a 36 px `dim` slot (`<1m`, `Nm`, `Nh` or
    `Nd`).
  - **New space action rows**: flat row layout with a `plus.svg` (14 px) lead
    in an 18 px slot (`accent` when selected, else `muted`), 13 px label
    (`New space` for local, `New space on <machine>` for remote), optional
    adjacent 11.5 px `muted` sub text (`This computer` for local; empty when a
    remote host is connected, or its non-connected state text such as
    `needs login` when offline), and the remote `server.svg` machine chip on
    the right for remote rows.
  - **Machine header `+` button**: on machine divider headers for connected
    hosts (local `This computer` and connected remote machines), a 20×20
    rounded hover button after `N spaces` with an 11 px `plus.svg` icon and
    tooltip `New space on <label>` (omitted on disconnected remote headers).
  - **Pins on screen**:
    - In Spaces browse with an empty prompt, pinned destinations appear in a
      `Pinned` section at the very top. Each pinned shortcut row leads with a
      18 px rounded square badge showing its slot digit (`1`–`9`, `accent`
      text on `raised` background with a 1 px border) instead of its icon.
      Tree rows and search rows for a pinned destination never repeat that
      badge (search rows get a `+260` score boost instead). When at least one
      pin exists and the prompt is empty in Spaces mode, the footer also
      shows `1–9 pinned` alongside the always-present `^p pin` hint.
    - In Agents view (and Agents search), pinned agents show a small accent
      `pin.svg` icon on the right just before their time-in-state and sort
      first inside their priority section. Pressing `Ctrl+P` flashes an
      `Agent pinned` or `Agent unpinned` note in the footer.
  - **Inline rename row**: the selected row's label is replaced by a 24 px
    tall rounded input box filled with `raised` color and an `accent` 1 px
    border, pre-filled with the current name (cursor at the end, nothing
    selected). Right-side badges/chips stay in place.
- **Preview pane**: metadata in a 14 px semibold title with 10.5 px `dim`
  section labels and 11.5 px label/value rows (`dim` 58 px label column +
  `muted` value), separated from the terminal snapshot by a hairline. Below
  it, up to 96 lines of terminal text render bottom-anchored so the newest
  line sits at the bottom padding, in 10.5 px monospace (`muted` color).
- **Footer** (34 px, under the left column only, top `border` hairline):
  - Normal hints: `↑↓ move`, `↵ jump` (`↵ focus` in Agents mode, `↵ create`
    when a New space action row is selected in Spaces mode), `⇥ agents`
    (`⇥ spaces` in Agents mode), `←→ fold` (Spaces mode with empty prompt
    only), `^r rename` (`^r rename tab` in Agents mode), `^p pin`, `1–9 pinned`
    (Spaces browse only, when pins exist), `^d close tab`, `esc close`.
  - While inline renaming: `↵ save`, `^r cancel`, `Renaming space` or
    `Renaming tab` in `muted`, and right-aligned dim note
    `Tab saves · Empty resets · Esc closes picker`.
  - Brief feedback notes replace hints in `accent` color until the next move
    or mode switch: `Pinned · 1`, `Unpinned`, `Agent pinned`, `Agent unpinned`,
    `Renamed to …`, `Reset to default name`, `Closed tab`, or error notes.

## How it behaves

The picker has two modes, **Spaces** and **Agents**, and opens in Spaces
mode by default (overlay props `mode: "agents"` and optional `select` row key
preselect the view and row when opened programmatically — `select` accepts a
destination key like `"space:<id>"` or an action key like
`"action:new-space:<machine>"`, e.g.
`openOverlay({ mod: "better-picker", kind: "popup", props: { mode: "agents" } })`). `Tab` (with no Ctrl/Alt/Super modifier; Shift
allowed) toggles
between them, as does clicking either switch segment. Switching keeps focus
in the prompt and keeps any typed query (filtering the new mode's items),
selects the top row in Agents mode and the active destination in Spaces
mode, and updates the preview.

### Spaces mode, empty prompt

Sections in order (all optional sections hidden when empty):

1. **Pinned** — resolved slot pins sorted by slot 1–9, each with its digit
   badge. Clicking one or pressing `1`–`9` on an empty prompt jumps straight
   to that destination.
2. **Recent** — up to six resolved recent destinations, newest first,
   excluding anything already pinned or already listed in Recent.
3. **Spaces** — the full tree of spaces, tabs and agents; shortcuts never
   remove destinations from this tree.
   - **Machine labels** appear only when at least one space is remote
     (`s.machine` non-null): `This computer` with a `monitor` icon first,
     then remote machines sorted by name (`localeCompare`), each with a
     `server` icon, a green `ansi2` dot when connected (or a dim dot plus
     state text such as `needs login` / `unreachable` when `hc machine ls`
     reports a non-`connected` state), and `N spaces` dim on the right.
     Machine labels are non-selectable headers: arrow keys skip them and
     clicks on the header row itself, `Enter` and `←`/`→` do nothing on
     them. The only click target inside a machine header is its `+` button
     (shown on connected hosts), which creates a space on that machine.
     When all spaces are local, there are no machine labels and repo groups /
     lone spaces sit directly under `Spaces`.
   - **Repo groups** appear whenever 2+ spaces share the same Git common dir
     and machine. They start unfolded and toggle on click, `Enter` or `←`/`→`
     (`←` collapses, `→` expands the selected repo or space row; does nothing
     on Pinned/Recent shortcut rows or action rows). Main checkout sorts first inside a repo
     group, labeled by space name when explicitly named, otherwise branch or checkout folder basename,
     others by branch/checkout folder. Lone/top-level spaces show `s.name`.
     Fold state is per open picker session only.
   - **Nesting**: tabs under every space (including tabs containing agents);
     agents under their tab with cleaned title and program name when not
     already in the title.
   - **Space folding**: clicking a space's chevron folds/unfolds just that
     space's tabs/agents without jumping. Clicking anywhere else on a space
     row jumps.
4. **Actions** — always present at the bottom of Spaces browse (after Spaces):
   one selectable `rowType: "action"` row per host for **New space only**
   (there is no `New tab` action row):
   - **Hosts**: `This computer` (`machine: null`) first, then every non-temporary
     machine sorted by `localeCompare` — the union of `machineRecords` (from
     `hc machine ls --json`, filtering `temporary`), `machines()` names and
     `spaces()` `s.machine` values. Hosts with **zero open spaces** still get a
     row. `hc machine ls` loads in `init` (when `!checking()`) and refreshes
     every 10 s via `pollSnapshot` while open in Spaces mode.
   - **Rows**: `rowType: "action"`, unique key `action:new-space:local` or
     `action:new-space:<machine>`, `action: { key, type: "new-space", machine,
     label, sub, connected, fields }`. All action rows are selectable by
     `↑`/`↓` and clicks, are never slot-badged/pinnable, and `←`/`→`, `Ctrl+P`,
     `Ctrl+R` and `Ctrl+D` never pin, rename or close a tab on them.

### Agents mode

- **Empty prompt** — an agent dashboard grouped by non-selectable headers
  using Herdr's priority order (`blocked` 4, `done` 3, `working` 2, `idle` 1,
  matching Herdr's `agents` sidebar): `Needs you · N` (`blocked`),
  `Done · N` (`done`), `Working · N` (`working`), `Idle · N` (`idle`). Empty
  sections are hidden. Within a section, Herdr-pinned agents come first,
  then most recently changed (`seq` descending), then label. Pinned agents
  stay inside their status sections (no separate Pinned section).
- **Agent statuses** in rows and preview:
  - `working`: animated braille spinner glyph (`⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏` advancing at
    90 ms per frame) in `working` color; word `working`.
  - `blocked`: `●` in `blocked` color; word `needs you` (shown in section
    header `Needs you`, preview status line and search keywords).
  - `done`: `●` in `done` color; word `finished` in search/preview words,
    section header `Done`.
  - `idle`: `○` in `idle` color; word `idle`.
  - Missing status: `·` in `dim`.
- **Query non-empty in Agents mode** — flat list of matching **agents only**
  (no spaces, tabs, headers or actions), sorted by score descending, then
  status priority rank descending, then label.

### Search (Spaces mode, query non-empty)

- Flat list of matching destinations (every space, tab and agent) scored
  against the query, sorted best score first, then label. No headers or
  machine labels, so a weaker local match never ranks above a stronger remote
  one. (Agents-mode search never includes actions.)
- **New space action rows in search**: included **only** when the query
  contains a create-intent token — a whitespace-separated token equal to
  `new`, `create` or `add` (case-insensitive) or starting with `+`. Plain
  queries such as `space` or `gaming` match destinations only. When intent is
  present, matching action rows are scored with `scoreFields` on their action
  `fields` and interleaved in the same score-descending list (ties by label),
  with no section header:
  - Local action fields: `New space` (1.8), `new space on this computer` (1.6),
    `new space` (1.4), `new local space` (1.2), `create space here` (1.2),
    `this computer local here` (0.8).
  - Remote action fields: label `New space on <m>` (1.8), `new space on <m>`
    (1.8), `new <m>` (1.4), `create space on <m>` (1.4), `<m>` (0.9),
    `new space` (1.0), `create add space host machine` (0.8).
- **Prompt count**: `results / total` counts destinations only (`resultCount`
  = matching destination rows before action rows are added, `totalCount` =
  total destination count `data.dests.length`), so action rows never make
  `results` exceed `total`.
- **Fields and weights** (each field's weighted best score is taken per token):
  - Space: label 2.2, space name 1.9, breadcrumb `repo › branch` / name 1.9,
    branch 1.5, repo group name (when grouped) 1.4, `s.folder`, live folder
    path and `~`-folded path 1.0 each, machine 0.8, `worktree space` or `space`
    0.7, `main checkout` (when main) 0.7.
  - Tab: label 2.2, `tab.name` 1.9, programs (`who`) 1.6, space crumb 1.5,
    space name 1.3, branch 1.1, space folder / live folder path / `~` path
    0.9 each, machine 0.8, `tab` 0.7. Unnamed numeric tabs have label
    `<n> · <program>` (or `Tab <n>` with no program); named tabs use `tab.name`.
  - Agent: label (cleaned title, else program, else `Agent`) 2.2, raw title
    `a.title` 1.9, program name 1.7, `app` 1.4, named tab title 1.4, location
    crumb 1.4, `tab_name` 1.3, space name 1.3, branch 1.1, folders 0.9,
    machine 0.8, raw status 0.8, status word 0.8, `agent` 0.7.
- **Scoring per token** (tokens split on whitespace, each must match
  somewhere; per token take the best weighted field score and sum):
  - exact match: 1000;
  - prefix match: `820 - min(80, textLen - tokenLen)`;
  - substring at offset `at`: `560 + (160 if preceding char is whitespace, `/`, `-`, `_`, `.` or `:` else 0) - min(120, at * 4) - min(60, textLen - tokenLen)`;
  - fuzzy subsequence: start at 120, first match penalty `-min(80, firstIdx * 8)`;
    non-adjacent char costs `-18 - gap * 8`, adjacent chars add `14 + streak * 5`
    (`streak` increments on consecutive matches); length penalty
    `-min(50, textLen - tokenLen) * 0.4`; scores `< 10` reject (`null`).
  - Spaces search adds `+260` for slot-pinned destinations, `+40` for recents
    and `+20` for active destinations. Agents-mode search applies only raw
    `scoreFields` (no boosts), tie-breaking by status rank then label.

### Selection, jumping, pins, rename, close

- **Selection**: tracked by row identity rather than a bare list index, so
  async loads of pins, repos or machines that reorder rows keep your place.
  On open (and after clearing a query) it selects your current context: the
  focused agent in the active space, else the active tab's focused agent or
  first agent if the tab has agents, else the active tab, else the active
  space. If that context row is hidden inside a collapsed repo group, it
  falls back to the active space row, else the first selectable row. Typing a
  query selects the top result; clearing the query returns to the active
  destination.
- **Navigation**: `↑`/`↓` move selection by one and wrap modulo selectable
  count (headers/dividers are never selectable). `move` reveals the row and
  clears notes. `j`/`k` are normal filter characters, not navigation.
  `Enter` on a repo row folds/unfolds it; on a space/tab/agent destination
  jumps; on a New space action row creates a space on that host. Mouse hover
  sets `hover` background. Clicking a row jumps (or folds a repo, toggles fold
  on a space's chevron, or creates a space on an action row); while renaming,
  action and destination row clicks are ignored (and ignored for 150 ms after
  a rename-blur cancel).
- **Jumping**: records destination key at the front of recents (de-duped,
  capped at 12 history entries), awaits saving `jump.json` to disk, then
  closes the overlay and runs `space.select {id}` (space), `tab.select {id}`
  (tab) or `agent.focus {terminal: address}` (agent).
- **New space creation (`performAction`)**: activating a New space action row
  (`Enter` via input `submit`, or click) or clicking a machine header `+`
  button calls `performAction({ type: "new-space", machine })` (`machine` is
  `null` for This computer, otherwise the machine name). It returns early if
  `this.leaving` or `this.closed` (so a double activation cannot create two
  spaces), then sets `leaving = true`, calls `cx.stop_propagation()`, closes
  the picker (`this.close()`) and **synchronously** runs
  `run("space.new", { machine: action.machine || "" })`:
  - `machine: ""` is passed explicitly for This computer so Herdr never falls
    back to the focused space's machine.
  - No `name` or `folder` is passed: Herdr names the space after its first
    terminal and starts terminals in the focused terminal's folder when on
    the same machine (otherwise that machine's home, with Herdr's built-in
    fallback to home if an inherited folder fails). Herdr shows the new space
    at once and its native toast reports offline/login failures.
  - Never touches `jump.json` or recents, and does not close or jump to any
    existing space first.
- **Pins (`Ctrl+P`)**:
  - **Spaces mode**: toggles a jump slot pin in `jump.json`. New pins take the
    lowest free slot 1–9; existing keep their slot; unpin frees it. A pin whose
    space, tab or agent is closed/deleted is automatically removed from
    `jump.json` and frees its slot (checked after loading the store and on each
    300 ms poll while open); pins on remote machines that are offline or still
    loading are kept until the machine is reachable again. All 9 full
    shows a note and does not save. `1`–`9` typed on an empty prompt (Spaces
    mode only) immediately jumps to that pin slot if it resolves (clearing
    input and suppressing the resulting change event first); if no pin
    resolves for that digit, it types normally as filter text.
  - **Agents mode**: toggles **Herdr's native agent pin** via
    `terminal.pin {terminal, pinned}`, synced across Herdr clients and shared
    with Herdr's `agents` sidebar — never writes `jump.json`. Shows
    `Agent pinned` / `Agent unpinned` and updates the pin icon. `1`–`9` always
    type into the filter in Agents mode (never slot-jump).
- **Persistence (`jump.json` in Herdr's app home)**:
  `{"pins":[{"slot":1,"key":"space:<id>","kind":"space","label":"…"}],"recents":["space:<id>"]}`
  with destination keys `space:<space id>`, `tab:<tab id>`, `agent:<agent address>`.
  On load: keeps the first pin per valid integer slot 1–9 and per key; filters
  recents to unique strings capped at 12. Invalid/missing file starts empty.
  Saves serialize through one module-level promise queue and use
  compare-and-swap `writeTextFile(path, text, oldText)` with up to 3 attempts
  on conflict. If saving fails after retries, shows `Could not save jump.json`
  and keeps picker open when toggling pins.
- **Inline rename (`Ctrl+R`)**:
  - Target: `space` row edits the space (`s.name`); `tab` row edits the tab
    (`tab.name`); `agent` row edits its containing tab (`dest.agent.tab`).
    Repo or non-destination rows show `Select a space, tab or agent to rename`.
  - Pre-fill is the current name with cursor at the very end, nothing selected
    (cursor moves after focus and value set), so typing appends naturally.
  - `Enter` or `Tab` saves: trimmed text runs `space.rename {id, name}` or
    `tab.rename {id, name}` (empty string passes `name: ""`, resetting to
    Herdr's folder/number default). Unchanged text sends no command. Picker
    stays open, selection stays on the row (keys are id-based), note shown,
    focus returns to prompt input 16 ms later.
  - `Ctrl+R` again cancels (no rename, focus returns to prompt). Clicking
    outside the inline input blurs it and cancels the editor without jumping.
  - **`Escape` caveat**: Herdr closes popups on `Escape` at host level, so
    `Escape` closes the whole picker even while inline renaming (footer warns
    `Esc closes picker`). Normal `Escape` in the picker always closes jump.
- **Close tab (`Ctrl+D`)**: on a tab or agent row runs
  `tab.close {id, confirmed: true}` and keeps the picker open, refocusing the
  prompt after 150 ms. On a space row shows `Select a tab or agent to close its
  tab`; on repo/header rows does nothing.

### Preview and live snapshots

- Metadata by selection type:
  - Repo group: section `Repository`, repo name, count, list of up to 10 member
    spaces with role/branch and status, then `Machine` row. No terminal
    snapshot on repo rows.
  - Action row: section `New space`, action label title, dim line
    `Creates a space on <machine|this computer>`, `Machine` and `Folder` meta
    rows, and two dim explanation lines (`Opens with the default shell in a
    new tab.` / `Same-machine folder, else machine home.`). `Folder` preview
    shows `focused()?.cwd` (fallback active/focused space `folder`, `~`
    folded for local) when the focused space is on the same machine as the
    target, else `~` (machine home). No terminal snapshot on action rows
    (`selectedDest` returns `null` for non-`dest` rows, so `ensureSnapshot`
    clears and `pollSnapshot` returns early).
  - Space: section `Main checkout space` / `Worktree space` / `Space`, crumb,
    status/active line, `Folder`, `Branch` (omitted when equal to label),
    `Space` (when named differently inside a group), `Machine` (`s.machine` or
    `This computer`), up to 8 `Tabs` with program and status, up to 8 `Agents`
    with program and status, then terminal snapshot.
  - Tab: section `Tab`, crumb, status/active line, `Space`, `Folder`, `Branch`,
    `Machine`, `Panes` (joined pane program/mod names), then terminal snapshot.
  - Agent: section `Agent`, label, `<status word> · <time> in state · active`
    line, `Space`, `Machine`, `Program`, `Tab`, `Terminal` address, then
    terminal snapshot.
- **Terminal snapshot**: for agents use `agent.address`; for tabs the focused
  or first terminal in that tab; for spaces the focused or first terminal of
  the active tab (falling back to any terminal in the space).
  Read via `terminalRows(terminal, start, 96)` from the end of retained history
  (clamped to Herdr's 128-row API limit), stripping carriage returns and CSI
  escape sequences and trimming trailing blank lines. Render up to 96 lines in
  the theme monospace font (`settings().font_family`, fallback `JetBrains Mono`),
  bottom-anchored (`justify_end`) inside a flex-1 clipped container so newest
  output reaches the bottom padding. When `terminalRows` returns null (no
  attached view), run `hc read <terminal> --lines 96` asynchronously via `hc()`
  fallback (at most once per 700 ms, only one read in flight). Poll every
  300 ms while open; re-render only when cleaned lines actually change, and
  invalidate any slower in-flight fallback when an attached view answers.
  In Agents mode, time-in-state durations refresh on a 20 s time-bucket tick
  of that same 300 ms timer. There is no live terminal widget.

## Built from

- **Package layout** (one mod folder plus root `keys.json` snippet; no
  relative JS imports — one self-contained script):
  - `mods/better-picker/main.js` (~1750 lines, single `View` subclass with section
    banners; no `tsconfig` or `.d.ts` needed at runtime).
  - `mods/better-picker/mod.json`:

    ```json
    {
      "place": "none",
      "title": "Better Picker",
      "overlay": { "kind": "popup", "at": "top", "offset": 28, "width": 0.92, "height": 0.86, "frame": "none" }
    }
    ```

  - Root `keys.json` snippet to **merge** into the person's `keys.json`
    (do not overwrite their file; ask before replacing an existing key —
    Herdr binds `ctrl-shift-k` to the shipped `picker` by default):

    ```json
    {
      "global": {
        "ctrl-shift-k": "mod.open:better-picker"
      }
    }
    ```

    `RECIPE.md` and `preview.png` stay out of `~/.config/herdr-app` on install.

- **Imports**: `View`, `div`, `svg` from `gpui-kit`; `v_flex`, `h_flex`,
  `InputState`, `Input`, `ScrollHandle` from `gpui-base`; `spaces`, `panes`,
  `agents`, `machines`, `focused`, `run`, `props`, `closeOverlay`, `readTextFile`,
  `writeTextFile`, `appHome`, `home`, `exec`, `hc`, `checking`, `theme`, `settings`,
  `shared`, `setShared`, `terminalRows` from `herdr`. Also reads global
  `window.viewport_size()` (wrapped in try/catch for check mode) and uses
  `cx.timer.after`, `cx.timer.every`, `cx.spawn`, `cx.notify`,
  `cx.focus_handle()`, `cx.stop_propagation()` on context objects and
  `.track_focus(this.handle)` on the panel.
- **Two `InputState` instances**: main search input created in `init` with
  `on("change")` and `on("submit")` handlers; inline rename `InputState`
  created in `init` with `on("submit")` and `on("blur")` handlers. Rows render
  with `Input.new(state)`.
- **Git repo/worktree grouping**: for each space, take the first pane with a
  live cwd on any of its tabs (fallback `space.folder`), normalize `\` to
  `/`, and run via `exec`:
  `git rev-parse --path-format=absolute --git-common-dir --show-toplevel`
  with `{ cwd: dir, on: s.machine, timeout: 8_000 }`. First non-empty stdout
  line is git common dir, second is worktree top. Strip trailing `/.git`
  (5 chars) when present; otherwise treat common dir as main path (bare
  `.bare` repos). Group key is `${machine ?? ""}::${mainPath}` (so repos on
  different machines never merge). Repo name is basename of main path, or
  its parent basename when main path ends in `.bare`. Main checkout member is
  the first whose top equals main path. Re-run grouping when a signature of
  `space id : folder : live cwd : branch` for all spaces changes (checked in
  `render`, skipped while a repo load is in flight).
- **Shared state and assets**:
  - Per-space colors read/written in Herdr's shared key `"space.colors"` via
    `shared`/`setShared` — same palette as Herdr's sidebar and shipped
    `picker` (palettes `ansi6`, `ansi3`, `ansi4`, `ansi5`, `ansi2`, `ansi1`,
    assigned least-used color per non-`~` space; `~` space uses theme `dim`).
  - Shipped `mods/workspace-chrome` SVGs only (no bundled images or fonts, no
    third-party mod assets): `search.svg`, `branch.svg`, `terminal.svg`,
    `folder.svg`, `monitor.svg`, `server.svg`, `pin.svg`, `plus.svg`,
    `chevron-down.svg`, `chevron-right.svg`.
- **Herdr commands called via `run`**: `space.select`, `tab.select`,
  `agent.focus`, `tab.close`, `space.rename`, `tab.rename`, `terminal.pin`,
  `space.new`; plus `closeOverlay(props().overlay)` from `herdr` in `close()`.
  Keybinding invokes `mod.open:better-picker`. Programs invoked: `git` (via `exec`) and
  `hc` (via `herdr`'s `hc()` helper: `hc machine ls --json`, `hc read`).
- **Disclosure / footprint**: no network calls. Executes `git` locally or on
  a remote machine (`on: space.machine`) to detect repos, and `hc machine ls`
  / `hc read` to list machine states and read terminal output. Writes
  `jump.json` in Herdr's app home (`appHome() + "/jump.json"`) and updates the
  Herdr-managed `"space.colors"` shared key. Runs `space.new {machine}` (local
  `""` or remote machine) only when the user activates a New space action row
  or clicks a machine header `+` button. Touches no other files, processes
  or mods.

## Watch out

- **Input change event on open**: `InputState` fires `change` once with `""`
  on open. Keep `if (val === this.query) return;` at the top of `change` so it
  doesn't wipe initial selection. When a digit `1`–`9` triggers a slot jump,
  wrap `set_value("")` in `suppressChange = true … false` before calling
  `jump` and clear `this.query`, otherwise the next typed character re-enters
  the digit.
- **Await saves before closing**: closing a popup cancels its tasks. Never run
  `save` and `close()` back-to-back in one `cx.spawn` task without awaiting —
  `jump` awaits `saveStoreText` (serialized queue + 3 CAS attempts), then
  closes and issues `space.select`/`tab.select`/`agent.focus`.
- **Unique row keys across sections**: `resolvedPins` mutates `pinSlot` onto
  shared `dest` objects in `destMap`. If Pinned/Recent rows reused bare `dest.key`,
  the same key would appear twice and `findIndex` would resolve `selKey` to
  the first copy — Down would bounce between rows after wrapping past bottom.
  Always give shortcut rows `pin:<slot>:<key>` / `recent:<key>` keys, and pass
  `pinSlot: null` on Spaces tree rows, Agents dashboard rows (both browse and
  agent search) and `agentDash` rendering so slot badges never replace status
  glyphs there.
- **Header rows, action rows and `selectable`**: filter selectable rows strictly
  with `r.rowType !== "header"`. Machine labels must use `rowType: "header"`
  (with `machineHeader: true` and a unique `header:machine:…` key) — never a
  separate selectable row type — or they will be selectable and their preview
  branch can fail. New space action rows intentionally use `rowType: "action"`
  (so they **are** selectable) and carry `action`, not `dest`; their keys
  (`action:new-space:…`) never collide with destination, pin, recent, repo or
  header keys. `previewPane` handles `repo` rows, `action` rows and `dest`
  rows (plus a safe `Nothing selected` fallback), never a machine row.
- **Never omit `machine` on scripted `space.new` from the picker**: Herdr's
  `space.new` defaults `machine` to the focused space's machine for keys and
  clicks. Always pass `{ machine: m || "" }` explicitly from action rows and
  header `+` clicks so `New space` on This computer never accidentally creates
  the space on whatever remote machine happens to be focused, and a remote
  action never creates locally. Also close the picker before calling
  `space.new` (synchronously in `performAction`, not in an un-awaited async
  task — closing cancels overlay tasks) so Herdr's new space cleanly takes
  focus.
- **Hoist `previewPane` local helpers to the top**: keep `meta`, `statusLine`,
  `title`, `dim`, `section`, `listLine` declared at the top of `previewPane`
  outside `if/else` branches. A helper declared inside `else if (dest)` called
  from another branch throws only when that row type is selected, showing
  `This view cannot be rendered` — `herdr-app check` passes because the branch
  isn't selected during check!
- **Focus changes inside `on_key_down`**: never call `this.input.focus()`
  synchronously inside the `ctrl+r` `key_down` handler — the in-flight `r`
  keystroke can be typed into the newly focused prompt or handlers can re-enter
  (observed as a ghost inline editor on the wrong row with `r` inside). Always
  clear `this.renaming` and `cx.notify()` first, then defer prompt refocus via
  `cx.timer.after(16, …)` guarded by `!this.closed && !this.renaming`. Handle
  `ctrl+r` in one place in `key()` with a 150 ms `renameToggleAt` debounce
  before the `this.renaming` guard, and clear `renaming` before calling
  `input.focus()` in `commitRename` so `renameInput`'s `blur` handler (which
  cancels an active editor) sees `renaming === null` and does nothing.
- **Escape is host-owned on popups**: on Herdr `popup` overlays, pressing
  `Escape` never reaches mod `on_key_down` or `on_key_up` — host intercepts it,
  blurs the focused input and closes the overlay even when bubble handlers call
  `cx.stop_propagation()`. Do not try two-stage `Esc` (`Esc` never reaches the
  mod) and do not advertise `Esc` as inline-rename cancel — use `Ctrl+R` (and
  click-outside blur cancel) while keeping `Esc closes picker` in the inline
  footer.
- **Tab must be bound in the keymap, not only `on_key_down`**: GPUI's focus
  traversal consumes a bare `Tab` / `Shift+Tab` before the panel's `key()`
  handler — it blurs the prompt `Input`, so subsequent typing stops working.
  Bind both chords with `cx.bind_keys` under the panel's
  `key_context("BetterPicker")` to the `better-picker.toggle-view` action and
  handle that with `.on_action(...)` on the panel (`handleTab` commits an active
  inline rename instead of toggling, then calls `cx.stop_propagation()`).
  Register the bindings once per mod runtime in `init` only when `!checking()`;
  keep the `key()` `tab` branches as fallback.
- **Guide hairlines must be alpha and span `gap(0)`**: solid `t.raised` or
  `t.border` bars are darker than `t.hover`/`t.selected` and turn into dark
  trenches on hovered/selected rows; use 14%-alpha foreground
  `` `${t.foreground}24` `` (works on both dark and light themes). Use `gap(0)`
  on the list and `h_full()` bars so lines join without being overdrawn by
  neighbor backgrounds or leaving 2 px gaps. Render guide elements with
  `.children(guides)` inside `rowShell` before chaining `.child(...)` so later
  children append after guides.
- **Unified surface and panel sizing**: draw all regions on one `t.background`
  surface with `t.border` hairlines and `shadow_2xl()` elevation (unselected
  `rowShell` left 2 px border must be `t.background`, not `t.popover`, or every
  row gets a faint dark left stripe). With `frame: "none"`, Herdr's container
  is still 92% wide; put `w(size.w).h(size.h)` from `panelSize()` on the panel
  inside a `size_full()` `justify_center()` wrapper so the 1600 px cap centers
  on ultrawide monitors (setting panel `size_full()` stretches it to the whole
  92% box).
- **Git edge cases**: `--path-format=absolute` needs git 2.31+. Do not require
  common dir to end in `/.git` (bare repos, e.g. `.bare`, don't). Normalize
  backslashes before comparing paths or stripping `~`. A failed or timed-out
  remote/local git read simply leaves that space ungrouped (`lone:<id>`).
  Spaces are treated as `lone` until repo load finishes (`repoReady`); once
  grouping resolves, `selKey` keeps the selected destination selected across
  regrouping (shortcut keys are keyed by space/tab/agent id, which don't change).
- **Check-mode cleanliness**: `herdr-app check` reports warnings if mod init
  starts host calls or timers that misbehave in check mode. Keep the initial
  `300 ms` focus timer, the `300 ms` snapshot poll, `loadStore`, `loadMachines`
  and `loadRepos` all inside `if (!checking())` in `init`. The `Ctrl+D` 150 ms
  refocus timer and `pollSnapshot`'s `checking()` early return ensure no
  timer callbacks or refocus run in check mode.

## Done when

All of these pass on a clean install (copy `mods/better-picker` into a mods folder,
merge `keys.json` with consent, then run from there):

1. **Static and check-mode validation**:
   - `herdr-app check <dir>/mods/better-picker` exits `0` and prints `check passed` with
     no warnings — also when tested on a fresh copy containing **only**
     `main.js` and `mod.json` in an empty `HERDR_APP_HOME` (with shipped
     `mods/workspace-chrome` present), proving no dependence on editor files,
     `jump.json` or prior `space.colors`.
   - `node --input-type=module --check < mods/better-picker/main.js` passes syntax check.
   - `mod.json` and `keys.json` parse as JSON and match the exact objects in
     **Built from**; every `mods/workspace-chrome/*.svg` path referenced in
     `main.js` (plus `monitor.svg`, `server.svg`, `plus.svg`,
     `chevron-down.svg`, `chevron-right.svg`) exists under shipped
     `mods/workspace-chrome/`.
2. **Open and close**: run `herdr-app do mod.open --name better-picker` (with focus on
   Herdr). Within 1.5 s `herdr-app status` lists `"better-picker"` in `overlays` and
   `errors: []`. Sending `Escape` closes it (`overlays: []`). Pressing the
   merged shortcut (`Ctrl+Shift+K` if assigned) opens it too.
3. **Spaces tree, Actions section and keyed selection**: open with an empty
   prompt. Initial selection is still the active destination (never an action
   row). At the bottom of the list, after `Spaces`, is an `Actions` section
   containing `New space` (`This computer` sub) followed by `New space on
   <machine>` for every non-temporary machine (including connected hosts with
   no open spaces) — never a `New tab` row. Press `↓` enough times to pass
   through the bottom wrap-around: highlight advances row by row (including
   onto action rows), wraps to the top, and never bounces between a
   Recent/Pinned shortcut and its duplicate tree row. `↑` wraps upward.
   Section headers and machine labels never receive the selected highlight.
4. **Folding and tree search**: with an empty prompt on a space row with tabs,
   `←` hides its tabs/agents and shows `chevron-right` while keeping selection
   on that space; `→` restores them. `←`/`→` on `Pinned` and action rows do
   nothing. Typing `space` (no create-intent token) shows only destinations,
   with no action rows and `results / total` equal to matching destinations /
   total destinations.
5. **Mode switch and Agents dashboard**: `Tab` (and `Shift+Tab`) switches to
   Agents mode (`Agents` segment active, footer shows `↵ focus` and `⇥ spaces`);
   typing in the prompt still updates the query and never loses focus. `Tab`
   again returns to Spaces mode with prompt input still focused and typed query
   kept. With two or more agents in different statuses, rows appear under
   priority headers in `Needs you` → `Done` → `Working` → `Idle` order. Typing a
   query in Agents mode matches agents only. Machine labels (when remote spaces
   exist) are skipped by `↑`/`↓`.
6. **Inline rename without closing**: select a tab row (or search for it and
   select it), press `Ctrl+R` — an inline accent-bordered input appears inside
   that row, overlay `"better-picker"` stays open, current name remains with cursor at
   end. Press `Ctrl+R` again — inline input disappears, overlay stays open,
   tab name unchanged and prompt input not polluted with `r`. Repeat and type
   a new name, press `Enter` — row label updates to the new name and overlay
   stays open. Restore original name (or clear input and press `Tab`/`Enter`
   to reset to default number/folder name) and verify via `herdr-app ls`.
7. **Mode-aware pinning**: in Spaces mode press `Ctrl+P` on a destination —
   `jump.json` in Herdr app home contains that entry at a free slot 1–9. In
   Agents mode press `Ctrl+P` on an agent — Herdr's `a.pinned` for that agent
   toggles (pin icon shown in Agents view) and `jump.json` is unchanged.
   Restore any pins changed during testing.
8. **New space creation per host**:
   - In Spaces search, typing `new <host>` for a remote machine `<m>` shows
     `New space on <m>` as a result (and `resultCount`/`totalCount` still
     reflect destinations only); selecting it shows the `New space` preview
     with `Machine` = `<m>` and footer `↵ create`. `jump.json` mtime/content is
     unchanged.
   - With a remote space currently active, press `Ctrl+Shift+K`, type `new`
     (or `new space`), select the first action `New space` (`This computer`)
     and press `Enter`: the picker closes and `herdr-app ls` shows a new
     space with `"machine": null` (this computer, not the remote machine),
     active. Close it with
     `herdr-app do space.close --id <new-id> --confirmed true`.
   - Repeat with `New space on <m>` for a connected remote host `<m>`:
     `herdr-app ls` shows a new space with `"machine": "<m>"` (on that host).
     Close it the same way afterwards.
   - With multiple machines present, machine headers show `+` for connected
     hosts; header rows themselves still cannot be selected or focused by
     `↑`/`↓` or `Enter`.
