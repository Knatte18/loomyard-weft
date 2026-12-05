# Farm run homes hold .NET's shared-memory folder; dotnet errors fail

A farm run of tier1 skipped `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`.
Its `dotnet nuget locals` probe exited 1 while it created NuGet's `NuGet-Migrations` mutex:
`mkdirat` of `$HOME/.dotnet/corefx/Runtime/SharedMemory/.dotnet/shm/session0` returned `ENOENT`.
The probe treated every dotnet error as a missing SDK and skipped the test, so the run reported no failure.

## Cause

A .NET runtime on Linux keeps a user-scoped named mutex's files under `XDG_RUNTIME_DIR`.
When that variable is unset, it uses `$HOME/.dotnet/corefx/Runtime/SharedMemory/.dotnet/shm` instead.
A farm run unsets `XDG_RUNTIME_DIR`, and its home starts empty, so each `dotnet` process creates the `shm` directory itself.
In the runtime's code, `shm` is created before the creation lock is taken.
When a create fails after the directory is made, its cleanup removes the directory, even if another process has already opened it.
That other process's `mkdirat` of `session0` then fails with `ENOENT`.
In the failing run, the gate package's three .NET tests started `dotnet` at the same moment in one fresh home, and one lost.

## Changes

- The farm's toolchain kinds (`serverToolchain` in `internal/farmserve/language.go`) now also name the directories their program needs in a run's home.
  The .NET SDK kind names the runtime's shared-memory directory; the Go kind names none.
- A new or emptied run directory creates those directories for every served language, mode 0700, before the run's commands start.
  Every language's directories go into every run's home, because a run of one language may start another language's program.
  The failing tier was a Go run that started `dotnet`.
- `requireDotnetTestPackages` in the gate package's .NET fixture tests now skips only when `dotnet` is missing from PATH, and its callers check that.
  A `dotnet --version` that fails, a failed `nuget locals` and a failed restore of the test packages now fail the test.
  The doc comments of the tests that use it now say the same.

## Design decisions

- The directory is created ahead of the runtime instead of setting `XDG_RUNTIME_DIR` for a run.
  The farm unsets `XDG_RUNTIME_DIR` on purpose, because it is one of the variables that reach a user session bus, which no farm run gets.
- The path is the runtime's own layout, kept as one constant in `internal/farmserve/dotnet.go` with a note that a newer runtime may move it.
- A machine with a `dotnet` host but no SDK, or without the test packages, now fails the .NET fixture tests instead of skipping them.
  That follows the rule that a skip covers only a missing program.

## Tests

`TestRunDirectory_HomeHoldsTheDotnetSharedMemoryDirectory` in `internal/farmserve/ramroot_test.go` checks that a new run directory's home holds the shared-memory directory with mode 0700.
It checks the same for an emptied run directory whose home had lost it.
It fails on the code before this change.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
