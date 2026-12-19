# Card 8 — reedengine-windows-layout-flow

**Create:**
- `internal/reedengine/windowflow_integration_test.go`
- `plan:internal/reedengine#TestWindowsAndLayout_RealTmux` -> `func TestWindowsAndLayout_RealTmux(t *testing.T)`

**Delete:**
- `internal/reedengine/ownwindow_integration_test.go`
- `internal/reedengine/windoworder_integration_test.go`
- `internal/reedengine/selvagepane_integration_test.go`
- `internal/reedengine/follow_integration_test.go`
- `internal/reedengine/windowtarget_integration_test.go`
- `internal/reedengine/sharedwindowresize_integration_test.go`
- `internal/reedengine/window_integration_test.go`
- `internal/reedengine/overlay_integration_test.go`
- `internal/reedengine#TestDeadSelvagePaneIsHealedByUpWithoutCorruptingLayout`
- `internal/reedengine#TestStrandOpsIgnoreASecondCurrentWindow`
- `internal/reedengine#TestStatus_ReportsOwnWindowStrandsFromTheSessionListing`

**Uses:**
- `internal/reedengine#newSharedServerEngine`
- `internal/reedengine#newColdScratchEngine`
- `internal/reedengine#startInPTY`
- `internal/reedengine#windowOfPane`

**After:**
- `2-reedengine-shell-window-fix-table`
- `3-reedengine-strands-window-table`
- `6-reedengine-tier2-rig`
- `7-reedengine-strand-lifecycle-flow`

**Intent:**
D5's family 2, windows and layout, as one broad tier2 test in the new file `internal/reedengine/windowflow_integration_test.go`, which is tier2.
`TestWindowsAndLayout_RealTmux` opens with `tiergate.Require(t, 2)` and `t.Parallel`, carries a doc comment listing its scenarios,
and runs one named parallel subtest per folded test:
own window and its group window, window order and replace, the Selvage pane and its healing by up, follow,
the window target and a second current window, the shared-window resize hook, open window, the session reap of `overlay_integration_test.go`,
the session listing of the same file, and status reading own-window strands from the session listing.

Each top-level test goes to one subtest of `TestWindowsAndLayout_RealTmux`:

- `ownwindow_integration_test.go`: `TestOwnWindow_RealTmux` and `TestJoinGroupWindowLocked_SplitsTheGroupWindowsFirstPaneDetached`.
- `windoworder_integration_test.go`: `TestWindowOrder_RealTmux` and `TestReplaceStrand_RealTmux`.
- `selvagepane_integration_test.go`: `TestEnsureSelvagePaneLocked_SplitsOnceBelowTheBottommostPane`.
- `follow_integration_test.go`: `TestFollow_RealTmux`.
- `windowtarget_integration_test.go`: `TestStrandWindowTarget_RealTmux`.
- `sharedwindowresize_integration_test.go`: `TestSharedWindowResizeHook_RealTmux`.
- `window_integration_test.go`: `TestOpenWindow_RealTmux`.
- `overlay_integration_test.go`: `TestListSessions_RealTmux`, `TestReapSessionPanes_RealTmux` and `TestReapSession_CallOrdering_RealTmux`.
- The three deleted members: `TestDeadSelvagePaneIsHealedByUpWithoutCorruptingLayout`, `TestStrandOpsIgnoreASecondCurrentWindow`
  and `TestStatus_ReportsOwnWindowStrandsFromTheSessionListing`.

The `TestListSessions_RealTmux` subtest keeps a key of its own and runs its steps in order,
since it asserts the server's whole session set and its `AServerThatStoppedAnsweringIsNoServer` step stops the server (D4).
`TestDeadSelvagePaneIsHealedByUpWithoutCorruptingLayout` and `TestStrandOpsIgnoreASecondCurrentWindow` leave `contract_integration_test.go`,
which pins no wire behaviour with them; its helper `assertOnlySelvageFillsTheWindow` moves with the first.

The per-file `_RealTmux` twins either fold in as a subtest that proves an effect on real tmux,
or lose the cases a D2 table row now decides (D5):
`TestStrandWindowTarget_RealTmux`'s choice cases go to card 3's rows and its effect on a real second window stays;
`TestWindowOrder_RealTmux`'s placement cases are `TestWindowOrder`'s and card 2's rows, and its real rename and move of the shell window stays.
Every other assertion of every deleted test is kept.
A subtest from a file built only on Linux (`follow_integration_test.go`) or never on Windows (`sharedwindowresize_integration_test.go`)
skips on the platforms its file's constraint left out, read from `runtime.GOOS`.
Server sources follow D4's sharing rules as card 7 states them:
`TestFollow_RealTmux` attaches a pty client, so it keeps a key of its own,
and the Selvage healing case, which boots its own server today, keeps one.
A helper only a deleted file used moves into the new file with its test.
No deleted test carries `//testtiming:keep`.

**ImpactSummary:** test-only; eight tier2 files and three tier2 members of reedengine fold into one family file, no production code changes.

**Commit:** 8: reedengine: fold the window and layout tier2 tests into one flow
