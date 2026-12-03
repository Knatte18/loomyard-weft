# Farm: one language seam, with Go and .NET as its implementations

The gate farm ran Go tiers only.
Its transport was already language-neutral, but four parts were Go-only:
the toolchain it provisions, its caches and their trim, the module source read from `go.sum`, and the runner's environment.
This change puts those four parts behind one language seam, with Go and .NET as its implementations,
so a .NET hub with NuGet packages can send tier runs to a farm.

## What changes

- **Protocol (`internal/farmwire`).** `ProtocolVersion` is 7.
  A `Language` (`go`, `dotnet`) and a `Toolchain` (language and version) replace the Go version in `Provision` and `RunRequest`.
  A `Dependency` (name, version, metadata-only) replaces the Go `Module` in the lease request and grant,
  and the lease request names its language.
  The toolchain frames keep their wire values under new names.
  `Hello` keeps its frozen `go_versions` field and appends `toolchains`.
  `Language.HeldFiles`, `IsDependencyFile` and `IsHeldMarker` hold the cache layout both ends share:
  a Go module cache's download directory, or a NuGet global packages folder.
- **Farm side (`internal/farmserve`).** A `language` interface owns the toolchain's form, the caches in the RAM root,
  the dependency cache and the run settings; `golang.go` and `dotnet.go` implement it.
  Toolchains sit in one directory per language under `/var/lib`: Go's stays `/var/lib/lymfarm-go`, so a farm keeps the Go versions it holds,
  and .NET SDKs go to `/var/lib/lymfarm-dotnet`.
  A .NET run gets `DOTNET_ROOT`, `NUGET_PACKAGES` pointing at the RAM root's global packages folder, NuGet's other caches in its temp directory,
  and telemetry, first-run, certificate, workload notices and build node reuse turned off.
  A NuGet package version is one trim item.
  A dependency stream installs the files that mark a NuGet package whole after all its other files,
  so a concurrent run never takes half a package for a whole one,
  and it keeps an executable file executable for every user whatever the server's umask.
- **Hub side (`internal/farmlisten`).** `CallerToolchain` reads the hub's Go or .NET toolchain.
  A .NET distribution travels with the one SDK the hub uses.
  `WorktreeDependencies` reads NuGet packages from every `packages.lock.json` and every `obj/project.assets.json`.
  Download dependencies with an exact range, such as a targeting pack, are read too.
  `DependencySource` sends the missing ones from the hub's own global packages folder, so the farm never reaches a feed.
  A private feed therefore needs no credentials on the farm.
- **Gate (`internal/gatecli`).** `gate.scoper` names the language of the farm runs: `dotnet` gives .NET, any other Go.
  A `vstest` tier may now go to the farm when it asks for no TRX results file.
- **Tied-child marker (`internal/gaterun`).** The environment entry that marks a tier shell's processes is now
  `LYM_GATE_CHILD_<pid>_<token>_<n>=1`, with a random token per gate process.
  A pid repeats across PID namespaces.
  A farm run's commands process could inherit a gate's marker of its own pid and number,
  and the leftover sweep after its first tier command then killed that process itself.
- **Farm robustness (`internal/farmserve`).** The farm's own tests failed now and then on three races, fixed here:
  - The runner's commands process starts without the run marker the runner inherited,
    since that marker could name the commands process's own pid and the enclosing run's process cap would then kill it.
  - An update's probe that fails to start because its binary is still open for writing is started again,
    up to five times with doubling waits from 100 ms.
    A child the server forks while it writes the binary holds the file open until that child execs.
  - The runner's read-only view of the disks is checked on a directory the test may write on a disk,
    falling back to `/var/tmp` when the package directory sits in a RAM root.

## Design decisions

- The language comes from `gate.scoper` rather than a new key, since the scoper already says whether the hub is a Go or a .NET repository.
- Go keeps its toolchain path, environment and dependency handling unchanged; only the names around them changed.
- A package the hub's global packages folder lacks keeps the tier run on the hub, naming `dotnet restore` as the way forward.
  Nothing runs a restore on the hub's behalf.
- The tier marker that keeps Windows-only tests local already exists as `gate.tiers.<tier>.farm: false`.
  This change adds no new key for it, and the operator's farm guide now names it for that use.
- The farm keeping one working tree per hub with its `obj/` and `bin/`, for incremental .NET builds, is left out.
  It is a speed step, independent of correctness, filed for a later change.
- Python fits the seam without a redesign: a third `language` implementation and a `Language` constant,
  with an interpreter version, a package cache, a lock file reader and the tier's own test command.
- The test kit's listener now provisions the Go on the farm server's PATH by default, since a relayed run takes the listener's toolchain.
- A probe start refused for a busy binary is retried rather than failed, because that refusal comes before the binary runs
  and says nothing about whether the update is sound.

## Not verified here

No run on a real farm machine with a .NET hub was made.
The .NET paths are covered by unit tests over temp directories, but not end to end.
The first real run may surface a missing OS package on the farm, such as ICU, which `gate.farm.packages` supplies.

## Merge danger

**Door:** two-way
**Blast radius:** farm
