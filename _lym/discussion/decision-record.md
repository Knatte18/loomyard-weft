# Gate runs on a LAN machine: Septim takes gate slots through a farm server in WSL2

## Goal

Let a hub send `lym gate test` tier runs to a farm: Septim's WSL2, where a farm server dials out to the hub's machine and holds the connection.
The operator runs one command on Septim, once, from a Windows shortcut; from then on the farm finds the caller, reconnects, updates itself and is provisioned by the caller on its own.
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
- The leak bounds the farm enforces in code: RAM root, redirected environment, loopback-only network namespace, no core dumps, no logged output.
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
It has a serve mode and a runner mode, which only the serve mode starts, and a `--probe` flag.
The wire format lives in `internal/farmwire` (new), standard library only.
The farm side lives in `internal/farmserve` (new) and the caller-side listener in `internal/farmlisten` (new).
The tier attempt's machinery moves from `internal/gatecli` into `internal/gaterun` (new), which both `lym` and `lymfarm` call: the tied child, CPU watchdog, memory guard, process cap, tier memory cap, stray-file check, prebuilt `lym` and the run of rendered commands.
`lym`'s caller-side verbs mount under `lym gate farm` in `internal/gatecli`: `pair` and `listen`.
`internal/gateslot` gains the farm lease and the chooser; `internal/gatecli` gains the executor seam.
`lymfarm` is built and installed beside `lym` by the same step that installs `lym`, so both come from one build.

Rationale: the operator decided the farm server is its own program, not `lym` (parent decision, 2026-11-29); one shared package keeps the farm's guards the same code as the local ones; the server, listener and wire format are separate so each is tested on its own and the leak bounds have one owner.

### D2 — Pairing: one generated command

`lym gate farm pair`, run on the caller, creates the hub's farm token (256 random bits, in a per-machine file named by `internal/lymdirs`, mode 0600) if none exists, starts the listener, and prints one shortcut target for the operator to paste once into a Windows shortcut.
The target runs `wsl -d Ubuntu -u root --` a fixed bash snippet holding the pairing: the token and the caller's candidate addresses (its host name, its `.local` name and its current LAN addresses, each with the listener port).
On each start the snippet execs the farm server installed in WSL2 with the pairing; when none is installed, it fetches the server binary from the first candidate that answers, over bash's `/dev/tcp`, through the listener's bootstrap request.
The server keeps the pairing in its install directory, and the listener sends its current candidate addresses on every connect, so a changed address reaches the farm without a new pairing.
Typing an address by hand is never needed.

Bound: the bootstrap request serves only the server binary, which holds no hub code, and answers only a request that names the hub's token.
The token sits in the Windows shortcut, outside WSL2; it is no code, and it lets its holder run commands on Septim (D4).

Rationale: the operator decided that exactly one command is run on Septim, once, from the shortcut, with no address typed by hand and nothing installed beyond the base distro (parent decision, 2026-11-29); bash and `/dev/tcp` are in the base distro, so the first binary needs no other tool.

### D3 — The farm dials out, finds the caller and holds one connection

The server dials each candidate of each pairing in turn, resolving names at every dial through WSL2's resolver, and holds one TCP connection per caller.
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

Bound: a drain lasts at most the longest active run's timeout; a run cut by hibernate or hub stop costs one local rerun (D15).

Rationale: a gate call is short-lived and many run at once, so the farm needs one fixed address to dial and one holder of the farm's state; a drain keeps a routine `lym` rebuild from cutting runs in flight.

### D5 — Mutual token authentication and frame integrity

On connect each end proves the pairing's token to the other with an HMAC-SHA256 challenge-response before any other frame, and both derive a session key from the token and the two challenges.
Every later frame carries an HMAC-SHA256 over its sequence number and body under the session key; a frame that fails it closes the connection.
A failed proof closes the connection and is logged on both ends without the token.
The stream is not encrypted.

