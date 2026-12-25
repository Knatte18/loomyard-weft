```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's functions, branches and error paths.

**Cases run**

`internal/gateslot/failedruns.go`
- `FailedRuns`, empty log, or a log with no closing line: returns nil. Correct.
- `FailedRuns`, `vet tier0 (exit 1), lint comments (2 findings); the exit code is vet tier0's`: returns two runs. Correct.
- `FailedRuns`, a shortage label with commas and `;` inside its parentheses: the depth count keeps it whole. Correct.
- `FailedRuns`, a halted call's suffix: cut at `;`. Correct.
- `FailedRuns`, two calls in one log: the last line wins. Correct for calls joined by `&&`.
- `ReportFindings`, no header, a report with only "its output:", a cut report, a lint line indented two spaces, and vet lines indented four: all correct.

`internal/verifytree/endedcall.go`
- `FindEndedCall`, no envelope: false. Correct.
- An envelope after a failed tier summary, or beside a report: false. Correct.
- A scope refusal: `ScopeRefused` is set. Correct.
- An envelope that does not parse cannot get past `ErrorEnvelopeLine`, so that branch is unreachable.
- `failedWithNoFailingRun` in landingshed gives the same answer as before for each of these inputs. Correct.

`internal/weaverengine/failedstep.go`
- `failedStep`, an ended call, runs only, runs with findings, neither, and a cut inside a rune: correct.
- `unfixableCause`, a timeout: empty. Correct.
- `unfixableCause`, a shell that cannot start (`ExitCode` -1 with `Detail`): named as the cause. Correct.
- `unfixableCause`, a shell killed by a signal (-1, empty `Detail`): empty, so it goes to a fixer. Correct.
- `unfixableCause`, a scope refusal: empty. Correct.
- `unfixableCause`, a shortage run beside a vet failure: empty. Correct.
- `unfixableCause`, a shortage label on a run whose tests failed: **wrong, finding 1**.
- `unfixableFindings`: reached only after a rerun, so "failed twice" holds. Correct.

`internal/weaverengine/verify.go`
- `verifyOnce`, a log that cannot be read: returns the error. Correct.
- `verifyOnce`, first run fails and the rerun is refused: halts. Correct.
- `spentFixersCause`, an empty tail, a tail of exactly 200 bytes, a longer tail, a failed step, and a timeout: correct, and the log path stays last.

`internal/weaverengine/strand.go`
- `batchGateClosure`, nil `MergeParent`, an unjudged result, or a budget result with no baseline behind: judged as before. Correct.
- `batchGateClosure`, `verify` fails, or `HeadTree` fails: the error is returned. Correct.
- `batchGateClosure`, merge moved and the second run passes, is dirty, is unjudged, fails for real, or is budget-only: correct.
- `batchGateClosure`, conflict or refused merge under a `NEEDS_PARENT` report: the row stops. Correct.
- `batchGateClosure`, conflict or refused merge under an `OK` report: **wrong, finding 2**.
- `reportAfterMerge`, an `OK` report whose head is from before the merge: `reconcileReportHead` walks the clean merge. Correct.
- `reportAfterMerge`, a report that is missing or does not parse: passes, and `classifyAttempt` reports it. Correct.
- `reportAfterMerge`, `NEEDS_PARENT` or `FAILED` rewritten to `OK`: **wrong head, finding 3**.
- `batchGateSpec`, `judgeBatchGate`, `failureReport`, `resumeAttempt`: correct. A resume builds a new closure with its counter at 0, as before.

**Findings**

1. **MEDIUM, design**, `internal/weaverengine/failedstep.go`, `unfixableCause`.
   - Summary: a run with real failing tests is halted as a resource shortage, with no fixer.
   - Path: `failedOnShortage` sets the marker whenever a failed run's log contains, say, "resource temporarily unavailable". It never looks at failed tests. The closing line then carries `ShortageNote`.
   - Case: `TestX` fails on an assertion in both runs, and some test's output prints an EAGAIN text. `unfixableCause` finds that every run has the note and returns "its machine ran short of resources". The row stops, the findings do not name `TestX`, and no fixer starts for a failure an edit can fix.
   - The gate's own farm check guards against this with `result.record.Failed == 0` and `failedBesideShortage`.
   - Fix: treat the shortage as unfixable only when the log names no failing test or build the shortage leaves unexplained.
   - Evidence: `internal/gatecli/tierrun.go` (`failedOnShortage`, about line 698), `internal/gatecli/farmfault.go:31-37`, `internal/gatecli/closing.go:224`, `internal/weaverengine/failedstep.go:49-54`.

2. **MEDIUM, design**, `internal/weaverengine/strand.go`, `batchGateClosure`, the branch where the merge did not move the tree.
   - Summary: a conflicting parent merge under an `OK` report climbs the model ladder instead of stopping for the parent.
   - Path: the terminal gate failure leaves the report at `OK`, so `classifyAttempt` returns `verdictFailed`. `nextAttemptRung` then starts the next rung. That attempt has nothing to build, meets the same conflict, and so on until the ladder is spent.
   - The stencil now tells the session not to report `NEEDS_PARENT` for this merge, so `OK` is the normal case. Before the diff a `NEEDS_PARENT` report stopped the row at once.
   - The board entry asks for escalation on a conflict.
   - Fix: end the attempt as needing the parent when the merge did not happen.
   - Evidence: `internal/weaverengine/strand.go`, `classifyAttempt`; `internal/weaverengine/run.go`, `nextAttemptRung`; `contracts/stencils/weaver/weaver-template-batch.md:125-127`.

3. **MEDIUM, design**, `internal/weaverengine/strand.go`, `reportAfterMerge`.
   - Summary: the re-prompt asks for a `head_sha` that is the merge commit, so the parent's changes are judged as the batch's own.
   - Path: `reconcileReportHead` returns that head unchanged. `PostBatchChecks` takes the delta from `StartSHA` to it, and `DeltaGit` gets only those two commits, with nothing that leaves out the merge.
   - Case: the parent's landing removed a symbol that a later card targets. `RemovedTargets` then hands the batch back as failed with `LaterTargetRemovedError`. Files the parent changed also become the batch's deviations.
   - An `OK` report written before the merge avoids this, since its head is the batch's last own commit.
   - Fix: ask for the batch's last own commit as `head_sha`, or keep the head from before the merge when no new commit was made.
   - Evidence: `internal/weaverengine/record.go`, `reconcileReportHead` and `checkRecordable`; `internal/runplan/postbatch.go:306` and `:320-328`; `internal/planglyph/delta.go:19-26`.

**Tool calls**
1. `internal/gatecli/tierrun.go` 672-790 and `internal/gatecli/farmfault.go` 14-60: how the shortage marker is set. My context held only grep lines of it.
2. `internal/planglyph/{delta,index}.go`: whether the batch delta leaves out a merge's parent side. My context stopped at `PostBatchChecks`.

I created no throwaway repository.
