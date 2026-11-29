# Gate runs on a LAN machine: Septim takes gate slots through a farm server in WSL2

## Goal

Let a hub send `lym gate test` tier runs to a farm: Septim's WSL2, where a farm server dials out to the hub's machine and holds the connection.
The operator pastes one command on Septim, once; from then on a Windows shortcut starts the farm with no further input, and the farm finds the caller, reconnects, updates itself and is provisioned by the caller on its own.
One gate slot pool spans the caller's machine and the farm, each with its own slot count, and each tier run goes where it is expected to finish first.
The caller keeps scope, the counter, records, the failure report and the fixer; the farm runs the tier's rendered commands on a copy of the worktree in RAM and streams the `go-json` output back.
Nothing of the code leaves Septim's WSL2, and a farm that is down, mismatched or lost costs at most one local rerun.

## Scope

In:

- The pairing command and its bootstrap, the farm server program `cmd/lymfarm` (new) and its self-update, and the runner it starts per run.
- Provisioning the farm from the caller: the Go toolchain, and the OS packages a tier run needs.
- The caller side: a hub listener the farm dials, a farm lease in `internal/gateslot`, the expected-finish chooser, and an executor seam under the tier run with a local and a farm form.
- The wire protocol: a frozen handshake, framing, mutual token authentication, frame integrity, heartbeat and the result message.
- Config keys for the hub opt-in and the machine's listen address.
- The host in run records, `lym gate status` and `lym gate report`.
- The leak bounds the farm enforces in code: RAM root, redirected environment, loopback-only network namespace, masked host sockets, no vsock socket, no swap or drive mount, interop off in `wsl.conf`, no core dumps, no logged output.
- An operator doc for Septim's one-time setup: `.wslconfig`, `wsl.conf` and the shortcut.
- The glossary line for farm.

Out:

- Work hubs and C#: the `vstest` counter, TRX return, the .NET SDK and NuGet shipping.
  The entry builds for loomyard from Neve first; work hubs wait for OSL-1046 on the LAN and the employer's approval.
- Non-tier slot holders (card `**Verify:**` lines, drift, red-first, `--copies`, the batch key's guard step, the plan lint's type load, `cmd/testtiming`) and a nested `lym gate test` that inherits its parent's slot: they stay local.
- Detecting sleep, Windows updates or desktop use on Septim.
- The trial on Septim (two concurrent runs, a night idle, the disk-leak listing): filed as a board note, since only the operator can start the farm.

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

### D4 — A hub listener on the caller's machine

`lym gate farm listen` is one long-lived process per hub, registered in `internal/runproc` under the hub's owner with a new role, which hibernate and hub stop end like the hub's other servers.
It listens on the machine layer's `gate.farm.listen` address for the farm and the bootstrap request, and on a unix socket under the hub's gate directory for the hub's own gate calls.
It accepts one authenticated farm at a time and refuses a second while one is up.
`lym gate farm pair` and a `lym gate test` call in an opted-in hub start it when it is not running, under a single-instance lock, as `lym board serve` is started.
When its binary is replaced or `gate.farm.enabled` or `gate.farm.listen` turns it off, it drains: it refuses new leases and exits once its active farm runs end.
A listener that cannot bind its address exits with the cause, which `lym gate status` shows; the hub's farm is then down.
The unix socket's messages carry the `internal/farmwire` (new) protocol version, and a gate call whose version differs runs locally.
Gate calls reach the farm only through it.

Bound: a drain lasts at most the longest active run's timeout; a run cut by hibernate or hub stop costs one local rerun (D17).

Rationale: a gate call is short-lived and many run at once, so the farm needs one fixed address to dial and one holder of the farm's state; a drain keeps a routine `lym` rebuild from cutting runs in flight.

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

### D8 — Provisioning from the caller

