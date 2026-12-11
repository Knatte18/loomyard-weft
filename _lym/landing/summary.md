# Fix four gate farm faults that lose runs or hold the farm's slots

Four faults in the gate farm, each of which cost a finished or granted farm run, or held the farm's slots with no end.

## A failed checkout no longer deletes a tree store a sibling lease relies on

A farm grant tells the caller which trees the hub's tree store holds, so the caller sends no pack for one of them.
When a checkout failed, `treeStore.discardBroken` removed the whole store if it was the only checkout in progress.
That count left out leases already granted and told of held trees.
A sibling lease still sending its tree then arrived with no pack, its checkout failed and its run ended with no result.

The store now counts every granted lease from its grant to its end (`joinLease` when the grant is answered, `leaveLease` when the connection ends the lease).
A failed checkout while another lease relies on the store empties only the list of held trees and marks the store broken;
the last lease to end removes it, so the next run makes it anew.
With no other lease, a failed checkout removes the store at once, as before.
The list of held trees is now replaced whole through a temporary file and rename, so a crash or a full RAM root never leaves it torn.

## A FIFO at the results path no longer hangs a farm run

`resultsFileChunks` opened the run's `tmp/junit.xml` with a blocking `os.OpenInRoot` and checked the file's mode only after the open returned.
The run's commands own `tmp/`, so a FIFO left there blocked the open forever once the runner had ended.
The run never returned, its slots were never freed and the server's shutdown hung.
It now `Lstat`s the file first and refuses anything but a regular file before opening it.
That also refuses a link that stays inside the run directory, which `OpenInRoot` followed though the package doc says a linked results file sends nothing.

## A large results file no longer overflows the relay buffer

The listener cancelled a run once more than `farmwire.RunBufferBytes` (8 MiB) of its frames waited for a lagging gate client.
Results chunks counted against that bound, and their base64 JSON bodies fit only about 6 MiB of results.
So a finished run's verdict was lost whenever a results file of several MiB arrived faster than the client took it.
Results chunks now have a bound of their own, `farmwire.ResultsBufferBytes`, twice `MaxResultsFileBytes`, which holds a whole encoded results file.
Output keeps its 8 MiB bound.

## A stalled dependency fetch no longer hangs the gate call while its lease blocks the farm

After a grant, `runFarmAttempt` gathered the dependencies the farm lacks under the call's own context, which only a terminating signal ends.
A registry that stalled mid-body, or a stuck `go mod download`, hung the call while the lease held the farm's slots.
The gathering now runs under a deadline of its own, `testRequest.farmDependencies`, ten minutes by default.
An attempt that passes it falls back to the local run with a line naming the bound, and the lease is released.

## Design decisions

- The tree store counts granted leases rather than having a checkout that misses its base tree ask the caller for the pack.
  Asking would need a new frame and a protocol version bump; counting leases is local to the farm server.
- The tree store's `held` reader had no production caller left once the grant reads the list through `joinLease`, so it moved into the tree store test.
- Results chunks get a separate, bounded buffer instead of no bound at all, so a client that never reads still cannot make the listener hold unbounded memory.
- The dependency step's deadline is on its context, not an HTTP client timeout.
  The context deadline already cancels a stalled body read and the toolchain programs.
  A per-request `http.Client.Timeout` would also cut short a large download that is still progressing.
  `DependencySource.Client` is left as it is.
- A zero `farmDependencies` takes the default, so request literals that do not set it keep a bounded step.

## Tests

- `TestTreeStoreIsMadeAnewAfterAFailedCheckoutOnceNoLeaseReliesOnIt` (tier 1): two leases told of a held tree; one fails with a broken pack, the sibling then checks the tree out with no pack, and the store is removed once both leases end.
- `TestResultsFileChunks` (tier 0): a FIFO at the results path is refused without waiting for a writer, and the link row now links to a file inside the run directory.
  The FIFO is made by a small helper, `makeFIFO`, which reports `errors.ErrUnsupported` on platforms without FIFOs so the row skips there.
- `TestRelayBuffersForALaggingClient` (tier 0): a whole results file of `MaxResultsFileBytes` is buffered for a client that takes nothing, and output past `RunBufferBytes` still cancels the run.
- `TestRunFarmAttemptJudgesOnTheCallersSide` (tier 0): a new row whose dependency gathering stalls until its context ends falls back once the bound passes.

## Merge danger

**Door:** two-way
**Blast radius:** farm
