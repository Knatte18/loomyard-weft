# A non-root farm server installs no package unless told its tool

Since the farm installs the libraries the .NET runtime loads (`libunwind8`, `libicu-dev`),
the .NET fixture tests in `internal/gatecli` failed on any machine that lacks one of them.
Their farm server runs in the non-root mode, which still defaulted its package tool to the host's `apt-get`.
`apt-get update` cannot lock `/var/lib/apt/lists` as a non-root user, so the farm refused every lease with
`the farm could not install libicu-dev: apt-get update exited 100: E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)`.
One test then fell back to this machine and failed its restore, and the umask test waited out its five-minute gate timeout.

## What changes

- `internal/farmserve`: in the non-root mode, an empty `Options.AptGet` now means no package tool.
  `machine.provision` on a machine with no package tool installs nothing:
  it logs the packages the machine lacks and serves without them, reporting none installed.
  Outside the non-root mode the default stays `apt-get` on the server's PATH.
  A server given `-test-apt-get` installs with that tool as before.
- `cmd/lymfarm` and the `farmserve` package doc say that the non-root mode installs no package without `-test-apt-get`.
- `TestRun` gains the subtest `ANonRootServerWithNoPackageToolProvisionsWithoutInstalling`.
  It calls `Run` in-process in the non-root mode, with no package tool and a dpkg status that lacks `jq`.
  A caller asks for `jq` and must read a ready provision state with nothing installed.
  On the base this fails, since `Run` runs the host's `apt-get`, which a non-root user cannot run.
  The test's `provisions` caller now hands the provision state it reads to a channel.
- `internal/gatecli`: the .NET fixture tests wait after the farm connects until it has met or refused the hub's provisioning.
  A refusal fails the test at once with the farm's cause, before any gate call.
  This applies to the non-root, umask and root-mode tests alike, through the new `farmRig.awaitProvisioned`.

## Design decisions

- **Rule in the server, not in the tests.**
  A non-root process cannot install with `apt-get`, so the non-root mode skipping the install is true of the mode itself.
  The alternative, the tests handing the server a dpkg status or a package tool of their own,
  would put a second hand-written stand-in for the host's packages in `internal/gatecli`.
- **Serve without the packages.**
  The tests' farm runs on the same machine as the hub, whose `dotnet` already runs there.
  Refusing the runs instead would keep both tests failing on a machine that lacks `libicu-dev` but has the ICU library itself.
- **The root-mode test is left on the real `apt-get`.**
  It runs as root of a user namespace, outside the non-root mode, so this change does not alter its install.
  On a host whose `/var/lib/apt/lists` that namespace cannot lock, it now fails at once naming the cause, rather than at the gate call.
- **A wait of its own.**
  The provisioning wait has a three-minute bound, longer than the shared 30-second `eventually`,
  since provisioning sends the hub's .NET SDK to the farm.
  A refusal ends the wait as soon as the listener records it.

## To check by hand

- The `internal/gatecli` .NET fixture tests are integration tests that need `dotnet` and were not run here.
  Run `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`
  on a machine that lacks `libicu-dev`, to confirm both reach the farm again.

## Merge danger

**Door:** two-way
**Blast radius:** farm
