```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I looked for the test row that would fail if that behaviour broke.

**Per behaviour, the test that pins it**

- **`StandInAnchor` falls back to the hub's first home (in position order) when the parent has no entry and no titled window, counted.** Pinned by `TestStandInAnchor/TheHubsFirstHomeWithNoEntryAndNoTitledWindow` (`internal/kwinplace/planner_test.go`, the `hubHomes` row). It wants `d2` from homes `d3` and `d2`, so it pins position order over map order.
- **`StandInAnchor` falls back to the hub's first home when the parent has an entry but neither a shown window nor a home, counted.** Pinned by `TestStandInAnchor/TheHubsFirstHomeWhenTheParentHasNeitherWindowNorHome`.
- **The parent's shown window and the parent's home win over the hub's first home, and are not counted.** Pinned by `TestStandInAnchor/TheParentsWindowWhereKWinShowsIt`, `TheParentsHomeWhileItsWindowIsNotShown` and `TheParentsHomeWhileItsWindowIsOnEveryDesktop`. These rows now also want `counted false`, so a swapped order fails on `Counted` or on the desktop.
- **The current desktop is the last resort when no hub entry has a home.** Pinned by the existing `TheCurrentDesktop…` rows, all with empty places or only a homeless parent.
- **The parent's window found by its title wins over the hub's first home.** No row pins this precedence. `TheParentsTitledWindowWithNoEntry` has empty places, so `firstHubHome` returns "" there whatever the order. Under the rubric this is a single uncovered case, so it is no finding.
- **`Plan` with `AnchorCounted` skips the `next` step and fills the anchor desktop.** Pinned by `TestRecordings_PlaceFillsTheHubsFirstDesktopWithRoom` (`internal/kwinplace/recordings_test.go`), through `Flow` and the recorded Neve query. It fails on the old code: the stand-in was the current desktop B3, and `next` stepped past it to B4. `TestPlan` has no `AnchorCounted` row, but the recordings test covers it.
- **A counted anchor still passes a full desktop.** Pinned by `TestRecordings_PlanPassesADesktopOverCapacity`, which now expects the B3 stand-in to be counted and still wants B4.
- **`Plan`: an anchor that names no desktop starts at the current one.** This branch was rewritten. Pinned by the existing `TestPlan/AnAnchorNamingNoDesktopStartsAtTheCurrentOne`.
- **`Plan`: a prime window under `next` takes no step, and a home wins over the mode.** Pinned by the existing `TestPlan/PrimeUnderNextStartsAtTheAnchor`, `HomeWinsOverTheMode` and `NextFromTheLastDesktopCreatesTheNextOne`.
- **`Placement.Reason`, the `logger.Info` plan line and `desktopLabel`.** No test. These are read only by a person in a log, so the rubric exempts them. Clearing `got.Reason` in `TestPlan` and the recordings test removes no prior assertion, since the field is new.
- **The placement child's trace goes to the logs of the window's worktree once the worktree resolves.** Pinned by `TestPlaceWindowChild/RefusedTaskMode` and `RefusedMachineMode` (`internal/reedcli/placewindowchild_integration_test.go`). They now poll `logger.LogsDir(location)`, which would time out if the trace stayed among the hub's logs.
- **A worktree that does not resolve keeps its trace among the hub's logs.** No test, before or after the diff. It neither broke before nor guards anything critical, so it is no finding.
- **`logsHold` now takes a directory.** `TestWindowWatch` still reads `fabriclayout.HubLogsDir(hubPath)`, so the watch child's assertion is unchanged.

**Findings**

None. I checked the remaining test-economy items and found nothing:
- **Loosened checks:** none. The over-capacity test changes its expected stand-in from `b2` to `b3`, counted, but keeps the same target.
- **Tautologies:** none. Every expected zone and desktop is a literal id from the recording or a fixture.
- **Duplicates:** none. Each new row and test pins a distinct branch.

**Tool calls**

1. I grepped the tests for the unresolved-worktree warning, the flow harness's `Parent` and `Mode` fields, and `AnchorCounted` and `Anchor:` uses, to learn whether the unresolved branch and the counted path have a test. My context did not hold the test files beyond the diff.
2. I listed `TestPlan`'s row names and anchors, to learn whether a row covers the rewritten "anchor names no desktop" branch. The diff showed none of those rows.

I created no throwaway repository.
