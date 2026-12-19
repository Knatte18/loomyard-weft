## Batch 01-cmd-wiring-table, attempt 1

cmd/lym after card 1: 11665 test lines and 97 top-level tests, against 11782 and 112 before.
Change description, cmd/lym list: each folded test's rule is now a row of TestRootWiring under the check of its area;
the other redundancy candidates, TestCLITree_EveryCommand (cited by PATTERN-cli-cobra, D6) and
TestCLIForm_EveryCommand (//lym:only marker, D6), are kept.
The redundancy report is in .scratch/test-redundancy-test-cut-cli-misc.md.

Reads:
- `cmd/lym/main_test.go` lines 40-72: TestRootWiring and its row table

## Batch 02-drift-rig, attempt 1

driftengine's before-cut redundancy report was taken before any test of the package changed;
it is the internal/driftengine section of .scratch/test-redundancy-test-cut-cli-misc.md (stderr: "redundancy: internal/driftengine (48 tests)").
The rig is commitstore_test.go (tier0: store, per-verb fixtures, tree writers, readers, config seeders) and capturerig_test.go (!windows, spawning tests).
Card 2 did not list gateLoopSeats, fakeChair and newAskingJudge, so they stay in verify_test.go and the rig calls gateLoopSeats from there;
the constants and vars the fixtures use (keyValuePattern, verifyBaseline, darnRows, testRunDirRel and the like) also stay in their test files.
A cut that empties one of those test files has to move what the rig still uses.
`lym loom lint-comments` refuses a header line of 120 characters or more.

Reads:
- `internal/driftengine/commitstore_test.go` lines 139-545: requireOneRecordsCommit and the baseline, recapture, check and expect fixtures with their methods
- `internal/driftengine/commitstore_test.go` lines 542-900: verifyFixture, newVerifyFixture and its methods
- `internal/driftengine/commitstore_test.go` lines 900-1240: judgeFixture, spawnFixture, tree writers and readers, config seeders
- `internal/driftengine/capturerig_test.go`: captureFixture, newCompareFixture, eventually, readFile, slotFree, holdLock
- `internal/driftengine/verify_test.go` lines 20-135: fakeChair, gateLoopSeats and the vars and constants the verify fixture uses

## Batch 03-drift-step-rules, attempt 1

internal/driftengine after card 6: 10875 test lines and 41 top-level tests, against 11144 and 48 before.
tier1 git calls and processes are not measured here.
Card 6 removed about 130 lines, under its estimate of 300: the other large tests are each the only holder of their rules.
TestLoosenedTrailerLines, TestNextQueueWait and TestJudgeChange are listed by the redundancy report and kept,
since each holds cases no other test asserts.
Change description, internal/driftengine list (deleted test: where its rule is now held):
- TestDriftVerify_ParentAgreementCarriedWhileAsking: TestDriftVerify rows on the judge table's gate entries (satisfied answer, key off with no ask, no parent seat, key off with a held ask)
- TestDriftVerify_RunAgentCapsTheParentAskByTheRunsStart: TestDriftVerify row "the ask's deadline is capped to the judge run's start plus its timeout less the margin"
- TestCaptureCurrent: the TestRunCapture rows that set current
- TestFailedCaptureError: the failed-state assertions of outcomeCase in TestRunCapture
- TestLoadConfig_ShippedJudgeKeys: TestLoadConfig row "template defaults"
- TestConfigSpec_SetNestedKeys, TestConfigSpec_SetWholeSteps: TestLoadConfig's --set subtest
- TestJudgeAskLimit: the TestDriftVerify cap row, and its ask-again rows for the no-limit case
Loosened-Check trailers are on the card 5 commit.
Board note filed in project test-cut: E4, driftcli-repeats-engine-cases.
Card 3's own gate reported the test-count budget (269 against 266); it cleared from card 4 on and no baseline was raised.
A card gate can start a cold fixer that edits and leaves the edit uncommitted (long comment lines, one nil halt row): check the diff before committing.

Reads:
- `internal/driftengine/verify_test.go` lines 140-270: verifyCase and verifyPass, the row driver and TestDriftVerify's row groups
- `internal/driftengine/commitstore_test.go` lines 130-160: requireRecordsCommits, the one records-commit counter

## Batch 07-farm-rig, attempt 1

farmserve's shared helpers now live in rig_test.go (connect-and-lease, untagged) and rig_linux_test.go (run-lease and polling).
serve_test.go, provision_test.go and ramroot_integration_linux_test.go are in package farmserve, so no `farmserve.` qualifier.
leasedSession, tarOf, strayingSleep, ownPID, exists and the check functions stay in runsession_integration_linux_test.go; rig_linux_test.go's readMarker calls exists.

Reads:
- `lymnet/farmserve/rig_test.go`: connect helpers (pipeDial, caller, options, storeOnly, waitRecorder), connection helpers (callerPair, connectionOn, policies, receiveEach) and update helpers (awaited, updaterIn)
- `lymnet/farmserve/rig_linux_test.go`: sessionDeadline, commandRequest, scriptRunner, waitUntil, lease and run helpers, heldSleep

## Batch 08-farm-update-rules, attempt 1

Cards 8 and 9 added subtest tables, which raised farmserve's declared test count past the merge base (248 against 243 after card 8).
`lym gate baseline raise github.com/Knatte18/lymnet/farmserve` was run with its reason; card 15's cut should bring the count down.
The pure rules are in lymnet/farmserve/updaterules.go and provisionrule.go; their tables are subtests named
AReportJudgedAnew (TestACallerOfAnotherBuildIsGrantedNoRun), WhenAKeptOffRefusalEnds and TheRefusalOfAProvisionStart
(TestBeginProvisionRefusesWhatItCannotMeet), and the loop at the end of TestBeginRefusesWhileTheFarmDrains.

Reads:
- `lymnet/farmserve/connection_test.go` lines 312-500: TestBeginProvisionRefusesWhatItCannotMeet: connection rows, the two rule tables, the kept-off end and second-Provision cases
- `lymnet/farmserve/update_test.go` lines 56-250: TestACallerOfAnotherBuildIsGrantedNoRun with the judgeReport rows and its live-connection cases

## Batch 10-farm-root-rules, attempt 2

Card 12 followed the answerer's decision "No test seam for a granted or waited lease through farmserve's Run in tier0":
card 15 keeps the granted and waited lease tests of connection_test.go, TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads included,
and counts no test needing a granted or waited lease as covered by TestRun.
TestRun's new rows drive a hub over hubSession, sessionCaller and runInBackground in serve_test.go.
The farm on septim refused this hub's lym build during card 12, so its gate and the batch gate ran with --host local.

Reads:
- `lymnet/farmserve/serve_test.go` lines 30-445: hubSession helpers and TestRun's flow rows: admission, kept-off, lease refusals, unheld run start, updates, drain
- `lymnet/farmserve/rig_test.go`: connect helpers: pipeDial, caller, options, storeOnly, connectionOn, kitPolicy
- `lymnet/farmserve/connection_test.go` lines 60-513: admit, waited-lease, run and provision cases that TestRun overlaps in part
- `lymnet/farmserve/update_test.go` lines 56-412: other-build, release push, broken update, pending update and drain cases
- `lymnet/farmserve/scheduler_test.go` lines 99-200: TestScheduler's pressureFacts, weighFacts and busyFacts tables
- `lymnet/farmserve/exitcodes_test.go`: TestModeExitCodes over serveExitFacts and probeExitFacts
