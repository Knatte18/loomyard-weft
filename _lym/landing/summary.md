# Turn the dotnet SDK's workload update check off in farm and fixture runs

`dotnet` has aborted with `Internal CLR error. (0x80131506)` in the .NET fixture tests, most often in farm runs.
`docs/research/dotnet-clr-crash-cause.md` found the SDK's background workload update check
(`WorkloadManifestUpdater.BackgroundUpdateAdvertisingManifestsAsync`) running in every crash that left a report.
A farm run gets a fresh home, so the SDK runs that check on every command,
and the run's loopback-only network makes every NuGet lookup in it throw.

The farm's .NET row in `internal/langtable/languages.yaml` already set `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=1`.
The SDK reads that switch with `bool.TryParse` (`BackgroundUpdatesAreDisabled` in the SDK's `WorkloadManifestUpdater.cs`, `release/10.0.1xx`),
which rejects `1`, so the check stayed on.

## Changes

- The farm's .NET row sets `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=true`, with a comment on why `1` does not work.
  `TestRunSettings` in `internal/farmserve` now requires that entry in a .NET run's settings;
  it fails on the old row.
- The local .NET fixture tests hand `dotnet` the same entry:
  `dotnetEnv` in `internal/gatecli`'s fixture test, which builds the environment of the gate run,
  and `runDotnet` in `cmd/lym`'s C# fixture compile.
- The study's preamble and index entry are now `acted-on` and name this change.

## Design decisions

- The switch is set in the language table row, not in `dotnetSDKToolchain.settings` in `internal/farmserve/dotnet.go`.
  The row already carried it and owns every fixed .NET run setting;
  a second entry in Go code would duplicate it, and correcting the row's value is the whole fix.
- The study's body says nothing in the repository set the switch.
  That was wrong, since the row held the ignored value;
  the body stays as written, and the preamble's outcome records the correction.
- The fix removes the only lead the crash reports gave.
  Whether it ends the crashes shows only over later farm runs;
  the two crashes outside the farm left no report, so whether the check explains them stays unknown.

## Merge danger

**Door:** two-way
**Blast radius:** farm