The farm's hello carries the Go version it holds, its `git --version` and `tmux -V` lines, and the OS packages it has of those the caller names.
When the farm lacks the caller's exact `go env GOVERSION`, the caller sends its own Go distribution (its `GOROOT`) once, with every symbolic link resolved: each link's target content travels in its place.
The server keeps the result in its Go directory (D11) by version.
The caller names the OS packages a tier run of its hub needs: `gcc`, `git`, `tmux` and `jq` for loomyard.
When any is missing, or git or tmux fails `toolfloor.CheckGit` or `toolfloor.CheckTmux`, the server, running as root, installs it from the distro's own package sources before it grants any slot.
The install runs `apt-get update`, then `apt-get -o DPkg::Lock::Timeout=300 install -y --no-install-recommends <packages>`, both with `DEBIAN_FRONTEND=noninteractive`.
A held lock is waited on for at most 300 s, a named constant: the install's option waits on the dpkg lock, and the server runs `apt-get update` again every 5 s while its output names a held lock, within the same bound.
A failed install marks the farm down for that caller with the package and the cause.
Neither toolchain nor package travels from the farm, and no tier run starts an install.

Bound: the server installs only packages the caller names that match `[a-z0-9][a-z0-9+.-]*`, from the distro's configured sources, never a file the caller sends; a Go distribution the caller sends is kept only under the Go directory and named by its version.

Evidence: Septim's WSL2 reached the internet in the measurement, where `go mod download` grew its module cache (`docs/research/gate/septim-gate-measure.md`); the measurement's 52 failures came from a missing `jq`, and Septim's git 2.43 and tmux 3.4 met the floors under Ubuntu 24.04, before its upgrade to 26.04.
On Neve, `go env GOROOT` printed `/usr/lib/go-1.26`, which `dpkg -S /usr/lib/go-1.26/bin/go` names as Ubuntu's `golang-1.26-go`;
`ls -la /usr/lib/go-1.26` shows `api`, `lib`, `misc`, `src` and `test` as relative links into `../../share/go-1.26/`.
`du -sh` prints 77M for it and `du -shL` 264M, and `file -L` prints `statically linked` for `bin/go` and the `compile`, `link`, `cgo` and `vet` tools.

Rationale: the operator decided the caller provisions what a tier run needs, so nothing is installed by hand beyond the base distro (parent decision, 2026-11-29); the caller's binaries of gcc, git or tmux are built against the caller's release, which the farm's need not match, so they are never shipped, while a Go distribution's binaries are statically linked and run on the farm once its links are resolved; a fresh distro's package lists may be empty, and nobody answers a prompt on the farm.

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

### D10 — The tree travels whole into a RAM root, with no checkout

The farm's RAM root is a tmpfs the server mounts at `/srv/lf` with `size=16g`, both named constants in `internal/lymdirs`, sized for Septim's 30 GB with 24 GB given to WSL2 (D19).
A server start that finds a tmpfs already mounted at the RAM root, left by a killed server or by the server before a re-exec (D7), reuses it:
it sets the mount's size again with a remount and never mounts a second tmpfs over it.
A remount the kernel refuses, since the root holds more than the new size, leaves the old size in place and is logged; the start goes on, and D13's trims bring the contents down.
A run gets its own run directory there, with a four-character name, split into `tree`, the worktree the tar unpacks into, whose path the slot grant returns, and siblings for the runner's slot pool, `HOME` and `TMPDIR`.
The runner opens an `internal/lymtemp` root in the run's `tmp` sibling, so a command's `TMPDIR` is a path such as `/srv/lf/<run>/tmp/lym-<uid>/r<4>`:
at most 32 characters for a uid of up to five digits, which leaves the rest of the 108-byte unix socket path limit to a tmux socket a test makes below it.
The caller sends the files git lists as tracked or untracked and not ignored, uncommitted edits included, as one tar stream through a new `internal/gitrepo` helper.
With them go the worktree's `info/exclude` patterns and, when it is set, those of the caller's `core.excludesFile`.
The farm runs `git init` in `tree`, writes both sets of patterns to its `info/exclude` and commits nothing: the repository holds no history or object of the caller's.
When a run ends, is cancelled, loses its connection or its runner crashes, the server ends the run's namespaces (D12), frees the slot once they are empty, and only then deletes the run directory.
Leftovers of a killed server are deleted at server start from that one mount, once the server holds its lock (D2).
Before granting a slot the server checks the RAM root's free space against 4096 MB; when short it trims (D13) and answers busy while still short.

