## Goal

The farm server's start probes and lymfarm --probe

Takes: farm-runner-namespaces' namespace and mount steps and farm-runner-seccomp-env's filter step, which the namespace probe runs. D9 whole: the closed-port probe within 1 s, the namespace probe, the swap, wsl.conf interop and Windows-drive mount refusals read through one injected set, the cause lines, the wsl --update way forward on a failed seccomp step, and the down reason in lym gate status. Of D7 it builds the --probe flag: every start probe and the handshake's local self-check over a fixed test token, the handshake version printed on success, and one exit code for a machine probe failure and another for the binary's own failure. The recordings of /proc/swaps, /proc/mounts and wsl.conf the Constraints name, each with its source, date and version, go under internal/farmserve/testdata.
Delivers: A server that refuses to start on a machine set up wrongly, naming the cause; lymfarm --probe telling a bad machine from a bad binary.
Exports: lymfarm --probe and its two failure exit codes, which the start script of farm-pair-bootstrap and the update of farm-self-update read; the production readers of swaps, mounts and wsl.conf, which farm-provisioning's stand-in tests run over every recording.

## Scope

The part changes these packages:

- internal/farmserve (about 950 changed lines)
- cmd/lymfarm (about 80 changed lines)

## Decisions

### D9 — Probes decide up or down

The caller treats the farm as down when the protocol version differs after an update attempt, when the build ids differ while an update is pending or after a refused one (D7), or when provisioning has failed (D8).
At start the server probes that a connect to a closed loopback port is refused within 1 s, and that it can create the D11 namespaces, through the same `Unshareflags` step and private remount the runner's start uses, then make the runner's mounts and install its seccomp filter (D11).
It also refuses to start when `/proc/swaps` lists any swap, when `/etc/wsl.conf` lacks `[interop] enabled=false`, or when `/proc/mounts` holds a `drvfs` or `9p` mount whose source is a Windows drive (a drive letter and a colon).
The interop probe reads the setting, never the binfmt entry `/proc/sys/fs/binfmt_misc/WSLInterop`, which may stay registered for the whole VM whatever the distro sets.
A run's protection from interop does not rest on either: the runner masks `/run`, where WSL's init keeps its interop sockets, its environment never carries `WSL_INTEROP`, and its seccomp filter refuses an `AF_VSOCK` socket (D11), so a Windows program started through a surviving binfmt entry reaches no interop server.
Any probe failing stops the server with a line naming the cause; the probes read their paths and addresses through one injected set.
A failed seccomp step's line names `wsl --update` as the way forward, since WSL2's kernel ships with WSL.
`lym gate status` shows a down farm's reason.

Evidence: whether `[interop] enabled=false` removes the `WSLInterop` entry was not settled.
WSL's documentation (https://wsl.dev/technical-documentation/interop/) says that for WSL2 `mini_init` registers the interpreter at the virtual machine level;
the reviewer read `src/linux/init/main.cpp`'s `Initialize` writing the registration with no `InteropEnabled` check, and `src/linux/init/config.cpp` using `InteropEnabled` only for the non-VM registration and the VM mode's vsock listener, at no named version.
The probe rests on neither reading.

Rationale: the green record does not hold the toolchain, so a mismatched farm must be refused, not recorded (`docs/research/gate/septim-farm-study.md`); mirrored networking hangs a closed-port connect to its timeout (`docs/research/gate/septim-gate-measure.md`), so the server refuses to run under it; swap, Windows interop and a mounted Windows drive reach Windows without the network, so the server checks the D19 settings instead of trusting the doc.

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
  - down-farm-probe-reason-not-in-gate-status (class design, severity MEDIUM, open in rounds 1, 2)
  - probe-exit-5-untested (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D9: a `tier1` test shows the server refuses to start, naming the cause, when its closed-port probe hangs past 1 s through an injected probe address, and for each of a listed swap and a missing `wsl.conf` through injected probe paths, while Septim's `9p` mount of `drivers`, which has no drive letter, a swap list with no swap and Septim's `wsl.conf` pass; every probe content is a recording.
