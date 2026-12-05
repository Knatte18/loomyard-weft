# farmserve: create dotnet's shared-memory dir; skip only a missing dotnet

On the farm, `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` skipped when `dotnet` ran and failed, so the run reported no failure.
`dotnet nuget locals` exited 1 with `ENOENT` from `mkdirat` on the runtime's shared-memory directory under the run's home.
The likely cause is a race: two runtimes that start at once in a fresh home both try to create that directory,
and one's cleanup of a failed create can remove the directory the other has opened.
The race is the diagnosis the new doc comments state; no measurement confirms it.

## What changes

- A run's home now holds `.dotnet/corefx/Runtime/SharedMemory/.dotnet/shm`, mode 0700, from the moment the run directory is made or emptied.
  The runtime then finds the directory and does not create it.
- `serverToolchain` gains `homeDirs()`: the directories, by slash path under a run's home, that the kind's program needs before it starts.
  The .NET toolchain returns the shared-memory directory and the Go toolchain returns none.
- `makeWorkDirs` creates the directories of every served language, whatever the run's own language, since a run of one language may start another's program.
- Two helpers no longer skip when `dotnet` runs and errors, and fail the test instead:
  - `dotnetTargetFramework` in `cmd/lym` fails on a `dotnet --version` error.
  - `requireDotnetTestPackages` in `internal/gatecli` fails on an error from `dotnet --version`, `dotnet nuget locals` or the probe restore.
  
  Their doc comments say so, and so does the doc comment of `TestGateRedFirst_Dotnet`, whose code the change leaves as it was.

## Design decisions

- The directory is created in the farm's code, not set through an environment variable such as `XDG_RUNTIME_DIR`.
  The path is the runtime's own layout, so a newer runtime may move it. `dotnetSharedMemoryDir` says so beside its value.
- The fix is in every run's home rather than the .NET runs' alone, for the reason above.

## Tests

- `TestRunDirectory_HomeHoldsTheDotnetSharedMemoryDirectory` covers a new run and an emptied run: the directory is present with mode 0700.
- `checkCleanedUp` in the farm's run-session integration test now expects the home to hold exactly the toolchains' directories and no file.

## To check by hand

- The farm run was not repeated, and no measurement shows the fix removes the failure.
  Run `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` on the farm to confirm it no longer skips.
- `dotnetTargetFramework` in `cmd/lym/csharpfixtures_integration_test.go`:
  an earlier version skipped when `dotnet --version` errored.
  It now fails the test; check that no other path in that file or in `TestGateRedFirst_Dotnet` still skips on a `dotnet` that runs and errors.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