Evidence: a `go build` in a fresh `git init` repository with no commit exits 0 with go1.26.8, and `go version -m` on the result lists `vcs=git` and `vcs.modified=true` and no `vcs.revision`.

Rationale: the entry forbids a checkout and asks for the worktree with uncommitted edits; an empty repository lets the stray-file check diff untracked files as it does locally and lets tests that run `git status` pass, which `TestFailBatch` failed without (`docs/research/gate/septim-gate-bench.md`); the `tree` subdirectory keeps the runner's own files out of the stray-file check, which lists every untracked file under the root; `/dev/shm` defaults to half of WSL2's memory, under the cache bound and the free-space floor together, so the server mounts a root of its own size.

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

### D12 — The seam sits at the tier attempt; the farm runner holds the guards

The executor seam wraps one attempt of one tier: for a farm attempt, the prebuilt `lym`, the stray-file check and the commands all run on the farm, and the caller runs none of them locally; a local attempt runs as today.
`internal/gaterun` (new) splits a farm attempt between the two ends.
The caller narrows `{test_targets}` and renders the tier's commands as today, against its own worktree, and sends a copy rewritten for the farm:
a tier `dir` inside the worktree and an env value naming a path under the worktree are rewritten under `tree`, and a tier whose `dir` lies outside the worktree runs locally.
Only the sent copy is rewritten: the caller's own rendered commands and invocation dirs stay for the record's `Command` and `RunDir` and for `emptyTierFailure`, which resolves the dirs on the caller's machine.
With the rendered commands it sends the guard settings the attempt reads from the call: `gate.busy_quit_sec`, `gate.memory_quit_mb`, the sample period, and whether the watchdog and the memory guard are on for the call, the watchdog being off for `-bench` or `-fuzz`.
The runner runs the rendered commands under the guards, through the same code a local attempt runs, and streams their raw output.
The caller's counter reads that output and builds the record, the failures and the inputs of `runnerCrash` and `stoppedOnSlicePressure`.
For each run the server starts its own binary in its runner mode inside the run's namespaces (D11); it matches the caller's build (D7).
The runner builds the prebuilt `lym` with `-buildvcs=false`, stamping the caller's revision and modified flag, sent with the tree, through `-ldflags -X` into a variable `internal/buildvcs` reads when a build carries no vcs settings;
prebuilt binaries are kept in the RAM root by content hash.
It holds a one-slot `internal/gateslot` pool in the run's pool sibling (D10), so a nested `lym gate test` inherits a slot as it does locally.
It applies the caller's timeout plus a grace, and ends its process tree when its input closes.
Its output and its guards' stop lines go back as output frames, ending in one result message.
The message holds the exit code, the guard facts the caller's counter needs (each guard kill with its slice-pressure flag, the process-cap line, the memory-cap line and whether the runner's timeout fired), stray files, a flag when the RAM root's free space fell under 256 MB during the run, and timings.
The caller records `TimedOut` from that flag; its own deadline for a farm attempt is the timeout plus twice the grace, and an attempt it ends is no verdict (D17).
The server ends a run by killing its PID namespace's init, after which the kernel kills every process in the namespace, tmux servers and detached daemons included.
It does so when the run is cancelled, its connection is lost or its runner exits, and frees the slot only once the namespace is empty.

Rationale: a runner of the caller's build carries the caller's guard code, so the farm's guards never drift from the caller's; the caller keeps the counter, so the farm sends raw output and guard facts, never counts; a dropped connection alone must not be trusted to end a command; a process a test detaches leaves the runner's process group but never its PID namespace; a local stray check during a farm run would blame the run for files local work made; the farm's tree has no commit, so without the caller's identity a test reading the prebuilt binary's build identity would see another one than it does locally.

### D13 — Build and module caches stay in RAM, bounded

