```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each branch the diff adds or changes with one concrete input.

**Per function or branch: the case I ran, and the verdict**

- **`gateslot.FindBudgetFindings`**
  - `budget findings: a, b; other failures: none; way forward: x\r\n` gives (`a, b`, false, true). Correct.
  - `…; other failures: stand; …` gives othersStand true. Correct.
  - A line with no second clause (`budget findings: a; way forward: x`) gives others `way forward: x`, which reads as standing. Correct, and it fails safe.
  - A line with no `;` at all gives packages = the whole rest and othersStand true. Correct.
  - `budget findings: ; other failures: none; …` gives ("", false, true). The callers then disagree; see finding 2.
  - A log with no budget line gives ("", false, false). Correct.
- **`gateslot.WithoutBudgetLines`**
  - A log whose last line is the budget line with no trailing newline: the line is dropped. Correct.
  - A budget line ending `\r\n`: dropped. Correct.
- **`verifytree.budgetFindings` / `runAndRecord`**
  - An unreadable log (a shell that could not start) gives ("", false). Correct.
  - A crash log with a budget line: both flags are set, and every site checks `Unjudged()` before `BudgetOnly()`. Correct.
- **`Result.BudgetOnly` / `CarriedBudget`**
  - A mixed result after `CarriedBudget()` keeps its Status, ExitCode and Log, and has OtherFailuresStand false, so BudgetOnly is true. Correct.
- **`verifytree.RemovePass`**
  - A missing or malformed record gives no write and nil. Correct.
  - A record with the command and other entries removes only the matching entries. Correct; `TestVerify_PerCommandRecord` shows it.
  - It does an unlocked read-modify-write, the same as the existing pass write at verify.go:544. Not new.
- **landingshed `rerunTestFailure`**
  - Budget-only first result: returned as is. Correct.
  - Mixed first result whose failed-tests-alone rerun passes: `onFlakyPass` fires, nothing is dropped, and the carried result is returned on the first log. Correct, since the rerun only recorded a pass for its own alone-call command.
  - Mixed first result where `FailedTestsCall` errors or the log names no Go tests, so the rerun is the whole command: it drops `command` at `g.paths`, then returns the carried result. Correct.
  - When `dropPass` errors, the error is returned after `onFlakyPass` already appended. Acceptable, since the producer fails anyway.
  - Mixed first result whose rerun fails: `second` is returned and takes the existing path. Correct.
- **landingshed `checkResult` / `recordFailure` / `verdict` / `checkHead` / `headFailureReason`**
  - The carried result has Status failed and BudgetOnly true, so halting is true. No landing failure record is written, and the reason opens with `LandingStopPrefix`. Correct.
  - A mixed result goes down the existing failed path. Correct.
- **`leadBatch` / `bisectBatch`**
  - Budget-only chain result: returns false with no outcome set. The deferred `removeDetachMarker` (finalize_batch.go:110) runs, and the caller lands alone. Correct.
  - Budget-only prefix in the bisection: returns `nil, true`, and `leadBatch` returns false. Correct.
  - Mixed chain result whose rerun passes: the carried result is budget-only, so the batch is given up. Correct.
  - Every other return of `bisectBatch` keeps `end` with givenUp false. Correct.
- **`fixerSession.judge` gate-halt end and `haltReason`**
  - A budget-only gate after a turn ends with gate-halt and its reason. Correct.
  - `fixerEnd` only reaches a log line (fixerrun.go:208), so the renamed value persists nowhere.
- **`parentalign` / `finalize` / `prreview` halting rename**: mechanical. Correct.
- **Webster `newVerifyGate`**
  - First run budget-only: `failBudget` at once. Correct.
  - Mixed first run whose rerun passes: `addFlaky`, `dropPass(command)` over the same `paths` as `verify` (verifygate.go:282), then `failBudget(firstRes.CarriedBudget())` on the first log. Correct.
  - When `dropPass` errors, a wrapped error is returned. Correct.
  - Mixed first run whose rerun is budget-only: `failBudget(res)` on the rerun's log. Correct.
- **Webster `verifyGateStuckReason`**: the budget prefix leads to reentry alone. Correct.
- **Weaver `runVerify`**
  - Budget-only result: Halts, with no rerun. Correct.
  - Mixed result whose rerun passes: `dropPass(call)` at the default paths, which equal `verify()`'s default (verify.go:97–109). Production wiring sets neither seam (loomcli/wiring.go:893), so the two match. The run then halts on the carried result. Correct.
  - Mixed result whose rerun fails: goes to `failureReport`. See finding 1.
- **Weaver `batchGateClosure`**: budget-only gives Terminal. Correct.
- **loomshed `NewVerifyGate` / `verifyFailureFindings`**: budget-only gives Terminal with budget wording, and a mixed result gives the exit-code wording. Correct.
- **webstercli `runVerify`**: budget-only gives `ErrFields` with `budget_findings`. Correct.
- **gatecli `endedBudgetOnly` / `fixAndRerun`**
  - stderr holding a `none` line: no fixer. Correct.
  - stderr holding a `stand` line: the fixer runs with the line stripped from its report. Correct.
  - An unreadable stderr gives false. Correct.

**Findings**

1. **BLOCKING · design** — `internal/weaverengine/strand.go:189` (`failureReport`), `internal/websterengine/verifygate.go:508` and `:656`.
   A mixed result whose failure names no test hands the cold fixer the log's tail, budget line included. Examples are a build failure, or a non-Go failure, beside budget findings.
   - The trace: `ParseVerifyRun` yields one opaque failure, so `report.LogTail = runplan.LogTail(output)` is written into the fixer's report. The gate prints the budget line near the end of the log, so the tail carries it.
   - This breaks the Bound "A cold fixer handed a mixed result gets only the test failures, never a budget finding."
   - The diff strips the line only on the gatecli card-fixer path (detachfixer.go:218, `WithoutBudgetLines`).
   - Evidence: `internal/weaverengine/strand.go:186–191`, `internal/websterengine/verifygate.go:652–657`, `internal/runplan/verifyreport.go:43–45`.
2. **LOW · design** — `internal/gateslot/runlog.go:433–444`.
   A budget line with an empty package list (`budget findings: ; other failures: none; …`) returns ok=true, packages "", othersStand false.
   - `gatecli.endedBudgetOnly` (detachfixer.go:150–157) then treats the call as budget-only and spawns no fixer.
   - `verifytree` sets `BudgetFindings` to "", so `BudgetOnly()` is false and every verifytree site takes the failed path.
   - The two readers of one line disagree. Reporting ok=false, or checking `packages != ""` in `endedBudgetOnly`, would make them agree.

I created no throwaway repository.

Tool calls:
1. The grep of `weaverengine.RunDeps{` wiring and `verify()`: needed to see whether the production Verify and DropPass defaults use the same paths. The manifest lacked the production wiring.
2. The grep of `leadBatch` callers and `removeDetachMarker`: needed to check detach-marker cleanup on the new give-up return. The manifest lacked `leadBatch`'s defer.
3. `internal/websterengine/verifygate.go` lines 560–600: needed to see the first-run status, timeout and unjudged checks ahead of the new `BudgetOnly` branch. The manifest read the diff only.
