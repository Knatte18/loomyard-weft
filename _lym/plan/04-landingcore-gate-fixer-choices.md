# Card 4 — landingcore-gate-fixer-choices

**Create:**
- `internal/landingcore/gate.go`
- `internal/landingcore/gate_test.go`
- `internal/landingcore/fixer.go`
- `internal/landingcore/fixer_test.go`
- `plan:internal/landingcore#GateResultFacts` -> `type GateResultFacts struct`
- `plan:internal/landingcore#Rerun` -> `type Rerun int`
- `plan:internal/landingcore#RerunChoice` -> `func RerunChoice(f GateResultFacts) Rerun`
- `plan:internal/landingcore#GateVerdict` -> `type GateVerdict struct`
- `plan:internal/landingcore#JudgeGate` -> `func JudgeGate(f GateResultFacts) GateVerdict`
- `plan:internal/landingcore#NarrowingFacts` -> `type NarrowingFacts struct`
- `plan:internal/landingcore#NarrowingTrusted` -> `func NarrowingTrusted(f NarrowingFacts) bool`
- `plan:internal/landingcore#FixFacts` -> `type FixFacts struct`
- `plan:internal/landingcore#FixStep` -> `type FixStep int`
- `plan:internal/landingcore#NextFixStep` -> `func NextFixStep(f FixFacts) FixStep`
- `plan:internal/landingcore#FixerTurnFacts` -> `type FixerTurnFacts struct`
- `plan:internal/landingcore#FixerTurnAnswer` -> `type FixerTurnAnswer struct`
- `plan:internal/landingcore#FixerTurn` -> `func FixerTurn(f FixerTurnFacts) FixerTurnAnswer`
- `plan:internal/landingcore#FixReviewFacts` -> `type FixReviewFacts struct`
- `plan:internal/landingcore#FixReviewEnd` -> `type FixReviewEnd int`
- `plan:internal/landingcore#JudgeFixReview` -> `func JudgeFixReview(f FixReviewFacts) FixReviewEnd`
- `plan:internal/landingcore#AcceptFacts` -> `type AcceptFacts struct`
- `plan:internal/landingcore#AcceptAnswer` -> `type AcceptAnswer struct`
- `plan:internal/landingcore#FixReviewAcceptance` -> `func FixReviewAcceptance(f AcceptFacts) AcceptAnswer`
- `plan:internal/landingcore_test#TestRerunChoice` -> `func TestRerunChoice(t *testing.T)`
- `plan:internal/landingcore_test#TestJudgeGate` -> `func TestJudgeGate(t *testing.T)`
- `plan:internal/landingcore_test#TestNarrowingTrusted` -> `func TestNarrowingTrusted(t *testing.T)`
- `plan:internal/landingcore_test#TestNextFixStep` -> `func TestNextFixStep(t *testing.T)`
- `plan:internal/landingcore_test#TestFixerTurn` -> `func TestFixerTurn(t *testing.T)`
- `plan:internal/landingcore_test#TestJudgeFixReview` -> `func TestJudgeFixReview(t *testing.T)`
- `plan:internal/landingcore_test#TestFixReviewAcceptance` -> `func TestFixReviewAcceptance(t *testing.T)`

**Edit:**
- `internal/landingshed#verifyGate.checkResult`
- `internal/landingshed#verifyGate.rerunTestFailure`
- `internal/landingshed#verifyGate.repeatsFailure`
- `internal/landingshed#verifyGate.checkHead`
- `internal/landingshed#verifyGate.headFailureReason`
- `internal/landingshed#verifyGate.verdict`
- `internal/landingshed#failedTestsRun`
- `internal/landingshed#Finalize.narrowedGate`
- `internal/landingshed#Finalize.changeTrustsNarrowing`
- `internal/landingshed#Finalize.gateAndFix`
- `internal/landingshed#Finalize.judgeFixerChange`
- `internal/landingshed#Finalize.haltReviewCapped`
- `internal/landingshed#Finalize.endSpent`
- `internal/landingshed#Finalize.runFixer`
- `internal/landingshed#fixerSession.judge`
- `internal/landingshed#fixerSession.check`
- `internal/landingshed#fixerRun.run`
- `internal/landingshed#runFixReview`
- `internal/landingshed#AcceptFixReview`
- `internal/landingshed/doc.go`
- `cmd/lym#fileLengthRatchet`

