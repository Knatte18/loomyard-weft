# Farm test over C# NuGet packages; refuse a package the hub lacks

Adds an integration test that runs a vstest tier of a C# fixture with NuGet references on a test farm
and compares it with a run on this machine.
It also changes what `lym gate test` does when the farm needs a NuGet package that the hub lacks,
and records which dependencies a farm run sent.

## Behaviour changes

- A NuGet package that the farm needs and the hub's global packages folder lacks now refuses the call.
  Before, the tier fell back to local slots.
  The refusal names the package and `dotnet restore` as the way forward.
  It also names `--host local` for a package that a restore does not fetch,
  such as one only a deleted project's `obj` directory still names.
  A refused call runs the tier on neither machine and writes no run record.
- A run record gains `sent_dependencies`, the `<name>@<version>` of each dependency a farm attempt sent.
  It is set only once the dependency archive has been written to the farm.

## Design notes

- `farmlisten.ErrPackagesLacking` marks the NuGet case, and `runFarmAttempt` matches it with `errors.Is`.
  Other failures to send the run to the farm still fall back to local slots,
  including a Go module that can be neither found nor downloaded.
  A .NET project with no lock file and no restore result as new as its project file also stays local.
- The fixture's own packages come from a folder feed committed under `internal/gatecli/testdata/nugetfeed`:
  `Fixture.Greeting`, its dependency `Fixture.Words`, and `Fixture.Numbers`.
  The test packages, such as NUnit, come from the machine's global packages folder, so the test needs no network.
  The test restores into a temporary `NUGET_PACKAGES` folder.
- The test asserts that:
  - a package missing from that folder refuses the call;
  - the first farm run sends the expected package list and the second sends nothing;
  - both farm runs match the local run's results;
  - the farm's package folder holds only what was sent, with `nuget.config` naming an absent source.
- The test removes the `obj` directories before the farm runs, so the lock files alone name what is sent.
- The probe for the SDK and test packages moves into `requireDotnetTestPackages`,
  which the existing .NET fixture shares with the new test.

## To check by hand

- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` is marked `//lym:only upkeep`
  and skips on a machine without a .NET SDK or the test packages.
  Run it at the `upkeep` key on a machine that has both, and confirm that it passes rather than skips.

## Merge danger

**Door:** two-way
**Blast radius:** farm
