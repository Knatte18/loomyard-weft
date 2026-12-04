# The root-mode .NET farm test installs packages with the apt-get stand-in

`TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` in `internal/gatecli` failed on every host where it ran.
Its farm server runs as root of a user namespace that maps root to the test's uid.
The .NET language adds `libunwind8` and `libicu-dev` to every provision.
The test named no package tool, so the server installed the missing `libicu-dev` with the host's `apt-get`.
That `apt-get` cannot open the host's `/var/lib/dpkg/lock-frontend`, so the farm refused every lease:

```
the farm could not install libicu-dev: apt-get install exited 100: E: Could not open lock file /var/lib/dpkg/lock-frontend - open (13: Permission denied)
```

The earlier fix for the non-root mode, where an empty package tool now means none, does not reach this test,
since the root mode still defaults to `apt-get`.

## Changes

- The stand-in for `apt-get`, which answers with the recordings under `internal/farmserve/testdata/apt-get`,
  moves from `farmserve`'s tests to `farmkit.AptStandIn`.
  The farm tests of `farmserve` and `gatecli` now share one stand-in, and `farmserve`'s tests call it unchanged in behaviour.
- `startRootFarm` passes the stand-in to the root-mode server with `-test-apt-get`, answering the recorded `update` and `install`.
  The provision then succeeds, and the run finds the libraries the host holds.

## Design decisions

- The test uses a package tool stand-in rather than a dpkg status that already lists the packages.
  The one dpkg status recording comes from a machine that lacks `libicu-dev`, and a status file listing it would be hand-written.
- The stand-in moves into `farmkit` instead of being copied into `gatecli`, so `apt-get` keeps one stand-in, read from one set of recordings.
- No production code changes: the root-mode server's default package tool stays `apt-get`.

## To check by hand

- On a host that grants the user a subordinate uid and gid range and has `newuidmap`, `newgidmap` and `dotnet`,
  run `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` in `internal/gatecli`.
  Before this change it failed at `awaitProvisioned` with the dpkg lock refusal above.

## Merge danger

**Door:** two-way
**Blast radius:** tests
