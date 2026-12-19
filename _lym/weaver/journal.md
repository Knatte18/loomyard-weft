## Batch 01-reedengine-verb-family-call-tests, attempt 1

The card gate fails a package with more top-level tests and subtests than the merge base; a table row counts as a subtest when it runs through t.Run.
Card 1 therefore has no PasteSubmit or ShellWindow wrapper subtests (rows are named "PasteSubmit/<row>" and "ShellWindow/<row>/<via>"),
and TestWindowVerbs_TmuxCalls' WindowTarget subtest is one body with no children.
Card 2 ran `lym gate baseline raise` for internal/reedengine for this task.
TestWindowVerbs_TmuxCalls carries the //testtiming:keep marker of the former TestPinGeometryOptionsLocked, whose subtests are now under its Geometry subtest.
windowsize_test.go holds TestPinArgvs beside the two shared helpers.
Card 3 created a new windowtarget_test.go for TestStrandsWindowChoice after card 1 deleted the old one.
Comment lint fails a comment line over the length limit or wrapped mid-sentence.

Reads:
- `internal/reedengine/verbfamilies_test.go`: the four per-verb-family tier0 tests, one per family
- `internal/reedengine/faketmux_test.go`: the fakeTmux script, its verb names and its derived session listings
- `internal/reedengine/enginefixture_helper_test.go` lines 15-62: newTestEngine
- `internal/reedengine/strand_test.go` lines 550-566: installIfAbsentTmux
- `internal/reedengine/generation_test.go`: answerGenerations, unprobeableSession and the classification table

## Batch 01-reedengine-verb-family-call-tests, attempt 2

Attempt 1 committed all five cards, but card 3 recreated internal/reedengine/windowtarget_test.go, which card 1 deletes, so the delete done-check failed.
Attempt 2 moved TestStrandsWindowChoice into windoworder_test.go beside TestPlanShellWindowFix and deleted windowtarget_test.go in a "(fix)" commit of card 1.
Never put a test back into a file an earlier card deletes; place it in an existing file of the same concern.

Reads:
- `internal/reedengine/windoworder_test.go`: TestWindowOrder, TestPlanShellWindowFix and TestStrandsWindowChoice, the tier0 window-choice tables

## Batch 06-reedengine-tier2-rig, attempt 1

Card 6 is done; the card gate and a full tier2 run of internal/reedengine passed (the one test the farm skipped ran locally).
attachgeometry_integration_test.go now holds only its package clause, for card 10 to delete.
The non-Linux drew and forget take no *testing.T, so they cannot skip; a pty only comes from startInPTY, which skips first.
The non-Linux attachGeometryPTY keeps the master and cmd fields, which the attach tests read directly.
bindingsClientRows moved with bindingsClientCols, as they share one const block.
`GOOS=windows go vet ./internal/reedengine` passed after the move; it failed before it on helpers only Linux files declared.
Comment lint rejects a mid-phrase wrap in a comment moved verbatim into a new file, so rewrap moved comments before committing.
The gate's rewrap fix is committed as "fix: rewrap startInPTY comments at sentence boundaries", not under the card's "(fix)" subject.

Reads:
- `internal/reedengine/realtmux_helper_test.go`: the shared tier2 rig, with the server starts, pane and window probes, config seeding and the tmux call recorder
- `internal/reedengine/realtmux_pty_linux_test.go`: the pty harness and the client attach helpers, with skipping counterparts in realtmux_pty_other_test.go

## Batch 07-reedengine-strand-lifecycle-flow, attempt 1

Card 7 is committed; the card gate and a full tier2 run of internal/reedengine (1422 passed, 0 skipped, local) passed.
Family 1's subtests are named functions in strandflow_integration_test.go, which also holds the moved helpers (openPane, launchableEngine, strandStatusOf, newRepairEngine, newReviveHub, waitForCapture).
The gate's comment lint rejects an over-long comment line, fixed in a follow-up commit.
internal/reedengine/windoworder_test.go carries a trailing blank line that gofmt reports; no gate flagged it.

