# Farm runs get the other-language toolchains a hub's tests need

Ten Go tests of this repository need `dotnet` on PATH: .NET fixture tests in `internal/gatecli` and `cmd/lym`.
They run on a local machine with the .NET SDK, but on the farm they skip with "dotnet is not on PATH",
because a Go hub's farm run gets only the Go toolchain.
Putting the SDK on PATH alone is not enough:
the .NET fixture tests of `internal/gatecli` also restore NuGet test packages from the global packages folder,
and a Go hub's farm run sends Go modules only.

## What changes

- **`gate.farm.toolchains`** is a new key: the languages besides the hub's own whose toolchains a farm run needs on PATH.
  It defaults to `[]`, and a language listed twice is refused.
  A Go hub whose tests run `dotnet` sets it to `[dotnet]`.
- **Provisioning.** The farm listener resolves this machine's toolchain of each named language in the prime,
  and `farmwire.Provision` names them as `ExtraToolchains`.
  The distribution of each one the farm's Hello lacks follows the hub language's, each ended by its own `FrameToolchainEnd`.
  The farm server keeps each in its language's toolchain directory,
  and installs the system libraries that language's runtime loads, which for .NET are `libunwind8` and `libicu-dev`.
- **Runs.** Every run the listener relays names the extra toolchains.
  The runner puts each one's program directory on PATH after the hub language's toolchain,
  and adds that language's run settings and GOFLAGS to the final override set.
  A run whose extra toolchain the farm lacks is refused before anything runs.
- **Dependencies.** `farmwire.Dependency` gains a `Language`, where empty means the run's own.
  A lease request also carries the dependencies the worktree's lock files name in each extra language,
  and the farm looks each one up in its own language's cache.
  `RunRequest.ExtraDependencies` names one stream per extra language with missing dependencies,
  and those streams follow the run language's stream, ahead of the tree.
- **`internal/gatecli/dotnettestpackages/packages.lock.json`** names the test packages
  the .NET fixture tests of `internal/gatecli` restore, with every package a restore of them reads,
  so a farm run sends them from this machine's global packages folder.
- `ProtocolVersion` goes from 8 to 9.

`docs/gate-farm.md`, `docs/overview.md` and the package docs of `farmwire`, `farmserve` and `farmlisten`
describe the new parts.

## Design decisions

- The lock file sits outside `testdata`, because the walk for lock files skips every `testdata` directory.
- A lock file maps each package id to one version per framework key.
  A restore needs `Microsoft.TestPlatform.ObjectModel` at two versions,
  so the lower one sits under a second key, `net8.0-lower-bounds`, which the README beside the file explains.
- On the calling machine, what cannot be had of an extra language is left out with a warning, and the run goes ahead:
  an unknown toolchain, or dependencies that cannot be read or sent.
  A language's dependency stream is sent whole or not at all.
  The hub's own language behaves as before:
  a .NET hub's missing NuGet package refuses the run, and a Go hub's unsendable module lets the tier run on this machine.
- A distribution that the farm listener cannot send whole closes the farm connection, for an extra language too.
- On the farm, a failure to take or keep an extra toolchain, or to install its libraries, fails the Provision,
  so the farm takes no run of the hub until a later connection provisions it.
- A lease request that the extra languages' dependencies push past one frame keeps the run on this machine.

## Verification

New and extended tests cover the behaviour:

- `TestProvisionSendsEachToolchainDistributionTheFarmLacks` in `internal/farmlisten`.
- `TestMissingDependencies`, `TestProvisionPackages` and `TestRunSession` in `internal/farmserve`.
- `TestSplitMissingDependencies` and `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree` in `internal/gatecli`.
- `TestLoadConfig` in `internal/gateslot`.

Whole farm runs of tier1 and tier2 were meant to show the ten .NET fixture tests running on the farm.
Neither ran any of them:

- `lym gate test --host farm --tier 1 --all` ran the installed `lym`, whose build does not hold this change.
  It ran no test: the Go compiler on the farm ended with a segmentation fault while building the `internal/shedengine` tests.
- `lym gate test --host farm --tier 2 --all` was refused before it started,
  since that call of the tmux tier had to name a package.

The in-tree tests above therefore count as the proof, and that the ten tests run on the farm is unproven.
Their results:

- On the final code, `lym gate test --tier 0 --tier 1` over `internal/farmserve`, `internal/gateslot`,
  `internal/gatecli` and `internal/farmlisten`, filtered to the changed tests, ran on the farm:
  167 passed, 0 failed, 0 skipped.
- On an earlier state of the change, a local tier0 and tier1 run of `internal/farmserve`, `internal/gateslot`
  and `internal/gatecli` had 1794 passed, 3 failed, 3 skipped.
  The failures were `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and two of its rows.
  One row showed its test farm refused the apt lock while installing `libicu-dev`, and the other timed out.

## To check by hand

- **The hub's `gate.farm.toolchains` is unset.**
  This change does not set the hub's own config, so after the merge the ten tests still skip on the farm.
  Once the farm listener runs a build with this change, run `lym config gate --set farm.toolchains=[dotnet]` from the prime,
  restart the listener so it reads the key, and check with whole farm runs that none of the ten skips.
  Some of the `internal/gatecli` .NET tests start a test farm of their own,
  which still fails to install `libicu-dev` when the apt lock is denied.
  This change does not fix that, so those may still fail or skip on the farm.
- **The lock file's location.**
  `packages.lock.json` sits in `internal/gatecli/dotnettestpackages/` and not under `internal/gatecli/testdata`,
  because the lock-file walk skips `testdata`, so the farm would get none of the packages from there.
  Check that the location is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** farm