`GOCACHE` is one directory in the RAM root shared by every run of the farm.
The cache, the prebuilt binaries and the logs share one bound, 8192 MB by default.
When a grant finds them over the bound, or the RAM root's free space under its floor (D10), the server grants no new slot until its active runs end, then removes the least recently used files, never a binary in use, until they are under three quarters of the bound.
`GOMODCACHE` is in the RAM root; the runner sets `GOPROXY` to the file proxy at its `cache/download`, `GOSUMDB` off and `-mod=readonly`.
At grant the caller sends the `cache/download` entries of modules its `go.sum` names that the farm reports missing, from its own module cache.
Before sending, the caller runs `go mod download` for the missing modules its own cache lacks;
a module it still cannot send is a pre-run failure, and the tier runs locally (D17).

Bound: a trim holds new grants back for at most the longest active run, and the farm's queue report carries the hold;
a held call moves local under D15's move margin, or falls back under D17 on a busy answer.

Evidence: Go's module reference (Go 1.26, "Module proxies", serving from a file system) states a module cache's `cache/download` directory serves as a `GOPROXY` through a `file://` URL.

Rationale: the entry keeps the build cache in RAM, and warm `tier1` ran 48 s faster than cold (bench); a `tier1` cache reached 2.3 GB after one cold run and each `lym` build adds a prebuilt binary, so they need a bound inside tmpfs, which a farm kept busy would never reach if the trim waited for idleness on its own; modules travel from the caller, so Septim needs no module source for a run, and a module the caller lacks must not turn into a failed test.

### D14 — The farm lease and its queue

`internal/gateslot` gains a farm lease beside the local `gateslot.Pool` lease: the call asks the listener, which asks the farm, for the tier's slot count, and sends its expected farm run time (D15) with the request.
A slot count above the farm's is clamped to the farm's count, and `slots: all` means every slot of the chosen machine.
The farm queues requests by the caller's slot priority (lock holder, implementer, other), then by arrival.
A call queued on the farm holds no local priority ticket; its Wait record gains the farm's host, which `lym gate status` alone reads.
A farm lease or request ends when the call releases or cancels it, when its gate client's socket closes, or when the connection is lost; the listener then cancels the run by id, and the farm ends its runner (D12).
A grant that reaches a request already cancelled is released at once.

Rationale: the entry's one pool spans both machines with a count each; the priority order keeps parent lock holders first on the farm as they are locally; a dead client must not leave a runner holding Septim past its slot count.

### D15 — The expected-finish chooser

Before acquiring, and once a second while waiting, the call estimates for each machine its expected finish: the expected wait plus the expected run time.
The expected run time on a host is the median `WallSec` of the last 20 records on that host of the same tier and gate key that ran to a verdict (not carried, abandoned or no-verdict).
With fewer than 3 such records it takes the same tier's records on that host of every gate key, then the other host's figure; with none at all it assumes the two equal.
The expected wait simulates that machine's queue.
Locally that is the free slots, the holders' starts with their tiers' medians, and the pool's priority tickets of equal or higher priority, counted as ahead.
The pool keeps its tickets in its hub-wide queue directory.
Every waiter, `PriorityOther` included, holds a ticket while it waits, and each ticket gains its tier and gate key;
a rank-0 ticket outranks nobody, since a waiter is outranked only by a ticket of a rank above its own.
The chooser counts only a ticket whose lock a live waiter holds, and removes an unheld ticket of any rank once it is older than the pool's stale-ticket age, so a crashed waiter counts as ahead of nobody.
`Holder` gains the gate key, so each local holder's expected run time is the median of its own tier and gate key.
On the farm it is the farm's queue report, which gives each holder's start and the expected run time its caller sent, and a hold for a trim (D13) or an update (D7), which counts as ahead until the last active run's expected end.
The call queues on the machine with the earlier finish, the farm on a tie, and moves to the other when the other's finish becomes earlier by at least 10 %; moving cancels the request it leaves.
A started run never moves.
The chooser is one pure function in `internal/gateslot`.
The detached front's wait cap weighs whole calls by call id; a call counts toward a host's figure only when every tier it ran to a verdict ran on that host, its no-verdict attempts left out, and the cap takes the longer of the two hosts' medians.

