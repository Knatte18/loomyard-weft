# gate test: a NuGet restore error is a restore failure, not a shortage

A .NET tier run on the farm failed with `error NU1301: Unable to load the service index for source https://api.nuget.org/v3/index.json`, whose detail line carries the socket's "Resource temporarily unavailable".
That text matched the resource-shortage marker, so the gate reran the tier locally as an environment error a rerun clears.
The cause was a restore that lacked a package, which fails the same way on every rerun.

## What changes

- `internal/gatecli/restoreerror.go` (new) recognises the NuGet restore errors a rerun cannot fix in a run's output: `error NU1100` to `error NU1103` (unresolved package, unknown package, missing version, no stable version) and `error NU1301` (unreachable source).
- `failedOnShortage` returns no marker for a run whose output holds one of them.
  Both rerun decisions go through it, so neither the local retry (`retryTier`) nor the farm-to-local rerun (`farmRerunCause`) reruns such a run.
- `runEnd` carries the error code, and `failedRunLabel` names it in the closing line:
  `tier1 (exit 1, a NuGet restore failure, NU1301: ... not a resource shortage, so it was not rerun; way forward: run dotnet restore on this machine with its package sources reachable, then re-run the same command, or pass --host local if the farm still lacks the package)`.
- The package doc's rerun rule says a shortage marker counts only when the output holds no NuGet restore error.

## Design decisions

- Only `error NU...` lines count, so a NuGet warning, such as NU1801 for one unreachable source among several, still leaves the shortage rule as it was.
- A runner crash or memory-guard stop that ran twice keeps its own closing label ahead of the restore label: those say more about the run than a restore line in its log.
- `tierrun.go` and `doc.go` are at their file-length ceilings, so the new matcher lives in its own file and their edits change existing lines only.

## Tests

- `TestRetryTier` gains `NuGetRestoreErrorIsNotAShortage`: an NU1301 log with the shortage words runs once and ends with exit 1. Without the fix, the tier runs twice.
- `TestFarmRerunCause` gains a row: a failing farm attempt with that log stands, with no rerun cause.
- `TestFailedRunLabel` gains a row for the restore-failure closing label.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
