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
  `Language.HeldFiles`, `Language.IsDependencyFile` and `IsHeldMarker` hold the cache layout both ends share:
  a Go module cache's download directory, or a NuGet global packages folder.
- **Farm side (`internal/farmserve`).** A `language` interface owns the toolchain's form, the caches in the RAM root,
  the dependency cache and the run settings; `golang.go` and `dotnet.go` implement it.
  Toolchains sit in one directory per language under `/var/lib`: Go's stays `/var/lib/lymfarm-go`,
  so a farm keeps the Go versions it holds, and .NET SDKs go to `/var/lib/lymfarm-dotnet`.
  The runner's `-go-dir` flag becomes `-toolchain-parent`.
  A .NET run gets `DOTNET_ROOT`, `NUGET_PACKAGES` pointing at the RAM root's global packages folder,
  NuGet's other caches in its temp directory,
  and telemetry, first-run notices, the developer certificate, workload notices and build node reuse turned off.
  A NuGet package version is one trim item.
  A dependency stream installs the files that mark a NuGet package whole after all its other files,
  so a concurrent run never takes half a package for a whole one,
  and it keeps an executable file executable for every user whatever the server's umask.
- **Hub side (`internal/farmlisten`).** `CallerToolchain` reads the hub's Go or .NET toolchain.
  A .NET distribution travels with the one SDK the hub uses.
  `WorktreeDependencies` reads NuGet packages from every `packages.lock.json` and every `obj/project.assets.json`,
  including download dependencies with an exact range, such as a targeting pack.
  The walk skips directories named `.git`, `node_modules`, `bin` or `testdata`, and those it may not read:
  a lock or assets file there names no package, and a project there is not checked for a restore.
  `DependencySource` sends the missing ones from the hub's own global packages folder, so the farm never reaches a feed
  and a private feed needs no credentials there.
  A .NET project with no lock file and no assets file as new as itself keeps the tier on the hub, naming `dotnet restore`.
  A run is stamped with the toolchain that resolves in its own worktree.
  The listener refuses a run whose toolchain differs from the one the farm was provisioned with,
  so that run goes to the hub.
- **Gate (`internal/gatecli`).** `gate.scoper` names the language of the farm runs: `dotnet` gives .NET, any other Go.
  A `vstest` tier may now go to the farm when it asks for no TRX results file and runs at most one invocation.
- **Tied-child marker (`internal/gaterun`).** The environment entry that marks a tier shell's processes is now
  `LYM_GATE_CHILD_<pid>_<token>_<n>=1`, with a random token per gate process.
  This applies to local gate runs too.
  A pid repeats across PID namespaces:
  a farm run's commands process could inherit a gate's marker of its own pid and number,
  and the leftover sweep after its first tier command then killed that process itself.
- **Other robustness fixes.** These address failures and hazards around the farm and its tests:
  - The runner's commands process starts without any run marker the runner inherited,
    since that marker could name the commands process's own pid and the enclosing run's process cap would then kill it.
  - An update's probe that fails to start because its binary is still open for writing is started again,
    up to five starts in all, with doubling waits from 100 ms.
    A child the server forks while it writes the binary holds the file open until that child execs.
    The refusal comes before the binary runs, so it says nothing about whether the update is sound.
  - The test of the runner's read-only view of the disks checks it on a directory the test may write on a disk,
    falling back to `/var/tmp` when the package directory sits in a RAM root.
    The `disk=read-only` assertion is made only when such a directory is found.
  - The update test restarts its listener through the new `farmkit.RestartListener`,
    which retries a bind that fails with the address in use for up to a minute.

## Design decisions

- The language comes from `gate.scoper` rather than a new key,
  since the scoper already says whether the hub is a Go or a .NET repository.
- Go keeps its toolchain path, run environment and dependency source; the seam generalizes the names around them.
- A package the hub's global packages folder lacks keeps the tier run on the hub,
  naming `dotnet restore` as the way forward.
  Nothing runs a restore on the hub's behalf.
  The check for a stale restore compares the assets file with the project file alone.
- Windows-only tests stay local through the existing `gate.tiers.<tier>.farm: false`.
  This change adds no key, and the operator's farm guide now names that one for this use.
- Incremental .NET builds, through a working tree per hub that the farm keeps with its `obj/` and `bin/`, are left out.
  That is a speed step, independent of correctness, and it touches the run directory lifecycle and the tree store.
- The seam is shaped so Python can fit without a redesign.
  A new language adds a `Language` constant and its entry in `farmwire.Languages()` (`internal/farmwire/dependency.go`),
  and one row to each table keyed by `Language`:
  the farm's `languages` map (`internal/farmserve/language.go`: version form, program location, caches, run settings),
  the hub's `hubLanguages` map (`internal/farmlisten/language.go`: toolchain, dependency read and send)
  and `farmwire`'s `cacheLayouts` map (cache file layout).
  It also needs a new scoper in `internal/gateslot` mapped in `gatecli`'s `scoperLanguages`,
  and, for a tier counted other than by `go-json` or `vstest`, a change to the condition in `farmRoute`.
  The test command stays in the tier's config.
- The test kit's listener now provisions the Go on the farm server's PATH by default,
  since a relayed run takes the listener's toolchain.

## To check by hand

- **Robustness fixes beyond the language seam** (from `internal/gaterun/child.go`, `newChildMarker`, on).
  Five fixes are not part of the seam or .NET support: the marker token,
  the commands process started without the inherited run marker (`internal/farmserve`),
  the probe retry on a busy binary (`internal/farmserve/update.go`),
  `writableDiskDir` (`internal/farmserve/namespace_integration_linux_test.go`)
  and `RestartListener` (`internal/testkit/farmkit/farmkit.go`).
  The marker token changes the marker every local gate run sets and sweeps.
  `RestartListener` widens the update test's tolerance for a failed bind,
  and its commit (`0b77d0fa0`) carries no `Loosened-Check` trailer for that.
  Decide whether they belong in this change.
- **A real .NET farm run.** None was made on a real farm machine with a .NET hub.
  Unit tests over temp directories cover parts of the .NET paths, none end to end.
  No test sends NuGet packages from a hub's global packages folder (`DependencySource.Archive` for .NET),
  and none runs `CallerToolchain` for .NET; of its `dotnet` calls only the parsing of `--list-sdks` lines is tested.
  The first real run may surface a missing OS package on the farm, such as ICU, which `gate.farm.packages` supplies.

## Merge danger

**Door:** one-way
**Blast radius:** gate
