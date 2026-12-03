---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/configreg/configreg_test.go:295
    summary: TestModules_EveryTemplateKeyClassified still expects the desktop module's machine keys to hold tiling.min_tile_height and tiling.min_tile_width, which the retirement removed, so the test fails on this tree
    fix: "In internal/configreg/configreg_test.go, in the `if m.Name == \"desktop\"` branch of TestModules_EveryTemplateKeyClassified, change wantMachineKeys to []string{\"buttons\", \"window_command\", \"window_placement\", \"window_wait_ms\"}. configengine.MachineKeys reads only ConfigSpec().Categories (internal/configengine/layers.go), and the retired `tiling` key sits in RetiredKeys, which MachineKeys does not list."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: "internal/kwinplace/watch.go#Flow.SeatAfterClose"
    summary: once a placed window closes, the watch moves the hub's untiled windows into free tiles, the freed tile included, and on to later desktops, against the operator decision that no window moves to fill a closed window's tile
    fix: "Make a close move no window. In internal/reedcli/placewindowchild.go, placeHandedWindow, stop setting request.WhenPlaced, so no watch starts for a placed window. Then delete the close watch and what only it uses: Flow.SeatAfterClose and its closePoll constants in internal/kwinplace/watch.go, SpawnWatch, StartWatchFromIntermediate, WindowWatch, WatchVerbName and the Watch*Flag constants in internal/kwinplace/child.go, the watch-window verb (internal/reedcli/watchwindowchild.go and its registration in internal/reedcli/cli.go), watchPlacedWindow, Request.WhenPlaced and flowRun.tiled in internal/kwinplace/flow.go, and the tests that drive them (TestFlow_SeatAfterClose, TestWindowWatch, TestWatchWindowVerb_LogsAHubThatCannotBeSeated, the WhenPlaced rows of TestFlow_Place). Keep Flow.Seat and seatUntiled, which the retile run by hand still calls. Rewrite the doc lines that describe the watch: internal/kwinplace/doc.go, internal/reedcli/doc.go, the placewindowchild.go header and docs/overview.md's kwinplace row. Also drop the summary's design bullet on the watch seating. Unverified: whether the runproc role RoleWindowWatch has other users; grep it before removing anything there."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: "internal/kwinplace/planner.go#Plan"
    summary: under mode next counted from the last desktop, the start index runs past the last desktop, so the window goes untiled onto the last desktop even when that desktop has free tiles, and takes no home
    fix: "In Plan's anchor branch (internal/kwinplace/planner.go), after the `start++` for mode next, clamp with `start = min(start, len(desktops)-1)`. A window counted past the last desktop then starts at the last desktop: it takes its first free tile, or goes untiled there only when that desktop is full. Update the tests that rely on the current result. In internal/kwinplace/planner_test.go, row NextFromTheLastDesktopGoesUntiledOntoIt becomes target d3, tile 0, overflowed false. Add a row with d3 full (tiles: d3Full, windows: d3Windows) that keeps target d3, tile -1, overflowed true. In internal/kwinplace/flow_test.go, EveryDesktopFromTheStartFullPutsTheWindowUntiledOntoTheLast and the `untiled` harness of WhenPlacedRunsForAWindowPutInATileOnly must fill d3's tiles first (h.tiles[\"d3\"] = tilesHolding(\"w7\", \"w8\", \"w9\") with those windows added to h.windows), so they still reach the untiled case."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedcli/window.go:5
    summary: three doc comments still say a window the placement child did not move into a desktop's grid, wording the diff retires elsewhere
    fix: "Replace \"did not move into a desktop's grid\" with \"did not move\" in internal/reedcli/window.go:5 (file header), internal/machinecli/doc.go:36 (package doc) and internal/desktophook/window.go:9 (package doc), matching placewindowchild.go and template.yaml."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: "internal/kwinplace/runner.go#Runner.Arm"
    summary: when an arm report is not armed and the unload then fails, the loaded-script record has already been cleared by the keep path, so no later run unloads the leftover script
    fix: "In Runner.Arm (internal/kwinplace/runner.go), when ParseArmReport fails, call r.unloadPlugin(ctx, plugin). If that fails, write the plugin name back to the loaded-script record with fsx.AtomicWriteBytes(filepath.Join(r.stateDir, loadedScriptFileName), []byte(plugin)), logging a failure of that write, so the next runLocked unloads it as a leftover. Return errors.Join of the parse error and the unload error as now. fsx and filepath are already imported in runner.go."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: "internal/reedcli/armwindowchild.go#armHandedWindow"
    summary: the arm verb's inner waits (tiling read, two 5 s script-lock waits, two script runs with journal waits and leftover unloads) can outlast the opener's 15 s armTimeout, whose SIGKILL can land after the script was kept but before the envelope prints, leaving a script no process knows to unload
    fix: "Bound the verb inside the opener's bound. In internal/kwinplace/child.go add an exported constant ArmVerbBudget = 10 * time.Second, documented as the time the arm verb gives its plan and load, shorter than armTimeout. In armHandedWindow (internal/reedcli/armwindowchild.go), wrap ctx with context.WithTimeout(ctx, kwinplace.ArmVerbBudget) before ArmDesktop, so the lock waits and the calls end on that deadline and the verb prints its envelope before the kill. Unverified: unloadPlugin runs under context.WithoutCancel with its own bound of up to 7 s, so a leftover unload can still run past the budget. Keep armTimeout at 15 s so that tail fits."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/kwinplace/recordings_test.go:350
    summary: the new ParseArmReport unknown-kind assertion in the Bogus subtest of TestRecordings_EveryRecordingReads duplicates the ALineOfAnotherKind row of TestParseArmReport in the same file
    fix: "Delete the three lines in the Bogus subtest of TestRecordings_EveryRecordingReads that call ParseArmReport(lines) and expect the unknown kind \"bogus\". TestParseArmReport's ALineOfAnotherKind row keeps the unknown-kind refusal covered."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:70
    summary: the blast radius kwinplace names less than the diff can break, since every terminal window lym reed window and lym machine start open now waits on the arm step, and the desktop config load changed
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line to `**Blast radius:** windows`."
---

