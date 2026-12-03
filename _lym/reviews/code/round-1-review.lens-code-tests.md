```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Critical behaviours and the tests that pin them**

- **The arm script stays loaded after its run, and the next run does not unload it as a leftover.** If this broke, every window would lose its pre-launch desktop, or a live script would be unloaded. Pinned by `TestRunner_Arm` `KeepsTheScriptLoadedAndNoLongerRecordedAsLoaded` and `ANextRunLeavesTheKeptScriptAndDisarmUnloadsIt` (`internal/kwinplace/runner_test.go`, diff 006 lines 781–829).
- **An arm report that does not say "armed" unloads its script.** Pinned by `TestRunner_Arm` `ANonArmedReportUnloadsTheScript` (diff 006 lines 831–844).
- **Placement unloads the armed script once the window shows, or at the end when it never shows.** Pinned by `TestFlow_PlaceDisarmsTheArmedScript` (`flow_test.go`, diff 004 lines 875–924).
- **The planned desktop, and which windows get no arm.** Covers mode off, a target on the current desktop and a parent with no known place. Pinned by `TestFlow_ArmDesktop` (`arm_test.go`, diff 003 lines 315–412).
- **Free-tile planning.** Covers the first free tile, a minimized window's tile counted free, the unsplit root as one tile, a full desktop passed on, and every desktop full putting the window untiled onto the last. Pinned by `TestPlan` (`planner_test.go`, diff 004 lines 460–634) and `TestRecordings_PlanTakesTheFirstFreeTileOfARecordedDesktop`.
- **An untiled window on the last desktop takes no home, and the watch does not start for it.** Pinned by `TestFlow_Place` `EveryDesktopFromTheStartFullPutsTheWindowUntiledOntoTheLast` and `WhenPlacedRunsForAWindowPutInATileOnly` (diff 004 lines 595–607 and 818–868).
- **Seating records the last-seen desktop, so a later report does not rehome a seated window, and no tiled window moves.** Pinned by `TestFlow_Seat`, through its `lastDesktop` checks and the row `NoFreeTileFromItsDesktopOnLeavesTheWindowAndTheTiledOnesStay` (`seat_test.go`, diff 008 lines 279–386).
- **Retile leaves a window that is already in a tile of its home, never gives two windows one tile, and keeps the home on a failed apply.** Pinned by `TestFlow_Retile` (`retile_test.go`, diff 007).
- **A machine file that still holds the retired `desktop.tiling` keys loads instead of being refused.** Without this, placement and the window command would stop. Pinned by `TestLoadConfig` `MachineOverrideSetsPlacementBesideTheRetiredTileSize` (`internal/desktophook/config_test.go`, diff 002 lines 101–105).
- **The plugin name rides to `place-window` and into the request.** Pinned by `TestWindowCmd_OpensATerminalAttachedToTheToldWorktree` (`internal/reedcli/window_test.go`, diff 013 lines 211–245) and `TestPlacementRequest` (diff 012 lines 458–470).
- **A failed launch unloads the armed script (`disarmUnlaunched`).** No test, but no finding: a break only leaks a script, which unloads itself when a window with that title appears. Nothing is lost or corrupted.
- **How `arm.js` matches and claims a window.** No test; no recording covers it, and the decision record leaves this as its open point. A broken script reports no "armed" and the window falls back to being placed once it shows, so the break is not critical.

**Findings**

1. **Severity:** LOW
   **Class:** consistency
   **Location:** `internal/kwinplace/recordings_test.go`, the `Bogus` subtest of `TestRecordings_EveryRecordingReads`
   **Summary:** The new `ParseArmReport` unknown-kind assertion duplicates the `ALineOfAnotherKind` row of the new `TestParseArmReport` in the same file. Drop the assertion from `TestRecordings_EveryRecordingReads` and keep the table row.
   **Evidence:** diff 005 lines 350–352 against lines 361–397, row at line 377.

No throwaway repositories created.

Tool calls:
1. Grepped for tests calling `OpenWindow(` and for retired-key tests in desktophook, to find which tests cover the arm hand-off and the retired key; the manifest held no test callers of `OpenWindow`.
2. Listed `prelaunch_test.go` and grepped the machinecli integration test for arm assertions, to check whether `OpenWindow`'s arm step and the armed hand-off are asserted; the manifest lacked those test files.
