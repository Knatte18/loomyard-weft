```yaml
lens: code-tests
outcome: reported
```

## Per behaviour → test that pins it

1. `ApplyOrder.Moved` serialised into the apply script's input as `moved` list — `TestApplyScript_AddressesWindowsByInternalID` (`internal/kwinplace/scripts_test.go:21-40`).
2. Opening placement passes its one window as a one-item `Moved` — `TestFlow_Place` (`flow_test.go:273`).
3. `apply.js` moves every window in `input.moved` to the target desktop and output — none run by any gate; only the tier3 contract test (`contract_test.go:248`) touches `apply.js`, with one id, and it was not run.
4. Drifted hub window goes back to its home grid; a window of no hub stays in the grid after the hub's windows, as it stands — `ADriftedWindowGoesBackToItsZone` (`retile_test.go:474`).
5. Members sorted by order key — `ADriftedWindowGoesBackToItsZone`, `AGridOutOfOrderIsBuiltAgain`. Tie-break on worktree name for equal keys — none.
6. `gridStands` true → desktop untouched, listed `in_place` — `AStandingGridIsLeftUntouched` (`retile_test.go:488`).
7. `gridStands` false on zone order — `AGridOutOfOrderIsBuiltAgain`. False when a member is on another output or on several desktops — none. Empty-zone-holds-a-window — none. "A one by one grid never stands" — none.
8. Hub window homed elsewhere leaves the grid of the desktop it sits on and is moved to its home — `AWindowOnAnotherHomeLeavesThatDesktopsGrid` (`retile_test.go:508`).
9. Each `leftReason` (placing, off, minimized, no home, home gone) plus mode error text and a closed window left out of the report — `WindowsLeftWhereTheyAreAreNamed` (`retile_test.go:522`).
10. Full home takes the windows that fit, rest reported full — `AFullHomeTakesTheWindowsThatFit` (`retile_test.go:553`). Room 0 (no grid built at all) — none.
11. Failed apply leaves only its desktop's windows unplaced and unrecorded — `AFailedApplyLeavesOnlyItsDesktopsWindows` (`retile_test.go:564`).
12. Context ending mid-apply returns the error with a partial report and skips `recordRetiled` — none.
13. `recordRetiled` sets `LastDesktop` and `Output`, no home/key change — `ADriftedWindowGoesBackToItsZone` t1 assertion (`retile_test.go:483`). Its PID guard (an entry that has taken a newer window is left unchanged) — none.
14. Held placement lock → no query, no apply — `AHeldLockMovesNothing` (`retile_test.go:587`).
15. No per-desktop tiling → refused — `NoPerDesktopTilingMovesNothing` (`retile_test.go:603`). Tiling screen read failure / output not in KWin's report — none.
16. `windowPlacementMode` through `place-window` (prime and task) — `TestPlacementRequest` rows `PrimeTakesTheMachinesMode`, `TaskTakesItsOwnModeUnderThePrime` (`placewindowchild_integration_test.go:131-132`). Reworded error texts — none (and none existed at base).
17. `lym reed retile` verb: refusal outside a hub (`reedcli/retile.go:146`), refusal of a session without KWin (`retile.go:150`), prime-key → empty-slug mapping (`retile.go:175-178`), skipped group pre-run (`cli.go:167`), envelope keys `retiled`/`in_place`/`not_placed` (`retile.go:235-239`) — none for any.
18. Loosened pre-existing assertions — none. The harness default apply report now names every `Moved` window (`flow_test.go:132-136`); the `TestFlow_Retile` expected values are literals, not computed the code's way. No duplicate test.

## Findings

- **MEDIUM · design · `internal/reedcli/retile.go:173-180` (and `:143-151`, `cli.go:167`)** — The verb has no coverage at all: the prime's places key mapped to `""` before reading the settings chain, the outside-a-hub refusal and its way forward, the pre-run skip and the envelope keys are all untested. The `Mode` closure is inline inside `retileHubWindows` after `PreLaunch`/`NewRunner`, so no test without a desktop session can reach it; extracting it into a function the tier1 `TestPlacementRequest`-style fixture drives (prime row and task row) would pin the mapping, and a `clihelp.ExecuteIn` row could reach the outside-a-hub refusal, which comes before `PreLaunch`. Evidence: `retile.go:143-181`; `placewindowchild_integration_test.go:126-160` shows the fixture exists.
- **LOW · design · `internal/kwinplace/retile.go:276-291`** — `recordRetiled`'s PID guard (an entry reopened by a newer window before the write keeps its `LastDesktop`) has no row; removing the guard passes every `TestFlow_Retile` row. Evidence: `retile.go:396`; `retile_test.go:483` only checks the success write.
- **LOW · design · `internal/kwinplace/retile.go:243-246`** — The context-ended-during-apply path (returns the partial report with the ctx error and leaves the landed windows unrecorded) has no row. Evidence: `retile.go:244-246`; no row cancels the context.
- **LOW · design · `internal/kwinplace/retile.go:243-264`** — `gridStands`' output branch (a member on another output, the two-screen drift the entry's `## Seen` names), its several-desktops branch and its one-by-one rule are unpinned: with the output check removed, a drifted window on the second screen would be reported `in_place` and never moved, and no row fails. Evidence: `retile.go:357-363`; every `planWindow` is on output `DP` (`planner_test.go:124`).
- **LOW · design · `internal/kwinplace/contract_test.go:248`** — The only real-KWin test of `apply.js` passes a one-item `Moved`; the new multi-window move loop (`apply.js:132-138`) is never exercised against KWin, and the summary records the test was not run.
- **NIT · consistency · `internal/kwinplace/retile_test.go:595`, `:606`** — `AHeldLockMovesNothing` and `NoPerDesktopTilingMovesNothing` check substrings ("placement lock", "unsupported") where exact error texts are fixed and could be compared.

## Tool calls

1. grep flow_test.go harness fields and reedcli tests for mode-error texts — needed the fixture's output/geometry/tiled flag, not in context.
2. read flow_test.go harness, planner_test.go `planWindow`/`homed`, and `TestPlacementRequest` — needed capacity arithmetic, window output, and the windowPlacementMode-covering rows.
