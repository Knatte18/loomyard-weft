# Card 10 — reedengine-server-flow

**Create:**
- `internal/reedengine/serverflow_integration_test.go`
- `plan:internal/reedengine#TestServer_RealTmux` -> `func TestServer_RealTmux(t *testing.T)`
- `plan:internal/reedengine#TestServerSerial_RealTmux` -> `func TestServerSerial_RealTmux(t *testing.T)`

**Delete:**
- `internal/reedengine/serverconfig_integration_test.go`
- `internal/reedengine/tmuxconf_integration_test.go`
- `internal/reedengine/stopserver_integration_test.go`
- `internal/reedengine/downforcekill_integration_test.go`
- `internal/reedengine/generation_integration_test.go`
- `internal/reedengine/serverpanes_integration_test.go`
- `internal/reedengine/listreconcile_integration_test.go`
- `internal/reedengine/reconcile_integration_test.go`
- `internal/reedengine/slacktoggle_integration_test.go`
- `internal/reedengine/slacktoggle_test.go`
- `internal/reedengine/lifecycle_integration_test.go`
- `internal/reedengine/attachgeometry_integration_test.go`

**Uses:**
- `internal/reedengine#newHubEngine`
- `internal/reedengine#newOwnServerEngine`
- `internal/reedengine#newSharedServerEngine`
- `internal/reedengine#newColdScratchEngine`

**After:**
- `4-reedengine-recorded-session-stages`
- `6-reedengine-tier2-rig`
- `7-reedengine-strand-lifecycle-flow`
- `8-reedengine-windows-layout-flow`

**Intent:**
D5's family 4, the server, as one broad tier2 test in the new file `internal/reedengine/serverflow_integration_test.go`, which is tier2.
`TestServer_RealTmux` opens with `tiergate.Require(t, 2)` and `t.Parallel`, carries a doc comment listing its scenarios,
and runs one named parallel subtest per folded test:
the kit config sharing reed's shell pins, the boot guard and `reed.tmux_conf` (`TestGuardBootSessionLocked`, `TestBoot_TmuxConf`),
stop server, down's force kill of hangup-immune pane children, down ending the server only when no session remains,
the generation stamps of real sessions, the server pane listing and a server that is not running, the list reconcile and the reconcile across sessions,
and the Slack toggle's boot by a test binary.

Each top-level test goes to one subtest of `TestServer_RealTmux`, except the three named for the serial companion:

- `serverconfig_integration_test.go`: `TestKitConfigSharesReedsShellPins`;
  to the serial companion, `TestBoot_ReadsNoOperatorConfigAndStartsNonLoginPanes` and `TestProbeCapability_LeavesTheHubSocketAndNoProbeSocketBehind`.
- `tmuxconf_integration_test.go`: `TestGuardBootSessionLocked` and `TestBoot_TmuxConf`.
- `stopserver_integration_test.go`: `TestStopServer`.
- `downforcekill_integration_test.go`: `TestDown_ForceKillsHangupImmunePaneChildren`.
- `generation_integration_test.go`: `TestAdoptPaneGenerationLocked_ReadsTheStampsOfRealSessions`.
- `serverpanes_integration_test.go`: `TestListServerPanes_ReadsEachStrandsLivenessFromOneListing`
  and `TestListServerPanes_ReadsAServerThatIsNotRunningAsNoPane`.
- `listreconcile_integration_test.go`: `TestListReconcilePanesLocked_BreaksAStrandOutOfTheShellWindowOnRealTmux`.
- `reconcile_integration_test.go`: `TestReconcileLocked_KeepsABindingFoundInAnotherSession`.
- `slacktoggle_integration_test.go`: `TestPinnedLines_RealTmuxBootByATestBinaryPinsNone`.
- `slacktoggle_test.go`: to the serial companion, `TestShowToggleOutcome`.
- `lifecycle_integration_test.go`: `TestDown_EndsTheServerOnlyWhenNoSessionRemainsAndWritesTheStop`, its one test left after cards 7 and 8.
- `attachgeometry_integration_test.go`: no test.
`TestShowToggleOutcome` is tier1 today with a `recordingTmux` stand-in; it moves here so no reedengine tier1 test is left outside a flow (acceptance criteria),
and `recordingTmux` moves with it.
It spawns that stand-in as a binary (`slacktoggle_test.go:3-4`), so tier0 refuses it and tier1 is its lowest tier;
reedengine has no tier1 flow, and the criteria admit no lone tier1 test, so it runs at tier2 as a subtest of `TestServerSerial_RealTmux`.
It sets the process-global version probe through `setTmuxVersionProbeForTest` (`tmuxfloor_helper_test.go:10-23`), which every boot's floor check reads.
`TestBoot_ReadsNoOperatorConfigAndStartsNonLoginPanes` sets `HOME` with `t.Setenv`,
and `TestProbeCapability_LeavesTheHubSocketAndNoProbeSocketBehind` asserts that no probe socket is left in the socket directory, a check over every server.
These three become the subtests of `TestServerSerial_RealTmux`, which calls no `t.Parallel`,
and its doc comment names that state: the version probe and its floor cache, `HOME` and the socket directory (D5).
Before the commit, break `ShowToggleOutcome`, see its moved subtest fail, and restore the code.

Each subtest that sets a server or global option of its own, a hook, a sourced config file, or kills a server keeps a key of its own (D4);
the `reed.tmux_conf` subtests and the boot-log subtests register their key after reed's first boot, per `PATTERN-test-isolation`'s hermetic servers section.
A subtest from a file built only on Linux (`tmuxconf_integration_test.go`) or never on Windows skips on the platforms its file's constraint left out.
The force-kill subtest keeps down's kill of hangup-immune children asserted, a critical past fault (D7).
`TestAdoptPaneGenerationLocked_ReadsTheStampsOfRealSessions` keeps the real stamps; card 4's rows hold the classification's cases.
`lifecycle_integration_test.go` loses its last test here, after cards 7 and 8 took the others, and is deleted with its single-file helpers moved along.
`attachgeometry_integration_test.go`, emptied by card 6, is deleted.
A helper only a deleted file used moves into the new file with its test.
Every other assertion of every deleted test is kept; no deleted test carries `//testtiming:keep`.
After this card reedengine's tier1 and tier2 test functions are the four family flows, their serial companions and the contract tests D5 keeps.

**ImpactSummary:** test-only; twelve reedengine test files fold into one family file with one serial companion, no production code changes.

**Commit:** 10: reedengine: fold the server tier2 tests into one flow
