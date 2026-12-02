```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran a concrete case through each function and branch the diff adds or changes.

**Per function or branch: the case run, and whether it is correct**

- **`windoworder.go` `ensureShellWindowLocked`, set and unset of the failure episode** (`"=<name>:"`): correct.
  - Case: a failed repair with no episode open. It warns, then `set-option -t =s: @opt 1`, a session option set through a pane target.
  - Case: a repair that succeeds while the episode is open. It logs at Info and then runs `set-option -u -t =s:`.
  - `episodeOpen` reads `windows[0].ShellCheckFailed`. `TestEnsureShellWindow_ASucceedingCheckClosesAnOpenFailureEpisode` drives this on a real server and reads the option back as empty.
  - No other production `set-option` uses `exactSessionTarget` (grep in the manifest).
- **`newSharedServerEngine`**: correct.
  - `MkdirTemp` with `"worktree-"` gives each test a unique session name.
  - The `new-session` failure path fails the test.
  - Cleanup kills the session; a session the test already ended is tolerated.
- **`recordTmuxCalls`**: correct. With no script and `real` set, `exec` forwards to `runStdin`, `output` or `run` according to stdin and capture (`faketmux_test.go:295-304`). The `sessionListVerb` synthesis is skipped when `real != nil` (`:268`).
- **`newOwnServerEngine`**: correct. `KillOnCleanup` registers the key before `new-session`.
- **`TestEndSessionByName`**: correct. Rows run: absent session, siblings remain, last session.
- **`TestDown_*` (tier2 and the tier0 listing-failure test)**: correct.
  - The `ServerNotConfirmedGone` row stubs `ensureServerGone`.
  - With `wantErr` nil, `errors.Is(err, nil)` holds only when `err` is nil.
- **`TestAdoptPaneGenerationLocked` (real)**: correct.
  - Probe failure: the own session is killed, and the stamp is kept.
  - The `-orig` name is gone.
  - Namesake of another incarnation: cleared.
- **`TestStatus_ReportsOwnWindowStrandsFromTheSessionListing`**: correct.
  - The engine pane waits for `sleep` in the foreground.
  - The ended window reads as unlisted.
  - The other session gives `session:index`.
- **`TestListReconcilePanesLocked_*OnRealTmux`**: correct.
  - The dead bound pane comes from `split-window ... true` under `remain-on-exit`.
  - With the session killed, the first listing fails.
- **`TestStrandWindowTarget_RealTmux`**: correct. Both failure rows kill the session before the listing they target.
- **`TestReconcileLocked_KeepsABindingFoundInAnotherSession` / `LookupFails`**: correct.
  - The absent socket makes `panePlacements` return the error (`ownwindow.go:112-115`).
  - The binding is cleared, as the row names.
- **`TestReapSession_CallOrdering_RealTmux`**: correct. The absent row hands `nil` live panes to `sessionReapRoots`, and the empty comparison holds.
- **`TestListSessions_RealTmux`**: correct. Kill, then a wait until `IsNoServer` reads true.
- **`TestListServerPanes_ReadsAServerThatIsNotRunningAsNoPane` / `AServerKilledAfterItStarted`**: not correct (F1).
- **`TestListServerPanes_ReadsEachStrandsLivenessFromOneListing`**: correct only when the race below is not hit (F2).
- **`TestOpenWindow_AgainstTheWindowsASessionHolds` / `AWindowGoneBeforeItsReadBackIsStillOpened`**: does not reliably reach the branch it names (F3).
- The rest are correct for the cases run:
  - `TestFollowSession_SelectsFromTheWindowMarks`: index mapping checked for every row.
  - `TestRepairNames_OnRealPanes`: the `queriedTag` empty-tag mapping checked.
  - `TestWatchNames`, `TestWithOpLock_RepinsBindingsAnOlderBuildPinned`, `TestGuardBootSessionLocked`, `TestServerIdentityLocked`.
  - `TestAttachArgv_RealTmux*`: the `\b` client match does not confuse `/dev/pts/1` with `/dev/pts/12`.
  - The remote-control, Selvage, join, probe, `RemoveStrand`, `ResolvePane`, `AddStrand*` and `LoadOrInitState` tests.

**Findings**

- **F1 — MEDIUM, design.** `internal/reedengine/serverpanes_integration_test.go:325-330`, the row `AServerKilledAfterItStarted`.
  - Summary: the row runs `kill-server` and lists at once. That is the race commit `744cc87c7` fixed for `ListSessions` and left open here.
  - Mechanism: `kill-server` returns before the server exits. A `list-panes -a` that reaches the dying server fails with "server exited unexpectedly".
  - `ListServerPanes` returns that error (`serverpanes.go:98-101`), and the tier0 row `AnotherFailure` pins that wording as an error (`serverpanes_test.go`). So `t.Fatalf("ListServerPanes() = %v; want nil")` can fire under load.
  - Fix: wait until the key reads as no server before listing, as `overlay_integration_test.go` does.
- **F2 — LOW, design.** `internal/reedengine/serverpanes_integration_test.go:143-145, 167`.
  - Summary: the shell-only rows (`shell-only`, `title-with-spaces`, `empty-title`) list panes without waiting for the start shell to reach the foreground.
  - Effect: a pane read before the shell's exec shows a foreground command other than the shell. Its strand would then read `Live:true` against the expected not-live row.
  - The Status test waits through `waitForForeground` (`lifecycle_integration_test.go:706-724`); this test does not.
- **F3 — LOW, design.** `internal/reedengine/window_integration_test.go:779` (the row with `seconds: "0"`).
  - Summary: the row claims to drive OpenWindow's read-back of a window that is already gone. A stub that sleeps 0 seconds may still be alive at the read-back, and the row asserts only `err == nil`.
  - So whether the gone-window branch runs depends on timing. The tier0 row it replaced injected the read-back failure every time (`window_test.go`, the removed `AWindowGoneBeforeItsReadBackIsStillOpened`).

**Tool calls**

1. grep for `serverListVerb` and the no-server handling in `serverpanes.go` and `reconcile.go`: needed to judge F1 and the `LookupFails` row, which the manifest did not hold.
2. `serverpanes.go:85-115` and a grep for callers of the server-wide listing: `ListServerPanes`' error switch, not in context.
3. grep for the `serverListVerb` definition and the production `list-panes -a` sites: to find reconcile's lookup.
4. `ownwindow.go:95-139`: `panePlacements`' error path, to check whether `LookupFails` fails the lookup.

I created no throwaway repositories.