Bound: the farm is a candidate only while D6 holds and the farm is up (D9); a call with no farm candidate acquires locally exactly as today.

Rationale: the operator asked for the machine expected to finish first, from each machine's history for the tier plus its queue wait; keying by gate key keeps narrow card runs from making whole-tree runs look slow; the 10 % margin stops a waiter from flapping between queues; Wait records hold no priority and live per worktree, while the tickets already order the hub's waiters.

### D16 — Every tier may go; nothing else does

A `go-json` tier run of `lym gate test` may go to the farm, `tier0` included.
A `vstest` tier, a tier that sets `shared_build`, a call that inherits its parent's slot and the non-tier holders stay local; a `shared_build` tier's build step thus runs under a local lease as today.

Rationale: the operator allowed every tier since the tree is sent anyway; work hubs and their counter are out of scope; the shared build step runs once per call on the caller, so a tier that needs it stays with it.

### D17 — Falling back

Before a run starts, any failure (no farm, a refused or busy grant, a failed tree send, a module the caller cannot send) runs the tier on a local slot, with one line naming the cause.
A farm attempt that ends without a result message, or whose result carries the low-free-space flag, is no verdict: the call writes the attempt's record with its host and a no-verdict outcome and never records it as a failed test.
A no-verdict farm attempt and a farm attempt that `retryTier` would rerun (a runner crash, a shortage or slice pressure) are rerun once, locally.
The rerun runs outside the farm attempt's lease: the call releases the farm lease and acquires a local lease of the tier's slot count, with its own Wait record, and takes the rerun's untracked-file listing once that lease is held.
That rerun is the tier's one rerun in the call, the one `retryTier` allows today, whatever it ends in.

Bound: one rerun per tier per call, on the caller's machine.

Rationale: the entry's rule; a lost or full farm costs one rerun, never a false red; a local run holds local slots (`PATTERN-gate-slot`), and a listing taken before the farm attempt would blame the rerun for files local work wrote meanwhile.

### D18 — The host in records, status and report

`gateslot.RunRecord` gains `Host`, the machine name the tier ran on, and the farm attempt's transfer seconds; a record without `Host` reads as the caller's machine.
`WallSec` of a farm run spans slot grant to result, the transfer included.
`lym gate status` names each held slot's host and shows the farm: up or down with its reason, its slots, holders and queue length.
`lym gate report` splits its figures by host.

Rationale: the entry's bound; without the host, two machines' timings mix, and D15 reads them per host.

### D19 — The operator's setup doc

A new doc, `docs/gate-farm.md` (new), covers Septim's one-time setup: `.wslconfig` with `networkingMode=nat`, `vmIdleTimeout=-1`, `swap=0`, `memory=24GB` and `guiApplications=false`; `wsl.conf` with `[automount] enabled=false` and `[interop] enabled=false`; turning off Windows hibernation and fast startup; running `lym gate farm pair` on the caller and pasting its command once into a PowerShell window on Septim, which writes the start script and creates the desktop shortcut; and the caller's inbound port.
It states that the farm installs its own packages, toolchain and updates, and that the server refuses to start while swap or a mounted Windows drive is on, or while `wsl.conf` lacks `[interop] enabled=false`, with the cause shown in the shortcut's window.

Rationale: Windows holds only `.wslconfig`, `wsl.conf`, its power settings and the shortcut, which no test reaches; the operator needs one place for them.

### D20 — Glossary: farm

The glossary in `internal/heddleengine/glossary.md` gains: "**farm**: a machine outside the hub that runs the hub's gate tier runs, through a farm server paired with the hub. Never: worker, build server."

Rationale: the task adds the term, and board entries already use it.

### D21 — A board note for the Septim trial

The run files one board note, not a task: the trial on Septim of the pairing from a fresh base distro, the start probes on a Septim set up as D19 says, two concurrent runs with their peak memory beside a full RAM root, a night idle and a wake from sleep, verdict parity with Neve on one tree, a listing of what changed on WSL2's disk across a run, whether `/mnt/wslg` is still mounted once `guiApplications=false` is set, and a comparison of a real `apt-get update` and install, including a held-lock answer, run as root with their recordings.