The diff turns window placement from building grids into filling the tiling that stands, and it adds the pre-launch arm.
It traces to every goal point of the board entry.
One test in another package now fails on this tree, and the watch's seating runs against one operator decision.

### [BLOCKING] configreg still expects the retired tiling keys as desktop machine keys
**Location:** internal/configreg/configreg_test.go:295
**Issue:** The diff moves `tiling.min_tile_*` out of `desktophook`'s `Categories` and into `RetiredKeys`, and leaves this expectation as it was.
`lym gate test ./internal/configreg` fails on this tree: `desktop MachineKeys = [buttons window_command window_placement window_wait_ms]; want [buttons tiling.min_tile_height tiling.min_tile_width window_command window_placement window_wait_ms]`.
The verify gate did not catch it, so the change would land a red test.

### [MEDIUM] The close watch moves windows into the freed tile
**Location:** internal/kwinplace/watch.go#Flow.SeatAfterClose
**Issue:** The operator decision reads: "A window that closes leaves its tile free for the next window, and no window moves to fill it."
After any close, `Seat` takes every settled untiled window of the hub whose mode is not off.
It puts each into the first free tile of its desktop or a later desktop (`seat.go` `planSeats`), the tile the closed window left included.
That covers a window the operator floated out of its tile, which is snapped back or moved to a later desktop at the next close anywhere in the hub.
The change description narrows the rule to "No tiled window moves to fill a freed tile", which the entry does not say.
The Work bullet that the watch's regrid "follows the same rule" leaves no room for moving windows on a close.

### [MEDIUM] Mode next from the last desktop leaves the window untiled beside free tiles
**Location:** internal/kwinplace/planner.go#Plan
**Issue:** With the anchor on the last desktop and mode next, `start` becomes `len(desktops)` and the loop never runs.
The window goes untiled onto the last desktop with `Overflowed` set, so it takes no home, even when that desktop has free tiles.
The entry sends a window untiled only onto the "last full desktop", once every desktop from the target on is full.
`TestPlan`'s row NextFromTheLastDesktopGoesUntiledOntoIt pins the current result over three free tiles.
So do the flow tests that reach the untiled case this way.

### [LOW] Grid wording left in three doc comments
**Location:** internal/reedcli/window.go:5
**Issue:** `reedcli/window.go:5`, `machinecli/doc.go:36` and `desktophook/window.go:9` still say the placement child runs the command for a window it "did not move into a desktop's grid".
The focus asks that the package docs keep nothing of grids.

### [LOW] An arm whose unload fails leaves a script nothing unloads
**Location:** internal/kwinplace/runner.go#Runner.Arm
**Issue:** With `keep` set, `runLocked` clears the loaded-script record once the report ends.
When `ParseArmReport` then fails and `unloadPlugin` fails too, the script stays loaded with no record, so the next run's leftover check never sees it.

