```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I looked for the test row that would fail if it broke.

**Behaviours and the tests that pin them**

1. `StandInAnchor` with no entry, where one Konsole window bears the title on one desktop, returns that window's desktop.
   - Pinned by `TestStandInAnchor/TheParentsTitledWindowWithNoEntry` (planner_test.go:113).
   - Without the change it returns `d1`, so the row fails.
2. With no entry and no titled window, the current desktop stands in.
   - Pinned by `TestStandInAnchor/TheCurrentDesktopWithNoEntryAndNoTitledWindow`.
3. With no entry and two titled Konsole windows, the current desktop stands in.
   - Pinned by `TestStandInAnchor/TheCurrentDesktopWithNoEntryAndTwoTitledWindows`.
   - Without the exactly-one check it would pick `d3`.
4. A titled window that is not Konsole is ignored.
   - Pinned by `TestStandInAnchor/TheCurrentDesktopWithNoEntryAndOnlyANonKonsoleWindowTitled`.
5. An empty title names no window (the `title == ""` guard in `onlyWindowTitled`).
   - Pinned indirectly by `TestFlow_Place/NoParentEntryFallsBackWithinTheAbsentBound` (flow_test.go:879).
   - That test leaves `ParentTitle` empty and keeps the placed Konsole window `w1` on d3.
   - Without the guard the anchor would be d3, and `next` would step past the last desktop instead of targeting d2.
6. A titled window that sits on every desktop, or on none, makes the current desktop stand in (the `desktopOf(window) != ""` check on the no-entry branch).
   - Pinned by: none.
7. A parent with an entry anchors as before.
   - Pinned by the existing `TestStandInAnchor` rows: `TheParentsWindowWhereKWinShowsIt`, `...NotShown`, `...OnEveryDesktop` and `TheCurrentDesktopWithNeither`.
8. `Flow.placeLocked` passes `req.ParentTitle` to the stand-in anchor.
   - Pinned by `TestFlow_Place/NextFromAParentWithNoEntryCountsFromItsTitledWindow` (flow_test.go:1015).
   - Without the change the anchor is d2, `next` steps to d3 and the target is d3, so the row fails.
   - Its zones `w2, w3, w1` are a literal, not derived from the code.
9. `placementRequest` sets `ParentTitle` for a task and leaves it empty for the prime.
   - Pinned by `TestPlacementRequest` (placewindowchild_integration_test.go:306–310).
   - The task row fails without the change.
   - The assertion is only a prefix/suffix check (finding 3).
10. `placementRequest` titles the parent's window after the parent worktree itself, which matters for a nested parent such as a beam.
    - Pinned by: none (finding 2).

**Findings**

1. **LOW**, class `design`, at `internal/kwinplace/planner_test.go:113-116`.
   - No row pins the no-entry branch's `desktopOf(window) != ""` check.
   - Drop the check and `StandInAnchor` returns `""` instead of the current desktop for a titled window on every desktop or on none, yet every row still passes.
   - The entry branch has `TheParentsHomeWhileItsWindowIsOnEveryDesktop`; the no-entry branch has nothing matching it.
   - Evidence: planner.go:67, planner_test.go:96 and 111–116.
2. **LOW**, class `design`, at `internal/reedcli/placewindowchild_integration_test.go:289-292`.
   - Neither row has a parent other than the prime, so swapping `parent` for `primeName` in `boardengine.ConsoleWindowTitle(window.hubPath, primeName, parent)` still passes.
   - The nested-parent title is therefore uncovered.
   - A row for a task under a beam would pin it; its expected title starts `ORCH` and carries the beam's slug.
   - Evidence: placewindowchild.go:182, placewindowchild_integration_test.go:289–292.
3. **LOW**, class `design`, at `internal/reedcli/placewindowchild_integration_test.go:307`.
   - The parent title is checked only by `HasPrefix("ORCH ")` and `HasSuffix("] root")`.
   - A wrong shortname or project handle inside the brackets, for example `ORCH [xx:P1] root`, still passes.
   - The testing rules prefer exact equality against a literal: the hub fixture's recorded shortname with `P0`.
   - Evidence: placewindowchild_integration_test.go:307–308, handles.go:221.

**Tool calls**

- `grep` for `planWindow` and for the absent-parent and current-desktop flow tests: I needed `planWindow`'s resource class and caption, and to know which existing flow test pins the empty-title guard.
- `sed` of flow_test.go spans 140–155, 676–700 and 879–912: I needed the harness's default windows and current desktop, and the absent-bound fallback test the grep pointed to.