Reads:
- `internal/reedengine/strandflow_integration_test.go` lines 25-70: the family 1 flow, its serial companion and the subtest list
- `internal/reedengine/realtmux_helper_test.go`: the shared tier2 rig, unchanged by card 7

## Batch 08-reedengine-windows-layout-flow, attempt 1

Cards 8 and 12 are committed; the batch gate and a tier2 run of internal/reedengine after card 8 passed.
Comment lint also covers new test files: keep one sentence per line and under the length limit.
Card 12 ran `lym gate baseline raise` for internal/reedcli (test count) for this task.
The per-task window key renders as `beam.window_placement`, not `dobby.window_placement`, and a guard test refuses the Bolt directory name spelled in a test literal.
TestWindowPlacementDecisions (tier0) is in internal/reedcli/window_test.go and holds the cases of TestPlacementRequestAndRetileWindowMode and TestTerminalWindowTitle that card 12 names.
TestSmokeRemoveLastStrandThenAddRunsTheNewCommand, which the gate lists as changed on this branch, was not run by this batch.

Reads:
- `internal/reedengine/windowflow_integration_test.go` lines 20-55: the family 2 flow and its subtest list
- `internal/reedengine/realtmux_helper_test.go`: the shared tier2 rig, unchanged by cards 8 and 12
- `internal/reedcli/placewindowchild_integration_test.go` lines 162-250: TestPlacementRequestAndRetileWindowMode
- `internal/reedcli/terminalwindowtitle_integration_test.go`: TestTerminalWindowTitle
- `internal/reedcli/window_test.go`: TestWindowPlacementDecisions and the window verb's tier0 table
- `internal/reedcli/window.go`: windowWorktree, windowHubOf, windowTitleFallback, terminalWindowTitle and the window verb

## Batch 09-reedengine-attached-client-flow, attempt 1

Card 9 is committed; the card gate and a tier2 run of TestAttachedClient_RealTmux (19 passed, 0 skipped) passed.
Family 3's subtests are named functions in clientflow_integration_test.go, each calling skipClientScenarioOffLinux except the two mouse ones.
`GOOS=windows go vet ./internal/reedengine` passes with the new file.

Reads:
- `internal/reedengine/clientflow_integration_test.go` lines 30-65: the family 3 flow, its subtest list and the Linux-only skip helper

## Batch 10-reedengine-server-flow, attempt 2

Cards 10, 11 and 13 are committed. The batch gate and a tier2 run of internal/reedengine (1406 passed, 1 farm skip rerun locally) passed.
Card 11 moved reedengine's tier0 tests into the four family tests of verbfamilies_test.go as t.Run subtests.
Their bodies stay as unexported testX functions in the concern files, which therefore hold no Test function and were not deleted.
A new test of a moved rule becomes a row in one of those bodies or a new entry in a family list.
The four family tests are serial (process-global logger, env and version probe).
tmuxfloor_windows_test.go and proctree_linux_test.go are gone.
The second redundancy run's removable set for reedengine is pure-function tables only, which stay.
TestSmokeRemoveLastStrandThenAddRunsTheNewCommand (Windows-only file in reedcli) was still not run.

Reads:
- `internal/reedengine/verbfamilies_test.go` lines 20-60: the familySubtest helper and the strand family's subtest list; the other families' lists head their own test functions
- `internal/reedcli/tented_test.go`: TestTentedRefusals, with literal refused and allowed verb lists a new reed verb must join
- `internal/reedcli/button_test.go` lines 18-65: TestValidateVerbFlags, the flag-check table of button, switch and follow

## Batch 14-reedcli-rig, attempt 1

Card 14 is committed; the card gate passed, and the changed reedcli tier2 tests the gate listed passed (27 discovered, 0 skipped).
The gate's cold fixer rewrapped two comments in smoke_test.go and committed them as 606f4c2f9.
`GOOS=windows go vet ./internal/reedcli` fails on `fileExists` in handterminalwindow_integration_test.go, declared only in a !windows file; card 14 did not change either file.
TestSmokeRemoveLastStrandThenAddRunsTheNewCommand is Windows-only and did not run.
smoke_proctree_test.go holds only its package clause.

