# Run each named .NET test project, and show why a test run failed early

`dotnet test` takes one project, so a `lym gate test` call naming several .NET test projects failed with `MSB1008`.
The failure report did not show that line either, and said only that no failing test or error line was read.

## What changes

- A call naming several .NET test projects runs the test command once per project and reports the results as one run.
  The run stops at the first project that fails, so the later ones stay unrun until that project passes and the call is run again.
- A run that reads no test, no failure and no other output line now lists its log's last error line on a local run too,
  not only on a farm run.
- In a .NET run, a project that fails before its tests run shows its error line even after earlier projects ran theirs.
- A line with a name ending in `error`, such as `ModuleNotFoundError:`, now counts as an error line.
- The .NET hub guide and the C# run trial's outcome say what now holds.

## Design decisions

- The one-target limit is a property of the .NET scope kind (`oneTargetPerInvocation` in `scopeKinds`).
  How other languages pass explicit targets is unchanged.
- `vstestCounter.Unparsed` returns the current invocation's last error line only when that invocation counted no test.

## To check by hand

- The error-line pattern, `errorWord` in `internal/gatecli/failurereport.go`, missed exception names.
  It now matches names ending in `error`, but this is tested only against a sample line, not a real pytest run.
  A line naming an exception that does not end in `Error` still does not match unless it matches another way.
- A `lym gate test` call over two real .NET test projects was not run with this change.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
