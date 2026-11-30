# Card 7 — gatecli-executor-seam

**Create:**
- `plan:internal/gatecli#executor` -> `type executor interface`
- `plan:internal/gatecli#localExecutor` -> `type localExecutor struct`
- `plan:internal/gatecli#localExecutor.attempt` -> `func (localExecutor) attempt(ctx context.Context, out io.Writer, run tierRun, env []string, request testRequest, before map[string]bool, listed bool) tierResult`
- `plan:internal/gatecli#TestExecutionRunsTheAttemptThroughTheExecutor` -> `func TestExecutionRunsTheAttemptThroughTheExecutor(t *testing.T)`

**Edit:**
- `internal/gatecli#execution`
- `internal/gatecli#execution.runListed`
- `internal/gatecli#execution.runGreenAware`
- `internal/gatecli/doc.go`

**Intent:** Put D1's executor seam under the tier attempt, with its local form, so farm-tier-run adds the farm form beside it and nothing else in the call changes.
`executor` has one method, `attempt`, with `runTierChecked`'s parameters and result: one attempt of one tier run inside slots already held.
`localExecutor.attempt` calls `runTierChecked`, which runs through `internal/gaterun`.
`execution` gains the field `executor executor`; a nil field means `localExecutor{}`, so a hand-built `execution` in a test and `runTest`, which sets none in this part, run locally.
`execution.runGreenAware` hands `retryTier` an attempt that calls the executor, and `execution.runListed`'s empty-scope run calls it with the listing it takes through `untrackedBeforeRun`.
The build step, the slots, the green record, the record writing and the rerun stay above the seam, so a farm attempt gets the same retry, report and green handling.
Behaviour is unchanged: every existing tier test runs the local form.
`gatecli`'s doc.go gains a short `# Executor` section naming the seam and its local form.

Tests: `TestExecutionRunsTheAttemptThroughTheExecutor`, tier0, hand-builds an unslotted `execution` over a `t.TempDir` run-log directory with no pool, no green record and a recording executor that returns a failing `tierResult`.
Its tier run holds no invocation, so `untrackedBeforeRun` lists nothing and no git or shell starts.
Rows: `runGreenAware` hands the executor the tier run it was given once and returns the result's exit code as the run's end code with its record written;
`runListed` over that empty-scope run hands the executor the run once the same way.
It adds under 0.1 s to one tier0 run.

**ImpactSummary:** Adds an interface and one execution field; two execution methods route through it, and with no executor set every call runs exactly as before.
