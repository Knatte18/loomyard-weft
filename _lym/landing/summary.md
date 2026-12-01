# gate farm: run go-json test tiers on a farm machine

Until now a farm could be paired and connected, but it ran nothing.
With this change a `go-json` tier of `lym gate test` runs on the farm when one is up,
so the hub's test load can move off the caller's machine.
The farm gets a copy of the worktree in memory, uncommitted edits and untracked unignored files included.
It streams the raw output back, and the caller counts and records it as it does a local run.

## What changes

- **Routing.** A tier goes to the farm when `gate.farm.enabled` is true, `gate.farm.listen` is set and a farm is up.
  These stay local: `vstest` tiers, tiers with `shared_build` or `memory_mb`, `--copies` calls, calls with an `-overlay` flag,
  runs on a temp checkout (so `red-first`), calls inside an inherited slot, calls outside a hub,
  and a tier whose `dir` lies outside the worktree.
- **Listener.** A `lym gate test` call in an opted-in hub starts `lym gate farm listen` when none is live.
  The listener serves gate calls over a unix socket in the hub's farm directory.
  It drains and exits when its binary is replaced, the farm is turned off, or the listen address or token changes.
  It now holds one farm at a time and refuses a second, where it held one per farm machine.
  `lym gate farm pair` waits for a listener with active runs to drain before it starts the new one.
- **Farm server.** `lymfarm serve` mounts a 16 GB tmpfs at `/srv/lf` (the RAM root moves from `/run/lymfarm`),
  queues lease requests from every caller by priority and then arrival,
  and runs each attempt in a new `lymfarm run` process under the same guards as a local run.
- **Reporting.** Run records gain `host`, `transfer_seconds` and the outcome `no-verdict`.
  `lym gate status` adds each held slot's `host`, the worktree's `waits`, and whether the farm is up, with its holders and queue.
  `lym gate report` has one row per slug, gate key and host, and counts `no_verdict_runs` apart.

## Design decisions

- **Falling back.** A failure before the run starts (no farm, a refused or busy lease, a failed tree send)
  prints one line with the cause and runs the tier on local slots.
  An attempt with no verdict (a lost connection, no result in time, low free space, a farm that cannot run it)
  is recorded as `no-verdict`, never as a failed test.
  It is rerun once on a local lease, as is a farm attempt that hit a resource shortage, a runner crash or slice pressure.
  A real test failure on the farm stands.
  A call queued on the farm waits there, even while local slots are free.
- **The farm holds the guards, the caller holds the counter.**
  Both ends run commands through `internal/gaterun`: `RunCommand` with its guards, and `PrebuildLym`.
  The farm composes them in `gaterun.RunAttempt` and sends output and guard facts, never counts.
- **The stray-file check runs on the farm** for a farm attempt, not on the caller,
  so a file a test writes is reported by the farm, and files local work writes meanwhile are not blamed on the run.
- **Stalled clients.** The listener buffers up to 8 MiB of output per run.
  A run whose gate call does not drain its buffer is cancelled, so it never stalls the farm's connection.
- **No history on the farm.** The tree is sent as a tar stream and unpacked into a `git init` repository with no commit.
  The caller's ignore patterns go with it, and its revision and modified flag are linked into the prebuilt `lym` through `internal/buildvcs`.
- **Deadline.** Once the tree is sent, the caller waits the tier timeout, plus twice a 30 s grace, plus 2 minutes for unpack and setup.
- **Nested gate calls** on the farm run unslotted, bounded by the farm run's own slot.
- **Protocol.** `farmwire.ProtocolVersion` is now 2.
  A farm on an older build is held but given no run until a fresh `lym gate farm pair` command is pasted on it.

## Limits a reviewer should weigh

- Tier commands on the farm run as the server's user, which the pair command makes root.
  There is no uid drop and no network, PID or mount namespace around a run yet.
- A run's processes are ended through the runner's process group and an environment marker.
  A process that clears its environment and leaves the group escapes.
- The caller's call environment is sent with the run request, less `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS`.
  Farm frames are authenticated but not encrypted, so that environment and the tree cross the network readable.
- Under 4096 MB free in the RAM root the farm answers busy.
  The Go build and module caches there only grow,
  so a root they fill stays busy until the `gocache` and `gomodcache` directories are removed by hand.
- Every lease request sends an expected run time of 0.
- A test may fail on the farm alone, through timing, `/proc`, its git version, running as root or WSL differences.
  The record's `host` shows where it ran.

## What the tests cover

The tests run both ends on one machine, the server without root inside a user and mount namespace.
They cover these behaviours:

- a connection cut mid-run records `no-verdict` and reruns the tier once locally;
- a stalled client's run is cancelled, and a second run on the same connection reaches its verdict;
- concurrent calls start one listener, a second farm is refused,
  and a draining listener lets its active run finish before it exits;
- calls that must stay local never go to the farm;
- a farm run sees uncommitted and untracked files, reports stray files and deletes its run directory;
- a farm run's output and failure report match the local run's,
  and the prebuilt `lym` carries the caller's revision and modified flag;
- a record without a host reads as the caller's, the report splits by host,
  and status shows holders' hosts and a down farm's reason.

## To check by hand

On a real WSL2 farm machine, check that:

- the server, started by the pair command, mounts `/srv/lf` and finds `go` on its `PATH`;
- a tier of an opted-in hub runs there and its record names that host;
- a connection cut mid-run ends in one local rerun.

## Merge danger

**Door:** two-way
**Blast radius:** gate
