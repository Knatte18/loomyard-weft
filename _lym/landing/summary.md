# gate test: a NuGet restore error is a restore failure, not a shortage

A .NET run on the farm that failed with `error NU1301` (api.nuget.org unreachable) was read as a resource shortage and rerun locally,
because the error's text holds the socket's "Resource temporarily unavailable", one of the shortage markers.
The cause was an offline restore that missed a package, which a rerun cannot fix.

## What changes

- `internal/gatecli/restoreerror.go` (new) looks for NuGet restore errors in a run's output:
  `error NU1100` to `error NU1103` (unresolved package, unknown package, missing version, no stable version)
  and `error NU1301` (unreachable source).
- A run whose output holds one of them is no longer treated as a resource shortage.
  This goes through `failedOnShortage`, so it covers both the local retry and the farm-to-local rerun.
- The closing line of failed runs names the failure and a way forward:
  `tier1 (exit 1, a NuGet restore failure, NU1301: a package source the restore could not reach or a package it lacks, not a resource shortage; way forward: run dotnet restore on this machine with its package sources reachable, then re-run the same command, or pass --host local if the farm still lacks the package)`.
  The `--host local` part appears only for a run on a farm machine.
- The package doc's rerun rule is updated to match.

## Design decisions

- Only the listed codes with an `error` prefix count.
  A NuGet warning such as `warning NU1801` leaves the shortage rule as it was, and so does any other `NU` error code.
- The match is a substring search over the whole output of any tier run, not only a .NET one.
  A failed run whose output merely quotes one of these strings gets no shortage rerun,
  and its closing line calls it a NuGet restore failure with the `dotnet restore` way forward,
  unless a runner-crash or memory-guard label takes precedence.
- Only the shortage rerun is suppressed.
  The runner-crash and memory-guard reruns do not look for a restore error,
  and the closing label of a run that crashed or was memory-stopped twice takes precedence over the restore label.

## Tests

- `TestRetryTier`: an NU1301 output holding the shortage words runs once and ends with exit 1.
- `TestFarmRerunCause`: a failing farm attempt with such output stands, with no rerun cause.
- `TestFailedRunLabel`: the restore-failure label of a farm run and of a run on this machine.

## To check by hand

- The new tests feed constructed results.
  A real .NET run with an unreachable package source, on the farm and on this machine, is worth one check of the closing line.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
