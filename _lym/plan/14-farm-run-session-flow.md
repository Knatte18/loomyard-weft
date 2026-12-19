# Card 14 — farm-run-session-flow

**Edit:**
- `lymnet/farmserve#TestRunSession`
- `lymnet/farmserve_test#waitState`

**Delete:**
- `lymnet/farmserve_test#askLease`
- `lymnet/farmserve_test#outcomeOf`
- `lymnet/farmserve_test#requireRefusal`
- `lymnet/farmserve_test#startedFarm`
- `lymnet/farmserve_test#startFarm`
- `lymnet/farmserve_test#lose`
- `lymnet/farmserve_test#grantedLease`
- `lymnet/farmserve_test#ranLease`
- `lymnet/farmserve_test#runLease`
- `lymnet/farmserve_test#emptyTree`
- `lymnet/farmserve_test#resultsOutput`
- `lymnet/farmserve_test#resultsOutput.Write`
- `lymnet/farmserve_test#resultsOutput.ReceiveResults`
- `lymnet/farmserve_test#runResultsLease`
- `lymnet/farmserve_test#eventually`
- `lymnet/farmserve_test#awaitFile`
- `lymnet/farmserve_test#holds`
- `lymnet/farmserve_test#waitForRelease`
- `lymnet/farmserve_test#TestSocketWithAFarm`

**Uses:**
- `lymnet/farmserve#leaseOn`
- `lymnet/farmserve#leaseThrough`
- `lymnet/farmserve#runOn`
- `lymnet/farmserve#waitUntil`
- `lymnet/farmserve#scriptRunner`

**After:**
- `8-farm-rig`

**Intent:**
Make `TestRunSession` the one `tier1` run-session flow over a spawned server and its listener socket (D4), folding `lymnet/farmserve/listenersocket_integration_linux_test.go` into it.

- `TestRunSession` keeps its spawned server and its rows (refused trees, a spool that cannot be written, a cancel during the tree wait, the runner's timeout, a cancel of the runner, the nested user namespace refused, a held unpack, a lost client's run).
  It takes `TestSocketWithAFarm`'s subtests as rows through the caller's listener socket, each kept where it reaches a branch no row reaches: a run's output and result coming back, a follow-up run on its lease's slots, a results file reaching the output as chunks, a failing tree, an approval that grows the pool, a farm lost while a lease waits, during the upload and before the run request, a release mid-run cancelling the run, a socket path past the limit, and a drain.
  Repeated cases merge into one row.
- The deleted file's helpers that rows still need move into `lymnet/farmserve/rig_linux_test.go`, the `_linux` rig card 8 made, renamed only where package `farmserve` already declares the name: its generic `outcomeOf` folds into the rig's `outcomeOf`, and `eventually` and `awaitFile` fold into the rig's `waitUntil`.
  `waitState` moves into `listenerdial_linux_test.go`, its one user once the file is gone; that file stays in `farmserve_test`, since it also calls `probe_integration_linux_test.go`'s `farmExit`, and `TestServerDialsTheNextCandidateAndFollowsAMovedListener` does not change.
  Every other helper of the deleted file goes with it.
- The deleted file's tests are `TestSocketWithAFarm` alone, every subtest of which becomes a row above or merges into one.

The flow stays `tier1`, the lowest tier a spawned server runs in.

**ImpactSummary:** Test-only inside `lymnet/farmserve`'s `_linux` `tier1` files: one test file folds into `TestRunSession` and one helper moves to its last user; no production file or other module changes.
