```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens on the functions and branches the diff adds or changes.

**Function / branch — case run — result**
- `Flow.ArmDesktop` with mode off: returns "" and arms nothing. Correct.
- `Flow.ArmDesktop` when `ReadTilingOutput` fails, or `Query` fails or reports no output: the error is wrapped and returned, and the opener falls back. Correct.
- `Flow.ArmDesktop` with `PerDesktopTiling` false: returns the unsupported error. Correct.
- `Flow.ArmDesktop` when the parent's place is unknown or is not a desktop: returns "", so the window is placed once it shows. Correct.
- `Flow.ArmDesktop` when the plan's target is "": returns an error carrying the warning. When the target is the current desktop: returns "". Correct.
- `Runner.Arm` when the script lock is busy: `errScriptLockBusy`, nothing loaded. Correct.
- `Runner.Arm` when `readReport` times out: `kept` is false, so the deferred unload runs and clears the record. Correct.
- `Runner.Arm` with an "armed" report: the script is kept, the record is cleared and the lock is released. Correct.
- `Runner.Arm` with a no-desktop report and an `unloadPlugin` that fails: **incorrect**, see finding 3.
- `runLocked` with `keep` false: unchanged; every exit unloads. Correct.
- `runLocked` with `keep` true and the record-clear failing: logged, and the next run unloads the script as a leftover. That degrades to the old behaviour. Correct.
- `unload` / `unloadPlugin` split: the record is cleared only by `unload`, so `Disarm` leaves another plugin's record alone. Correct.
- `kwinplace.Arm` (child.go) when the verb exits non-zero, times out or prints undecodable output: returns "" and logs. When the envelope has no `armed` key: the type assertion gives "". Correct.
- `kwinplace.Arm` when the 15 s bound kills the child after the script was kept: **incorrect**, see finding 2.
- `Session.OpenWindow` not placed: `arm` is not called and `Armed` is "". Placed, with the launch failing: `disarmUnlaunched` runs. Placed, with the launch succeeding: `Armed` is passed on. Correct.
- `Flow.disarm` with `Armed` "": no call. Called twice: the `disarmed` flag stops the second call. When `Disarm` fails: logged only. Correct.
- `Flow.Place` when the window never appears (`windows` nil): all attempts fail, then the unload runs after the loop with a ctx that cannot be cancelled. Correct.
- `Flow.Place` when ctx is cancelled mid-await: the unload runs through `WithoutCancel`. Correct.
- `placeLocked` when the window is missing from the locked snapshot: error that is not transient, the entry is settled, and the command runs. Correct.
- `placeLocked` with `plan.Tile` -1: `Snaps` is an empty list, `applied` is true, `tiled` is false, so no watch and no command. Correct.
- `placeLocked` with `plan.Tile >= 0`: `tiled` is set from the plan, not from the apply report. A window KWin did not tile still gets a watch. Harmless; not raised.
- `Plan` with no tiling output, or no desktops: the warning is returned with `Tile` -1. Correct.
- `Plan` when the home is full: passes to a later desktop with `Overflowed` true. Every desktop from the start on full: untiled onto the last desktop with `Overflowed` true. Correct.
- `Plan` with mode next counted from the last desktop, where that desktop has free tiles: **incorrect**, see finding 1.
- `Snapshot.freeTiles` with a minimized holder: the tile counts as free. Tile ids in `taken`: excluded. A desktop absent from `Tiles`: nil, read as full. Correct as specified.
- `apply.js` `tilesOf` on an unsplit root: `[root]`. A snap with an index out of range is ignored. It reads tiles in the same reading order as `query.js`'s `leavesOf`. Correct.
- `arm.js` when the output or the desktop is missing: reports and returns with nothing connected, and the Go side unloads it. When the caption matches at `windowAdded`: claims at once. When the caption matches later: claimed through `captionChanged`, then disconnected. Correct.
- `ParseArmReport` with only an end line: error. With no-output: `ErrNoTilingOutput` via `decodeReport`. With no-desktop: error naming the desktop. With an unknown kind: error. Correct.
- `planSeats` over random map order: `CurrentOrder` is a stable sort on stacking, so the order is deterministic. The `taken` map stops two windows being promised one tile. A window on several desktops, on another output or minimized is skipped. Correct.
- `seatUntiled` with a busy apply: `busy` is returned and the other desktops go on. With a cancelled ctx: the remaining desktops are skipped and only the windows that landed are recorded. A window that stays on its desktop gets a `Snap` and no `Moved` entry. Correct.
- `recordSeated` when the entry has a newer pid: skipped. When nothing was seated: no write. Correct.
- `Retile` when an apply fails: those windows go to NotPlaced, and the requery and seating still run. When the requery fails: the report and the error are returned and nothing is seated. With no window going home: the original snapshot is used for seating. Correct.
- `planRetile` with a window in a tile of its home that also sits elsewhere (`sitsOn` false): it goes home into another free tile, since its own tile still counts as taken. This is conservative and puts no two windows in one tile. Correct.
- `SeatAfterClose` with a busy apply: retried. With an unsupported tiling: not retried. Correct.
- `windowWorktree`, `armTerminalWindow` and `handTerminalWindow` for a dir in no worktree: nil, nothing armed or handed. For no hub: `errNoHub`, nothing armed. Correct.
- `desktophook.LoadConfig` with a machine file holding the retired `tiling`: loads, covered by the test row. Correct.

**Findings**

1. MEDIUM, design — `internal/kwinplace/planner.go`, the counting loop in `Plan` (diff 004, lines 171–227).
   Summary: with mode next counted from the last desktop, the loop runs zero times. The window then goes untiled onto the last desktop even when that desktop has free tiles, and the reason says no desktop has a free tile.
   Evidence: `internal/kwinplace/planner_test.go` row `NextFromTheLastDesktopGoesUntiledOntoIt` (diff 004, lines 537–541) uses the default three free tiles on d3 and expects `target: "d3", tile: -1, overflowed: true`. The answer key sends a window untiled only onto the "last full desktop". Here the desktop is not full, so the window is left loose beside free tiles, takes no home, and a later seating snaps it into the parent's desktop.

2. LOW, design — `internal/kwinplace/child.go` `Arm` with `armTimeout` 15 s (diff 003, lines 449–517), against `ArmDesktop` (`arm.go`).
   Summary: the arm verb's own waits can exceed the 15 s bound. They are `ReadTilingOutput` (5 s call), the `Query` script-lock wait of 5 s, the `Arm` script-lock wait of 5 s, two script runs with load, run and journal waits of up to about 5–10 s each, and a leftover unload of up to 7 s.
   When the bound passes, `exec.CommandContext` sends SIGKILL. A kill that lands after `runLocked` has kept the script and cleared its record, but before the envelope prints, leaves an armed script that no process knows to unload. It unloads itself only if a matching window is ever added.
   Evidence: `runner.go:42-50` and `runner.go:296-303`, `arm.go` lines 162–163 and 178–219.

3. LOW, design — `internal/kwinplace/runner.go:202-203`, `Runner.Arm`.
   Summary: when the report is not "armed" (no-desktop, or a missing "armed" line) and `unloadPlugin` then fails, the error is returned. But `runLocked`'s keep path has already cleared the loaded-script record (`runner.go:299-303`), so no later run sees the script as a leftover and nothing unloads it. The deferred unload of the non-keep path would have kept that guarantee.
   Evidence: `runner.go:195-205`, `runner.go:296-304`.

Tool calls:
- Read `decodeReport` in `internal/kwinplace/report.go` and `output.Ok` in `internal/output/output.go`. The context had only the diff of `ParseArmReport`, not how no-output and end lines are decoded or how the arm verb's envelope is shaped.

No throwaway repositories were created.