Rationale: the entry lists these as not yet measured, and only the operator can start the farm.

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

- A test may fail on the farm alone through timing, `/proc`, cases the farm's git version skips or WSL differences; each reaches an agent as a real failure.
  `gate status` and the record's host let an agent see where it ran.
- A WSL2 shutdown empties the RAM root, so the next runs are cold.
- The 10 % margin, the 20-record median and the 8 MiB per-run buffer are first values, unmeasured on a two-machine queue.
- The RAM root's 16 GB and WSL2's 24 GB are first values: with no swap, a RAM root filled to its floor leaves about 12 GB for two runs whose peak memory is unmeasured, and an oversized tmpfs can deadlock the machine (`docs/research/gate/septim-farm-study.md`); the D21 trial measures it.
- Card `**Verify:**` lines stay local, so implementer rows gain only through their tier calls.
- WSL2 resolves the caller's host name only through its DNS forwarding to Windows, unverified on Septim; a caller whose address changed while the farm was down, with a host name that does not resolve, stays unreachable until a new pairing.
- The installer stand-in's update, install and held-lock answers are recorded as root on Septim's Ubuntu 26.04, and the parent must ask the operator for them before the implementation run.
  As root in WSL2 on Septim, on a distro that lacks `jq`, the operator records in this order, each as `<command> >stdout 2>stderr; echo $? >exit` in a directory of its own:
  the update answer, `apt-get update`;
  the held-lock answers, `apt-get update` and `DEBIAN_FRONTEND=noninteractive apt-get -o DPkg::Lock::Timeout=0 install -y --no-install-recommends jq`, while a second root shell holds the locks through `apt-get -o 'APT::Update::Pre-Invoke::=sleep 120' update` and then `apt-get -o 'DPkg::Pre-Invoke::=sleep 120' install --reinstall -y base-files`;
  and the install answer, the same install command with `DPkg::Lock::Timeout=300`.
  That those hooks run while apt holds its locks is unverified: an answer whose output names no held lock is no held-lock answer, and without one D8's held-lock retry is left to the D21 trial.
  Beside the answers go the outputs of `apt-get --version | head -1`, `grep VERSION= /etc/os-release`, `uname -r`, `date -u` and `cat /etc/wsl.conf`, the last so the `wsl.conf` recording holds the file's own lines.
  The operator pastes each file to the parent, as for the added Septim entry, and the parent commits them verbatim under `internal/farmserve/testdata/apt-get/` (new) on the task branch.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 4: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-4-review.md; fixer report: _lym/reviews/discussion/round-4-fixer-report.md.
  - core-dump-limit-lowerable-by-run (class design, severity BLOCKING, open in rounds 4)
  - gate-farm-pattern-text-narrower-than-decisions (class consistency, severity BLOCKING, open in rounds 1, 4)
  - remount-pass-fails-on-hidden-mounts (class design, severity BLOCKING, open in rounds 4)
  - stand-ins-lack-recording-and-contract-test (class design, severity BLOCKING, open in rounds 3, 4)
<!-- /lym:carry-over Discussion-Review -->

## Acceptance criteria