**Extends:**
- `internal/landingcore/doc.go`

**Uses:**
- `internal/landingshed#gateHaltKind`
- `internal/landingshed#FixCap.Exceeded`

**After:**
- `2-landingcore-finalize-steps`
- `3-landingcore-queue-choices`

**Intent:**
Move the gate and fixer choices (D2's third bullet) into `internal/landingcore`: flaky pass, fix cap, batch wait, narrowing trust, fixer acceptance and fix review outcome.
Rules a lower package owns stay there: `verifytree`'s verdicts and `gateslot`'s tier lists are read as facts, never decided again (scope, Out).
`FixCap.Exceeded`, `gateHaltKind` and the report parsers already have tier0 rows and stay.

- `GateResultFacts` carries the gate result as plain values: status, timed out, unjudged, budget-only, exit code, config refused, prebuilt lost, memory pressure, the build-timeout flag,
  and the facts `landingshed` reads from the log (the tiers it ran, the failed tests named, whether they are every failure, the watchdog clause) and the key's tiers.
- `RerunChoice` holds `checkResult`'s and `rerunTestFailure`'s rerun rules (once on config refused or prebuilt lost; a test-failure rerun only with a flaky-pass seam,
  a failed, untimed, judged, in-budget run with a non-negative exit, a log and named tests; a pass is flaky and carries a budget finding forward)
  and `repeatsFailure`'s repeat rule; the batch wait's gate watch is card 3's.
- `JudgeGate` holds the halting flag (`Failed && (Unjudged || BudgetOnly)`) and the reason `verdict`, `checkHead` and `headFailureReason` choose per case, each way forward in its current words.
  `landingshed` still reads the log and hands its facts in; `failedTestsRun`'s probe choice (`coversGate`) is a row here.
- `NarrowingTrusted` holds `narrowedGate`'s and `changeTrustsNarrowing`'s rule: a beam landing never; no merge base, seam or trust answer, or a failed read, never; otherwise the key runs whole and the change is trusted.
- `NextFixStep` holds `gateAndFix`, `judgeFixerChange`, `endSpent` and `runFixer`: the undecodable-record halt, the review-capped reset, `spent`, judge on a pass,
  let through when the fixer never ran, the baseline is the head, the change is within the cap or already reviewed or accepted at the head,
  the stale-acceptance reset, the review rounds cap halt with its `lym loom circling accept` way forward, the fixer-commits clause, and a landed-while-pre-verifying run running no fixer.
- `FixerTurn` holds `fixerSession.judge`'s and `check`'s turn verdicts (timeout, dirty, no report, escalate, gate halting, gate pass, spent, charge) and `fixerRun.run`'s end (session end, fixed, timeout, no report, pushed when the remote ref moved to a commit the head lacks).
- `JudgeFixReview` holds `runFixReview`'s end kinds: dirty or moved head is changed, a timeout or parse error is no verdict, approved, else rejected with findings.
- `FixReviewAcceptance` holds `AcceptFixReview`'s choice: not halted at review-capped refuses with `ErrNoFixReviewHalt`'s words, an accepted head is a no-op, the section is appended only when absent.

Each function has one tier0 table, `gate_test.go` and `fixer_test.go` both tier0 in package `landingcore_test`, with literal expected values asserting the step, the halt kind and the verb a way forward names.
`landingshed` keeps every read (the log, the attempt record, `TaskHead`, `LineChange`) and every write where it is; no `Deps` field changes.
The gate pass keeps no flow (D6): its existing tests in `finalize_test.go`, `finalize_gate_test.go` and `verifygate_integration_test.go` stay as wiring tests.
`internal/landingshed/finalize.go` shrinks: lower its entry in `cmd/lym#fileLengthRatchet` to the length the card leaves, or remove it at 1000 lines or fewer.
A new paragraph in `internal/landingcore/doc.go` names the family.
`internal/landingshed/doc.go`'s passages on narrowing trust and on the gate's reruns of test failures say that `internal/landingcore` decides them over the facts this package reads, their described behaviour unchanged.
The seven new tier0 tests add under 0.3 seconds to one tier0 run.

**ImpactSummary:** The verify gate and fixer functions inside landingshed call the core with unchanged signatures and words; `AcceptFixReview`'s exported signature and its loomcli caller stay as they are.

**Commit:** 4: Move the gate and fixer choices into internal/landingcore