Reads:
- `internal/reedcli/smoke_test.go`: the shared rig: newRigHub, newRigHubAndServer, probes, deferHubRelease, fakeStrandOps and the Linux process probes

## Batch 15-reedcli-window-flow, attempt 1

Card 15 is committed; the card gate passed with tier0 and tier1.
The gate's cold fixer rewrapped comments in windowflow_integration_test.go and committed them as 85aa42f45, not under the card's "(fix)" subject.
Comment lint wants one sentence per line in a moved comment too.
`GOOS=windows go vet ./internal/reedcli` passes now that fileExists lives in the untagged flow file.
The hub helpers setMachineDesktop, upsertBoardEntry, eventually and fileExists now sit in windowflow_integration_test.go.
The gate lists changed reedcli tier2 tests it did not run; card 15 touched no tier2 test.

Reads:
- `internal/reedcli/windowflow_integration_test.go` lines 67-240: the window flow and its subtest list; TestWindowVerbsSerial_OnAHub follows the two subtest bodies after it
- `internal/reedcli/smoke_test.go` lines 89-102: newRigHub and newRigHubAndServer

## Batch 16-reedcli-recovery-flow, attempt 1

Card 16 is committed; the card gate passed, and a tier2 run of the changed reedcli tests the gate listed passed (29 discovered, 0 skipped).
The gate's cold fixer rewrapped two comments in recovery_integration_test.go and committed them as 579ea9237, not under the card's "(fix)" subject.
A reed CLI refusal is JSON-escaped in the output, so assert on its text through envelopeError: a quoted phrase never matches the raw bytes.
TestSmokeSessionReconcile has lost its scrubbed-state subtest; smoke_lifecycle_test.go no longer imports os or path/filepath.

Reads:
- `internal/reedcli/recovery_integration_test.go` lines 25-50: TestRecovery_RealTmux and its four subtests
- `internal/reedcli/smoke_lifecycle_test.go`: TestSmokeSessionReconcile and TestSmokeUpRefusesAWorktreeNameTmuxWouldRewrite
- `internal/reedcli/smoke_test.go` lines 89-102: newRigHub and newRigHubAndServer

## Batch 17-reedcli-cli-lifecycle-flow, attempt 1

Card 17 is committed; the card gate passed, and a tier2 run of the changed reedcli tests the gate listed passed (54 discovered, 0 skipped).
That tier2 run needed `--host local`: the farm refused tier2 because its lym build differs from this hub's.
The gate's cold fixer rewrapped comments in cli_integration_test.go and committed them as 7a15e27e4, not under the card's "(fix)" subject.
TestCLILifecycle_RealTmux holds its scenarios as testX functions in the same file, each on a hub of its own.
It now holds coldAddLaunchCmd, skipWithoutMultiplexer, runVerb, statusNames, listRows, writeTruncatedState and downOnCleanup.
TestSmokeRemoveLastStrandThenAddRunsTheNewCommand is Windows-only and did not run.

Reads:
- `internal/reedcli/cli_integration_test.go` lines 33-85: TestCLILifecycle_RealTmux, its scenario table and downOnCleanup
- `internal/reedcli/smoke_test.go` lines 89-102: newRigHub and newRigHubAndServer

## Batch 18-reedcli-watchdog-flow, attempt 1

Cards 18 and 19 are committed; the batch card gate passed (--host local), and the uncached tier2 run of internal/reedcli passed.
The farm on septim takes no run of this hub since the hub's lym build changed: pass --host local to every gate call.
The figures table is in card 19's commit message. reedcli's tier1 git_calls fell 655 -> 544,
but its tier2 counts rose (git_calls 782 -> 870, tmux_servers 25 -> 28, processes 1035 -> 1131); the change description should say so.
Card 18's reap sibling is now a pair whose session name extends the orphan's, since the prime session shared no prefix.
The Windows-only TestSmokeRemoveLastStrandThenAddRunsTheNewCommand is deleted.

Reads:
- `internal/reedcli/watchdog_integration_test.go`: TestWatchdog_RealTmux with its Daemon and ReapByExactName subtests, listingLog and the reap helpers
- `internal/reedcli/smoke_test.go` lines 89-102: newRigHub and newRigHubAndServer