- D1, D3, D5: a `tier1` test starts a real farm server built from `cmd/lymfarm` (new) and `lym gate farm listen` on one machine over loopback; the farm dials, both ends authenticate, a wrong token on either side closes the connection with no other frame exchanged, a reflected challenge fails the proof, and a frame with a bad MAC closes it.
- D1: a `tier1` test builds `lymfarm` as the install step does and reads `CGO_ENABLED=0` from its build info.
- D2: a `tier0` test pins that, for a pairing with the longest candidate list, the shortcut target in the command `lym gate farm pair` renders is exactly `wsl -d Ubuntu -u root -- bash <install directory>/start-<hub>` and holds no token, digest or candidate, and that the token travels only in the piped start script.
- D2: a `tier1` test runs the start script carried by the command `lym gate farm pair` prints against a listener on loopback with no server installed; it fetches the server by digest, checks and probes it, and the server connects; a second start reuses the installed server; an installed server that fails `--probe` on the binary is fetched again, while one that fails on the machine stops the start script with the cause and no fetch; a bootstrap answer whose SHA-256 differs from the pairing's is deleted and never executed.
- D2: a `tier1` test shows a second start with a new pairing while a server runs adds the pairing to the running server and exits, and a live run's directory survives that start; that a pairing of another handshake version makes the running server drain and the new one start once it exits; and that `lym gate farm pair` on a hub whose `gate.farm.enabled` is false refuses, naming the way forward.
- D3: a `tier1` test shows the server tries the next candidate when the first refuses, and that after a restart of the listener on another port named in the last connect's candidates it reconnects with no new pairing.
- D3, D17: a `tier1` test cuts the connection mid-run; the call records a no-verdict attempt with the farm's host, reruns the tier once locally, and reports the local verdict; no failed test is recorded for the cut attempt.
- D3, D14: a `tier1` test stalls one gate client mid-run; its run is cancelled once its buffer fills, its runner ends, and a second run on the same connection reaches its verdict.
- D4: a `tier1` test shows a gate call in an opted-in hub starts the listener once under concurrent calls, that a second farm is refused while one is connected, and that a draining listener refuses a new lease, lets an active run reach its verdict, then exits.
- D6: a `tier0` test pins that `lym gate farm pair` writes a wildcard listen address, and that the rendered candidates hold no loopback address.
- D6, D16: a `tier1` test shows a hub without `gate.farm.enabled`, or a machine with an empty `gate.farm.listen`, never contacts the listener, and that a nested call inheriting its parent's slot and a `shared_build` tier run locally.
- D7: a `tier1` test connects a server of another build id; the caller sends its binary, the server probes, swaps and re-execs, and serves a run; a caller whose `lymfarm` differs only by a dirty-tree change is updated the same way; while the update is pending, a second caller's request is not granted; a binary whose probe fails leaves the old server running and the farm down with the cause; a new server whose start probes fail after its swap execs the previous binary, which serves the next run.
- D8: a `tier0` test pins the provisioning rule over hello values (Go version exact, missing packages, git and tmux floors), the package-name rule and the rendered `apt-get` argv and environment; a `tier1` test shows a missing Go version is sent and used by the next run, including a `GOROOT` whose `src` is a relative link to a directory outside it, and that a missing package is installed through the installer seam's recorded stand-in before any grant.
- D9: a `tier1` test shows the server refuses to start, naming the cause, when its closed-port probe hangs past 1 s through an injected probe address, and for each of a listed swap and a missing `wsl.conf` through injected probe paths, while Septim's `9p` mount of `drivers`, which has no drive letter, a swap list with no swap and Septim's `wsl.conf` pass; every probe content is a recording.
- Stand-ins: a `tier0` test runs the production readers over every recording of `/proc/swaps`, `/proc/mounts`, `wsl.conf` and `apt-get`;
  a `tier1` contract test runs the production readers over this host's real `/proc/swaps` and `/proc/mounts` and finds the fields they read where the recordings have them;
  a `tier1` contract test runs the real `apt-get update`, unprivileged in a user and mount namespace against a `file:` source, and the real `apt-get -s install` of a package the sources lack, and compares each one's exit code and the output the installer reads with its recording.
- D10, D12: a `tier1` test runs a tier over a fixture module with an uncommitted edit and an untracked file on the farm; the tests see both, a file the test writes into the tree is reported as a stray file by the farm and not by a local check, the runner's own files are not, and the run directory is gone after the result.
- D10: a `tier1` test shows the server sweeps a leftover run directory at start, that a start finding the RAM root already mounted keeps one mount and sweeps the leftover run directory in it, on a real tmpfs a killed server mounted in the helper's namespace, and that the server answers busy when free space is still under its floor after a trim.
- D11: a `tier1` test shows a command in a farm run cannot connect to a listener on a non-loopback address of the host, can connect on loopback, cannot connect to a unix socket the test creates at an injected masked path and sees each masked path empty, cannot write to a directory of the root filesystem that the test's user can write outside the run, cannot write to a second disk-backed or injected writable mount, such as the test directory the non-root mode bind-mounts at an injected read-only path, can write to its run directory and each mask, cannot create an `AF_VSOCK` socket, sees `HOME`, `TMPDIR` and `GOCACHE` under the run's RAM directory even when the tier env sets `HOME` and `GOCACHE`, has a `TMPDIR` that is an `internal/lymtemp` run directory, has `RLIMIT_CORE` 1, which still reads 1 after a command sets it to 0 and exits 0, has the test-cache-off flag and `-mod=readonly` in `GOFLAGS`, carries a run marker other than the caller's, and does not see a variable set only in the caller's session environment;
  the runner starts while the old `/proc` holds a submount, such as Neve's `binfmt_misc` mount at `/proc/sys/fs/binfmt_misc`, and the test fails, naming the missing precondition, when the host's `/proc/mounts` lists no mount below `/proc`.
