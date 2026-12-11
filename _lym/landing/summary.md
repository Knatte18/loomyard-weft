# Fix four gate farm faults that lose or hang a farm run

This change fixes four faults in the gate farm, each of which threw away a farm run's work or left a run hanging with its slots held.

## A failed checkout no longer deletes the tree store a sibling relies on

A farm grant tells the caller which trees the hub's tree store holds, so the caller sends no pack for them.
`treeStore.discardBroken` removed the whole store after a failed checkout whenever at most one checkout was in progress.
A sibling lease that was granted and told the store held tree T, but had not yet started its checkout, was not counted.
Its checkout then found no base tree and the run ended without a result.

The store now counts granted leases instead of checkouts in progress (`internal/farmserve/treestore.go`):

- `joinLease` replaces `held`: the grant in `connection.answerLease` counts the lease and reads the held trees under the same lock.
- `connection.endLease` replaces `removeRunDir` and calls `leaveLease` for every granted lease that ends, whether it ran, ended or was cancelled.
  A zero run directory is a lease that was never granted, so it neither removes a directory nor leaves the store.
- A failed checkout while another lease is counted removes only the held-tree list and marks the store `broken`.
  The last lease to leave removes the repository, so the next run makes it anew.
  With no other lease counted, the store is removed at once, as before.
- `markHeld` writes the held-tree list with `fsx.AtomicWriteBytes` instead of `os.WriteFile`, so a crash or a full RAM root never leaves a torn list.

## A FIFO at the results path no longer hangs a farm run

`resultsFileChunks` (`internal/farmserve/runsession.go`) opened `tmp/junit.xml` with `os.OpenInRoot` and checked its mode only after the open returned.
The run's own commands own `tmp/`, so a FIFO there blocked the open forever:
`run` never returned, its slots were never freed, and the server's shutdown hung.
It now `Lstat`s the path first and refuses anything but a regular file, links included.
This also makes the package doc's claim that a linked results file sends nothing true; `OpenInRoot` had followed a link that stays inside the run directory.

## A large results file no longer overflows the relay buffer

The listener cancelled a run once more than `farmwire.RunBufferBytes` (8 MiB) of its frames waited for a lagging gate client.
A finished run sends its whole results file, up to `farmwire.MaxResultsFileBytes` (32 MiB), as a burst of base64-encoded chunks,
so a results file over about 6 MiB could cancel a finished run and lose its verdict.

`runRelay` (`internal/farmlisten/relay.go`) now counts results chunks apart from output, under a new `farmwire.ResultsBufferBytes`.
That bound is twice `MaxResultsFileBytes`, which holds a whole file after base64 and JSON framing.
Output keeps its 8 MiB bound, so a client that stalls on output is still cancelled.

## A stalled dependency fetch no longer hangs the gate call and holds the farm lease

After a grant, `gate test` gathers the dependencies the farm lacks with no deadline,
and `fetchFile` used `http.DefaultClient`, which has no timeout.
A registry that stalled kept the gate call hanging and the farm's slots blocked for every other caller.

- `runFarmAttempt` (`internal/gatecli/farmattempt.go`) gathers the run's own language's dependencies and every other language's under one deadline,
  `defaultFarmDependencies` (10 minutes), overridable through the new `testRequest.farmDependencies`.
  An attempt that passes it falls back to running the tier on this machine, for an extra language too, instead of logging a warning and going on without that language.
- `worktreeTree.Dependencies` sets `DependencySource.Client` to `dependencyFetchClient`:
  a clone of `http.DefaultTransport` with `ResponseHeaderTimeout` of 3 minutes and no `Client.Timeout`.
  A whole-request timeout would cut short a large download still arriving, and the deadline already bounds a stall mid-body.
  The 3 minutes allow a caching proxy that holds the headers while it pulls a large file upstream.
- `DependencySource.run` and `runToolchain` (`internal/farmlisten`) set `cmd.WaitDelay` to `toolchainWaitDelay` (5 s).
  Without it, a child such as a `git` that `go mod download` starts keeps the inherited pipes open, and `cmd.Output` outlives the deadline's kill.
  An `exec.ErrWaitDelay` comes only after the program itself succeeded with its output whole, so it counts as success.

## Tests

- `TestTreeStoreIsMadeAnewAfterAFailedCheckoutOnceNoLeaseReliesOnIt` checks that a sibling told of a held tree still checks it out after another lease's checkout fails, and that the store is removed once the last lease ends.
- `resultsFileChunks`'s tests gain one row, a FIFO refused without waiting for a writer, which skips on a platform that makes no FIFO.
  The link row now links to a file inside the run directory instead of outside it, renamed `ALinkIsRefusedEvenToAFileInsideTheRunDirectory`;
  since the `Lstat` refuses every link, a link outside the run directory is no longer tested apart.
- `TestRelayBuffersForALaggingClient` checks that a whole 32 MiB results file is buffered and that output past its bound still cancels the run.
- `TestRunFarmAttemptJudgesOnTheCallersSide` gains rows where gathering stalls past a 1 ms bound, for the run's own language and for another language, and checks both fall back.

## To check by hand

- In `runFarmAttempt`'s loop over other languages' dependencies (`internal/gatecli/farmattempt.go`), confirm that a deadline passing there falls back rather than sending the run on without that language.
  The new test row covers it with a stub tree only.
- In `DependencySource.run` (`internal/farmlisten/dependencies.go`), confirm that a toolchain program whose child holds its pipes returns soon after the deadline's kill.
  No test starts a real `go mod download` or `dotnet nuget locals` with a stalling child.
- Confirm that the fetch client in `worktreeTree.Dependencies` (`internal/gatecli/farmattempt.go`) is what `fetchFile` uses, so a server that sends no headers is cut off after 3 minutes.
  No test stalls a real HTTP server.

## Merge danger

**Door:** two-way
**Blast radius:** farm
