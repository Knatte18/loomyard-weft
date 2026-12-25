# A failed build on the farm reports only its last error

`farm-build-errors-last-only` · Note · bug, gate, farm, dotnet

## What was seen

In the C# farm trial (`docs/research/csharp-farm-trial.md`, fault 5) a landing gate failed on three `NU1008` errors, one per project. The failure report named one for tier0 and another for tier1; the third stood only in the log.

- `tierFailedRun` keeps `lastErrorLine` alone for a farm run that read no test (`internal/gatecli/failurereport.go`).
- On the hub's machine the shared build is a step of its own, whose report keeps its last lines.

The task `dotnet-gate-several-projects` changes the same function, so that a tier that fails before any test shows its error line on every machine.

## Idea

List the distinct error lines of such a run up to a cap, not the last one.
