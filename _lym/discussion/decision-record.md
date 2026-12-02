## Goal

The caller brings the farm server up to its own build

Takes: farm-core-connect's frozen handshake and update frame shapes, farm-start-probes' --probe, farm-pair-bootstrap's start script and its kept previous binary. D7 whole but the frozen frames and --probe, which those parts built: the caller reading the build id of the lymfarm beside its lym at each connect and sending that binary when the ids differ; the pending update granting no new request of any caller; no grant to a caller of another build id; the write, --probe, keeping the old binary as the previous one and re-exec with the same pairings once no run is active; the previous binary kept until the new server has connected once; a new server whose start probes fail execing the previous binary; a failed probe leaving the farm down for that caller with the cause; at most one update per 10 minutes.
Delivers: A rebuilt lym on the caller updates the farm with no copy by hand, and a bad build never replaces a working server.
Exports: none beyond D7's behaviour.

## Scope

The part changes these packages:

- internal/farmserve (about 800 changed lines)
- internal/farmlisten (about 350 changed lines)
- cmd/lymfarm (about 50 changed lines)

## Decisions

### D7 — A frozen handshake and self-update

The handshake (the token proof and a hello naming the server's build id and protocol version) and the update frames are frozen: no later build changes them.
A build id is the SHA-256 of a `lymfarm` binary: the caller reads the one installed beside its `lym` at each connect, and the server hashes its own binary at start.
When the two differ, the caller sends that binary over the connection.
While an update is pending, the server grants no new request of any caller, so its active runs end within the longest run's timeout; the farm reads as down for the updating caller until the swap.
The server never grants a run to a caller whose build id differs from its own.
Once it has no active run, the server writes the binary beside its own in the install directory and runs it with `--probe`.
On success it keeps its own binary as the previous one, puts the new one in place and re-execs it with the same pairings.
`--probe` runs every start probe of D9 and the handshake's local self-check, a proof made and checked over a fixed test token in memory, then prints the handshake version and exits 0.
A failure prints the cause and exits with one code when a start probe of the machine failed and another when the binary itself failed (its self-check, or a crash), so the start script tells a machine set up wrongly from a bad binary (D2).
The previous binary stays until the new server has connected to a caller once.
A new server whose start probes fail execs the previous binary instead of exiting, and the start script starts the previous binary when the installed one fails `--probe` (D2).
A probe that fails keeps the old binary, and the farm reads as down for that caller with the cause, until the caller's build changes.
A farm takes at most one update per 10 minutes; a caller still mismatched after that sees the farm down.

Bound: the update path runs only after a passed token proof (D5); it replaces only the server's own binary; two callers of different builds swap the server at most once per 10 minutes, each reads the farm as down while the other's build runs, and each swap holds every caller's new grants for at most the longest active run's timeout.
A frozen-frame change needs a new pairing, which the farm's down cause names: the new pairing's start script carries the new handshake version, and its next start replaces an installed server whose `--probe` prints another.

Rationale: the operator decided the caller brings the server up to date with no manual copy (parent decision, 2026-11-29); the probe keeps a binary that fails the start probes from replacing a working server, and the kept previous binary recovers a server that fails after its swap; a server that serves only its own build keeps every run's guards equal to its caller's (D12); the 10-minute bound limits swaps between two callers of different builds to one per 10 minutes.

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
  - F1 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D7: a `tier1` test connects a server of another build id; the caller sends its binary, the server probes, swaps and re-execs, and serves a run; a caller whose `lymfarm` differs only by a dirty-tree change is updated the same way; while the update is pending, a second caller's request is not granted; a binary whose probe fails leaves the old server running and the farm down with the cause; a new server whose start probes fail after its swap execs the previous binary, which serves the next run.
