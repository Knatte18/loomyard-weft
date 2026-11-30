## Goal

Farm core: lymfarm, the farmwire protocol, the farm dialling a hub listener, pairing's command and the gaterun move

Takes: The record, plus D7's frozen-handshake clause, which this part fixes for good: the token proof and a hello naming the server's build id (the SHA-256 of its own lymfarm binary) and protocol version, and the shape of the update frames and of D2's handoff message, frozen so no later build changes them; the provisioning facts of D8 travel after the frozen part. Of D1 it builds every clause: the gaterun move (child, watchdog, memory guard, process cap, tier memory cap lines, stray-file check, prebuilt lym and the run of rendered commands, moved whole by rename from internal/gatecli), the executor seam under the tier attempt with its local form, cmd/lymfarm with CGO_ENABLED=0 and its serve mode, the lym gate farm subtree with pair and listen, and the install step in tools/deploy writing lymfarm before lym (lym itself keeps CGO_ENABLED=1 for quarry). Of D2: pair's refusal while gate.farm.enabled is false, the token file, the kept lymfarm under its SHA-256 in the hub's farm directory, the candidate seam, the pasted PowerShell command with the shortcut and a start script that writes the pairing and execs the installed server, and the server's exclusive lock in the install directory, taken before anything else (a start finding it held exits naming the running server until farm-pair-bootstrap adds the handoff). Of D3: dialling every candidate in turn with name resolution at each dial, the 1 s to 30 s redial backoff, one held connection per caller, run-id multiplexing, the 64 KiB frame cap and the 5 s heartbeat with its 15 s silence; the 8 MiB per-run buffer is farm-tier-run's. D5 whole. Of D6: both keys in the gate module's ConfigSpec, pair writing 0.0.0.0 and a free port, the listener's bind-failure cause naming pair, pair picking a new port when the written one is held, and the farm slot count in the hello. The listener registers in internal/runproc under the hub's owner with a new role, as the Constraints ask; the rest of D4 is farm-tier-run's. Every path the Constraints list is named in internal/lymdirs here. D21: the run files the board note for the Septim trial.
Delivers: lymfarm built and installed beside lym; lym gate farm listen holding one authenticated, heartbeated connection with a farm that dials it over loopback, closing on a wrong token, a reflected challenge or a bad MAC; lym gate farm pair printing the command and writing gate.farm.listen; gatecli's tier attempt running through internal/gaterun behind the executor seam's local form, with no change in behaviour; PATTERN-cli-cobra naming cmd/lymfarm; the D21 board note.
Exports: internal/farmwire's frames, proofs, session keys and connection mux (the frozen handshake); internal/gaterun's attempt API, which the farm runner calls in farm-tier-run; the executor seam interface in internal/gatecli; the gate.farm.enabled and gate.farm.listen keys; the internal/lymdirs farm paths; the runproc listener role.

## Scope

The part changes these packages:

- internal/gaterun (about 700 changed lines)
- internal/gatecli (about 900 changed lines)
- internal/gateslot (about 120 changed lines)
- internal/farmwire (about 1200 changed lines)
- internal/farmserve (about 700 changed lines)
- internal/farmlisten (about 700 changed lines)
- cmd/lymfarm (about 100 changed lines)
- internal/lymdirs (about 120 changed lines)
- internal/runproc (about 20 changed lines)
- tools/deploy (about 80 changed lines)

## Decisions

### D1 — A farm server program, shared packages and the caller's verbs

The farm server is its own program with its own binary, `cmd/lymfarm` (new), never a `lym` subcommand.
It has a serve mode and a runner mode, which only the serve mode starts, and a `--probe` flag (D7).
The wire format lives in `internal/farmwire` (new), standard library only.
The farm side lives in `internal/farmserve` (new) and the caller-side listener in `internal/farmlisten` (new).
The tier attempt's machinery moves from `internal/gatecli` into `internal/gaterun` (new), which both `lym` and `lymfarm` call: the tied child, CPU watchdog, memory guard, process cap, tier memory cap, stray-file check, prebuilt `lym` and the run of rendered commands.
`lym`'s caller-side verbs mount under `lym gate farm` in `internal/gatecli`: `pair` and `listen`.
`internal/gateslot` gains the farm lease and the chooser; `internal/gatecli` gains the executor seam.
`lymfarm` is built with `CGO_ENABLED=0`, so it is static and needs no glibc on Septim.
`lymfarm` is built and installed beside `lym` by the same step that installs `lym`, so both come from one build;
the step writes `lymfarm` before `lym`, so an installed `lym` never finds an older `lymfarm` beside it.

Rationale: the operator decided the farm server is its own program, not `lym` (parent decision, 2026-11-29); one shared package keeps the farm's guards the same code as the local ones; the server, listener and wire format are separate so each is tested on its own and the leak bounds have one owner; a static build keeps the caller's newer glibc from deciding whether the server starts on Septim.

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

