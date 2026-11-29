```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that pins it.

**Per behaviour, the test that pins it**

1. At `stops`, a child whose state is `done` is no stop (`runwatch.go:293`). Pinned by `AChildDoneIsNoStopAndACancellingRunIsOne`, `StopsTellsOnlyTheStops` and `ANormalLandingPostsOnlyItsLandedLine` (`runwatch_test.go:287-341`). If done counted as a stop again, each would see an extra line.
2. A normal landing posts only its `landed` line, and posts it while batten moves Land → Worktree-Teardown → landed. Pinned by `ANormalLandingPostsOnlyItsLandedLine` (`runwatch_test.go:297-306`).
3. A batten state other than running over a done child is still a stop. This covers a failed Land or Worktree-Teardown row. Pinned by `BattenBlockedAtLandOverADoneChildPostsItsLine` (`runwatch_test.go:317-329`). No row sits at Worktree-Teardown, but it is the same predicate.
4. A derived state of `cancelling` over a done child, with batten still running, is a stop. Pinned by `AChildDoneIsNoStopAndACancellingRunIsOne` (`runwatch_test.go:292-294`), where the derived-state arm alone carries the stop.
5. A derived state of `halted` over a done child is a stop. No row pins the halted arm, though `AHaltedLandingPostsItsLine` names it (finding 2).
6. A derived state of `paused` over a done child, with batten's state still running (a pause intent alone), is a stop. Nothing pins this (finding 1).
7. A child that is blocked or failed is still a stop. Pinned by the existing rows `AChildBlockedAtARowPostsItsLineOnce` and `AChildGoingFromBlockedToFailedAndAPauseLiftingOverItEachPost`.
8. At `rows`, the child's finish is still told. Pinned by `RowsTellsEveryChange` (`runwatch_test.go:354`).

**Findings**

1. **MEDIUM**, `design`, `internal/dobbyengine/runwatch_test.go:287-341`: a pause over a done child has no covering row.
   - Before this diff, a done child was a stop of its own, so a pause at that point was told even without the `runfsm.Paused` arm in `watchStop`.
   - Now that arm alone carries the board entry's "a pause still sends its line" once the child is done.
   - A pause intent leaves batten's state at running, and then nothing else makes the reading a stop.
   - If `runfsm.Paused` were dropped from the switch at `runwatch.go:290`, every test would still pass. In `AChildGoingFromBlockedToFailedAndAPauseLiftingOverItEachPost`, the paused line is already a stop because the child failed and batten is paused.
   - Fix: add a row that writes the child done at Finalize, ticks `landingView`, then ticks with `r.Run = runfsm.Paused` and batten still running. It expects `[run watch] task: paused; batten running at Land; child done at Finalize`.
   - Evidence: `runwatch.go:289-294`, `runwatch_test.go:372`, `runfsm/state.go:83-86`.

2. **LOW**, `design` (test economy), `internal/dobbyengine/runwatch_test.go:308-315`: `AHaltedLandingPostsItsLine` does not test a halt.
   - The row also sets batten to `blocked`, so the line is owed whether or not the `runfsm.Halted` arm exists. Removing `Halted` from the switch leaves it passing.
   - What it pins is batten blocked over a done child, which `BattenBlockedAtLandOverADoneChildPostsItsLine` (`runwatch_test.go:317-329`) already covers.
   - The input can also never occur: `runfsm.Derive` takes `Halted` only from a child that is blocked, failed or awaiting, never from a done one (`runfsm/state.go:87-97`).
   - Fix: drop the row as a duplicate of `BattenBlockedAtLandOverADoneChildPostsItsLine`. The halt half of the board entry's line is reached over a blocked or failed child, which existing rows cover.

**Not a finding**
- **Loosened checks:** the expectations removed from `StopsTellsOnlyTheStops` and the renamed cancelling row still compare with exact `slices.Equal`. They now pin that the finish is not told, which is the behaviour this task asks for, so no check was loosened.

Tool calls: none, since the context already held everything this lens needed.
