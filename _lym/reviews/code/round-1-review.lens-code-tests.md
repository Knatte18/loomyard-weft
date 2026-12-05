```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that would catch it breaking.

**Per critical behaviour, the test that pins it**

1. **A window whose parent has no entry in the places file gets a pre-launch plan and an armed script.** This is the reported bug: such a window opened on the active desktop. Pinned by `TestFlow_ArmDesktop/AParentWithNoEntryIsFoundByItsTitle` (`internal/kwinplace/arm_test.go:74`). The old code returned "" and armed nothing, so the row's `wantArms` of d2 fails on it.
2. **A parent whose entry settles during the pre-launch wait anchors where its window stands after a fresh KWin query.** Pinned by `TestFlow_ArmDesktop/AParentThatSettlesWhileTheLaunchWaitsAnchorsWhereItsWindowNowIs` (`arm_test.go:53`).
   - The old code armed nothing, so the row fails on it.
   - Code that kept the first snapshot would find no window 9 and anchor on the entry's `LastDesktop` d3. It would arm d3, not the d2 the row asks for, so the re-query is pinned too.
3. **A parent that never settles within the bound still gets an arm, from the stand-in.** Pinned by `TestFlow_ArmDesktop/AParentThatNeverSettlesCountsFromAStandIn` (`arm_test.go:65`). The old code armed nothing, so the row fails on it.
4. **The pre-launch wait stays within `armParentWait` and `armParentAbsentWait`, not the flow's 180 s and 10 s.** No test asserts this. It is not critical as the rubric defines it: breaking it loses no data and corrupts no record or run state. The arm verb's `ArmVerbBudget` would cut the wait, the arm would fail and be logged, and the window would be placed once it shows. So there is no finding.

**Findings:** none.
- Every behaviour above that broke before has a row that fails on the old code.
- Each `wantArms` value is a literal desktop, not one computed by the code under test.
- The removed row `AParentWhosePlaceIsNotKnownArmsNothing` pinned behaviour the goal asks to change. Its three replacement rows sit in the same table test, so nothing is loosened.
- The three new rows are rows of the existing broad `TestFlow_ArmDesktop`, not separate narrow tests, so there is no merge finding.

One note outside this lens's procedure: in the harness, the stand-in in row 3 resolves to the current desktop d1. The row would therefore also pass if `ArmDesktop` anchored on the current desktop without using the stand-in. Row 1 does tell the stand-in apart from the current desktop.

Tool calls: none.
