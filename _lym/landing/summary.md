# Fix four faults in how gate runs handle .NET projects

`lym gate test` handled a .NET worktree wrongly in four ways, all found by the trial in `docs/research/csharp-farm-trial.md`.

- **Unrestored projects.**
  A call pinned to the farm ran on the calling machine, and exited 0, when a project had neither a lock file nor a current restore result.
  The call now runs `dotnet restore` on each such project before it places the run, which also fetches packages the machine lacks.
  If the restore fails, a pinned call is refused with the restore's error lines.
  Any other call runs on this machine and prints the cause.
- **Workload update check.**
  Every build and tier a gate call starts now gets `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=true`, as farm runs already did.
  The check is the likely cause of an `Internal CLR error` that aborts `dotnet`; that it caused the crash seen in the trial is not shown.
- **Failure report.**
  A run that fails before any test now lists its distinct error lines, the last 12 when there are more.
  It listed only the last one, so three `NU1008` errors in three projects showed as one.
- **NuGet audit on the farm.**
  The .NET row's farm settings now hold `NuGetAudit=false`, since the farm reaches no vulnerability source.
  A project that sets the property itself still wins.

## Design decisions

- Projects are restored one by one, each in its own directory, because a worktree's root need not hold a solution.
  A project that an earlier restore already covered is skipped.
- The restore takes no gate slot and has the same time bound as gathering the dependencies the farm lacks.
- An assets file that records a restore error no longer counts as a current restore result.
- After a successful restore the assets file's modification time is set to now.
  NuGet may leave an unchanged file untouched, and a project file that is only newer would otherwise still read as not restored.
- A machine that keeps the .NET row off itself, in a call not pinned to the farm, still runs the tier locally when the restore fails, as for other dependencies that cannot be sent.
- A project with a lock file is not restored first.
  A package it names that this machine lacks is still refused with the existing way forward.

## Not measured

The effect of `NuGetAudit=false` on restore time is not measured.
`docs/research/csharp-farm-trial.md` holds the times before the change.
The time after it can be taken once the change is deployed to the farm.

## Merge danger

**Door:** two-way
**Blast radius:** gate
