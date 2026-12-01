## Goal

The farm runner's network, PID and mount namespaces, masks, read-only mounts and uid drop

Takes: farm-tier-run's runner start and queue. Of D11 it builds the run user, the runner started as root with CLONE_NEWNET and CLONE_NEWPID clone flags and CLONE_NEWNS through Unshareflags, the fresh /proc, the 256 MB tmpfs masks over /run, /mnt/wsl, /mnt/wslg, /tmp, /var/tmp and /dev/shm from one named list the probes' injected set replaces, the bind remount of / read-only, the /proc/mounts walk remounting every other non-memory, non-kernel mount and every injected path read-only and skipping unreachable entries, loopback up, the drop to the run user's uid and gid with no supplementary groups behind the privilege seam, orphan reaping as init, the root-only install directory, the world-readable Go directory and run directories of mode 0700 owned by the run user. The non-root mode's nested user namespace, its fallback to the server's user namespace (which the implementation run reports to its parent when it is taken) and the bind-mounted stand-in for a second disk mount, as the Constraints give them. Of D12 it builds the end of a run by killing its PID namespace's init and freeing the slot only once the namespace is empty; of D14 the farm ending a cancelled or lost run's runner that way. The seccomp filter, no_new_privs, RLIMIT_CORE and the environment are farm-runner-seccomp-env's.
Delivers: Every farm run in its own network, PID and mount namespaces, loopback only, with masked host sockets and read-only disk mounts, ended whole when cancelled.
Exports: the runner's namespace and mount steps as one function farm-start-probes runs as its start probe.

## Scope

The part changes these packages:

- internal/farmserve (about 1100 changed lines)
- cmd/lymfarm (about 60 changed lines)

## Decisions

### D11 — Leak bounds enforced in the runner's environment

