## Goal

Pairing end to end: the start script fetches and probes lymfarm, and a running server joins new pairings

Takes: farm-core-connect's pair command, start script and server lock; farm-start-probes' --probe exit codes; farm-tier-run's run directories. Of D2 it builds the start script's run logic: CR stripping, the installed server's --probe and exec, the kept previous binary tried the same way, the stop with the cause and a key press on a machine failure, and the fetch over /dev/tcp from the first candidate that answers through the listener's bootstrap request, written to a temporary name, checked with sha256sum and --probe before the rename and exec, and deleted on a failed check; the bootstrap request serving only binaries a pairing of this hub named; the pairing handed on stdin; the root-only handoff socket through which a start finding the lock held hands its pairing to the running server and exits; and the drain of a running server handed a pairing of another handshake version, with the handing start waiting for the lock.
Delivers: One pasted command pairs a fresh distro: the start script fetches, checks and starts lymfarm, later starts reuse it, and a new pairing or a second start joins the running server without sweeping its live runs.
Exports: the listener's bootstrap request and the server's handoff socket.

## Scope

The part changes these packages:

- internal/farmserve (about 500 changed lines)
- internal/farmlisten (about 200 changed lines)
- internal/gatecli (about 450 changed lines)
- cmd/lymfarm (about 50 changed lines)

## Decisions

### D2 — Pairing: one generated command

`lym gate farm pair`, run on the caller, refuses on a hub whose `gate.farm.enabled` is false, naming `lym config gate --set farm.enabled=true` from the prime as the way forward.
Otherwise it creates the hub's farm token (256 random bits, in a per-machine file named by `internal/lymdirs`, mode 0600) if none exists, keeps a copy of the `lymfarm` installed beside its `lym` in the hub's farm directory under its SHA-256, starts the listener, and prints one command for the operator to paste once into a PowerShell window on Septim.
The hub has one token, and the farm keeps one pairing per hub.
The command pipes a fixed bash start script holding the pairing into `wsl -d Ubuntu -u root --`: the token, the kept binary's SHA-256 and handshake version, the install directory, and the caller's candidate addresses (its host name and its current LAN addresses, each with the listener port, never a loopback address).
The candidate list comes through one seam, which a test on one machine fills with a loopback address.
Inside WSL2 the piped bash strips carriage returns and writes the script to `start-<hub>` in the install directory, named by the hub's short name, mode 0700, creating the directory root-only when it is missing.
The command then creates a desktop shortcut named by the hub, whose fixed target is `wsl -d Ubuntu -u root -- bash <install directory>/start-<hub>`, and runs that target once.
From then on the shortcut starts the farm with no further input;
a new pairing of the hub is a new pasted command, which rewrites that hub's script, and another hub's pairing writes its own script and shortcut.
PowerShell creates the shortcut, since a command inside WSL2 reaches no Windows program once D19 turns interop off.
On each start the start script runs the installed server with `--probe` (D7) and execs it when the probe passes and prints the pairing's handshake version;
otherwise it tries the kept previous binary (D7) the same way, and otherwise it fetches the server.
A `--probe` that fails on the machine rather than the binary (D7's machine exit code) stops the start script before any fetch: it prints the cause and keeps the shortcut's window open until a key is pressed.
A fetch asks the first candidate that answers, over bash's `/dev/tcp`, for the binary of the pairing's SHA-256 through the listener's bootstrap request, which carries no token.
The start script writes the answer to a temporary name in the install directory, checks it with `sha256sum` against the pairing's SHA-256 and runs it with `--probe`;
only then does it rename the binary into place and exec it.
An answer that fails either check is deleted, never executed, and the start script tries the next candidate.
The start script hands the pairing to the server on stdin, never in argv (D11).
At start the server takes an exclusive lock in the install directory before anything else.
A server start that finds the lock held hands its pairing to the running server over a root-only unix socket in the install directory and exits, so a further pairing, or a second start of one, joins the running server.
The handoff message is frozen with the handshake (D7) and carries the pairing's handshake version.
A running server handed a pairing of another handshake version drains: it grants nothing new and exits once its active runs end, while the handing start waits for the lock and then runs.
The server keeps its pairings in its install directory, and the listener sends its current candidate addresses on every connect, so a changed address reaches the farm without a new pairing.
Typing an address by hand is never needed.

Bound: the bootstrap request serves only binaries a pairing of this hub named, by SHA-256, to anyone who names one, and the start script executes only a binary whose SHA-256 matches its pairing.
An observer of the LAN learns the server binary, built from the hub's own tree, and its digest, never the token; the binary's confidentiality rests on the closed network, as the tree's does (D5).
The token sits in the root-only start script inside WSL2, never in the shortcut; it passes once through the pasted command on Windows, whose PowerShell history may keep it.
It is no code, and it lets its holder run commands on Septim (D5).

Evidence: on Neve, `apt-cache show coreutils | grep ^Priority` printed `Priority: required`, and `dpkg -S /usr/bin/sha256sum` printed `coreutils-from-uutils: /usr/bin/sha256sum`, the coreutils implementation of Neve's Ubuntu 26.04.
That `sha256sum` sits in a required package on Septim's Ubuntu 26.04, the same release, which Ubuntu installs in every image, is inferred from Neve and was not checked on Septim; the D21 trial's fresh-distro pairing shows it.

Rationale: the operator decided that exactly one command is run on Septim, with no address typed by hand and nothing installed beyond the base distro (parent decision, 2026-11-29);
the parent then ruled, since no shortcut target holds the pairing, that the operator runs exactly one pasted command on Septim, once, and after that the shortcut starts the farm with no further input (parent decision, 2026-11-29); bash, `/dev/tcp` and `sha256sum` are in the base distro, so the first binary needs no other tool; a digest in the pairing lets the start script check the binary without sending the token, and a binary kept by digest keeps that check valid after the caller's `lymfarm` changes; the lock keeps a second start from sweeping a running server's live runs (D10).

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
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - draining-refusal-of-same-version-untested (class design, severity MEDIUM, open in rounds 1)
  - gatecli-doc-listener-bound-ignores-bootstrap (class consistency, severity MEDIUM, open in rounds 1)
  - gatecli-doc-stale-start-script-and-running-server (class consistency, severity MEDIUM, open in rounds 1)
  - handoff-loops-missing-from-declared-wakeups (class scope, severity MEDIUM, open in rounds 1)
  - handoff-socket-mode-untested (class design, severity MEDIUM, open in rounds 1)
  - kept-previous-server-start-untested (class design, severity MEDIUM, open in rounds 1)
  - next-candidate-after-failed-answer-untested (class design, severity MEDIUM, open in rounds 1)
  - second-handoff-during-drain-stays-blocked (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D2: a `tier1` test runs the start script carried by the command `lym gate farm pair` prints against a listener on loopback with no server installed; it fetches the server by digest, checks and probes it, and the server connects; a second start reuses the installed server; an installed server that fails `--probe` on the binary is fetched again, while one that fails on the machine stops the start script with the cause and no fetch; a bootstrap answer whose SHA-256 differs from the pairing's is deleted and never executed.
- D2: a `tier1` test shows a second start with a new pairing while a server runs adds the pairing to the running server and exits, and a live run's directory survives that start; that a pairing of another handshake version makes the running server drain and the new one start once it exits; and that `lym gate farm pair` on a hub whose `gate.farm.enabled` is false refuses, naming the way forward.
