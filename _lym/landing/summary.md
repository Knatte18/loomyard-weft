# Test a root-mode farm through a user namespace

No test could run a farm in its root mode, so none caught a fault such as toolchain modes that umask 077 closed to the run user.
Root mode needs real root for `useradd`, a chown to another uid and the fixed paths `/var/lib/lymfarm`, `/var/lib` and `/srv/lf`.
`lymbin.StartFarm` maps only the test's own uid, so a test farm could not drop to a second uid.

## What changes

- `lymbin.StartRootFarm` starts a built `lymfarm` in its root mode.
  It runs the server as uid 0 of a user namespace whose maps `newuidmap` and `newgidmap` write from the user's `/etc/subuid` and `/etc/subgid` ranges.
  Uid and gid 0 map to the test's own ids, and the ids from 1 to the first subordinate range.
  The run user is the highest id both maps hold, a second uid the server can hand files to.
- The server's start script runs in a mount namespace of its own.
  It lays a tmpfs over the parent of the farm's RAM root and over the toolchain parent, and keeps the host's dpkg directory readable through a bind.
  It binds over `/etc/passwd` a copy of the host's that holds `lymfarm-run`, so the server creates no user.
  The script is two shell stages: the first waits for the id maps, then execs the second, because only an exec made as the namespace's uid 0 hands the process its capabilities.
- A host with no subordinate uid or gid range for the user, or without `newuidmap` or `newgidmap` on `PATH`, skips the test and names the cause.
  A host that refuses the user namespace, or a map program that fails, fails it.
- `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` (upkeep only, integration) runs the dotnet fixture through that server under umask 077 and expects both tests to pass on the farm.
- `farmRig.startServer` now splits its pairing and stderr set-up into `serverInput`, which the root-mode start shares.
- The run user's name, home and shell, and the dpkg status path, move from `farmserve` to `lymdirs` (`FarmRunUserName`, `FarmRunUserHome`, `FarmRunUserShell`, `FarmDpkgStatusFile`), so `lymbin` and `farmserve` read one definition.
- `PATTERN-test-isolation` and the `lymbin` package doc widen the `os/exec` exemption to `newuidmap` and `newgidmap`, and name `StartRootFarm` beside `StartFarm` as a way to start a farm server.
- The note on the non-root umask test that said no test could start a root-mode farm is dropped; the test itself is unchanged.

## Design decisions

- The root-mode test skips, naming the cause, when the process's hard core file size limit is below 1.
  A root-mode server sets both the soft and the hard limit to 1, and root of a user namespace cannot raise a hard limit without `CAP_SYS_RESOURCE` in the initial namespace.
  A shell that ran `ulimit -c 0` sets the hard limit to 0, so there the server would refuse to start.
  The skip is keyed on the limit itself, so it lifts once a run no longer sets the hard limit.
  The server's core-dump limit is left as it is, and the non-root umask test stays as it was.
- A toolchain mode fault of that kind shows only with a separate run user, which is why this test needs the second mapped uid rather than the test's own.

## To check by hand

- Run the new test on a host that has a subordinate range for the user and setuid `newuidmap` and `newgidmap`, in a shell with no hard core limit of 0.
  Confirm it runs rather than skips there, and that both fixture tests pass.

## Merge danger

**Door:** two-way
**Blast radius:** lymbin