Bound: anyone holding the token can run commands on Septim as the farm's run user and receive what the caller sends, as an SSH key would allow; the tree is readable to anyone who can watch the LAN, so its confidentiality rests on the closed network the operator confirmed.

Rationale: the listener hands the worktree to whoever passes as the farm, and the farm runs whatever the caller sends, so both directions need proof, and the frames after the proof need integrity so no one injects a command.

### D6 — The hub opts in; the machine switches it

The hub file gains `gate.farm.enabled` (hub-only, default false).
The machine layer gains `gate.farm.listen` (host and port, default empty), which `lym gate farm pair` writes when it is empty.
A tier run goes to the farm only when both are set and the listener reports a farm up.
The local slot count stays `gate.slots` on the machine layer; the farm's count is the server's, sent in its hello: by default two slots per 16 hardware threads, at least one.
Messages name the keys in full through `configengine`'s key-name helper.

Rationale: the entry has a hub opt in; reachability and the local count belong to the calling machine; an empty machine key turns the farm off without editing the hub file; the bench estimates two four-core slots on Septim's 16 threads (`docs/research/gate/septim-gate-bench.md`).

### D7 — A frozen handshake and self-update

The handshake (the token proof and a hello naming the server's build id and protocol version) and the update frames are frozen: no later build changes them.
When the server's build id differs from the caller's, the caller sends the `lymfarm` binary installed beside its own `lym` over the connection.
The server waits until it has no active run, writes the binary beside its own in the install directory, runs it with `--probe`, and on success replaces its own binary and re-execs itself with the same pairings.
A probe that fails keeps the old binary, and the farm reads as down for that caller with the cause, until the caller's build changes.
A farm takes at most one update per 10 minutes; a caller still mismatched after that sees the farm down.

Bound: the update path runs only after a passed token proof (D5); it replaces only the server's own binary; a frozen-frame change needs a new pairing, which the farm's down cause names.

Rationale: the operator decided the caller brings the server up to date with no manual copy (parent decision, 2026-11-29); the caller's builds are linked against glibc, so a build from a newer glibc may not start on Septim, and the probe keeps such a build from replacing a working server; the 10-minute bound stops two callers of different builds from swapping the server back and forth.

### D8 — Provisioning from the caller

The farm's hello carries the Go version it holds, its `git --version` and `tmux -V` lines, and the OS packages it has of those the caller names.
When the farm lacks the caller's exact `go env GOVERSION`, the caller sends its own Go distribution (its `GOROOT`) once, and the server keeps it in the install directory by version.
The caller names the OS packages a tier run of its hub needs: `gcc`, `git`, `tmux` and `jq` for loomyard.
When any is missing, or git or tmux fails `toolfloor.CheckGit` or `toolfloor.CheckTmux`, the server, running as root, installs it with `apt-get` from the distro's own package sources, before it grants any slot.
A failed install marks the farm down for that caller with the package and the cause.
Neither toolchain nor package travels from the farm, and no tier run starts an install.

Bound: the server installs only packages the caller names that match `[a-z0-9][a-z0-9+.-]*`, from the distro's configured sources, never a file the caller sends; a Go distribution the caller sends is kept only under the install directory and named by its version.

Evidence: Septim's WSL2 reached the internet in the measurement, where `go mod download` grew its module cache (`docs/research/gate/septim-gate-measure.md`); the measurement's 52 failures came from a missing `jq`, and Septim's git 2.43 and tmux 3.4 met the floors.

Rationale: the operator decided the caller provisions what a tier run needs, so nothing is installed by hand beyond the base distro (parent decision, 2026-11-29); Neve runs a newer Ubuntu than Septim's WSL2, so its binaries of gcc, git or tmux cannot be shipped, while a Go distribution is self-contained.

### D9 — Probes decide up or down

The caller treats the farm as down when the protocol version differs after an update attempt (D7) or provisioning has failed (D8).
At start the server probes that a connect to a closed loopback port is refused within 1 s, and that it can create the D11 namespace; either probe failing stops the server with a line naming the cause.
`lym gate status` shows a down farm's reason.

Rationale: the green record does not hold the toolchain, so a mismatched farm must be refused, not recorded (`docs/research/gate/septim-farm-study.md`); mirrored networking hangs a closed-port connect to its timeout (`docs/research/gate/septim-gate-measure.md`), so the server refuses to run under it.

### D10 — The tree travels whole into a RAM root, with no checkout

The farm's RAM root is a directory on tmpfs, `/dev/shm/lf` by default, named as a constant in `internal/lymdirs`; run directories under it have short names, so a run's `TMPDIR` path stays under 32 characters for tmux's socket path limit.
A run gets its own run directory there, whose path the slot grant returns.
The caller sends the files git lists as tracked or untracked and not ignored, uncommitted edits included, as one tar stream through a new `internal/gitrepo` helper, plus the worktree's `info/exclude` patterns.
The farm runs `git init` in the run directory, writes those patterns to its `info/exclude` and commits nothing: the repository holds no history or object of the caller's.
The run directory is deleted when the run ends, when its runner crashes, when the run is cancelled, when the connection is lost and, for leftovers of a killed server, at server start.
Before granting a slot the server checks the RAM root's free space against 4096 MB and answers busy when short.

Rationale: the entry forbids a checkout and asks for the worktree with uncommitted edits; an empty repository lets the stray-file check diff untracked files as it does locally and lets tests that run `git status` pass, which `TestFailBatch` failed without (`docs/research/gate/septim-gate-bench.md`).

### D11 — Leak bounds enforced in the runner's environment

The server runs as root only to install, update and manage the RAM root; it creates an unprivileged run user once, and every runner runs as that user.
Each runner starts in its own user and network namespace that holds only loopback, mapped to the run user's own uid; the server grants the runner `CAP_NET_ADMIN` as an ambient capability, and the runner brings loopback up and clears the capability before starting a command.
The caller sends the environment its gate builds for the tier, with every entry it inherits unchanged from the session left out: the hub `env` module's and the tier's entries and the entries lym sets itself, such as the test-cache-off `GOFLAGS`, the run marker and the build-server-off entry.
The runner starts from a `PATH` holding the provisioned Go and the distro's binaries, applies the sent entries, then sets `HOME`, `TMPDIR`, `GOTMPDIR`, `XDG_*`, `GOCACHE`, `GOMODCACHE`, `GOPROXY`, `GOSUMDB` and `GOTELEMETRY` itself, so a sent entry for any of them is overridden.
`RLIMIT_CORE` is set to 1, soft and hard, for the server, the runner and its tree.
The server and runner log connection, slot, update and install events only, never paths of the tree, commands' output or test names; logs go to the RAM root.
The install directory, `/var/lib/lym-farm` by default and named in `internal/lymdirs`, holds only the server binary, the pairings and the Go distributions, never a tree, cache or output.

Bound: a farm on which the namespace cannot be created serves nothing (D9).

Evidence: the kernel aborts a piped core dump when `RLIMIT_CORE` is 1 (`fs/coredump.c` in Linux's source, `do_coredump`), whereas `RLIMIT_CORE` 0 is ignored for a piped dump (core(5)); the study states, unverified, that WSL keeps piped dumps in `%Temp%\wsl-crashes`, and the limit of 1 stops a dump either way.
`unshare -Urn` with loopback up works unprivileged on Neve (Linux 7.0, `kernel.apparmor_restrict_unprivileged_userns = 0`).

Rationale: the entry asks the design to ensure no crash dump, log or network reach leaves WSL2; tier runs need no network beyond loopback, since output travels through the runner's pipes; root is needed for installs, never for a run; the test-cache-off entry keeps the shared warm cache from answering tests from Go's test-result cache.

### D12 — The seam sits at the tier attempt; the farm runner holds the guards

The executor seam wraps one attempt of one tier: for a farm attempt, the prebuilt `lym`, the stray-file check and the commands all run on the farm, and the caller runs none of them locally; a local attempt runs as today.
The caller renders the tier's commands with the farm's run directory as the worktree root: a tier `dir` inside the worktree and an env value naming a path under the worktree are rewritten under the run directory, and a tier whose `dir` lies outside the worktree runs locally.
`{test_targets}` is computed on the caller as today.
For each run the server starts its own binary in its runner mode; it matches the caller's build (D7).
The runner runs the rendered commands through `internal/gaterun` (new), the same code a local attempt runs; prebuilt binaries are kept in the RAM root by content hash.
It holds a one-slot `internal/gateslot` pool in its run directory, so a nested `lym gate test` inherits a slot as it does locally.
It applies the caller's timeout plus a grace, and ends its process tree when its input closes.
Its output and its guards' stop lines go back as output frames, ending in one result message with the exit code, guard flags, stray files, a flag when the RAM root's free space fell under 256 MB during the run, and timings.
The server kills a runner's process group when its run is cancelled or its connection is lost, and frees the slot only once the runner has exited.

Rationale: a runner of the caller's build carries the caller's guard code, so the farm's guards never drift from the caller's; a dropped connection alone must not be trusted to end a command; a local stray check during a farm run would blame the run for files local work made.

### D13 — Build and module caches stay in RAM, bounded

`GOCACHE` is one directory in the RAM root shared by every run of the farm.
The cache, the prebuilt binaries and the logs share one bound, 8192 MB by default.
When a grant finds them over the bound, the server grants no new slot until its active runs end, then removes the least recently used files, never a binary in use, until they are under three quarters of it.
`GOMODCACHE` is in the RAM root; the runner sets `GOPROXY` to the file proxy at its `cache/download`, `GOSUMDB` off and `-mod=readonly`.
At grant the caller sends the `cache/download` entries of modules its `go.sum` names that the farm reports missing, from its own module cache.

Bound: a trim holds new grants back for at most the longest active run; callers then run locally (D14).

Evidence: Go's module reference (Go 1.26, "Module proxies", serving from a file system) states a module cache's `cache/download` directory serves as a `GOPROXY` through a `file://` URL.

Rationale: the entry keeps the build cache in RAM, and warm `tier1` ran 48 s faster than cold (bench); a `tier1` cache reached 2.3 GB after one cold run and each `lym` build adds a prebuilt binary, so they need a bound inside tmpfs, which a farm kept busy would never reach if the trim waited for idleness on its own; modules travel from the caller, so Septim needs no module source for a run.

### D14 — The farm lease and its queue

`internal/gateslot` gains a farm lease beside the local `gateslot.Pool` lease: the call asks the listener, which asks the farm, for the tier's slot count, and sends its expected farm run time (D15) with the request.
`slots: all` means every slot of the chosen machine.
The farm queues requests by the caller's slot priority (lock holder, implementer, other), then by arrival.
A call queued on the farm holds no local priority ticket, and writes its Wait record with the farm's host.
A farm lease or request ends when the call releases or cancels it, when its gate client's socket closes, or when the connection is lost; the listener then cancels the run by id, and the farm ends its runner (D12).
A grant that reaches a request already cancelled is released at once.

Rationale: the entry's one pool spans both machines with a count each; the priority order keeps parent lock holders first on the farm as they are locally; a dead client must not leave a runner holding Septim past its slot count.

### D15 — The expected-finish chooser

Before acquiring, and once a second while waiting, the call estimates for each machine its expected finish: the expected wait plus the expected run time.
The expected run time on a host is the median `WallSec` of the last 20 records on that host of the same tier and gate key that ran to a verdict (not carried, abandoned or no-verdict).
With fewer than 3 such records it takes the same tier's records on that host of every gate key, then the other host's figure; with none at all it assumes the two equal.
The expected wait simulates that machine's queue.
Locally that is the free slots, the holders' starts with their tiers' medians, and the live Wait records of equal or higher priority, counted as ahead.
On the farm it is the farm's queue report, which gives each holder's start and the expected run time its caller sent.
The call queues on the machine with the earlier finish, the farm on a tie, and moves to the other when the other's finish becomes earlier by at least 10 %; moving cancels the request it leaves.
A started run never moves.
The chooser is one pure function in `internal/gateslot`.
The detached front's wait cap, which reads recent calls per gate key, takes the longer of each host's figure.

Bound: the farm is a candidate only while D6 holds and the farm is up (D9); a call with no farm candidate acquires locally exactly as today.

Rationale: the operator asked for the machine expected to finish first, from each machine's history for the tier plus its queue wait; keying by gate key keeps narrow card runs from making whole-tree runs look slow; the 10 % margin stops a waiter from flapping between queues.

### D16 — Every tier may go; nothing else does

A `go-json` tier run of `lym gate test` may go to the farm, `tier0` included.
A `vstest` tier, a call that inherits its parent's slot and the non-tier holders stay local.

Rationale: the operator allowed every tier since the tree is sent anyway; work hubs and their counter are out of scope.

### D17 — Falling back

Before a run starts, any failure (no farm, a refused or busy grant, a failed tree send) runs the tier on a local slot, with one line naming the cause.
A farm attempt that ends without a result message, or whose result carries the low-free-space flag, is no verdict: the call writes the attempt's record with its host and a no-verdict outcome and never records it as a failed test.
A no-verdict farm attempt and a farm attempt that `retryTier` would rerun (a runner crash, a shortage or slice pressure) are rerun once, locally.
That rerun is the tier's one rerun in the call, the one `retryTier` allows today, whatever it ends in.

Bound: one rerun per tier per call, on the caller's machine.

Rationale: the entry's rule; a lost or full farm costs one rerun, never a false red.

### D18 — The host in records, status and report

`gateslot.RunRecord` gains `Host`, the machine name the tier ran on, and the farm attempt's transfer seconds; a record without `Host` reads as the caller's machine.
`WallSec` of a farm run spans slot grant to result, the transfer included.
`lym gate status` names each held slot's host and shows the farm: up or down with its reason, its slots, holders and queue length.
`lym gate report` splits its figures by host.

Rationale: the entry's bound; without the host, two machines' timings mix, and D15 reads them per host.

### D19 — The operator's setup doc

A new doc, `docs/gate-farm.md` (new), covers Septim's one-time setup: `.wslconfig` with `networkingMode=nat`, `vmIdleTimeout=-1` and `swap=0`; `wsl.conf` with `[automount] enabled=false` and `[interop] enabled=false`; running `lym gate farm pair` on the caller and pasting its target into a desktop shortcut; and the caller's inbound port.
It states that the farm installs its own packages, toolchain and updates.
`docs/overview.md` names the new keys where it names the gate's others, and `internal/gateslot/doc.go` lists the farm lease as a form of slot.

Rationale: Windows holds only `.wslconfig`, `wsl.conf` and the shortcut, which no test reaches; the operator needs one place for them.

### D20 — Glossary: farm

The glossary in `internal/heddleengine/glossary.md` gains: "**farm**: a machine outside the hub that runs the hub's gate tier runs, through a farm server paired with the hub. Never: worker, build server."

Rationale: the task adds the term, and board entries already use it.

### D21 — A board note for the Septim trial

The run files one board note, not a task: the trial on Septim of the pairing from a fresh base distro, two concurrent runs, a night idle and a wake from sleep, verdict parity with Neve on one tree, and a listing of what changed on WSL2's disk across a run.

Rationale: the entry lists these as not yet measured, and only the operator can start the farm.

## Constraints

- Every Go gate build on the farm keeps `-trimpath`, so worktrees at different paths share the farm's build cache, and the hub's tier env (`-p=4`, `GOMAXPROCS=4`) applies unchanged.
- The green record never leaves the caller's machine (`PATTERN-gate-slot`'s gate carry); a farm pass is recorded by the caller.
- Long-lived loops in the server and listener wake at most once a second and back off while idle (`PATTERN-daemon-wakeups`); their files join the declared list.
- Every spawn is logged and waited on; the listener registers in `internal/runproc`; the lym binary is named through `selfexec.LymBinary`, and the caller finds `lymfarm` beside it (`PATTERN-child-processes`).
- `lymfarm` is a program of its own, not a `lym` CLI module, so it mounts no cobra subtree under `cmd/lym/main.go`; `PATTERN-cli-cobra` names it as the one other program.
- Paths of the RAM root, the install directory, the token file and the listener socket are named only in `internal/lymdirs` (`PATTERN-lym-files`).
- Git on the caller and the runner's `git init` go through `internal/gitexec` and `internal/gitrepo` (`PATTERN-gitrepo-client-boundary`).
- New keys are classified in the gate module's `ConfigSpec` (`PATTERN-config-layers`).
- The server and listener are repository modules, so tests drive both for real on one machine; no stand-in is needed (`PATTERN-test-stand-ins`).
  `apt-get` is reached only by the server, behind one installer seam a test replaces with a recorded stand-in; only the Windows side is untested.
- A tier run on the farm holds a farm lease from `internal/gateslot`, so `PATTERN-gate-slot`'s rule that a gate test runs in held gateslot slots holds unchanged; its slot count now holds per machine.

## Auto-mode assumptions

- Septim's WSL2 kernel allows unprivileged user and network namespaces; if not, the server refuses to start (D9) and the farm stays down.
- WSL2's resolver resolves the caller's host name or `.local` name; the pairing's LAN addresses and the addresses each connect sends cover a name that does not resolve.
- The farm's machine name comes from `internal/machinename` inside WSL2.

## Open risks

- A test may fail on the farm alone through timing, `/proc`, git 2.43's skipped reftable cases or WSL differences; each reaches an agent as a real failure.
  `gate status` and the record's host let an agent see where it ran.
- A WSL2 shutdown empties `/dev/shm`, so the next runs are cold.
- The 10 % margin, the 20-record median and the 8 MiB per-run buffer are first values, unmeasured on a two-machine queue.
- Card `**Verify:**` lines stay local, so implementer rows gain only through their tier calls.
- A caller whose address changed while the farm was down, with no name WSL2 resolves, stays unreachable until a new pairing.

## Acceptance criteria

- D1, D3, D5: a `tier1` test starts a real farm server built from `cmd/lymfarm` (new) and `lym gate farm listen` on one machine over loopback; the farm dials, both ends authenticate, a wrong token on either side closes the connection with no other frame exchanged, and a frame with a bad MAC closes it.
- D2: a `tier1` test runs the snippet `lym gate farm pair` prints against a listener on loopback with no server installed; it fetches the server, which connects; a second start reuses the installed server; a bootstrap request without the token is refused.
- D3: a `tier1` test shows the server tries the next candidate when the first refuses, and that after a restart of the listener on another port named in the last connect's candidates it reconnects with no new pairing.
- D3, D17: a `tier1` test cuts the connection mid-run; the call records a no-verdict attempt with the farm's host, reruns the tier once locally, and reports the local verdict; no failed test is recorded for the cut attempt.
- D3, D14: a `tier1` test stalls one gate client mid-run; its run is cancelled once its buffer fills, its runner ends, and a second run on the same connection reaches its verdict.
- D4: a `tier1` test shows a gate call in an opted-in hub starts the listener once under concurrent calls, that a second farm is refused while one is connected, and that a draining listener refuses a new lease, lets an active run reach its verdict, then exits.
- D6, D16: a `tier1` test shows a hub without `gate.farm.enabled`, or a machine with an empty `gate.farm.listen`, never contacts the listener, and that a nested call inheriting its parent's slot runs locally.
- D7: a `tier1` test connects a server of another build id; the caller sends its binary, the server probes, swaps and re-execs, and serves a run; a binary whose probe fails leaves the old server running and the farm down with the cause.
- D8: a `tier0` test pins the provisioning rule over hello values (Go version exact, missing packages, git and tmux floors) and the package-name rule; a `tier1` test shows a missing Go version is sent and used by the next run, and that a missing package is installed through the installer seam's recorded stand-in before any grant.
- D9: a `tier1` test shows the server refuses to start when its closed-port probe hangs past 1 s, through an injected probe address.
- D10, D12: a `tier1` test runs a tier over a fixture module with an uncommitted edit and an untracked file on the farm; the tests see both, a file the test writes into the tree is reported as a stray file by the farm and not by a local check, and the run directory is gone after the result.
- D10: a `tier1` test shows the server sweeps a leftover run directory at start, and answers busy when free space is under its floor.
- D11: a `tier1` test shows a command in a farm run cannot connect to a listener on a non-loopback address of the host, can connect on loopback, runs as the unprivileged run user, sees `HOME`, `TMPDIR` and `GOCACHE` under the run's RAM root even when the tier env sets them, has `RLIMIT_CORE` 1, has the test-cache-off flag in `GOFLAGS`, and does not see a variable set only in the caller's session environment.
- D12: a `tier1` test shows a farm run's output and failure report match those of the same tier run locally over the same fixture, that a runner whose input closes ends its process tree, and that a tier `dir` inside the worktree is rewritten under the run directory.
- D13: a `tier0` test pins the trim's choice of files by last use, its target, and that it skips a binary in use; a `tier1` test shows a grant over the bound waits for active runs and trims before granting, and that a module the farm lacks is sent and the build succeeds with `GOPROXY` on the file proxy.
- D14: a `tier0` test pins the farm queue's order by priority then arrival, `slots: all` taking every farm slot, and the release of a grant that reaches a cancelled request; a `tier1` test kills a gate client mid-run and shows the farm ends its runner before granting the slot again.
- D15: a `tier0` table test pins the chooser: a free slow machine against a busy fast one, the per-gate-key median and its fallbacks, the exclusion of no-verdict records, the tie to the farm, the 10 % move margin, no farm candidate, and the detached front's cap taking the longer host figure.
- D17: a `tier0` test pins that a farm attempt with the low-free-space flag or a runner crash is rerun once locally and that the rerun is the call's only one.
- D18: a `tier0` test shows a record without `Host` reads as the caller's machine and `lym gate report` splits by host; a `tier1` test shows `lym gate status` lists a farm holder with its host and a down farm's reason.
- Review: `docs/gate-farm.md` (new) states the `.wslconfig` and `wsl.conf` settings, the pairing step, the shortcut and the caller's inbound port, and that the farm installs its own packages, toolchain and updates (D19).
- Review: `docs/overview.md` names `gate.farm.enabled` and `gate.farm.listen`, and `internal/gateslot/doc.go` lists the farm lease as a slot form (D19).
- Review: the glossary holds D20's farm line.
- Review: the board holds the D21 note for the Septim trial.

## PATTERN changes

- `PATTERN-cli-cobra` — changes: Adding or wiring a CLI module: a cobra subtree under one root in `cmd/lym/main.go`; standalone wiring only through `internal/cliwire`; the farm server `cmd/lymfarm` (new) is the one other program. (test)
- `PATTERN-gate-farm` — adds: Sending a gate tier run to a farm: only via `farmlisten` and `farmserve` over `farmwire`, the farm dialling out; only the tree, the tier's env, rendered commands and the caller's builds travel; a run stays in the farm's RAM root, in a loopback-only namespace. (test)
