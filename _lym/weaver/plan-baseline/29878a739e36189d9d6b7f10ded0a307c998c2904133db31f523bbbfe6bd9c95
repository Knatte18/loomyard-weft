# Card 30 — loomshed-gate-flows

**Create:**
- `plan:internal/loomshed#TestVerifyGate_Flow` -> `func TestVerifyGate_Flow(t *testing.T)`
- `plan:internal/loomshed#TestRedFirstGate_GitCases` -> `func TestRedFirstGate_GitCases(t *testing.T)`

**Edit:**
- `internal/loomshed#TestCleanGate`

**Delete:**
- `internal/loomshed#TestVerifyGate_Scenario`
- `internal/loomshed#TestVerifyGate_RoundScenario`
- `internal/loomshed#TestUndoCleanGate`
- `internal/loomshed#TestRedFirstGate_VerdictPerLabelRecordAndExitCode`
- `internal/loomshed#TestRedFirstGate_FinalOnTheHeldTreeFailsFromTheHoldWithoutRunningTheCheck`
- `internal/loomshed#TestRedFirstGate_HoldRunsNothingUntilACommitOrTheRecordLands`

**Uses:**
- `internal/loomshed#newScratchRepo`
- `internal/loomshed#roundGateFixture`
- `internal/loomshed#verifyLogs`

**After:**
- `28-loomshed-redfirst-rules`

**Intent:** Replace the package's `tier1` gate tests with one verify gate flow, one clean gate table and one red-first table of the cases that need real git (D4, D6).

`TestVerifyGate_Flow`, `tier1`, in `internal/loomshed/verifygate_integration_test.go`, replaces `TestVerifyGate_Scenario` and `TestVerifyGate_RoundScenario`:
one ordered flow over one scratch repo from `newScratchRepo`, holding every step of the two scenarios with its assertions,
the empty and failing commands, the record of unrun changed tests, the skip on a verified tree and the round gate's steps over `roundGateFixture`, with the dirty-tree refusal last.
It is not parallel, since the round steps put a built `lym` first on the path and set the environment, as `TestVerifyGate_RoundScenario` did.

`TestCleanGate` stays the one clean gate table, `tier1`: `TestUndoCleanGate`'s case becomes its row, and each row takes its repo from `newScratchRepo`.

`TestRedFirstGate_GitCases`, `tier1`, in `internal/loomshed/redfirstgate_test.go`, holds only the cases that need real git, each with the assertions of the test it comes from:
the hold that runs nothing until a commit or the record lands; the final on the held tree, which fails from the hold without running the check;
a prose-only diff from the merge base that passes and runs nothing; and a code-beside-prose diff that runs the check and holds, whose line to the writer names the title `No test seam`.
The per-label, record and exit-code cases of `TestRedFirstGate_VerdictPerLabelRecordAndExitCode` are rows of card 28's `tier0` tables, so that test goes whole.

The repos the deleted tests built per row and per step become one per flow and one per table row, so the package's `tier1` git calls and processes fall well under its before figures.

**ImpactSummary:** Six `tier1` tests of `internal/loomshed` fold into two new ones and one widened table; no production code changes.
