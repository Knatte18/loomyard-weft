# Card 36 — shedadapters-producer-rules

**Create:**
- `internal/shedadapters/outcomerules.go`
- `plan:internal/shedadapters#websterFacts` -> `type websterFacts struct`
- `plan:internal/shedadapters#websterStep` -> `type websterStep int`
- `plan:internal/shedadapters#decideWebster` -> `func decideWebster(facts websterFacts) websterStep`
- `plan:internal/shedadapters#leadFacts` -> `type leadFacts struct`
- `plan:internal/shedadapters#leadStep` -> `type leadStep int`
- `plan:internal/shedadapters#decideLead` -> `func decideLead(facts leadFacts) leadStep`
- `plan:internal/shedadapters#halfFacts` -> `type halfFacts struct`
- `plan:internal/shedadapters#halfStep` -> `type halfStep int`
- `plan:internal/shedadapters#decideHalf` -> `func decideHalf(facts halfFacts) halfStep`
- `plan:internal/shedadapters#TestDecideWebster` -> `func TestDecideWebster(t *testing.T)`
- `plan:internal/shedadapters#TestDecideLead` -> `func TestDecideLead(t *testing.T)`
- `plan:internal/shedadapters#TestDecideHalf` -> `func TestDecideHalf(t *testing.T)`

**Edit:**
- `internal/shedadapters#WebsterProducer.Call`
- `internal/shedadapters#MultiLLMProducer.mapOutcome`
- `internal/shedadapters#BurlerReviewProducer.Call`
- `internal/shedadapters#BurlerReviewProducer.probeLiveReview`
- `internal/shedadapters#BurlerFixProducer.Call`
- `internal/shedadapters#BurlerFixProducer.probeLiveFix`

**Uses:**
- `internal/shedadapters/doc.go`

**After:**
- `32-shedadapters-rig`

**Intent:** Move the Burler half, Webster and MultiLLM outcome mappings into pure functions (D2), in `internal/shedadapters/outcomerules.go` (new); none makes a gate, verify-tree, git or file call.

`decideWebster`, for `WebsterProducer.Call`: facts are the run's error, carried as a value, and the outcome;
a pending-audit, auto-rebaseline or batch-dead-end error halts as Stuck with the error's text; any other error returns it; done; stuck; an unrecognised outcome.

`decideLead`, for `MultiLLMProducer.mapOutcome`: facts are whether a writer seat ended the step, the chair's ending with an API-error stall read as died by the caller through `shuttleengine.EndedOnAPIErrorStall`,
the count of chair outputs, whether the chair's gate failed, and whether the chair never started and with a start error;
a writer that ended the step exits as the writer; done with no outputs fails; done with a failed gate is Stuck; done passes;
died or timed out never started fails with or without its start error; died fails; timed out is Stuck with the session-timeout cause; anything else is unrecognised.

`decideHalf`, for the spawn loops of `BurlerReviewProducer.Call` and `BurlerFixProducer.Call` and their resume probes `probeLiveReview` and `probeLiveFix`:
facts are the ending, with the stall read as died by the caller, the attempt number, whether this attempt's run failed on a fork-count mismatch, whether an earlier attempt failed to fork, and whether the call is a resume probe;
the fork-count facts are the review half's alone, since only `BurlerReviewProducer.Call` and `probeLiveReview` raise a fork mismatch, and the fix half's callers leave them false;
`decideHalf` reads the fork-count mismatch before the ending,
so an attempt or a resumed review whose ending is done and whose run failed on a fork-count mismatch is never accepted:
`internal/burlerengine`'s `concludeReview` returns that error only from `acceptReview`, after the outcome is done.
The arms, read in this order:
a resume probe whose resume failed on a fork-count mismatch respawns, as `probeLiveReview` returns handled false on `ErrClusterForksMissing` today;
a first attempt that failed on a fork-count mismatch retries;
a later attempt that failed on a fork-count mismatch fails as a fork mismatch, the `forkMismatchError` arm `BurlerReviewProducer.Call` reaches today with `priorErr` and the run's error;
done accepts;
a resume probe's died or timed-out ending respawns;
a died or timed-out first attempt retries;
a died or timed-out later attempt fails as a fork mismatch after a failed fork, else as two consecutive failures;
anything else is unrecognised.
`ErrHalfNotStopped` and any other run or resume error stay in the callers, handled as today.
`errorExit`'s two sentinel errors stay where they are: a pure mapping no test reaches only through a flow.

Every caller keeps its logs, `cancelErr` calls, archive calls, records and errors on the arms they run on today.

The three tests are `tier0` tables, `t.Parallel`, about 0.1 seconds each in one `tier0` run; each row builds its fact struct and asserts the step, one row per step;
`TestDecideHalf` also has a row for the first attempt's, the later attempt's and the resume probe's fork-count mismatch,
each with the ending set to done.

**ImpactSummary:** Six producer methods call three new pure functions; every outcome, pointer and error they return is unchanged.