The server runs as root to install, update, mount the RAM root and start runners; it creates an unprivileged run user once.
For each run the server starts the runner as root in new network, PID and mount namespaces, with no user namespace and no capability granted.
`CLONE_NEWNET` and `CLONE_NEWPID` are clone flags, while `CLONE_NEWNS` goes through `Unshareflags`, so Go marks `/` recursively private (`MS_REC|MS_PRIVATE`) in the new mount namespace before the runner runs, and no mount the runner makes propagates to the server.
The runner, the init of its PID namespace, mounts a fresh `/proc` in that private namespace.
It then mounts an empty tmpfs of 256 MB, a named constant, over each path of one named list, `/run` whole, `/mnt/wsl`, `/mnt/wslg`, `/tmp`, `/var/tmp` and `/dev/shm`, skipping a path that does not exist;
the probes' injected set replaces the list.
The tmpfs over `/run` hides every socket the host's daemons keep there, such as the system D-Bus, systemd-resolved and journald, as well as WSL init's interop sockets under `/run/WSL`.
It remounts `/` read-only in its namespace with a bind remount, which changes the flags of that one mount alone and only in that namespace's view;
the root filesystem's writable directories, the run user's home and `/var/crash` among them, are then read-only to the run.
It then reads its namespace's `/proc/mounts` and remounts read-only, the same way and keeping each mount's other flags, every other mount whose filesystem type is not one of a named list of memory and kernel types (`tmpfs`, `ramfs`, `proc`, `sysfs`, `devtmpfs`, `devpts`, `mqueue`, `cgroup`, `cgroup2`, `securityfs`, `debugfs`, `tracefs`, `bpf`, `configfs`, `fusectl`, `hugetlbfs`, `binfmt_misc`, `autofs` and `nsfs`), and every path the probes' injected set names whatever its type;
it leaves the RAM root and its own masks writable.
It skips every entry the namespace no longer reaches, whose remount fails:
an entry at or below `/proc`, whose old subtree the fresh `/proc` hides, an entry at or below a masked path, which the mask hides, and any other entry that a later entry of `/proc/mounts` covers at its own mount point or a parent directory of it.
The runner's own mounts are listed after every copied one; that a copied mount which covers another is listed after it is unverified.
A disk mount such as `/boot/efi`, a `drvfs` or `9p` mount and a type the list does not name are thus read-only to the run.
Before the first command it sets `no_new_privs` and installs a seccomp filter, which every process of the run inherits:
it refuses `socket()` with `AF_VSOCK`, the transport to the Windows host, refuses `io_uring_setup`, which can create sockets past such a filter, and refuses every syscall of a non-native ABI.
A mount step or the filter failing ends the runner before any command; D9's start probe runs both steps, so a farm on which they fail serves nothing.
A run thus sees no socket under the masked paths, such as the host's daemon sockets or WSLg's X11 and PulseAudio sockets, creates no vsock socket, and writes nothing to WSL2's disk.
The runner brings loopback up, and drops to the run user's uid and gid with no supplementary groups before it starts any command; as init it reaps every orphan in its namespace.
The caller sends the environment its gate builds for the tier, with every entry it inherits unchanged from the session left out: the hub `env` module's and the tier's entries and the entries lym sets itself, such as the test-cache-off `GOFLAGS` and the build-server-off entry.
The runner starts from a `PATH` holding the provisioned Go and the distro's binaries and applies the sent entries.
It then sets `HOME`, `TMPDIR` (the lymtemp run directory, D10), `GOTMPDIR`, `XDG_*`, `GOCACHE`, `GOMODCACHE`, `GOPROXY`, `GOSUMDB`, `GOTOOLCHAIN=local` and `GOTELEMETRY` itself;
it replaces the run marker `LYM_GATE_TEST_PID` with its own pid as its namespace sees it, which differs from the caller's and keeps a nested `lym gate test` under the runner's guards, and `LYM_GATE_SLOT` with its own pool's slot.
`internal/gaterun` (new) takes a final override set, applied after the tier env and the test-cache-off `GOFLAGS` rewrite;
the runner's settings above and `-mod=readonly` appended to `GOFLAGS` (D13) go there, so a sent entry or a tier env entry for any of them is overridden.
`RLIMIT_CORE` is set to 1, soft and hard, for the server, the runner and its tree.
The seccomp filter keeps it at 1: a `setrlimit` call, and a `prlimit64` call with a non-null new limit and a null old limit, whose resource argument is `RLIMIT_CORE` return 0 without running (`SECCOMP_RET_ERRNO` with data 0);
a `prlimit64` call that sets that limit and also asks for the old one fails with `EPERM`, so its caller never reads an old limit the skipped call left unwritten.
A command that sets the limit to 0, such as `ulimit -c 0`, thus succeeds and leaves it at 1.
The server and runner log connection, slot, update and install events, never commands' output.
In runner mode every spawn line of `internal/gaterun` (new) names the tier alone, without a directory, path or command, the prebuild's `go build` spawn line included;
other lines of shared code, such as git calls and guard lines, may name tree paths and test names.
The server's and runner's own logs stay in the RAM root, and none reaches WSL2's disk;
apt and dpkg write their own logs of package names to the root filesystem during an install (D8).
The install directory, `/var/lib/lym-farm` by default and named in `internal/lymdirs`, is root-only (mode 0700).
It holds only the server binary, the previous binary, the start scripts and a fetch's temporary file (D2), the lock, the handoff socket and the pairings file (mode 0600), never a tree, cache or output.
The Go distributions live in a separate world-readable directory, `/var/lib/lym-farm-go`, named in `internal/lymdirs`.
A pairing reaches the server on stdin or through the handoff socket, never in argv.
Run directories are mode 0700 and owned by the run user.

Bound: a farm on which the namespaces cannot be created serves nothing (D9).
A network namespace cuts neither filesystem unix sockets nor `AF_VSOCK`:
the masks hide the sockets under the masked paths, and the seccomp filter refuses a vsock socket.
A socket file elsewhere on a read-only mount stays connectable when its mode lets the run user connect, since a read-only mount does not stop a connect; the host's daemons keep theirs under `/run`.
With these, the code closes network reach beyond loopback, the sockets under the masked paths, vsock to the Windows host, writes to WSL2's disk, swap, Windows interop, mounted Windows drives (D9) and core dumps, whose limit the seccomp filter holds at 1;
Windows paging and hibernation of the VM's memory stay on the operator (D19).
Runs of different pairings share the run user and the build cache, so a run of one hub can read another hub's tree and builds; this holds while the farm serves loomyard alone, and a farm serving work hubs needs a uid per pairing.

