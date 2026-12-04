# farm: a non-root server installs no package unless told its tool

A farm server in the non-root mode that tests use ran the host's own `apt-get` whenever the machine lacked a package
the caller needs.
The .NET language adds `libunwind8` and `libicu-dev` to every provision,
so a test farm for a .NET hub ran `apt-get update` against the host's `/var/lib/apt/lists`, which only root may lock.
The farm then refused every lease.
`TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`
printed that refusal but did not stop on it:
they went on to a restore error, a run that did not reach the farm, or a five-minute timeout.

Closes #391

## Changes

- In the non-root mode, an empty `farmserve.Options.AptGet` now means the machine has no package tool.
  The server installs nothing, logs the packages it lacks, and serves without them.
  A test that names a stand-in with `-test-apt-get` still installs with it.
  Outside the non-root mode the default stays `apt-get`.
- The .NET farm fixture tests now wait, after the farm connects, until it has met the hub's provisioning or refused it.
  A refusal fails the test at once with the farm's cause.
  The wait is bounded by `farmProvisionBound`.

## Design decisions

- A non-root farm with no package tool reports itself ready even when packages are missing,
  since `apt-get` cannot install there.
  A run that needs one of those packages fails in the run itself, not at provisioning.
- A git or tmux below lym's floor still fails the Provision on such a farm.
  The server reads their version lines again on each Provision that finds a package missing,
  so an upgrade made by hand clears the refusal.

## To check by hand

- Run the .NET farm fixture tests in `internal/gatecli`, which are marked `lym:only upkeep`:
  `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`,
  `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` and
  `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests`.
  This description has no result for them with this change.

## Merge danger

**Door:** two-way
**Blast radius:** farm
