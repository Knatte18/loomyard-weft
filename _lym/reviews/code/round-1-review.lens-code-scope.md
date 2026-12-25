```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the board entry's goal points (lens code-scope).

**Decisions.** The record is a decision record alone, with no `Added after Discussion` entries.
- G1 (#545): when a budget finding says the branch lacks a baseline's landing, merge the parent in Weave, escalating only on a conflict. The alternative is to judge against the branch's own baseline.
- G2 (#543): when the verify exits non-zero with no failing test, put the failing step or the log tail into the stop reason.
- G3 (#543): start no fixer for a failure no source edit can fix.

**Changes and what each traces to**

| # | Change | Traces to |
|---|---|---|
| 1 | `strand.go`: `batchGateClosure` merges the parent and re-runs; `judgeBatchGate` is split out | G1 |
| 2 | `strand.go`: `batchGateSpec` takes `deps` and the report path; callers in `run.go` and `resume.go` | forced by 1 |
| 3 | `strand.go`: `reportAfterMerge` asks for a report rewrite after a merge clears the findings | forced by 1, since a stale `NEEDS_PARENT` would still stop for the parent |
| 4 | `weaver-template-batch.md`: do not merge or hand the merge over; `OK` despite behind-baseline cost findings; the rewrite is allowed | forced by 1 and 3 |
| 5 | `failedstep.go` `failedStep`, `verifyreport.go` `FailedStep`, `failureReport`, `spentFixersCause` log tail | G2 |
| 6 | `gateslot/failedruns.go` `FailedRuns` and `ReportFindings` | G2; `FailedRuns` also serves G3 |
| 7 | `failedstep.go` `unfixableCause` and `unfixableFindings`, and the halt in `verifyOnce` | G3 |
| 8 | `verifytree/endedcall.go` and its `doc.go` lines | G3, also used by G2 |
| 9 | `landingshed/finalize_batchgate.go` and the import allowlist in `seam_enforcement_test.go` | forced by 8: one shared rule instead of a copy |
| 10 | `gatecli/closing.go` uses `gateslot.ShortageNote` | forced by 7: shared constant |
| 11 | `docs/overview.md`, and the `RunDeps`, `verifyOutcome` and `runVerify` docs | forced by 1 and 7 |
| 12 | `run_test.go`, `verifymerge_integration_test.go`, `export_test.go` | tests of 1, 5 and 7 |

The step text also reaches the batch gate's re-prompt, because `failureReport` is shared. That is a side effect of change 5, not separate scope.

**Decisions and what builds them**
- G1: changes 1 to 4. The merge is built, but the escalation on a conflict is only partly built (finding below).
- G2: changes 5 and 6. A budget-only result already stopped with its packages named, through `budgetFindings`, so that listed step needed no change.
- G3: changes 7 and 8. Config refusals, runner crashes and similar already halted through `Unjudged`.

No change traces to nothing.

**Finding**

1. **MEDIUM, class `scope`, `internal/weaverengine/strand.go` (`batchGateClosure`, not-moved path).** A conflicting parent merge does not escalate to the run's parent when it happens.
   - G1 asks to merge, "escalating only on a conflict".
   - On a conflict the gate returns a terminal failure. With an `OK` report, which the new stencil text now tells the session to write, `classifyAttempt` returns `verdictFailed` (the `result.Gate != nil && !result.Gate.Passed` branch).
   - `nextAttemptRung` (`internal/weaverengine/run.go`, final `return attempt.Rung + 1, ""`) then starts a new implementer on the next rung. The row stops only after the last rung, and no session can resolve the conflict because the prompt forbids the merge.
   - Before the diff, a session could report `NEEDS_PARENT` for this merge, which stops the row at once. The stencil now says the merge is "not your parent's either" (`contracts/stencils/weaver/weaver-template-batch.md:125-127`).
   - `docs/overview.md:1111-1114` says a conflicting merge "stops the row for the run's parent". For the batch gate that holds only once the ladder is spent.
   - Fix: make a refused or conflicting baseline merge at the batch gate end the attempt as a stop for the parent, not as a failed attempt that climbs the ladder.

Tool calls: none. Throwaway repositories created: none.
