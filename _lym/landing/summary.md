# farmserve: start each farm runner in network, PID and mount namespaces

Every farm run now starts its runner in new network, PID and mount namespaces, so a run reaches loopback only, sees no host sockets and writes to no disk mount.
The server starts the runner as root with no user namespace and no capability granted, and the runner drops to an unprivileged run user before any command.
A cancelled or lost run ends by killing its runner, which is the init of the run's PID namespace, so every process the run left goes with it.

## What changes

- `internal/farmserve` starts each runner with `CLONE_NEWNET` and `CLONE_NEWPID` as clone flags and `CLONE_NEWNS` through `Unshareflags`.
  Go then marks `/` recursively private in the new mount namespace, so no mount the runner makes reaches the server.
- The runner, `lymfarm run`, is the PID namespace's init.
  It takes `PrepareRunNamespace`'s steps, then starts the commands process (`lymfarm commands <run directory>`) and reaps every orphan until that process ends.
  The steps, in order:
  - mount a fresh `/proc`;
  - lay a 256 MB tmpfs over each path of one named list, `/run`, `/mnt/wsl`, `/mnt/wslg`, `/tmp`, `/var/tmp` and `/dev/shm`, skipping a path that does not exist;
  - remount `/` read-only with a bind remount, which changes that one mount in this namespace's view alone;
  - walk the namespace's `/proc/mounts` and remount read-only, keeping each mount's other flags,
    every mount whose type is not a memory or kernel type, and every path the injected `MountSteps.ReadOnly` names whatever its type;
  - bring loopback up.
- The walk skips an entry the namespace no longer reaches, whose remount would fail:
  one at or below `/proc` or a masked path, and one a later entry covers at its mount point or a parent directory.
  It leaves the RAM root and the masks writable.
- The commands process runs as the run user's uid and gid with no supplementary groups.
  `farmserve` creates the run user once, as a system account with a group of its own, and gives it the RAM root's shared directories and each run's directory.
  Run directories are owned by the run user.
- The install directory (`/var/lib/lymfarm`) becomes root-only (mode 0700).
  The Go distributions move to a separate world-readable directory, `lymdirs.FarmGoDir` (`/var/lib/lymfarm-go`), which replaces `lymdirs.FarmGoDirName`.
  The runner binary is made executable for every user, since the run user starts it.
- A run ends through `endRunner`, which kills the runner and waits for it.
  The kernel finishes an init's exit only once its namespace is empty, so the slot frees only then.
  This replaces the old kill of a process group plus a scan of `/proc` for processes carrying the `LYMFARM_RUN` environment marker, which is removed.
  The runner's pid, as its namespace numbers it, now marks the processes of a run for the process cap.
- `cmd/lymfarm` gains the `commands` mode and the runner's flags, which the server writes and `ParseRunnerArgs` reads.

## Design decisions

- The non-root mode, which tests use, starts each runner in a further user namespace nested in the server's, mapped to the same uid.
  When the kernel refuses that namespace (`EPERM`, `ENOSPC` or `EINVAL` from the start), `startRunner` logs a warning and starts the runner again with the namespaces in the server's user namespace, as root does in production.
- The non-root mode makes no run user and drops no uid, and `apt-get` stays behind its own seam; both are untested for real.
  A test directory bind-mounted at a path `MountSteps.ReadOnly` names stands in for a second disk mount.
- `MountSteps` is the one place the mask list and the injected read-only paths live, so the start probe farm-start-probes adds can replace them.
  `PrepareRunNamespace` is the function that probe runs.
- The mask list is a default in `DefaultMountSteps`, not configuration.
- `internal/testkit/lymbin.StartFarm` now grants `CAP_NET_ADMIN` and `CAP_SYS_RESOURCE` beside `CAP_SYS_ADMIN`, so the tests' server can make network namespaces, bring loopback up and write `user.max_user_namespaces`.

## Tests

`ALostClientsRunEndsWholeBeforeItsSlotIsGrantedAgain` in `internal/farmserve/runsession_integration_linux_test.go` kills a gate client mid-run.
It shows the farm ends the run's runner, and so its whole namespace, before the slot is granted again.
This change holds no test of the farm queue's order, of `slots: all` or of a grant that reaches a cancelled request.

## Installed farms

A farm already installed keeps its Go distributions under the old directory.
The new server looks for them in `/var/lib/lymfarm-go`, so an installed farm needs them there, and its install directory turns root-only at the first start.

## Left to the farm

Seccomp, `no_new_privs`, `RLIMIT_CORE` and the runner's environment are not in this change.
A socket file elsewhere on a read-only mount stays connectable when its mode lets the run user connect, since a read-only mount does not stop a connect.
Runs of different pairings share the run user and the build cache.

## To check by hand

- Run on a real root start, which no test covers: the uid and gid drop to the run user, and the private remount of the runner's mount namespace before `/proc` is mounted.
  The non-root mode leaves both untested.
- Confirm the `internal/gatecli` farm tests now run their runners in the nested user namespace and not only in the fallback.
  They no longer pass a flag that forced the fallback, so they run nested; the fallback keeps its own row in `internal/farmserve`.
- Read the nested-start fallback in `startRunner` on a host that refuses a nested user namespace.
  The tests reach it by lowering `user.max_user_namespaces`, not by a host policy.

## Merge danger

**Door:** two-way
**Blast radius:** lymfarm
