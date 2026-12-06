```yaml
lens: code-tests
outcome: reported
```

Restating the task: code-tests lens. For each critical behaviour, name the test that pins it, and flag narrow, per-helper or tautological tests.

**Per critical behaviour, the test that pins it:**
- **Production default of the watchdog durable sink** (nil seam falls back to `logger.SetDurableSinkDir`): pinned. `TestWatchdogCmd_ExitsZeroBeforeOrInsteadOfLooping` reads the trace file from `HubLogsDir(hub)` with no seam set (`internal/reedcli/watchdog_test.go` ~1023–1028). `TestWatchdogCmd_FailsOnAnUnusableLockPath` also runs the default.
- **Debug log reaching the boot through a variable set on the child only:** pinned by `TestSmokeDebugLog`. `lymbin.RunWithEnv` sets `LYM_REED_DEBUG=2`, and `template_posix.yaml:5` reads `${env:LYM_REED_DEBUG:-0}`.
- **Remove never kills a sibling worktree's pane:** pinned by `TestSmokeOrphanSession/RemoveNeverKillsASiblingWorktreesPane` (`smoke_staterecovery_test.go`).
- **Down kills only its own session, by exact name, and ends the server only when no session remains:** pinned by `TestDown_ListsEveryWindowsPanesOverACorruptState` (`lifecycleplan_test.go:442-479`, exact `kill-session` target) and `TestDown_EndsTheServerOnlyWhenNoSessionRemainsAndWritesTheStop` (`lifecycle_integration_test.go`).
- **A foreign pane is never adopted:** pinned by `TestSmokeSessionReconcile/ForeignPaneIsReapedByUpAndNeverAdoptedByAdd`.
- **A stale `reed.json` is not read as live, and resume rebuilds:** pinned by `TestSmokeStaleStateFile`.
- **The orphan reap spares the prefix-sharing sibling, ends every descendant and allows a second reap:** pinned by `TestWatchdogReap`.
- **A never-entered orphan is still reaped:** pinned. `planReapCycle` takes only the live list, not the known map, and `TestPlanReapCycle` drives it (`watchdog_test.go:160`, call at :297).
- **A relaunched own window leaves no second copy of the old pane:** pinned by `TestKillReplacedOwnWindowPaneLocked` (`ownwindow_test.go`, new).
- **A sole leftover pane stays while Selvage is gone:** pinned by `selvagepane_test.go:40` `SoleBoundPaneWithoutSelvageStays`.
- **A size mismatch creates nothing:** pinned by `TestCreateOwnWindowPaneLocked_SizeMismatchCreatesNothing`.
- **A hold op on a removed strand wraps `ErrUnknownStrand`, and a relaunch of a strand that is not held is refused:** pinned by `TestHoldOps_RefuseWhatTheStrandTableCannotServe`.
- **Selvage keeps the session alive when every strand pane dies:** pinned by `TestSmokeSelvage/SurvivesAndStaysSoleAcrossAddRemoveAndReconcile`.
- **A cold add runs the whole boot body, Selvage included:** none. The deleted `ColdAddBootsAndAddsInOneCall` asserted 2 panes (Selvage plus the strand). `TestCommand_ColdHub/AddNotUp_SelfHealsAndSucceeds` checks only envelope, status and live (`cli_integration_test.go`). `runUnlessNameSteps` compares panes before and after only. See finding 1.
- **Resume of a shell-only strand past the grace keeps the Selvage pane:** none found in my calls. The deleted `ShellOnlyStrandReadsDeadPastTheGraceAndResumeRelaunchesIt` asserted that the Selvage ID is unchanged, and I found no tier0 row for it. Not verified exhaustively.

**Findings:**

1. **MEDIUM**, design, `internal/reedcli/smoke_coldstart_test.go:70`. No remaining test asserts that a cold `add` builds Selvage, the pane that keeps the session alive. The deleted step's "2 panes" assertion is the only one that did, and the new header comment's claim that `TestCommand_ColdHub` pins this does not hold. Evidence: diff 003 lines 376-399 (deleted step), and `cli_integration_test.go` `AddNotUp_SelfHealsAndSucceeds`, which has no pane count or Selvage check.

2. **LOW**, design, `internal/reedengine/strandplan_test.go:79`. `TestLogColdAddAttribution_NamesTheSocketAndSessionOnlyWhenTheAddBooted` is a per-helper test of a helper extracted for it. It pins `logColdAddAttribution` alone, not the call `AddStrandUnless` makes with `booted` (`strand.go:591`). The deleted tier2 `TestAddStrand_LogsAttributionOnlyOnColdBoot` pinned the cold-versus-warm wiring through `AddStrand`. Fix: drive `AddStrand` over the fake with a scripted cold and warm `EnsureSession`.

3. **LOW**, design, `internal/reedengine/ownwindow_test.go`, `TestRelayoutSharedWindowsLocked`. The test is tautological on the hook: the expected `set-hook` argv is built with the production `evenLayoutResizeHook(tt.wantLayout)`. It should assert a literal hook string from a worked example.

4. **LOW**, consistency, `internal/reedengine/ownwindow_test.go`. `TestMarkOwnWindowLocked` repeats `TestOpenOwnWindowLocked`'s `wantOptions` assertion on the same options (`@lym_own`, `@lym_unseen`, `@lym_overview`) through `openOwnWindowLocked` (`windoworderplan_test.go`). Its segment-color and group rows belong as rows of `TestOpenOwnWindowLocked`.

5. **LOW**, consistency, `internal/reedengine/ownwindow_test.go`. `TestJoinGroupWindowLocked_SplitsTheFirstListedPaneInTheToldDirection` and the existing `TestJoinGroupWindowLocked_RefusesASilentlyReusedPane` are narrow tests of one function. They belong in one table test of `joinGroupWindowLocked`.

6. **LOW**, consistency, `internal/reedengine/lifecycleplan_test.go:446`. `TestDown_ListsEveryWindowsPanesOverACorruptState` runs the same `downEngine` with a sibling listing as the `SiblingLive` row of `TestDown_WritesTheDiscoverStopOnlyWhenItEndsTheServer`. Its corrupt-state, sequence and exact-target assertions could be a row there.

7. **LOW**, consistency, `internal/reedengine/probe_test.go:53`. `TestProbeCapabilityLocked_RunsVersionThenListCommandsThroughTmuxCmd` is a narrow test beside the table test `TestProbeCapability` in the same file. The call-sequence check could be an assertion on its healthy row.

8. **LOW**, consistency, `internal/reedengine/windoworderplan_test.go`. `TestSelectStrandWindowLocked` is a per-helper test of a two-branch helper that its callers reach (the replace path). A public-surface test should hold it.

Tool calls:
- Read `watchdog_test.go` ~990-1035, ~160-240 and grepped `reedengine` tier0 tests and `unlessname_integration_test.go`. The manifest lacked the trace-row reading, the reap-planner rows and the tier0 coverage of sole-leftover, grace and cold-add Selvage.

No throwaway repositories created.
