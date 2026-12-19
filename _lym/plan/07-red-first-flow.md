# Card 7 — red-first-flow

**Edit:**
- `internal/gatecli#TestGateRedFirst`

**Uses:**
- `internal/gatecli#TestJudgeRedFirst_ReadsTheRunsExitCodeAndFailureReport`
- `internal/gatecli#TestRedFirstCallRun_JudgesTheTierRunsOfTheChangedTestsOnTheBase`

**Intent:** Cut `TestGateRedFirst` to the cases that need a real `go test` run on the base (D2's red-first judging, D4).
Every judging case it asserts is already a row of the `tier0` tables in `internal/gatecli/redfirst_test.go`, so no row is added.
Two cases go:

- `ATestThatFailsOnTheBaseExitsZeroNamingIt`: `TestJudgeRedFirst_…`'s row `ATestTheReportNamesAsFailedIsRed` and `TestRedFirstCallRun_…`'s row `ATestThatFailedOnTheBaseExitsZeroNamingIt` hold the verdict,
  and the kept case `ATestOfAnEmbeddedFileTheDiffChangesRunsOnTheBasesText` walks the same red path, asserting exit 0 and `red_tests`.
- `ATestThatPassesOnTheBaseExitsWithTheGreenCode`: `TestJudgeRedFirst_…`'s row `ARunThatPassedIsGreen` and `TestRedFirstCallRun_…`'s green row hold the verdict and its text,
  and the kept cases `AChangedTestDoesNotRunUnderItsNameInAnotherTargetPackage` and `ANonGoFileNoProductionFileEmbedsLeavesTheVerdictToTheTests` assert the green exit.

The refusal table, the unjudged and no-test exits and the three cases above stay, since each needs the real probes or the real run.
The Go, .NET, Python and TypeScript red-first runs keep their tests, markers and skips.

**ImpactSummary:** Test-only; one tier1 test loses two cases its tier0 rows hold.
