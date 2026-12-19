---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/reedengine/realtmux_pty_other_test.go:35
    summary: "OS-bound tests and subtests now skip at run time on runtime.GOOS, which PATTERN-test-speed's \"No test skips by design\" forbids"
    fix: "Replace every GOOS-conditional t.Skip in the reedengine and reedcli test files by not generating the subtest on that OS. Declare OS-bound subtest entries in files only that OS compiles (a _linux or _windows file name, or a //go:build !windows line), as a function returning the list (familySubtest slices in reedengine's verb families, name/run slices in the flows) with a counterpart for the other platforms returning nil, and register them by looping over that list. In a table loop, `continue` before t.Run. Sites are every runtime.GOOS skip in bindings_test.go, buttonrow_test.go, lifecycle_unix_test.go, server_unix_test.go, socketfile_unix_test.go, tmuxfloor_test.go, clientflow_integration_test.go, serverflow_integration_test.go, strandflow_integration_test.go, windowflow_integration_test.go, reedcli's cli_integration_test.go and skipOnWindows in reedcli's windowflow_integration_test.go. testCheckTmuxFloorNoProbeOnWindows goes back into a _windows_test.go file. Once no non-Linux build reaches the pty helpers, realtmux_pty_other_test.go's t.Skip stubs go (keep only what a non-Linux compile still needs). Keep the skips that name a missing prerequisite (tmux, shell or symlink absent, uid 0, no memory-capping systemd manager). The plan's Platforms shared decision asks for the GOOS skips; the PATTERN entry wins. Unverified: that the non-Linux build compiles after the move; cross-compile the two test packages' files through the repository's gate."
    origin: handler
  - id: F2
    severity: MEDIUM
    class: scope
    location: internal/reedcli/cli_test.go:68
    summary: "reedcli keeps tier0 test functions of no admitted kind, against the acceptance criterion's list"
    fix: "Fold each of these as a row or subtest into a kept tier0 table or scripted flow that drives the same verb, keeping its assertions, or delete it where a kept row already holds its rule: TestCommand_NotAGitRepo and TestCommand_Down_IsNotRefusedInBolt (cli_test.go), TestWatchdogCmd_FailsOnAnUnusableLockPath (watchdog_test.go, into TestWatchdogCmd_ExitsZeroBeforeOrInsteadOfLooping or a table of watchdog command outcomes), TestWatchPaneOOMKills_PostsANewKillOnceAndStopsWithItsContext (oomnotice_test.go, under TestReportPaneOOMKills), TestWaitPIDGone_GivesUpAtCap (removename_test.go, under TestWaitParentExit). TestWaitPIDGone_GivesUpAtCap carries //testtiming:keep, so the folded subtest still asserts that a zero pid is never polled and that the wait returns after the third poll finds the pid gone. Unverified: that each folded assertion still fails once its code is broken."
    origin: lens:code-scope
  - id: F3
    severity: LOW
    class: consistency
    location: internal/reedcli/cli_test.go:177
    summary: "TestCommand_Switch_RefusesBadFlagsAndNeedsNoRepository now drives only button, and the file header still places the live round-trip in smoke_test.go, which holds no test"
    fix: "Rename the function to TestCommand_Button_RefusesBadFlagsAndNeedsNoRepository and its doc comment's opening with it. In the header of internal/reedcli/cli_test.go, drop the sentence saying the up/add/status/down round-trip lives in smoke_test.go behind a build tag."
    origin: handler
  - id: F4
    severity: LOW
    class: consistency
    location: docs/research/no-fake-other-modules/shuttle-reed.md:170
    summary: "The stand-in inventory is half-updated: the edited row and its neighbours still name test files the diff deletes"
    fix: "In docs/research/no-fake-other-modules/shuttle-reed.md, replace each deleted test file name (rows at lines 153, 158 and 170-173: slacktoggle_test.go, window_integration_test.go, windoworder_integration_test.go, ownwindow_integration_test.go, smoke_warmpath_test.go, smoke_coldstart_test.go, smoke_switchseed_test.go, smoke_debuglog_test.go, unlessname_integration_test.go) with the file that now holds the stand-in, found by grep, or drop the name where the stand-in is gone. Check the report's preamble and index entry against PATTERN-research-preamble."
    origin: lens:code-affected-set
---

The production extractions behave as before: the code-correctness lens found no defect in them, and each D2 decision I checked has a sequence pin at tier0.

### [BLOCKING] GOOS-conditional skips replace platform build constraints

**Location:** `internal/reedengine/realtmux_pty_other_test.go:35`, and the `runtime.GOOS` skips across both packages' test files.
**Issue:** `pattern/PATTERN-test-speed.md`, "No test skips by design", requires a test meaning something on one OS to sit in a file only that OS compiles, and a bound subtest not to be generated elsewhere.
The fold moved OS-bound bodies into unconstrained family files that skip at run time, and added skipping stubs for the pty harness.
`testCheckTmuxFloorNoProbeOnWindows` now skips on every Linux run.
The plan's "Platforms" shared decision asks for these skips; the constraint wins over it.

### [MEDIUM] reedcli tier0 tests of no admitted kind remain

**Location:** `internal/reedcli/cli_test.go:68`
**Issue:** The acceptance criteria limit tier0 test functions to D6's kept tests, the D2 and D3 tables, existing tables of pure functions and source scans.
Card 19 deleted only report-removable and D7-named tests and had no fold step, so single-case tests outside that list survive.

### [LOW] Stale test name and file header in cli_test.go

**Location:** `internal/reedcli/cli_test.go:177`
**Issue:** The switch rows moved to `TestValidateVerbFlags`, leaving a function named for switch that drives only button.
The header points at a round-trip in `smoke_test.go`, which is now the rig.

### [LOW] Stand-in inventory names deleted files

**Location:** `docs/research/no-fake-other-modules/shuttle-reed.md:170`
**Issue:** The diff renamed one file name in a row and left the other deleted names in that row and its neighbours.

## Rejected

- reedcli's higher tier2 counts in card 19's commit message: the figures follow D8's method and are stated as higher, and no rubric rule asks for their cause.
- reedengine's unchanged tier2 `tmux_servers`: D4 permits server sharing and asks for no reduction.
- The watchdog reap subtest's sibling cannot by itself catch a prefix-matched kill target while the orphan session exists: the exact-match `kill-session` argv is pinned by a moved tier0 subtest, so the rule is held.
