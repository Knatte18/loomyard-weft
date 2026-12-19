# Card 5 — verify-gate-rules

**Create:**
- `internal/webstercore/verifygate.go`
- `internal/webstercore/verifygate_test.go`
- `plan:internal/webstercore#VerifyArrivalFacts` -> `type VerifyArrivalFacts struct`
- `plan:internal/webstercore#VerifyArrivalStep` -> `type VerifyArrivalStep int`
- `plan:internal/webstercore#StepVerifyArrival` -> `func StepVerifyArrival(f VerifyArrivalFacts) VerifyArrivalStep`
- `plan:internal/webstercore#VerifyRunFacts` -> `type VerifyRunFacts struct`
- `plan:internal/webstercore#VerifyRunChoice` -> `type VerifyRunChoice int`
- `plan:internal/webstercore#ChooseAfterVerifyRun` -> `func ChooseAfterVerifyRun(run VerifyRunFacts, rerun bool, firstBudget bool) VerifyRunChoice`
- `plan:internal/webstercore#RouteFailure` -> `func RouteFailure(cold bool, failures, attempts, fixCommits, lastFixCommits int) bool`
- `plan:internal/webstercore#FixedHeadOnPass` -> `func FixedHeadOnPass(preFix, head string) string`
- `plan:internal/webstercore#EarlierPreFixFacts` -> `type EarlierPreFixFacts struct`
- `plan:internal/webstercore#EarlierPreFixStep` -> `type EarlierPreFixStep int`
- `plan:internal/webstercore#StepEarlierPreFix` -> `func StepEarlierPreFix(f EarlierPreFixFacts) EarlierPreFixStep`
- `plan:internal/webstercore#GatePassFacts` -> `type GatePassFacts struct`
- `plan:internal/webstercore#GatePassRecord` -> `type GatePassRecord struct`
- `plan:internal/webstercore#RecordGatePass` -> `func RecordGatePass(f GatePassFacts) GatePassRecord`
- `plan:internal/webstercore#TestVerifyGateRules` -> `func TestVerifyGateRules(t *testing.T)`

**Edit:**
- `internal/websterengine#newVerifyGate`
- `internal/websterengine#earlierPreFixHead`
- `internal/websterengine#recordGatePass`

**Extends:**
- `internal/webstercore/doc.go`

**Uses:**
- `internal/websterengine/doc.go`
- `internal/websterengine#verifyGateSeams`
- `internal/websterengine#classifyHang`

**After:**
- `1-core-leaf`

**Intent:**
Move the verify gate's choices (D2: dirty tree, retry since the first failure, earlier pre-fix head takeover, pass record) into `internal/webstercore/verifygate.go`, with no change of behaviour or words.
The closure keeps every seam call, its order and the state it carries for one shuttle run; the choices between calls become core calls.
`verifytree`'s verdicts stay `verifytree`'s: the core reads only the facts the engine copies out of a `verifytree.Result`.

- `VerifyArrivalFacts` holds, each set once read: whether outcome.yaml read and names done, whether the earlier pre-fix head has been read, the dirty paths,
  the pre-fix head, and the fix-commit rejection's commit once read.
  `StepVerifyArrival` returns, in the closure's order: pass without verifying, read the earlier pre-fix head, read the dirty paths, fail on the dirty paths,
  read the rejection, fail `Terminal` on a rejected commit, or run the verify.
  The closure builds the dirty report and the rejection's findings, whose words stay at their sites.
- `VerifyRunFacts` copies a run's status (passed, skipped, dirty, failed), whether it timed out, judged no code and failed on budget alone,
  and whether it hung as `classifyHang` read its log, a pointer nil until the log is read.
  `ChooseAfterVerifyRun` returns pass, fail dirty, fail timed out, fail unjudged, fail budget, read the log (once none of those decided and the hang fact is unset),
  fail hung, or, after the first run, rerun, so the closure reads the log only where it does today, after status, timeout, unjudged and budget-only;
  after the rerun a pass is flaky, and it fails on the first run's budget findings when `firstBudget` is set, so the closure drops the pass first, as today.
- `RouteFailure` is the routing line: cold once it was cold, once failures reach attempts, or once a later failure follows a fixer that added no commit above the pre-fix head.
- `FixedHeadOnPass` returns HEAD when a pre-fix head is recorded and HEAD moved above it, else `""`.
- `EarlierPreFixFacts` holds whether a pre-fix head is recorded, whether it exists, whether it is on HEAD's history, whether a recorded commit is missing,
  whether a last batch head is recorded and the pre-fix head lies above it, and whether a commit above it was rejected, each nil until read.
  `StepEarlierPreFix` returns the next read due in `earlierPreFixHead`'s order, take over, or start with none.
- `GatePassFacts` holds the recorded pre-fix head, fixed head and fixed base, the pass's fixed base and head, and the walk's outcome from the earlier fixed head (clean, mismatch or read error) once walked.
  `RecordGatePass` returns whether the walk is due, the state's new fixed base and head, and whether anything changed; `recordGatePass` applies it under the state lease as today.

`internal/webstercore/verifygate_test.go` holds `TestVerifyGateRules`, a tier0 table whose rows build the facts by hand and assert the step or choice from literals:
an outcome other than done, an unreadable outcome, a dirty tree, a rejected fix commit, a clean first pass, a skipped run, a timeout, an unjudged run, a budget-only run,
a failure whose log is not read yet (read the log), a hang, a failure then a rerun pass, a rerun pass after budget findings, a rerun failure, the cold routing at the cap, after a commitless fixer and once cold,
a fixed head on pass, the earlier pre-fix head kept, stale below a batch head, dropped below a rejected merge and missing,
and the pass record keeping and replacing the fixed base.
They hold the rules that `verifygate_test.go`'s `gateFake` tests prove through the `verify`, `readLog` and `changedPaths` seams,
`TestGateStateWrites` proves over `mergeOnlyGit`, and `verifygate_integration_test.go` proves over its own repository; the engine's verify flow keeps the reads.
The table adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** The gate closure and two state helpers in `verifygate.go` delegate their choices to core functions; `NewVerifyGate`'s signature, the seams and every finding's words are unchanged, so `Run` and the CLI's verify verb are untouched.

**Commit:** 5: Move the verify gate's choices into webstercore