- D12: a `tier1` test shows a farm run's output and failure report match those of the same tier run locally over the same fixture, that the prebuilt binary's build identity carries the caller's revision and modified flag, that a runner whose input closes ends its process tree, that a tier `dir` inside the worktree is rewritten under the run's tree, and that a farm run of a package whose command lacks its tier tag fails as it does locally.
- D13: a `tier0` test pins the trim's choice of files by last use, its target, and that it skips a binary in use; a `tier1` test shows a grant over the bound waits for active runs and trims before granting, that a module the farm lacks is sent and the build succeeds with `GOPROXY` on the file proxy, that a module missing from the caller's cache is downloaded and sent, and that a module the caller cannot get runs the tier locally.
- D14: a `tier0` test pins the farm queue's order by priority then arrival, `slots: all` and a slot count above the farm's both taking every farm slot, and the release of a grant that reaches a cancelled request; a `tier1` test kills a gate client mid-run and shows the farm ends its runner, and that a process which left the runner's process group is gone, before granting the slot again.
- D15: a `tier0` table test pins the chooser: a free slow machine against a busy fast one, the per-gate-key median and its fallbacks, the exclusion of no-verdict records, the local queue read from priority tickets, an Other-priority call behind Other-priority waiters, a crashed waiter's unheld ticket left uncounted, the tie to the farm, the 10 % move margin, no farm candidate, and the detached front's cap counting a call toward a host only when every tier it ran to a verdict ran there and taking the longer host median.
- D17: a `tier0` test pins that a farm attempt with the low-free-space flag or a runner crash is rerun once locally under a local lease, against an untracked-file listing taken after the farm attempt, and that the rerun is the call's only one.
- D18: a `tier0` test shows a record without `Host` reads as the caller's machine and `lym gate report` splits by host; a `tier1` test shows `lym gate status` lists a farm holder with its host and a down farm's reason.
- Review: the runner drops to the run user's uid and gid before it starts a command (D11), a step the non-root mode leaves untested.
- Review: the runner's mount namespace is made private, through `Unshareflags`, before the runner mounts `/proc` (D11), a step the non-root mode leaves untested.
- Review: `docs/gate-farm.md` (new) states the `.wslconfig` and `wsl.conf` settings, the Windows power settings, the pairing step, the shortcut and the caller's inbound port, and that the farm installs its own packages, toolchain and updates (D19).
- Review: `docs/overview.md` names `gate.farm.enabled` and `gate.farm.listen`, and `internal/gateslot/doc.go` lists the farm lease as a slot form (D19).
- Review: the glossary holds D20's farm line.
- Review: the board holds the D21 note for the Septim trial.

## PATTERN changes

- `PATTERN-cli-cobra` — changes: Adding or wiring a CLI module: a cobra subtree under one root in `cmd/lym/main.go`; standalone wiring only through `internal/cliwire`; the farm server `cmd/lymfarm` (new) is the one other program. (test)
- `PATTERN-gate-farm` — adds: Sending a gate tier run to a farm: only via `farmlisten` and `farmserve` over `farmwire`, dialling out; of the caller's files only the tree, excludes, builds, toolchain and modules travel, beside run settings; a run stays in RAM and loopback-only, `/run` masked, vsock refused. (test)
