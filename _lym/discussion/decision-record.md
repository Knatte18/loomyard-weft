## Goal

A tier run on the farm: farm lease and queue, the tree into a RAM root, the runner, fallback and the host in records

Takes: farm-core-connect's farmwire mux and frozen handshake, its listener and server connection, the executor seam and internal/gaterun's attempt API. Of D3 it builds the 8 MiB per-run buffer and the cancel of a run whose client does not drain it. D4 whole but the runproc registration: the unix socket under the hub's gate directory carrying the farmwire protocol version, one authenticated farm at a time, the single-instance start by a gate call, the drain on a replaced binary or a key turned off, and the bind failure shown in lym gate status. Of D6: a tier run goes to the farm only when both keys are set and the listener reports a farm up. Of D10 every clause but D13's trim before the free-space answer: the RAM root tmpfs at /srv/lf with size=16g, its reuse with a remount, the run directory with tree and its siblings, the lymtemp root in tmp, the internal/gitrepo tar stream of tracked and untracked unignored files with both exclude sets, git init with no commit, deletion after the run, the sweep once the lock is held, and the 4096 MB check answering busy. D12 whole but the PID-namespace kill, which farm-runner-namespaces builds; until then the runner ends its process tree through gaterun's process group. The test-only non-root mode and its user and mount namespace helper of the Constraints start here, since the server now mounts the RAM root. The runner sets HOME and TMPDIR from the run's siblings per D10; D11's full environment is farm-runner-seccomp-env's. D14 whole but the end of a runner through its PID namespace. D16, D17 and D18 whole. A tier shell's systemd scope from gate-runs-low-cpuweight-scope finds no scope starter inside the runner and keeps its nice fallback.
Delivers: A go-json tier run of an opted-in hub goes to the farm when a farm is up, runs its rendered commands there under gaterun's guards on a RAM copy of the worktree, and streams output and one result message back to the caller's counter; any pre-run failure runs it locally, a no-verdict or retried attempt reruns once locally under a local lease; the record carries Host and transfer seconds, lym gate status shows the farm and each holder's host, and lym gate report splits by host.
Exports: the farm lease in internal/gateslot and its request over the listener socket; the farm queue report (holders' starts, expected run times, holds) that farm-chooser reads; gateslot.RunRecord.Host; the run request and result frames; the runner mode of lymfarm; the gaterun runner entry that farm-runner-seccomp-env gives its override set.

## Scope

The part changes these packages:

- internal/gatecli (about 1300 changed lines)
- internal/gateslot (about 400 changed lines)
- internal/farmlisten (about 900 changed lines)
- internal/farmserve (about 1200 changed lines)
- internal/farmwire (about 250 changed lines)
- cmd/lymfarm (about 150 changed lines)
- internal/gaterun (about 200 changed lines)
- internal/gitrepo (about 200 changed lines)
- internal/buildvcs (about 60 changed lines)

## Decisions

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

### D14 — The farm lease and its queue

`internal/gateslot` gains a farm lease beside the local `gateslot.Pool` lease: the call asks the listener, which asks the farm, for the tier's slot count, and sends its expected farm run time (D15) with the request.
A slot count above the farm's is clamped to the farm's count, and `slots: all` means every slot of the chosen machine.
The farm queues requests by the caller's slot priority (lock holder, implementer, other), then by arrival.
A call queued on the farm holds no local priority ticket; its Wait record gains the farm's host, which `lym gate status` alone reads.
A farm lease or request ends when the call releases or cancels it, when its gate client's socket closes, or when the connection is lost; the listener then cancels the run by id, and the farm ends its runner (D12).
A grant that reaches a request already cancelled is released at once.

Rationale: the entry's one pool spans both machines with a count each; the priority order keeps parent lock holders first on the farm as they are locally; a dead client must not leave a runner holding Septim past its slot count.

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

### Added after Discussion (parent, 2026-11-29): Septim recordings for D9, D11 and the stand-ins

Decision: The operator ran, in WSL2 on Septim (user henri, 2026-11-29): grep -E 'drvfs|9p' /proc/mounts; cat /etc/wsl.conf; grep Seccomp /proc/self/status. Output, verbatim: /proc/mounts holds one 9p line and no drvfs line: 'drivers /usr/lib/wsl/drivers 9p ro,nosuid,nodev,noatime,aname=drivers;fmask=222;dmask=222,cache=5,access=client,msize=65536,trans=fd,rfd=8,wfd=8 0 0'. /etc/wsl.conf: '[boot] systemd=true / [user] default=henri / [automount] enabled=false / [interop] enabled=false appendWindowsPath=false' (one key per line in the file). /proc/self/status: 'Seccomp: 0' and 'Seccomp_filters: 0', so Septim's WSL2 kernel has seccomp. These are the recordings the stand-ins read; no Windows-drive drvfs line exists on Septim, since automount is off, so a drvfs recording is not needed while D19 keeps automount off.

Rationale: Replaces the Auto-mode assumption that the operator records these on Septim before the implementation run, and settles the unverified seccomp premise of D9 and D11.

### Added after Discussion (parent, 2026-11-29): Septim runs Ubuntu 26.04

Decision: Septim's WSL2 distribution is Ubuntu 26.04.1 LTS (resolute) from 2026-11-29, kernel 6.6.87.2-microsoft-standard-WSL2; the farm's setup and its apt answers target 26.04.

Rationale: The operator upgraded Septim from 24.04.5 after the earlier recordings; the kernel is unchanged, so the seccomp and mount recordings stand.

### Added after Discussion (parent, 2026-11-30): A nested gate call on the farm runs unslotted

Decision: F15, option (a): card 6 keeps the one-slot pool, states that a nested lym gate test on the farm runs unslotted from the tree's own gate config, which the farm run's own slot bounds, and drops the claim that it inherits a slot as it does locally. No runner change makes the farm tree resolve as a hub.

Rationale: Parent decision, 2026-11-30, the narrower reading: option (b) needs a decision-record change outside D10, and the farm run already holds one slot, so a nested call cannot add load beyond it.

### Added after Discussion (parent, 2026-11-30): Tiers with memory_mb and --copies calls stay local until D11

Decision: Add to D16's stay-local list: a tier that sets memory_mb, and a gate call with --copies. farmRoute keeps both local, as it does now. Cards 1, 4 and 11 drop their memory fields and the rows that test them; TestFarmRunStaysLocal keeps its memory_mb and --copies rows as stay-local cases.

Rationale: F29: the narrower reading. The farm cannot set a memory cap before D11, so sending such a tier would only buy a refusal and a local rerun; carrying memory fields no caller ever fills is dead weight. --copies runs are rare and stay local for the same reason.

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
- Card `**Verify:**` lines stay local, so implementer rows gain only through their tier calls.

## Acceptance criteria

- D3, D17: a `tier1` test cuts the connection mid-run; the call records a no-verdict attempt with the farm's host, reruns the tier once locally, and reports the local verdict; no failed test is recorded for the cut attempt.
- D3, D14: a `tier1` test stalls one gate client mid-run; its run is cancelled once its buffer fills, its runner ends, and a second run on the same connection reaches its verdict.
- D4: a `tier1` test shows a gate call in an opted-in hub starts the listener once under concurrent calls, that a second farm is refused while one is connected, and that a draining listener refuses a new lease, lets an active run reach its verdict, then exits.
- D6, D16: a `tier1` test shows a hub without `gate.farm.enabled`, or a machine with an empty `gate.farm.listen`, never contacts the listener, and that a nested call inheriting its parent's slot and a `shared_build` tier run locally.
- D10, D12: a `tier1` test runs a tier over a fixture module with an uncommitted edit and an untracked file on the farm; the tests see both, a file the test writes into the tree is reported as a stray file by the farm and not by a local check, the runner's own files are not, and the run directory is gone after the result.
- D12: a `tier1` test shows a farm run's output and failure report match those of the same tier run locally over the same fixture, that the prebuilt binary's build identity carries the caller's revision and modified flag, that a runner whose input closes ends its process tree, that a tier `dir` inside the worktree is rewritten under the run's tree, and that a farm run of a package whose command lacks its tier tag fails as it does locally.
- D17: a `tier0` test pins that a farm attempt with the low-free-space flag or a runner crash is rerun once locally under a local lease, against an untracked-file listing taken after the farm attempt, and that the rerun is the call's only one.
- D18: a `tier0` test shows a record without `Host` reads as the caller's machine and `lym gate report` splits by host; a `tier1` test shows `lym gate status` lists a farm holder with its host and a down farm's reason.
