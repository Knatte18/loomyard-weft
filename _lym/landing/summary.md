# A test farm in root mode through a user namespace

The farm server's root mode creates a separate run user, hands each run's files to it and writes `/srv/lf` and `/var/lib`.
All of that needed real root, so no test could run a farm whose commands drop to a second uid.
The umask-077 fault, where a kept .NET toolchain stayed closed to the run user, could therefore show on no test farm.
This change adds a way to start the server in its root mode as root of a user namespace that maps the user's subordinate uid and gid ranges.
It also adds a .NET test that runs through that server.

## What changes

- `lymbin.StartRootFarm` (`internal/testkit/lymbin/farm_linux.go`) starts a built `lymfarm serve`, with no test root, through a two-stage `/bin/sh` start script.
  The script runs in new user and mount namespaces.
  - The first stage waits on a pipe until `newuidmap` and `newgidmap` have mapped id 0 to the test's own uid and gid, and ids from 1 to the first subordinate range in `/etc/subuid` and `/etc/subgid`.
    It then execs the second stage, which starts as namespace uid 0 and so holds every capability there.
  - The second stage lays a tmpfs over `/srv` and over `/var/lib`, carrying `/var/lib/dpkg` over through a stash bind, so the server still reads the dpkg status file.
    It binds over `/etc/passwd` a copy of the host's file that adds `lymfarm-run`, with the highest mapped id as its uid and gid, so the server finds the user and creates none.
    The copy is mode 0644 whatever the test's umask.
  - A host with no subordinate range for the user, or without `newuidmap` or `newgidmap`, skips the test and names the cause.
  - Cleanup kills the session's process group, as `StartFarm` does.
    `StartFarm` and `StartRootFarm` now share that cleanup.
- `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` (new, tier 2, `//lym:only upkeep`) runs the C# fixture's vstest tier on such a farm, started under umask 077.
  It wants both tests to pass on the farm.
  It skips when the process's hard core file size limit is below 1 (see Design decisions).
  On failure it also logs the server's log from its RAM root.
- `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` keeps its non-root farm and body.
  Its doc comment loses the sentences that said no test can start a root-mode farm.
- The farm rig's `startServer` hands its pairing and stderr setup to a new `serverInput`, which the root-mode start reuses.
- `lymdirs` now holds the run user's name, home and shell (`FarmRunUserName`, `FarmRunUserHome`, `FarmRunUserShell`) and `FarmDpkgStatusFile`.
  Before, these were private constants in `farmserve`, and the test kit can't import `farmserve` because `farmserve`'s in-package tests import the kit.
  `farmserve` now reads them from `lymdirs`, and its behaviour does not change.
- `PATTERN-test-isolation` and the `lymbin` package doc widen `lymbin`'s `os/exec` exemption to cover `newuidmap` and `newgidmap` on the farm's namespace.
  They also name `lymbin.StartRootFarm` as the second permitted way to start a farm server.
  The package doc's "tier1 alone calls the farm functions" now reads tier 1 and above, as the tier-2 umask test already did.

## Design decisions

- **The core-limit step fails inside a user namespace, and it is reported here rather than worked around.**
  At start, the root-mode server sets `RLIMIT_CORE` to 1, both soft and hard.
  Every gate tier shell opens with `ulimit -c 0`, which leaves a hard limit of 0.
  Raising a hard limit needs `CAP_SYS_RESOURCE` in the initial user namespace, which namespace root lacks.
  The server therefore exits with `set the core file size to 1: operation not permitted`.
  The namespace start, the id maps, the tmpfs mounts and the passwd bind all worked before that point.
  The steps after the core limit (install dir modes, run user lookup, RAM root ownership, the runners) have not run in a user namespace yet.
  `LimitCoreDumps` is untouched: keeping a hard limit of 0 would weaken its guard against core dumps piped to a helper.
  The new test skips under a hard limit below 1 and names the cause.
  Making the gate prelude set only the soft limit is a separate change.
  Once that lands, the skip no longer fires in gate runs.
- The non-root umask test stays beside the new one, so the fixture still runs under umask 077 on hosts where the new test skips.
- `/var/lib` gets a whole tmpfs, not one per farm directory.
  The farm's toolchain directories (`/var/lib/lymfarm-<language>`) don't exist on the host, and namespace root can't create them in the host's `/var/lib`.
- The server keeps the test's temporary install directory rather than `/var/lib/lymfarm`, as the other farm tests do.

## To check by hand

- Run `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` from a shell whose hard core limit is at least 1 and with `dotnet` on `PATH`.
  This runs the root-mode steps after the core limit inside the namespace.
  A step that fails there is a finding about root mode in a user namespace, not about this test kit.

## Merge danger

**Door:** two-way
**Blast radius:** lymbin