Evidence: the kernel aborts a piped core dump when `RLIMIT_CORE` is 1 (`fs/coredump.c` in Linux's source, `do_coredump`), whereas `RLIMIT_CORE` 0 is ignored for a piped dump (core(5)); the study states, unverified, that WSL keeps piped dumps in `%Temp%\wsl-crashes`, and the limit of 1 stops a dump either way.
seccomp(2) says `SECCOMP_RET_ERRNO` passes its data to user space as the errno without executing the call, so data 0 makes the call return 0.
On Neve, `findmnt -no PROPAGATION` printed `shared` for both `/` and `/proc`.
Go 1.26.8's `syscall/exec_linux.go` (lines 466–478) marks `/` `MS_REC|MS_PRIVATE` in the child only when `Unshareflags` holds `CLONE_NEWNS`, so with a `CLONE_NEWNS` clone flag alone the runner's `/proc` mount would propagate into the server's namespace and cover its `/proc`.
WSLg's socket paths under `/mnt/wslg` and `/tmp/.X11-unix` and its clipboard bridge to Windows come from WSL's documentation and were not checked on Septim; the masks hold either way.
On Neve, `/run/dbus/system_bus_socket`, `/run/systemd/resolve/io.systemd.Resolve` and the sockets under `/run/systemd/journal` are mode `srw-rw-rw-`.
`unshare -Urm sh -c 'mount -o remount,bind,ro / && findmnt -rno TARGET,FSTYPE,OPTIONS'` on Neve shows `/` read-only while `/dev`, `/dev/shm`, `/run`, `/tmp` and `/boot/efi` (vfat, on disk) stay writable.
On Neve, inside `unshare -Urnpm --fork --mount-proc`, `/proc/mounts` still lists an `autofs` and a `binfmt_misc` entry at `/proc/sys/fs/binfmt_misc`, and `mount -o remount,bind,ro` on that path exits 32 (reproduced in review);
Septim registers `WSLInterop` under that path, so the mount is inferred there too.
Linux added vsock network namespaces in 7.0 for the vhost-vsock and loopback transports only (https://stefano-garzarella.github.io/posts/2026-02-11-vsock-netns/), not for the Hyper-V guest transport WSL2 uses, and WSL's interop listens on vsock; not driven on a WSL machine.
`/proc/self/status` carries a `Seccomp` line on Neve, and on Septim's WSL2 the operator read `Seccomp: 0` and `Seccomp_filters: 0` (the added Septim entry), so both kernels have seccomp; D9's probe still refuses a start without it.

Rationale: the entry asks the design to ensure no crash dump, log or network reach leaves WSL2; tier runs need no network beyond loopback, since output travels through the runner's pipes; root creates the namespaces and the runner drops to the run user before any command, so no capability reaches a run; the test-cache-off entry keeps the shared warm cache from answering tests from Go's test-result cache; a fresh `/proc` lets the guards read the namespace's own process ids.

### D14 — The farm lease and its queue

`internal/gateslot` gains a farm lease beside the local `gateslot.Pool` lease: the call asks the listener, which asks the farm, for the tier's slot count, and sends its expected farm run time (D15) with the request.
A slot count above the farm's is clamped to the farm's count, and `slots: all` means every slot of the chosen machine.
The farm queues requests by the caller's slot priority (lock holder, implementer, other), then by arrival.
A call queued on the farm holds no local priority ticket; its Wait record gains the farm's host, which `lym gate status` alone reads.
A farm lease or request ends when the call releases or cancels it, when its gate client's socket closes, or when the connection is lost; the listener then cancels the run by id, and the farm ends its runner (D12).
A grant that reaches a request already cancelled is released at once.

Rationale: the entry's one pool spans both machines with a count each; the priority order keeps parent lock holders first on the farm as they are locally; a dead client must not leave a runner holding Septim past its slot count.

### Added after Discussion (parent, 2026-11-29): Septim recordings for D9, D11 and the stand-ins

Decision: The operator ran, in WSL2 on Septim (user henri, 2026-11-29): grep -E 'drvfs|9p' /proc/mounts; cat /etc/wsl.conf; grep Seccomp /proc/self/status. Output, verbatim: /proc/mounts holds one 9p line and no drvfs line: 'drivers /usr/lib/wsl/drivers 9p ro,nosuid,nodev,noatime,aname=drivers;fmask=222;dmask=222,cache=5,access=client,msize=65536,trans=fd,rfd=8,wfd=8 0 0'. /etc/wsl.conf: '[boot] systemd=true / [user] default=henri / [automount] enabled=false / [interop] enabled=false appendWindowsPath=false' (one key per line in the file). /proc/self/status: 'Seccomp: 0' and 'Seccomp_filters: 0', so Septim's WSL2 kernel has seccomp. These are the recordings the stand-ins read; no Windows-drive drvfs line exists on Septim, since automount is off, so a drvfs recording is not needed while D19 keeps automount off.

Rationale: Replaces the Auto-mode assumption that the operator records these on Septim before the implementation run, and settles the unverified seccomp premise of D9 and D11.

### Added after Discussion (parent, 2026-11-29): Septim runs Ubuntu 26.04

Decision: Septim's WSL2 distribution is Ubuntu 26.04.1 LTS (resolute) from 2026-11-29, kernel 6.6.87.2-microsoft-standard-WSL2; the farm's setup and its apt answers target 26.04.

Rationale: The operator upgraded Septim from 24.04.5 after the earlier recordings; the kernel is unchanged, so the seccomp and mount recordings stand.

## Constraints

- Every Go gate build on the farm keeps `-trimpath`, so worktrees at different paths share the farm's build cache, and the hub's tier env (`-p=4`, `GOMAXPROCS=4`) applies unchanged.
- The green record never leaves the caller's machine (`PATTERN-gate-slot`'s gate carry); a farm pass is recorded by the caller.
- Long-lived loops in the server and listener wake at most once a second and back off while idle (`PATTERN-daemon-wakeups`); their files join the declared list.
- Every spawn is logged and waited on; the listener registers in `internal/runproc`; the lym binary is named through `selfexec.LymBinary`, and the caller finds `lymfarm` beside it (`PATTERN-child-processes`).
- `lymfarm` is a program of its own, not a `lym` CLI module, so it mounts no cobra subtree under `cmd/lym/main.go`; `PATTERN-cli-cobra` names it as the one other program.
- Paths of the RAM root, the install directory, the Go directory, the token file, the hub's farm directory of kept `lymfarm` binaries and the listener socket are named only in `internal/lymdirs` (`PATTERN-lym-files`).
- Git on the caller and the runner's `git init` go through `internal/gitexec` and `internal/gitrepo` (`PATTERN-gitrepo-client-boundary`).
- New keys are classified in the gate module's `ConfigSpec` (`PATTERN-config-layers`).
- The server and listener are repository modules, so tests drive both for real on one machine (`PATTERN-test-stand-ins`).
  The server has a non-root mode, selected by a test-only option, that skips the run-user creation and the uid drop.
  A test starts every non-root server, directly or through the start script, in an unprivileged user and mount namespace mapped to the test's uid, through the `CLONE_NEWUSER` and `CLONE_NEWNS` clone flags, where the server mounts the RAM root's tmpfs for real at a directory the test names.
  A test that kills a server and starts another starts both as children of one helper process it starts in that namespace, so the killed server's tmpfs stays mounted for the next start.
  In that mode the server starts the runner in a further unprivileged user namespace nested in its own and mapped to the same uid, with D11's network, PID and mount namespaces, and keeps its install directory and probe paths in directories the test names.
  That the nested user namespace starts inside the server's is unverified.
  When it is refused, the runner makes D11's network, PID and mount namespaces in the server's user namespace instead, as it does as root in production, a run's commands keep that namespace's capabilities, and the implementation run reports the fallback to its parent.
  Before the runner's mount steps it bind-mounts a test directory at a path the probes' injected set names for the read-only remount, standing in for a second disk mount.
  The start script reads its install directory from the pairing, so a test runs it without the `wsl` prefix, in that namespace, against a directory the test names.
  On Neve (Linux 7.0, `kernel.apparmor_restrict_unprivileged_userns = 0`), `unshare -Urnpf --mount-proc sh -c 'ip link set lo up && ...'` runs unprivileged: the shell sees itself as pid 1, loopback is `UP`, and the fresh `/proc` lists only the namespace's processes.
  Inside `unshare -Urm` on Neve, a tmpfs mounted with `size=10m`, and a remount below its use was refused (reproduced in review).
  Left untested in that mode, each behind one seam: the run-user creation and the uid drop (the privilege seam), and `apt-get` (the installer seam, which a test replaces with a recorded stand-in).
- Every stand-in for an outside thing answers recordings only, each naming its source, date and version beside it, and is held to them by a contract test (`PATTERN-test-stand-ins`);
  a test may cut a recording to some of its lines, never rewrite one:
  - `apt-get`: its answers are recorded from the real tool.
    A `tier1` contract test runs the real `apt-get update` unprivileged inside a user and mount namespace, with `Dir::State`, `Dir::State::status`, `Dir::Cache` and the source list redirected into a test directory, a `file:` source the test writes and `APT::Sandbox::User=root`.
    It compares the exit code and whether the output names a held lock with the update answer's recording; on Neve such a run exited 0 inside `unshare -Urm` (reproduced in review).
    The same test runs the real `apt-get -s install` of a package the sources lack and compares its exit code and the package it names with that answer's recording.
    The operator records every answer as root on Septim before the implementation run (Open risks); the install and held-lock answers need root, which no gate test has, so the D21 trial compares them again.
  - The swap, mount-table and `wsl.conf` contents behind D9's injected probe paths: recorded lines only, never hand-written ones.
    Neve's `/proc/swaps` and `/proc/mounts` are recorded on Neve, and Septim's `9p` line and `wsl.conf` are the operator's recordings in the added Septim entry.
    A `wsl.conf` lacking `[interop] enabled=false` is a missing file, as on Neve, and a swap list with no swap is Neve's `/proc/swaps` cut to its header line.
    A `tier0` test runs the production reader over every recording.
    A `tier1` contract test runs the production reader over this host's real `/proc/swaps` and `/proc/mounts` and checks that the fields it reads, a swap entry's file name and a mount's source, mount point and type, are found where the recordings have them;
    it requires no equal swap presence, type or source, and on a host with no swap, such as a Septim set up as D19 says, it checks the header line alone.
  - Septim holds no Windows-drive mount line while D19 keeps automount off, so none is recorded, and D9's drive-mount refusal is left untested.
  The private remount of the runner's mount namespace is also left untested there: a mount namespace made inside a user namespace turns the copied shared mounts slave, so a missing remount propagates nothing in that mode.
  Apart from those, only the Windows side is untested.
- A tier run on the farm holds a farm lease from `internal/gateslot`, so `PATTERN-gate-slot`'s rule that a gate test runs in held gateslot slots holds unchanged; its slot count now holds per machine.

## Auto-mode assumptions

- The farm's machine name comes from `internal/machinename` inside WSL2.
- The operator records the root `apt-get` update, install and held-lock answers on Septim before the implementation run (Open risks).
  An implementation run that finds them missing asks its parent for them before it writes the D8 tests that read them.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - test-shared-userns-flag-forces-fallback (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D14: a `tier0` test pins the farm queue's order by priority then arrival, `slots: all` and a slot count above the farm's both taking every farm slot, and the release of a grant that reaches a cancelled request; a `tier1` test kills a gate client mid-run and shows the farm ends its runner, and that a process which left the runner's process group is gone, before granting the slot again.
- Review: the runner drops to the run user's uid and gid before it starts a command (D11), a step the non-root mode leaves untested.
- Review: the runner's mount namespace is made private, through `Unshareflags`, before the runner mounts `/proc` (D11), a step the non-root mode leaves untested.
