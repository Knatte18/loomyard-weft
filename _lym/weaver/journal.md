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
