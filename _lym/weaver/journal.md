## Batch 01-pytest-tier-config, attempt 1

Cards 1 and 2 are committed; each card gate and the batch gate passed.
This machine's python3 has no pytest module, so the four JUnit recordings under internal/gatecli/testdata/junit are rebuilt by hand from the output format of _pytest/junitxml.py.
Each is marked rebuilt in sources.txt.
TestPytestJUnitContract skips here; with pytest installed, run it with -record-junit through lym gate test to replace the recordings.
Card 1's cold fixer added the account-dir-trials directory to the allowlists in internal/fslink/linkcalls_enforcement_test.go and internal/lymcwd/enforcement_test.go.
A pytest tier must set results junit; the refusal is raised on the counter key after the results switch in decodeTier.

Reads:
- `internal/gateslot/tiers.go` lines 20-350: Tier, the result and counter constants, and decodeTier's validation
- `internal/gatecli/trx.go`: the TRX reader that junit.go mirrors, and nonEmptyLines
- `internal/gatecli/counters.go` lines 49-145: tierCounts, runFailure and failureKeptLines

## Batch 03-results-file-seam, attempt 2

Cards 3 and 4 are committed; each card gate and the batch gate passed.
Card 3 moved the per-invocation results handling into internal/gatecli/invocationresults.go and lowered tierrun.go's ratchet entry to 1103.
Card 4 added pytestcounter.go (pytestCounter, judgedPytestExit) and the invocationResults pytest and junitFile fields.
finish returns pytestCounter.readInvocation's judged exit for a pytest tier, and runCommandStep assigns it to exit before finishTierRun reads it.
judgedPytestExit reads exit 5 as 0 only when the file holds no test; a file that is unread keeps the code, or turns 0 and 5 into 1.
resultsFileLines returns pytestCounter.RunMessages(tier) for a pytest counter: one line per failing exit code, then one per unread file.
tierRun.junitFile names a file the caller keeps; empty means the gate writes gate.xml in a temp directory it removes.
conflictingResultsWord now takes the tier's results value as its first parameter.
The card gates' cold fixers only split comment lines to one sentence per line.

Reads:
- `internal/gatecli/tierrun.go` lines 721-860: runInvocations and runCommandStep, where the results handling is called
- `internal/gatecli/trx.go` lines 48-90: resultsArgsRefusal and conflictingResultsWord
- `internal/gatecli/counters.go` lines 632-720: vstestCounter, the counter pytestCounter mirrors
- `internal/gatecli/tierrun_test.go` lines 563-652: TestRunTierNoTestNotice, the sh-command tier test TestRunTierReadsTheJUnitFile follows

## Batch 05-farm-results-wire, attempt 1

Cards 5 and 7 are committed, and the parent had this batch build card 6's farm side too, since card 7's live-farm subtest needs it.
Card 6 is built to its own card text in the fix commit on top of card 7: junitFileName, junitFilePath and resultsFileChunks in runsession.go,
runSession.sendResults, the JUnitFileEnv entry in runRequest's final env, connection.startRun's chunk sender,
TestResultsFileChunks in results_test.go, the widened TestRunnerMode subtest and farmserve's doc.go.
Batch 06 checks card 6 against its card and does only what is left of it and card 8.
The gate for cards 5, 6 and 7 together passed, tier0, tier1 and the tier0 guards.
Cold fixers only split comment lines.

Reads:
- `internal/farmserve/runsession.go`: runSession and run, where the results file is sent after the runner's result
- `internal/farmserve/runner.go` lines 96-205: runRequest and its final env, where JUnitFileEnv is set
- `internal/farmserve/connection.go` lines 376-425: startRun, which builds the runSession and sends the run end
- `internal/farmlisten/relay.go`: runRelay, its buffer of relayFrame, receive, drain and next
- `internal/gateslot/farmlease.go` lines 97-200: FarmLease.Run and readRun, which hand results chunks to a FarmResultsReceiver output

## Batch 06-farm-results-send, attempt 1

Card 6 was built in batch 05 and matches its card text, so this batch changed and committed nothing.
The card gate passed: tier0, tier1 over internal/farmserve, and the tier0 guards.

Reads:
- `internal/farmserve/runsession.go` lines 25-175: junitFileName, junitFilePath, resultsFileChunks, the runSession.sendResults field and its call in run
- `internal/farmserve/connection.go` lines 400-430: startRun, whose sendResults sends each chunk as a FrameResultsChunk ahead of sendRunEnd
- `internal/farmserve/doc.go` lines 225-254: the Runs and Runner sections' lines on the JUnit file and farmwire.JUnitFileEnv

## Batch 08-farm-junit-attempt, attempt 1

Card 8 is committed; the card gate, which is also the batch gate, passed on the committed tree.
New file internal/gatecli/farmresults.go holds farmResultsFile (ReceiveResults, complete, discard, newFarmResultsFile) and farmResultsOutput.
runFarmAttempt builds the output only for a pytest counter with results junit, reads the file after lease.Run,
and passes the farm's exit code through pytestCounter.readInvocation before finishTierRun.
A file that is not whole gives noVerdict with "the farm sent back no JUnit XML file of at most 32 MiB", derived from farmwire.MaxResultsFileBytes.
farmBar bars a results junit tier with more than one invocation.
The tier1 rows in runAttemptRows copy testdata/junit/passed.xml into the rig's worktree and remove it in cleanup.
The cold fixer only reworded comment lines.

Reads:
- `internal/gatecli/farmattempt.go` lines 195-280, 405-614: farmRunRequest and runFarmAttempt, where the gate word, the request field, the results output and the exit judgment live
- `internal/gatecli/farmroute.go` lines 147-195: farmBar and its doc comment
- `internal/gatecli/tiers.go` lines 434-474: renderTierCommand
- `internal/gatecli/farmattempt_integration_linux_test.go` lines 277-345: attemptCase, its helpers and the start of runAttemptRows
