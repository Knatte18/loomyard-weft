```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I looked for the test that would fail if it broke.

**Critical behaviours and the tests that pin them**

1. A Ctrl+C-ended session (pane dead or back at its start shell) reads exited, and a held, retiring, elsewhere, unlisted or untracked strand reads down. Without this, `lym beam stop` or `lym orch stop` would relaunch instead of stop.
   Pinned by `TestRunnerSession_StrandPresence` (internal/orchcli/watch_test.go:18).
2. A down strand ends the watcher even when an Exited restart is wired.
   Pinned by `TestWatcher_ExitedSessionRelaunchesTheOrch/ADownStrandEndsTheWatcher` (internal/orchengine/restart_test.go:151).
3. An exited session is relaunched once and the watcher follows the new strand.
   Pinned by `TestWatcher_ExitedSessionRelaunchesTheOrch/AnExitedSessionIsRelaunchedOnce` (restart_test.go:150).
4. The no-loop guard: a session that ends within `exitRelaunchMinUptime` of its launch ends the watcher.
   Pinned by `TestWatcher_ExitedSessionRelaunchesTheOrch/ASessionEndedSoonAfterItsLaunchEndsTheWatcher`.
5. A failed relaunch ends the watcher and records the reason.
   Pinned by `TestWatcher_ExitedSessionRelaunchesTheOrch/AFailedRelaunchEndsTheWatcher`.
6. The note joins the prompt of a fresh launch.
   Pinned by `TestRelaunchOrch_RestartsOverTheLiveLimitedStrand/FreshLaunchCarriesTheNote` (internal/orchcli/start_test.go:858).
7. The prime's note names no beam stop, so the empty optional marker renders.
   Pinned by `TestRenderPointers_OneLineNamingTheirPaths` (internal/orchengine/prompt_test.go:166 and :183).
8. The owner check runs before an exit relaunch, so a beam another machine owns is stopped, not relaunched. If this breaks, a second orch runs for that beam on the wrong machine.
   **None.** `watcher_owner_test.go` has only `TestWatcher_AnAdoptThatLiftsLetsTheNextTickStopTheStrand` and `TestWatcher_EndsTheProcessesAndStopsTheOrchOfABeamOwnedElsewhere`, and both drive a live strand. No test drives an exited strand with the owner elsewhere.
9. The beam's stop button is in the shipped template.
   Pinned by `TestLoadConfig_TemplateDefaultsResolve` (internal/reedengine/config_test.go:112). It is not state-critical.

**Findings**

- **MEDIUM, design.** Location: internal/orchengine/restart.go:104, the `w.ownerTick(st)` call in `strandNotLive`.
  Summary: no test pins that an exited strand of a beam owned by another machine is stopped instead of relaunched. If the call were dropped or moved after `w.restart.Exited(st)`, every test would still pass, and the beam's orch would be relaunched on a machine that does not own it.
  Evidence: internal/orchengine/watcher_owner_test.go:14 and :42 drive only live strands. restart_test.go:149–155 has no owner row.
  Fix: add a row to `TestWatcher_ExitedSessionRelaunchesTheOrch` with an owner watch that reads elsewhere. Assert that the watcher ends with `owned by machine …`, that the owner's Stop was called, and that `calls` holds no `exited`.

I found no narrow-test finding. The new cases are rows or assertions in existing tests, plus one table test, `TestWatcher_ExitedSessionRelaunchesTheOrch`, whose behaviour no existing test covers.

**Tool calls**
1. grep of the owner, restart and exit-relaunch tests in orchengine and orchcli, to find which tests drive the exited path. My context held only the diff's test hunks.
2. grep for the files and names of the owner-check tests, to locate the owner test file my context lacked.
3. grep of `watcher_owner_test.go`'s tests and strand liveness, to see whether either test drives an exited strand.

I created no throwaway repository.