### [LOW] The arm verb's waits do not fit the opener's 15 s bound
**Location:** internal/reedcli/armwindowchild.go#armHandedWindow
**Issue:** `ArmDesktop` makes several waits in a row:
- a kscreen call of up to 5 s;
- a query whose script-lock wait is 5 s, followed by a load, a run, journal reads and an unload;
- an arm with another 5 s lock wait and the same run steps.

Under contention these can pass 15 s.
`exec.CommandContext` then sends SIGKILL with no cleanup.
A kill after the keep and before the envelope leaves an armed script no process knows of.
It unloads itself only when a matching window is added.
The usual outcome is a harmless fall back to placing the window once it shows, which is why this is LOW.

### [LOW] Duplicate unknown-kind assertion for the arm report
**Location:** internal/kwinplace/recordings_test.go:350
**Issue:** The Bogus subtest's new `ParseArmReport` check and `TestParseArmReport`'s ALineOfAnotherKind row both pin the same refusal.

### [LOW] The blast radius names less than the diff can break
**Location:** _lym/landing/summary.md:70
**Issue:** Both terminal openers now run and wait on `arm-window` before every placed launch.
`OpenWindow`'s signature and failure path changed, and `desktophook`'s config load changed.
A defect there breaks opening terminal windows for every run, not only the kwinplace package.

## Verdicts on the focus directive

- **Armed script lifetime:**
  - Every ordinary path unloads the script: the script itself once it claims the window, `Place` after the window shows or at its end (through `WithoutCancel`), and `disarmUnlaunched` on a failed launch.
  - The leaks are F5 and F6. A failed or unresolved place-window hand-off, or a SIGKILLed placement, also leaves the script loaded, but it unloads itself when the launched window appears.
  - The script-lock waits do not fit the bound (F6).
- **arm.js matching:**
  - It matches by substring of the title, like `Window.Matches` without the pid. Titles carry the task handle, so different worktrees do not contain one another's titles.
  - The `captionChanged` connections of windows that do not match stay until the script unloads, and that unload follows the claim at once.
  - Setting `desktops` and the output agrees with the placement that follows. The placement plans again under the lock and moves the window only when the target changed.
  - Whether `windowAdded` fires before the first frame stays the record's open point.
- **Free-tile planning:**
  - An unsplit root counts as one tile in `query.js`, `apply.js` and the planner.
  - Reading order agrees between `query.js` and `apply.js`.
  - Minimized and foreign windows follow the stated rule. A full desktop passes the window on, and no tile is built, split or resized.
  - The window's own current tile is never in play for a freshly launched window.
  - The pre-launch plan and the locked plan take the same inputs, bar the stand-in anchor, which the pre-launch plan declines.
  - The one defect is F3.
- **Retile, watch and seating:**
  - No two windows are told into one tile: the `taken` map in seating and the distinct free indexes in the retile see to that.
  - Seated and retiled windows record their last-seen desktop, so a later report does not rehome them.
  - A busy lock is retried, and a cancelled context stops the remaining applies.
  - Seating on a close contradicts the entry (F2).
- **Compatibility:**
  - The retired key loads beside the machine layer, as PATTERN-config-layers asks.
  - `watch-window --desktop` and the retile envelope's `overflowed` change only between processes of one binary, or for a human reader.
  - The door call `two-way` holds.
  - The blast radius is narrow (F8).
- **Tests:**
  - The removed tests pin behaviour the entry removes: grids, spill, desktop creation and other-hub counting.
  - The arm unload, the kept script and the seating records each have a test that fails when they break.
  - One duplicate assertion is noted (F7).
- **Docs and rules:**
  - `docs/overview.md`, the kwinplace and reedcli package docs, the template and the help texts describe the new rule, except the three comments in F4.
  - The new verb sits in reed's cobra subtree.
  - The retired key goes through `RetiredKeys`.

## Rejected

- The contract test `TestContract_TheRealKWinAppliesAsRecorded` now asks for at least one tile instead of two, and checks tiling for the first window only. This is not a loosened check: the grid the old assertions pinned is behaviour the entry removes, and the tile count now depends on the operator's own tiling.
- The correctness lens's note that `flowRun.tiled` is set from the plan rather than the apply report: a watch started for a window KWin did not tile changes nothing, and the lens itself did not raise it.
