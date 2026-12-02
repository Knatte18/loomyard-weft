```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical or previously broken behaviour, find the test that would fail if it broke, and flag narrow or redundant tests.

**Per critical behaviour, the test that pins it**

1. **Shell-check episode option unset on a real server** (the fixed defect, `windoworder.go:261`). Pinned by `TestEnsureShellWindow_ASucceedingCheckClosesAnOpenFailureEpisode` (`windoworder_integration_test.go`). It sets the option with `=<name>:`, runs the check, then reads the option back and expects it unset, so reverting to `exactSessionTarget` would leave it at `1` and fail the test.
2. **Shell-check episode option set on a real server** (the same defect, `windoworder.go:256`). **None.** On real tmux a rename failure cannot be forced. The tier0 row "a failed rename logs one Warn and sets the episode option" (`windoworder_test.go:205-218`) checks only that some `set-option` carrying `shellCheckFailedOption` was issued. It never checks the `-t` target, so reverting line 256 to `exactSessionTarget(session)` passes every test.
3. **Generation adoption: refuse a live foreign session, clear a stale incarnation, keep bindings on a probe failure** (guards against double launch and corrupt state). Pinned by `TestAdoptPaneGenerationLocked` (tier2) and `TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession` (tier0).
4. **`RemoveStrand` never kills a pane outside this session.** Pinned by `TestRemoveStrand_NeverKillsAPaneOutsideThisSession` (`strand_integration_test.go`), which asserts the other session's pane is still alive.
5. **Pane resolution refuses another session's pane** (input typed into the wrong agent). Pinned by `TestResolvePaneInThisSessionLocked` (tier2).
6. **Status never reports a strand live on a pane another owner claims.** Pinned by `TestStatus_NeverReportsAStrandLiveOnAPaneAnotherOwnerClaims` (`spawn_integration_test.go`).
7. **The launch reaps only the untracked pane, before `new-window`.** Pinned by `TestLaunchStrandLocked_ReapsUntrackedPanesBeforeChoosingASplitTarget` (tier2). Its exact-argv `kill-pane` check is stronger than the base test's.
8. **Reconcile keeps a binding found in another session and kills nothing.** Pinned by `TestReconcileLocked_KeepsABindingFoundInAnotherSession` (tier2).
9. **`Down` over a corrupt state deletes the state and spares a sibling session.** Pinned by `TestDown_ListsEveryWindowsPanesOverACorruptState` (tier2).
10. **`Down`'s discover stop, including after a failed listing.** Pinned by `TestDown_WritesTheDiscoverStopOnlyWhenItEndsTheServer` (tier2) and `TestDown_WritesTheDiscoverStopWhenTheSessionListingFails` (tier0).
11. **Ending a session by name: no kill when absent, `kill-session` alone beside siblings, `kill-server` after the last.** Pinned by `TestEndSessionByName` (tier2).
12. **Dead-holder name reclaim leaves live, hidden, paused and parent holders alone.** Pinned by `TestAddStrand_ReclaimsADeadHoldersName` (tier2), plus `TestAddStrand_FailedHolderListingIsTheAddsErrorAndTheHolderStays` (tier0).
13. **The op lock re-pins the bindings of an older build** (stale bindings run the wrong commands). Pinned by `TestWithOpLock_RepinsBindingsAnOlderBuildPinned` (tier2), plus `OpLockLeavesTheBindingsAloneWhenTheStampReadFails` (tier0).
14. **The capability probe goes through the socket-scoped `TmuxCmd`.** Pinned by `TestProbeCapabilityLocked_RunsVersionThenListCommandsThroughTmuxCmd` (tier2).

**Findings**

- **MEDIUM**, `design`, `internal/reedengine/windoworder_test.go:205-218`: the episode option's set path, a fixed defect, has no test that would catch it breaking again.
  - The tier0 row only checks that a `set-option` naming `shellCheckFailedOption` was issued. Reverting `windoworder.go:256` to `exactSessionTarget(session)` passes, and the unset-path test in `windoworder_integration_test.go` does not reach line 256.
  - Fix: in that row, assert the set call's argv equals `set-option -t =worktree: <option> 1`, or its `-t` value equals `exactSessionWindowTarget(e.SessionName())`.
- **LOW**, `design`, `internal/reedengine/overlay_integration_test.go` (`TestReapSessionPanes_RealTmux` / `AnAbsentSessionIsAnError`): a redundant subtest.
  - The "list-panes failure still reaches kill-session" row of `TestReapSession_CallOrdering_RealTmux`, in the same file, already asserts that `reapSessionPanes` errors exactly when the session is absent.
  - Fix: drop the subtest.
- **LOW**, `design`, `internal/reedengine/window_integration_test.go` (`TestOpenWindow_WithNoSessionCreatesNothing`): a narrow test the broad table could hold.
  - It is a separate top-level test for one case that was a row of the base `TestOpenWindow` table.
  - Fix: fold it into `TestOpenWindow_AgainstTheWindowsASessionHolds` as a row that ends the session first and expects `ErrNoSession` and no `new-window`.
- **LOW**, `design`, `internal/reedengine/listreconcile_integration_test.go` (lines from `6abe712c4`): the move order of shell-window strands is no longer pinned.
  - The base tier0 rows compared `wantBreaks` in exact order. The moved test sorts both sides, and the commit carries no `Loosened-Check:` trailer, though the order is a non-critical property.
  - Fix: either pin tmux's listing order, read from `list-panes`, or add the trailer naming the cause.
- **LOW**, `design`, `internal/reedengine/namerepair_integration_test.go` (`TestRepairNames_OnRealPanes`): name repair's log lines are no longer asserted.
  - The deleted `TestRepairNames_PaneTitle` was `//testtiming:keep` for the "reed: repaired pane title" log line and the exact `select-pane -T` argv.
  - The deleted rows of `TestRepairNames_SessionName` asserted the "reed: repaired session name" Info count for single-run renames.
  - The moved test asserts neither the log lines nor the argv, and no commit carries a `Loosened-Check:` trailer.
  - Fix: assert both log lines through `logcapture`, which drops `t.Parallel`, or keep a small tier0 row for them.

No throwaway repositories were created.

Tool calls:
1. Read the episode-option check in `windoworder_test.go`, because the diff showed only part of that hunk and not whether the `-t` target is asserted.
