# Keep a landing batch in place when its gate fails with no failed run

A batch landing gate that failed without any test failing, as happens when the farm refuses the hub's build during a deploy, used to break up the landing queue.
`judgeBatchGate` read every failed chain gate that was neither unjudged nor budget-only as blaming a run.
The leader bisected the chain, and the bisection's first prefix failed the same way.
The leader then got the `failed` outcome, the batch dropped, and every run went on to merge, gate and land alone.

## What changes

- **A chain gate that no run failed blames no run.**
  `failedWithNoFailingRun` reads the failed call's log.
  A log with no failure report and no tier or build summary line with a failing exit code stopped before or between its runs, so it judged no code.
  `judgeBatchGate` gives such a result the new verdict `batchGateNoFailingRun`.
  The leader does not bisect.
  It gates the same chain commit again, up to `chainGateReruns` (two) more times, with the batch's gate mark written again for each rerun, so a run that joins meanwhile is still left to the batch.
  A rerun that passes lands the chain as before.
  If the reruns fail the same way, the row halts with the new `HaltNoFailingRun` kind, and no run of the batch gets an outcome.
  Each run keeps its place in the queue, and the next lock holder leads them again.
  A bisection prefix whose gate fails that way halts the same way, landing none and setting no outcome.
- **`HaltNoFailingRun` is transient**, as memory pressure and a lost prebuilt binary are.
  A gate a farm refused passes once the farm takes the hub's runs again, so a driver that re-runs transient halts resumes it once.
  The halt's way forward is to mend what stopped the gate call, then `lym loom resume`.
- **A pre-verified run no longer lands ahead of waiting runs.**
  A run whose pre-verify still stands under the parent lock used to lead no batch and land alone on that pass.
  Every other queued run then had to merge the moved parent and gate again.
  It now leads a batch while the queue holds another live run with no outcome (`othersQueued`).
  With none waiting, it lands alone on its pre-verify as before.

The verdict and its helpers move to the new file `internal/landingshed/finalize_batchgate.go`, which keeps `finalize_batch.go` under the 1000-line limit.
The package doc of `internal/landingshed` states both rules.

## Design decisions

- "No failed run" is read from the gate call's own output, not from the refusal's wording.
  The gate answers a refusal with an error envelope and prints no failure report, and every failed tier, vet, guard, build or lint run prints one.
  An unreadable log still blames a run, as before.
- The reruns are bounded so that a refusal that does not clear never keeps the parent lock held.
  The halt that follows sets no outcome, so the bound costs no run its place.
- A run landing alone whose own landing gate fails with no failed run is unchanged: it still goes to its merge fixer.
  This change covers the batch gate and its bisection.
- Finalize passes no `--host` to its landing gate.
  When the farm refused, those tier runs ended up on this machine through the gate's own placement, which moves a run here after a failed farm attempt.
  This change leaves that placement alone.
  Keeping a gate call waiting for a farm whose release is still on its way is a change to the gate's farm placement, outside this package.

## Tests

- `TestJudgeBatchGate_VerdictPerResult` gains the `NoFailingRun` row.
- The batch-lead flow test is now `TestLeadBatch_GatesTheChainAndActsOnItsVerdict`, a table over a real landing queue store.
  Its existing row is the earlier probe-and-crash scenario.
  Its new row scripts three gate calls that each fail with only the farm's refusal envelope in the log.
  The row asserts three whole-gate calls on the same chain, the gate mark standing during both reruns, the `no-failing-run` halt, and no outcome on either queue entry.
- `TestLeadDecision_RunLeadsABatchOnlyWhenNothingBarsIt` gains the row in which a standing pre-verify leads because others wait.
- `TestGateHaltKind` asserts that `HaltNoFailingRun` is transient.

The rows raise the package's test count, and its baseline rise is stated with the reason.

## Merge danger

**Door:** two-way
**Blast radius:** landing
