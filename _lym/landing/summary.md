# Run testtiming -redundancy under a memory cap

`testtiming -redundancy` once grew its own process to 6.8 GB, filled swap and hung the machine.
The memory cap covered only each test binary it ran alone, never the measuring process.
The measurement now runs as `testtiming` started again under an 8 GiB cap.
The capped process takes the machine-wide one-run-at-a-time lock and writes the report.

What the cap holds depends on the host:

- Where the user's systemd manager can cap a scope, the whole process tree runs under one cap with no swap.
  Each test run alone keeps its own lower limit, outside this cap where it is a scope.
- On a Linux host that cannot, a headless one included, the cap limits each process's data segment alone.
  No tree-wide cap is built for such a host: it gets the same kind of limit the test binaries already get.
- On Windows the cap is the memory limit of a job object.

Where the measurement runs in a scope, a kill is reported as follows:

- If the capped process is killed, the run fails and says that no report was written.
- If another process in its tree is killed at the scope's limit, the run fails and says not to trust a written report.

On the other hosts the cap fails an allocation inside a process instead of killing it.
A measuring process that runs out of memory there fails the run with its exit status,
and the message names no cap and says nothing about the report.

On every host, a timing `go test` ended by a signal now fails the run, since its timings are partial.

SIGINT, SIGTERM and SIGHUP are forwarded to the capped process, and an ignored signal stays ignored.
On Linux the capped process is also killed when the outer one dies.

`internal/proc` gains `RunMemoryCappedVia`, which caps a command started through the caller's own start function
and also reports a kill anywhere in its tree. `RunMemoryCapped` now calls it.

## Check by hand

- Peak RSS of a `loomcli` redundancy run is unmeasured, both before and after this change.
  To measure it, run this at the merge base and again with the change:
  `/usr/bin/time -v go run ./cmd/testtiming -redundancy -pkg ./internal/loomcli`,
  and read "Maximum resident set size".
  The figure is the peak of the largest single process, not of the tree.
  The run rewrites the report at its default `-out` path.
  At the merge base the measuring process has no cap, so run it on a machine you can afford to have hang.
- Confirm the weaker bound is acceptable on a Linux host that cannot cap a scope
  (`runRedundancyCapped` in `cmd/testtiming/redundancy.go`):
  the 8 GiB limit is per process, so it bounds neither the measurement's process tree nor its swap use and kills nothing.

## Merge danger

**Door:** two-way
**Blast radius:** testtiming
