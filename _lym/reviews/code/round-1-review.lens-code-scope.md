```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the amended board entry's goal points and its added entry.

**Decisions** (the answer key is the decision record alone; the goal's `Takes`/`Delivers`/`Exports` points, plus one `Added after Discussion` entry)

- **G1 `gateslot.FindBudgetFindings`**, with the prefix constant documented on it, beside `FindRunnerCrash`. Built in `internal/gateslot/runlog.go` (`budgetFindingsPrefix`, `budgetOthersClause`, `budgetOthersNone`, `FindBudgetFindings`).
- **G2 `verifytree.Result.BudgetFindings` read in `runAndRecord`'s cascade.** Built by `verify.go`'s `Result.BudgetFindings` and `OtherFailuresStand` and by `budgetFindings(logPath)`, called in `runAndRecord`.
- **G3 budget-only predicate with stop and advice wording.** Built by `verify.go`'s `BudgetOnly`, `BudgetStop` and `BudgetAdvice`. `CarriedBudget` supports G6.
- **G4 verifytree call that removes one entry.** Built by `verify.go`'s `RemovePass`.
- **G5 every listed site branches on budget-only.**
  - Landing verify (`rerunTestFailure`, `recordFailure`, `checkHead`, `verdict`): built in `landingshed/verifygate.go`.
  - Parent-Align: `parentalign.go`, through `check`'s `halting`.
  - Finalize: `finalize.go`.
  - Merge fixer per-turn check: `fixerrun.go`, end `gate-halt`.
  - Pr-review gate: `prreview.go`, through `checkHead`.
  - Queue-batch chain gate and bisection: `finalize_batch.go` (`leadBatch`, `bisectBatch` with `givenUp`, `logBatchGivenUp`).
  - Webster end gate: `websterengine/verifygate.go` (`failBudget`, both runs).
  - Weaver plan-level verify and batch gate: `weaverengine/verify.go` (`Halts`) and `strand.go` (`batchGateClosure`).
  - Darn and burler row gates: `loomshed/verifygate.go`, where `Terminal` covers `BudgetOnly`, plus the `verifyFailureFindings` case.
  - `lym webster verify`: `webstercli/verify.go`.
  - Card fixer and gatecli `endedUnjudged`: `gatecli/detachfixer.go` (`endedBudgetOnly`). The card fixer is `detachRun.runWithFixer`, reached from `detachrun.go:314`, so the two listed items are one site and both are built.
- **G6 mixed results and the carried rerun pass.**
  - Mixed results take the existing path: all three rerun sites gate only on `BudgetOnly`.
  - A rerun pass returns a budget-only result on the first result's log: `landingshed rerunTestFailure`, `websterengine` (`firstRes.CarriedBudget()`) and `weaverengine runVerify` (`first.CarriedBudget()`).
  - The entry is dropped always at Webster and Weaver, and at landing only when `rerun == command`.
  - D4's carry clause keeps budget lines out of a cold fixer. The entry's `Takes: D4's reader side` brings D4 in. That clause is built for the card fixer by `gateslot.WithoutBudgetLines`.
- **G7 exports.** All present: `BudgetFindings`, `BudgetOnly`, `RemovePass`, `FindBudgetFindings`.
- **G8 new budget-only chain subtest in `TestFinalizeQueue_BisectsAFailedBatch`.** Built in `loomcli/finalize_queue_integration_test.go`.
- **Added entry: the implementer row is named Weave.** Nothing to build. The diff writes and matches no implementer row name in `internal/loomshed` or `internal/weaverengine`: the new strings are "verify gate", "verify command's …" and "The verify gate halts on a budget finding". The entry is satisfied.

**Changes, each mapped to a decision**

- `gateslot` finder, header edit, `doc.go` paragraph and test rows → G1. Doc and test are forced by it.
- `gateslot.WithoutBudgetLines` → G6 (D4's carry clause via `Takes`). It is an export the entry's `Exports` list leaves out, but the traced carry rule forces it.
- `verifytree` fields, predicate, wording, `CarriedBudget`, `RemovePass`, and the `doc.go` and test rows → G2, G3, G4 and G6. The edit to `doc.go`'s "only Verify writes an entry" line is forced by `RemovePass`.
- `landingshed`:
  - `unjudged` becomes `halting` in `check`, `checkResult` and `checkHead`, and in their callers in `finalize.go`, `parentalign.go` and `prreview.go` → G5. The renames are forced once the flag covers two classes.
  - `fixerEndUnjudged` becomes `fixerEndGateHalt` with value `gate-halt` → G5 (merge fixer check). This is forced by the same merge of the two classes; the value only reaches logs.
  - `dropPass` seam → G6. Batch and bisect → G5. `doc.go` and tests → forced.
- `loomcli` subtest → G8.
- `loomshed` `Terminal` and findings case, doc and test rows → G5.
- `envkit` `nilLegal` `WeaverDeps.DropPass` → forced by the new `RunDeps.DropPass` field.
- `weaverengine` `Halts`, `DropPass` seam, `budgetFindings`, the batch gate, doc and test → G5 and G6.
- `websterengine` `failBudget`, `dropPass`, the budget-findings prefix and its stuck-reason reading, doc and test → G5 and G6.
- `webstercli` budget-only branch → G5.
- `gatecli` `endedBudgetOnly`, the `fixAndRerun` report filter, doc and tests → G5 and G6.

**Findings:** none. Every change traces to a goal point or is forced by a traced change. Every goal point and the added entry are built or satisfied. No commit carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls:
1. Grepped `internal/gatecli` for the card-fixer entry point (`runWithFixer` and its callers), to settle whether the goal's "card fixer run" is a site apart from the detach fixer's `endedUnjudged`. My context had only `detachfixer.go`. I created no throwaway repositories.
