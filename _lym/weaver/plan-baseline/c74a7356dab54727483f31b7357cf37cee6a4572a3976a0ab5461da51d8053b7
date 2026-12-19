# Card 9 — reedengine-attached-client-flow

**Create:**
- `internal/reedengine/clientflow_integration_test.go`
- `plan:internal/reedengine#TestAttachedClient_RealTmux` -> `func TestAttachedClient_RealTmux(t *testing.T)`

**Delete:**
- `internal/reedengine/attach_integration_test.go`
- `internal/reedengine/bar_integration_test.go`
- `internal/reedengine/bindings_integration_test.go`
- `internal/reedengine/buttonclick_integration_test.go`
- `internal/reedengine/remotecontrol_integration_test.go`
- `internal/reedengine/activity_integration_test.go`
- `internal/reedengine/mouse_boot_integration_test.go`

**Uses:**
- `internal/reedengine#newIntegrationEngine`
- `internal/reedengine#startInPTY`
- `internal/reedengine#waitForClientAttached`
- `internal/reedengine#attachOneClientPerSession`

**After:**
- `6-reedengine-tier2-rig`

**Intent:**
D5's family 3, the attached client through `ptykit`, as one broad tier2 test in the new file `internal/reedengine/clientflow_integration_test.go`, which is tier2.
`TestAttachedClient_RealTmux` opens with `tiergate.Require(t, 2)` and `t.Parallel`, carries a doc comment listing its scenarios,
and runs one named parallel subtest per folded test:
attach and its geometry, the three bar lines, key and click bindings, the run button, remote-control marks,
operator activity, and the mouse option at boot and without a live toggle.

Each top-level test goes to one subtest of `TestAttachedClient_RealTmux`:

- `attach_integration_test.go`: `TestAttach_RealTmux`.
- `bar_integration_test.go`: `TestBar_ThreeLinesExpandAsAClientRendersThem`.
- `bindings_integration_test.go`: `TestBindings_KeysAndClicksThroughARealClient`.
- `buttonclick_integration_test.go`: `TestRunButton_StrandNamesTheClickingClientsOwnPane` and `TestRunButton_RealTmux`.
- `remotecontrol_integration_test.go`: `TestClientAgentPane_ReadsEachClientsOwnSession`,
  `TestClientAgentPane_ReadsTheMarkAndReportsWhatItCannotRead`, `TestMarkPaneRemoteControlOn_AnUnknownPaneIsAnErrorNamingThePane`
  and `TestMarkRemoteControlOn_MarksTheStrandsPane`.
- `activity_integration_test.go`: `TestOperatorActive_ReadsAnAttachedClientsKeystroke`.
- `mouse_boot_integration_test.go`: `TestMouseBootIntegration_PinsOptionAtBoot` and `TestMouseBootIntegration_NoLiveToggleWithoutRestart`.
`TestBoot_TmuxConf`, the `reed.tmux_conf` boot, goes to family 4 (card 10) with the other server-config pins, per the overview's family map.

Every subtest attaches a client, reads every client of the server, or sets a global option of its own (the mouse setting),
so each keeps a key of its own, as `newIntegrationEngine` gives it today (D4);
the parallel subtests are what the family shares, not a server.
A subtest from a file built only on Linux skips off Linux, read from `runtime.GOOS`;
the mouse-boot subtests, untagged today, run on every platform.
A helper only a deleted file used moves into the new file with its test.
Every assertion of every deleted test is kept.
No deleted test carries `//testtiming:keep`.

**ImpactSummary:** test-only; seven tier2 files of reedengine fold into one family file, no production code changes.

**Commit:** 9: reedengine: fold the attached-client tier2 tests into one flow
