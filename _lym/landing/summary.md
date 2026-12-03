# Farm test over a C# fixture with NuGet packages

The gate farm can run .NET tiers and send a farm the NuGet packages its cache lacks,
but no test had run a real .NET tier on a farm.
This change adds that test, with a C# fixture whose packages come from a committed folder feed,
and records in each farm run's record which dependencies the hub sent.

## What changes

- **Run record (`internal/gateslot`, `internal/gatecli`).**
  `RunRecord` gains `sent_dependencies`: the dependencies, each `<name>@<version>`, that a farm attempt sent
  because the farm's dependency cache lacked them.
  It is empty for a run that sent none and for every local run.
- **Folder feed (`internal/gatecli/testdata/nugetfeed`).** Three small packages:
  `Fixture.Greeting`, which depends on `Fixture.Words`, and `Fixture.Numbers`.
  `Greeting` and `Numbers` each add one C# source file to the consuming project through `contentFiles`,
  so the packages need no compiled assembly. `Words` holds its nuspec alone.
  A README beside them lists them.
- **Test (`TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`, `internal/gatecli`).**
  It copies a fixture into a test hub: a library that references `Fixture.Greeting` and `Fixture.Numbers`,
  and an NUnit test project with two passing tests.
  The fixture's `Directory.Build.props` turns on `packages.lock.json`, and its `nuget.config` names one source, a directory that does not exist.
  A restore from the feed and this machine's global packages folder, into a global packages folder of the test's own, writes the lock files.
  The hub's scoper is `dotnet`, and its tier0 runs `dotnet test` on the test project with the `vstest` counter.
  The test then asserts four things in order:
  - a local run passes both tests;
  - with `fixture.words` removed from the hub's cache, the tier is kept off the farm.
    The gate prints `lacks Fixture.Words@1.0.0; way forward: run \`dotnet restore\` in the worktree`,
    and the run fails here, since its restore can reach no source;
  - after a new restore, the first farm run's record lists all sixteen packages the fixture resolves as sent,
    and the second lists none;
  - both farm runs report the local run's command, run directory and counts.
    The farm's global packages folder holds exactly the packages it was sent.
    Its restore can reach no feed, so it restored from its cache alone.
- **Shared probe (`internal/gatecli/dotnetfixture_integration_test.go`).**
  The SDK, global-packages and test-package probe of the existing .NET fixture test moves into `requireDotnetTestPackages`,
  which both tests call.

## Design decisions

- The farm keeps its tested behaviour for a package the hub's cache lacks:
  the tier runs on the hub, and the gate names the package and `dotnet restore`.
  The test asserts that the call fails with that line.
  It does not change the gate to refuse the call outright.
- The fixture's C# sources live as strings in the test file, not under `testdata/`.
  The C# fixtures guard in `cmd/lym` compiles every `.cs` file under a `testdata/` directory alone,
  and these reference NuGet packages and NUnit.
- The lock files are written by the test's restore, not committed.
  Their framework key follows the installed SDK's major version, which the fixture's target framework also follows.
- The test packages (NUnit, its adapter and `Microsoft.NET.Test.Sdk`, with their closure) come from this machine's global packages folder, read as an offline source.
  They are too large to commit.
  The test skips, as the existing .NET fixture test does, when that folder lacks them.
- The expected set of sent packages is a literal list.
  A restore can fetch a version it only reads while resolving, here `Microsoft.TestPlatform.ObjectModel` 17.12.0,
  into its global packages folder.
  No lock file names it and no run needs it, so the hub's cache is no measure of what the farm should get.
- The test is `tier1` and marked `//lym:only upkeep`, as every test that builds a real .NET project is.
  The hub's listener sends the farm the whole .NET distribution the hub uses (about 600 MB) at connect.
  One run takes about a minute.

## Merge danger

**Door:** two-way
**Blast radius:** gate
