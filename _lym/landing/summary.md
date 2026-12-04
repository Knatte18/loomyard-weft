# Farm runs get the toolchains of other languages a hub's tests need

Ten Go tests of this repository need `dotnet` on PATH: the .NET fixture tests in `internal/gatecli` and `cmd/lym`.
They ran on a local machine with the .NET SDK, but on the farm they skipped with "dotnet is not on PATH", because a Go hub's farm run got only the Go toolchain.
Putting the SDK on PATH alone would not have been enough:
each of those tests then restores `Microsoft.NET.Test.Sdk`, `NUnit` and `NUnit3TestAdapter` from the NuGet global packages folder,
and a Go hub's farm run sent Go modules only, so the tests would have skipped again for the missing packages.

## What changes

- **`gate.farm.toolchains`** is a new key: the languages besides the hub's own whose toolchains a farm run needs on PATH.
  It defaults to `[]`.
  A Go hub whose tests run `dotnet` sets it to `[dotnet]`.
- **Provisioning.** The farm listener resolves this machine's toolchain of each named language in the prime,
  as it already did for the hub's own language, `dotnet --version` for .NET.
  Its `Provision` names them as `ExtraToolchains`.
  The distribution of each one the farm's Hello lacks follows the hub language's, each ended by its own `FrameToolchainEnd`.
  The farm server spools those streams in turn and keeps each in its language's toolchain directory.
  It also installs the system libraries each extra language's runtime loads, which for .NET are `libunwind8` and `libicu-dev`.
- **Runs.** Every run the listener relays names the extra toolchains.
  The runner puts each one's program directory on PATH after the hub language's toolchain.
  It adds that language's run settings and GOFLAGS to the final override set.
  For .NET those include `DOTNET_ROOT` and `NUGET_PACKAGES` pointing at the farm's shared NuGet folder.
  A run whose extra toolchain the farm lacks is refused before anything runs, as one whose own toolchain it lacks already was.
- **Dependencies.** `farmwire.Dependency` gains a `Language`; empty still means the run's own language.
  A lease request also carries the dependencies the worktree's lock files name in each extra language, marked with that language.
  The farm looks each dependency up in its own language's cache.
  The run request's `ExtraDependencies` names one stream per extra language, which follows the run language's stream before the tree.
  An extra language's dependencies that this machine cannot read or send are left out with a warning.
  The run then goes ahead, and the tests needing them skip on the farm as they would on a machine without them.
  A missing package of the hub's own language still refuses the run as before.
- **`internal/gatecli/dotnettestpackages/packages.lock.json`** names the three test packages and every package a restore of them reads,
  so a farm run sends them from this machine's global packages folder.
  Its README says which test constant it mirrors.
- `ProtocolVersion` goes from 8 to 9, since `Provision`, `RunRequest` and `Dependency` change shape.

`docs/gate-farm.md` and the package docs of `farmwire`, `farmserve` and `farmlisten` describe the new parts.

## Design decisions

- The lock file sits in `internal/gatecli/dotnettestpackages/`, not under `internal/gatecli/testdata` as first planned.
  The worktree's walk for lock files skips every `testdata` directory, since fixtures there are never restored.
  A file under `testdata` would never be read.
- A lock file maps each package id to one version per framework.
  `Microsoft.TestPlatform.ObjectModel` is needed at 17.14.1, which wins, and at 17.12.0, the lowest version `Microsoft.Testing.Extensions.VSTestBridge` admits, which a restore reads while it resolves.
  The lower version sits under a second framework key, `net8.0-lower-bounds`, which the README explains.
- Failures of an extra language's toolchain or dependencies never refuse a farm run.
  They are what the extra toolchains add, and a run without them is what the hub ran before this change.
- The hub's own config is not part of this change.
  The hub turns the feature on with `lym config gate --set farm.toolchains=[dotnet]` from the prime.
  The farm listener reads the key when it starts.
- The farm's dotnet fixture tests in `internal/gatecli` start a test farm of their own.
  That test farm still fails to install `libicu-dev` when the apt lock is denied, which is a separate fix,
  so some of those tests may still fail or skip on the farm for that cause.

## Verification

New and extended table tests cover the new behaviour:

- `TestProvisionSendsEachToolchainDistributionTheFarmLacks` in `internal/farmlisten`:
  which distributions follow a provision, by what the farm's Hello holds, and the end frames sent.
- `TestMissingDependencies` in `internal/farmserve`: a dependency that names its language is looked up in that language's cache.
- `TestProvisionPackages` in `internal/farmserve`: a Go caller with an extra .NET toolchain gets the .NET runtime's libraries.
- `TestSplitMissingDependencies` in `internal/gatecli`: missing dependencies are split into the run's own and one group per other language.
- `TestLoadConfig` in `internal/gateslot`: `farm.toolchains` loads.

No whole farm run of the tiers that hold the ten tests was made for this change.
Such a run uses the installed `lym` and its farm listener, which do not hold this change, so it would show the skips of the base.
The proof that the ten tests run on the farm comes once the hub runs a build with this change and sets `farm.toolchains` to `[dotnet]`.

## Merge danger

**Door:** two-way
**Blast radius:** farm
