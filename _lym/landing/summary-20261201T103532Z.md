# Run each farm run in its own network, PID and mount namespaces

Every run on a gate farm now runs in network, PID and mount namespaces of its own.
It has loopback only, the host's sockets are masked, and every disk mount is read-only.
A cancelled or lost run is ended whole before its slot goes to the next request.

## What changes

**Runner start (`internal/farmserve`, `launch*.go`, `runsession.go`).**
The server starts `lymfarm run` with `CLONE_NEWNET | CLONE_NEWPID` as clone flags and `CLONE_NEWNS` through `Unshareflags`.
Go therefore makes every mount of the new namespace private (`MS_REC|MS_PRIVATE`) before the runner runs,
so no mount the runner makes reaches the server.
In production there is no user namespace and the runner starts as root.
The runner's flags carry the run user's uid and gid and the mount steps.

**Runner side (`namespace_linux.go`).**
`lymfarm run` is now the init of its PID namespace.
`RunInit` takes the steps, starts `lymfarm commands <run dir>` (the former runner body) and reaps every orphan with `wait4(-1)`.
In production it starts the commands process as the run user, with no supplementary group.
It exits with that process's exit code.
`PrepareRunNamespace` is exported as one function so the farm's start probe can run the same steps.
It takes these steps in order:
- a fresh `/proc`;
- an empty 256 MB tmpfs over each existing path of one list (`/run`, `/mnt/wsl`, `/mnt/wslg`, `/tmp`, `/var/tmp`, `/dev/shm`);
- a bind remount of `/` read-only;
- a walk of `/proc/mounts` that remounts every other mount read-only, keeping its other flags,
  unless it is already read-only or of a memory or kernel file system type.
  A path the injected read-only set names is remounted whatever its type.
  The walk skips mounts the namespace no longer reaches: those at or below `/proc` or a mask,
  and those a later entry covers at its mount point or a parent directory;
- loopback up, through `SIOCSIFFLAGS`.

A failing step ends the runner before any command.

**Run end (D12, D14).**
A cancel, a lost connection or an overdue runner now SIGKILLs the runner, which is the namespace's init.
The kernel finishes an init's exit only once every other process of its namespace is gone,
so once the wait returns the namespace is empty, and only then are the run directory removed and the slots freed.
This replaces the process-group kill and the `LYMFARM_RUN` environment scan.
The old way missed a process that cleared its environment and left the group; the new one misses nothing.

**Root mode (`serve.go`, `ramroot.go`).**
After mounting the RAM root, a server run as root:
- creates the run user `lymfarm-run` once, with `useradd --system`;
- gives it the shared cache directories in the RAM root;
- sets the install directory to mode 0700;
- creates `lymdirs.FarmGoDir` (`/var/lib/lymfarm-go`) with mode 0755.

Each run directory is handed to the run user, recursively and without following links, after the tree is unpacked.
A server that cannot make the run user serves with no RAM root, so it grants no run, as when the mount fails.

**Non-root mode (tests).**
`lymfarm serve -test-root` now selects the non-root mode.
It makes no run user, and it nests the runner's namespaces in a further user namespace mapped to the server's uid.
When the kernel refuses that namespace it falls back to the server's own user namespace, with a warning.
The runner gets `CAP_SYS_ADMIN` and `CAP_NET_ADMIN` as ambient capabilities.
`-test-mask` replaces the mask list, which is empty without it.
`-test-read-only` names a path that the runner first binds onto itself, as a stand-in for a disk mount, and then remounts read-only.
`-test-shared-userns` skips the nested user namespace and takes the fallback at once.
The gate farm rig in `internal/gatecli` passes it, because its low-free-space rows resize the RAM root's tmpfs from a run,
and only the server's user namespace, which owns that mount, may do that.
`lymbin.StartFarm` also grants `CAP_NET_ADMIN`, so the fallback can bring loopback up.

## Tests

- `TestRunnerNamespacesAndMounts` (new, tier1) runs commands on a real non-root server. It checks that:
  - the runner is pid 1 of a fresh `/proc`;
  - `lo` is the only link, and it is up;
  - the masked directory is empty and writable while the host's copy is untouched;
  - the read-only stand-in refuses a write;
  - the package directory, on a disk mount, is not writable;
  - the tree is writable.
- `ALostClientsRunEndsWholeBeforeItsSlotIsGrantedAgain` (new, tier1) holds the farm's one slot with a run whose command starts a `setsid` process.
  It queues a second request and closes the first client's socket, as a killed gate client's end does.
  When the second request is granted, it checks that neither the runner nor the stray process remains in the process table.
- The run-session script rows now find processes by their pid in the test's process table, read from `/proc/self/stat`.
  The escaped-process test is now a row of that table.
  A runner can no longer `kill -9` itself as init, so the crash row became a runner that exits with no result.
- The runner-mode tests start `lymfarm run` with the non-root mode's attributes.
  They find the held sleep by its unique argv[0] rather than by a pid, because the runner's `/proc` numbers pids in its own namespace.

- The gate farm and listener tests that killed or probed a command's `$$` now find the command by a marker in its command line.
  They use `farmkit.ProcessesNaming`, because the pids a run's commands see are their namespace's.
- A test that holds a sleep under a name of its own copies the shell rather than `sleep`,
  since a multicall `sleep` binary refuses to run under another name.

## Design decisions

- **Init and commands are two processes.** The init stays root, or keeps the namespace's capabilities, so it can reap.
  The commands process alone drops to the run user.
  Reaping with `wait4(-1)` in the same process as `os/exec`'s waits would steal their statuses.
- **A cancel kills at once.** The runner writes no result once its input closes,
  so the former close-then-grace wait only held the slot longer.
- **Go directory path.** The install directory already landed as `/var/lib/lymfarm`, so the Go directory is `/var/lib/lymfarm-go` beside it,
  not the `/var/lib/lym-farm-go` the design named.
- **Remount flags come from `/proc/mounts` options.** The atime mode is passed explicitly (`noatime`, `relatime`, or `strictatime` when neither is listed),
  because a remount with any atime flag resets the others and a locked atime flag would refuse the change.
- **Nested user namespace.** On the development machine (Linux 7.0) the runner's user namespace differs from the server's,
  so the nested namespace starts and the fallback is not taken.

## Not tested

- The run-user creation, the uid and gid drop, the install-directory mode and the Go directory need root, which no test has.
- The private remount through `Unshareflags` cannot be observed in the non-root mode,
  because a mount namespace made inside a user namespace already turns copied shared mounts into slaves.
- The walk's skip rules for unreachable mounts (below `/proc`, below a mask, covered by a later entry) run on the host's real mount table only.
  No test feeds them a recorded mount table, since recording the farm's mount tables belongs to the start-probe work.

## Merge danger

**Door:** two-way
**Blast radius:** farm
