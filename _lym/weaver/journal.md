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