### D3 — The farm dials out, finds the caller and holds one connection

The server dials each candidate of each pairing in turn, resolving names at every dial through WSL2's resolver, which forwards to Windows' DNS, and holds one TCP connection per caller.
It redials after a loss, a caller restart or Septim waking from sleep, with a backoff from 1 s to 30 s.
Every run between that farm and that caller travels over the held connection as frames tagged with a run id, multiplexed by `internal/farmwire` (new).
A frame holds at most 64 KiB, and heartbeats go out between frames, every 5 s from both ends; 15 s of silence ends the connection.
The listener buffers each run's incoming frames up to 8 MiB; a run whose gate client does not drain its buffer is cancelled (D12) instead of stalling the connection.
The caller never connects into Septim.

Rationale: WSL2 on NAT reaches out without a portproxy, firewall rule or changing address (the entry's bound), and receives no LAN broadcast, so the farm finds the caller from names and addresses the pairing and each connect hand it; the frame cap and per-run buffer keep one large upload or one stalled client from starving the heartbeat and every other run.

### D5 — Mutual token authentication and frame integrity

On connect each end sends a challenge and proves the pairing's token to the other before any other frame.
Each proof is HMAC-SHA256 under the token over the prover's role label, `farm` or `caller`, and both challenges, so a reflected challenge yields a proof of the wrong role.
Both ends derive two session keys from the token and the two challenges, one per direction.
Every later frame carries an HMAC-SHA256 under its direction's session key over its direction, sequence number, run id, type and body; a frame that fails it closes the connection.
A failed proof closes the connection and is logged on both ends without the token.
The stream is not encrypted.

Bound: anyone holding the token can run commands on Septim as the farm's run user and receive what the caller sends, as an SSH key would allow; the tree is readable to anyone who can watch the LAN, so its confidentiality rests on the closed network the operator confirmed.

Rationale: the listener hands the worktree to whoever passes as the farm, and the farm runs whatever the caller sends, so both directions need proof, and the frames after the proof need integrity so no one injects or reflects a command.

### D6 — The hub opts in; the machine switches it

The hub file gains `gate.farm.enabled` (hub-only, default false).
The machine layer gains `gate.farm.listen` (host and port, default empty), which `lym gate farm pair` writes when it is empty: the wildcard address `0.0.0.0` and a free port, which pair picks by binding port 0 and keeping the port it got.
Pair never writes the host name or one LAN address: a host name can resolve to loopback alone, and a written address that later changes would fail the bind (D3).
When the listener cannot bind the written port, its cause in `lym gate status` names `lym gate farm pair` as the way forward, and pair, finding the port held, picks a new free port the same way, writes it and prints a new command.
A tier run goes to the farm only when both are set and the listener reports a farm up.
The local slot count stays `gate.slots` on the machine layer; the farm's count is the server's, sent in its hello: by default two slots per 16 hardware threads, at least one.
Messages name the keys in full through `configengine`'s key-name helper.

Bound: a wildcard listener answers on every interface of the caller's machine;
what it serves there is guarded by D5's proof and by the bootstrap request serving only binaries a pairing named (D2).

Evidence: on Neve, `getent hosts Neve` prints `127.0.1.1 Neve`, from `/etc/hosts`.
Go's `net.Listen` documentation (`src/net/dial.go`, go1.26.8) says a host name gets a listener on at most one of the host's IP addresses.

Rationale: the entry has a hub opt in; reachability and the local count belong to the calling machine; an empty machine key turns the farm off without editing the hub file; a port the kernel hands out keeps two hubs on one machine from picking the same one; the bench estimates two four-core slots on Septim's 16 threads (`docs/research/gate/septim-gate-bench.md`).

### D21 — A board note for the Septim trial

The run files one board note, not a task: the trial on Septim of the pairing from a fresh base distro, the start probes on a Septim set up as D19 says, two concurrent runs with their peak memory beside a full RAM root, a night idle and a wake from sleep, verdict parity with Neve on one tree, a listing of what changed on WSL2's disk across a run, whether `/mnt/wslg` is still mounted once `guiApplications=false` is set, and a comparison of a real `apt-get update` and install, including a held-lock answer, run as root with their recordings.

Rationale: the entry lists these as not yet measured, and only the operator can start the farm.

### Added after Discussion (parent, 2026-11-29): Septim recordings for D9, D11 and the stand-ins

Decision: The operator ran, in WSL2 on Septim (user henri, 2026-11-29): grep -E 'drvfs|9p' /proc/mounts; cat /etc/wsl.conf; grep Seccomp /proc/self/status. Output, verbatim: /proc/mounts holds one 9p line and no drvfs line: 'drivers /usr/lib/wsl/drivers 9p ro,nosuid,nodev,noatime,aname=drivers;fmask=222;dmask=222,cache=5,access=client,msize=65536,trans=fd,rfd=8,wfd=8 0 0'. /etc/wsl.conf: '[boot] systemd=true / [user] default=henri / [automount] enabled=false / [interop] enabled=false appendWindowsPath=false' (one key per line in the file). /proc/self/status: 'Seccomp: 0' and 'Seccomp_filters: 0', so Septim's WSL2 kernel has seccomp. These are the recordings the stand-ins read; no Windows-drive drvfs line exists on Septim, since automount is off, so a drvfs recording is not needed while D19 keeps automount off.

Rationale: Replaces the Auto-mode assumption that the operator records these on Septim before the implementation run, and settles the unverified seccomp premise of D9 and D11.

### Added after Discussion (parent, 2026-11-29): Septim runs Ubuntu 26.04

Decision: Septim's WSL2 distribution is Ubuntu 26.04.1 LTS (resolute) from 2026-11-29, kernel 6.6.87.2-microsoft-standard-WSL2; the farm's setup and its apt answers target 26.04.

Rationale: The operator upgraded Septim from 24.04.5 after the earlier recordings; the kernel is unchanged, so the seccomp and mount recordings stand.

### Added after Discussion (parent, 2026-11-30): The farm test start lives in lymbin, whose os/exec bound widens to lymfarm

Decision: Plan-Review round 1 F1 takes option 2: no new kit farmkit. The namespace start of a built lymfarm or its start script, in an unprivileged user and mount namespace and ended at cleanup, goes into lymbin, the kit already allowed to spawn the binaries it builds. lymbin's os/exec bound widens from the go build of ./cmd/lym to also the go build of ./cmd/lymfarm and that start. Card 12 drops farmkit from its Create list and adds under Edit: internal/testkit#TestEnforcement_TestkitInvariant (lymbin's widened bound), internal/testkit/doc.go (the exempt-kit sentence) and pattern/PATTERN-test-isolation.md (lymbin's widened bound).

Rationale: Under unattended autonomy the parent takes the narrower reading: widening an existing exemption keeps the set of process-spawning kits unchanged, where option 1 adds a fourth exempt kit.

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

- WSL2 resolves the caller's host name only through its DNS forwarding to Windows, unverified on Septim; a caller whose address changed while the farm was down, with a host name that does not resolve, stays unreachable until a new pairing.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - candidate-list-persistence-untested (class design, severity MEDIUM, open in rounds 1)
  - frame-type-numbers-unpinned (class design, severity MEDIUM, open in rounds 1)
  - listen-accepts-short-token (class design, severity MEDIUM, open in rounds 1)
  - listener-liveness-trusts-recorded-pid (class design, severity MEDIUM, open in rounds 1)
  - live-listener-kept-after-token-change (class design, severity MEDIUM, open in rounds 1)
  - pair-ok-while-listener-start-fails (class design, severity MEDIUM, open in rounds 1)
  - printed-pair-command-untested (class design, severity MEDIUM, open in rounds 1)
  - shortcut-target-and-arguments-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1, D3, D5: a `tier1` test starts a real farm server built from `cmd/lymfarm` (new) and `lym gate farm listen` on one machine over loopback; the farm dials, both ends authenticate, a wrong token on either side closes the connection with no other frame exchanged, a reflected challenge fails the proof, and a frame with a bad MAC closes it.
- D1: a `tier1` test builds `lymfarm` as the install step does and reads `CGO_ENABLED=0` from its build info.
- D2: a `tier0` test pins that, for a pairing with the longest candidate list, the shortcut target in the command `lym gate farm pair` renders is exactly `wsl -d Ubuntu -u root -- bash <install directory>/start-<hub>` and holds no token, digest or candidate, and that the token travels only in the piped start script.
- D3: a `tier1` test shows the server tries the next candidate when the first refuses, and that after a restart of the listener on another port named in the last connect's candidates it reconnects with no new pairing.
- D6: a `tier0` test pins that `lym gate farm pair` writes a wildcard listen address, and that the rendered candidates hold no loopback address.
- Review: the board holds the D21 note for the Septim trial.

## PATTERN changes

- `PATTERN-cli-cobra` — changes: Adding or wiring a CLI module: a cobra subtree under one root in `cmd/lym/main.go`; standalone wiring only through `internal/cliwire`; the farm server `cmd/lymfarm` (new) is the one other program. (test)
- `PATTERN-test-isolation` — changes: lymbin's os/exec exemption covers the go build of ./cmd/lym and ./cmd/lymfarm, and starting a built lymfarm or its start script in an unprivileged user and mount namespace, ended at cleanup. — added after Discussion (parent, 2026-11-30)
