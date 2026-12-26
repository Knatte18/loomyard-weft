# Fix four faults in how gate runs handle .NET projects

`lym gate test` handled a .NET worktree wrongly in four ways, all found by the trial in `docs/research/csharp-farm-trial.md`.

- **Unrestored projects.**
  A call pinned to the farm ran on the calling machine, and exited 0, when a project had neither a lock file nor a current restore result.
  A run that may go to the farm now first runs `dotnet restore` on each such project, which also fetches packages the machine lacks.
  If the restore fails, a call that never falls back to the calling machine is refused with the restore's error lines:
  a call with `--host farm` or under `beam.gate_host: farm`, such a `--gate finalize` call,
  and a run of a language this machine is kept off.
  Any other call runs on this machine and prints the cause.
- **Workload update check.**
  Every build and tier a gate call starts now gets `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=true`, as farm runs already did.
  The check is the likely cause of an `Internal CLR error` that aborts `dotnet`; that it caused the crash seen in the trial is not shown.
- **Failure report.**
  A run that fails before any test now lists its distinct error lines, the last 12 when there are more.
  It listed only the last one, so three `NU1008` errors in three projects did not all show.
- **NuGet audit on the farm.**
  The .NET row's farm settings now hold `NuGetAudit=false`, since the farm reaches no vulnerability source.
  A project that sets the property itself still wins.

## Design decisions

- A call that never falls back to the calling machine is also refused when a lock or assets file, or a Go `go.sum`, cannot be read.
  A request over the farm's size cap still runs on the calling machine.
- Projects are restored one by one, each in its own directory.
  A project that an earlier restore in the same pass already covered is skipped.
- The restore takes no gate slot and has the same time bound as gathering the dependencies the farm lacks.
- An assets file that records a restore error no longer counts as a current restore result.
- After a successful restore, an assets file older than the project file gets the project file's modification time.
  NuGet may leave an unchanged file untouched, and a project file that is only newer would otherwise still read as not restored.
  A project file edited during the restore gets no such stamp of its new time.
- A failed restore is not run again for the later tiers of the same call.
- A project with a lock file is not restored first.
  A package it names that this machine lacks is still refused with the existing way forward.

## To check by hand

- A restore that writes its result outside the project's own `obj` directory, as under `UseArtifactsOutput`,
  counts as failed unless it leaves a `packages.lock.json` beside the project (`lymnet/farmcaller/nugetrestore.go`).
  The refusal says to set `RestorePackagesWithLockFile`, or to keep `obj` beside the project.
  No test covers this; check that either way lets the call through.
- No test runs a failed restore for a language this machine is kept off.
  Check that such a call is refused and does not run here (`placeUnsendable` in `internal/gatecli/farmchoice.go`).
- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` in `internal/gatecli` is changed and was not run.
  It needs `dotnet`; run `LYM_TEST_TIER=1 go test ./internal/gatecli -run '^TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks$'`.

## Not measured

The effect of `NuGetAudit=false` on restore time is not measured.
`docs/research/csharp-farm-trial.md` holds the times before the change.
The time after it can be taken once the change is deployed to the farm.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
