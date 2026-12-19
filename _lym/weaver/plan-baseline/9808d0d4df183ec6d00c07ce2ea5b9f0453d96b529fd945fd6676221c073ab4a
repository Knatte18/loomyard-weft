# Card 13 — farm-run-session-flow

**Edit:**
- `lymnet/farmserve#TestRunSession`
- `lymnet/farmserve#outcomeOf`
- `lymnet/farmserve_test#TestServerDialsTheNextCandidateAndFollowsAMovedListener`

**Delete:**
- `lymnet/farmserve/listenersocket_integration_linux_test.go`

**Uses:**
- `lymnet/farmserve#leaseOn`
- `lymnet/farmserve#leaseThrough`
- `lymnet/farmserve#runOn`
- `lymnet/farmserve#waitUntil`
- `lymnet/farmserve#noTree`
- `lymnet/farmserve#scriptRunner`

**After:**
- `7-farm-rig`

**Intent:**
Make `TestRunSession` the one `tier1` run-session flow over a spawned server and its listener socket (D4), folding `lymnet/farmserve/listenersocket_integration_linux_test.go` into it.

- `TestRunSession` keeps its spawned server and its rows (refused trees, a spool that cannot be written, a cancel during the tree wait, the runner's timeout, a cancel of the runner, the nested user namespace refused, a held unpack, a lost client's run).
  It takes `TestSocketWithAFarm`'s subtests as rows through the caller's listener socket, each kept where it reaches a branch no row reaches: a run's output and result coming back, a follow-up run on its lease's slots, a results file reaching the output as chunks, a failing tree, an approval that grows the pool, a farm lost while a lease waits, during the upload and before the run request, an ended context cancelling a queued lease, with its assertions kept, a release mid-run cancelling the run, a socket path past the limit, and a drain.
  Repeated cases merge into one row.
- The helpers those rows call move into `lymnet/farmserve/rig_linux_test.go`, the `_linux` rig card 7 made, with their names: `startedFarm`, `startFarm`, `lose`, `grantedLease`, `ranLease`, `runLease`, `resultsOutput` with its two methods, `runResultsLease`, `holds`, `requireRefusal`, `waitForRelease` and `awaitFile`, plus `askLease = farmkit.AskLease` and `waitState = farmkit.WaitState`.
  `emptyTree` folds into the rig's `noTree`, and `eventually` into its `waitUntil`.
- The rig's `outcomeOf` becomes generic, `func outcomeOf[T any](t *testing.T, returned <-chan T) T`, keeping its `sessionDeadline` wait, a minute as the deleted helper's was; its failure message names no run.
  Its existing callers infer `T` as `leaseEnded` and do not change.
- The moved rows name the test host's machine, `farm-test-machine`, as a literal: its const `testMachine` is declared in `starthost_test.go` of package `farmserve_test`, which package `farmserve` cannot see.
- `TestServerDialsTheNextCandidateAndFollowsAMovedListener` calls `farmkit.WaitState` directly in place of `waitState`, since its file stays in `farmserve_test`.
- The deleted file's tests are `TestSocketWithAFarm` alone, every subtest of which becomes a row above or merges into one.

The flow stays `tier1`, the lowest tier a spawned server runs in.

**ImpactSummary:** Test-only inside `lymnet/farmserve`'s `_linux` `tier1` files: one test file folds into `TestRunSession` and its rig, one rig helper becomes generic and one external test calls the kit directly; no production file or other module changes.
