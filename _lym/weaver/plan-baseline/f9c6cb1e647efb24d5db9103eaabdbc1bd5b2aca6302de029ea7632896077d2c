---
format: 5
approved: true
language: go
---

# Plan: A tier run on the farm

farm-core-connect gave a hub a listener and a farm server holding an authenticated connection, with no run sent over it.
This plan sends a `go-json` tier run of an opted-in hub to the farm: the protocol's run messages, the worktree as a tar into a RAM root with an empty repository, the farm's lease queue, the runner that runs the caller's rendered commands under gaterun's guards, the listener's relay and unix socket with its drain, and the gate call's farm path with its fallback and one local rerun.
Records carry the host, `lym gate report` splits by it and `lym gate status` shows the farm.
The PID-namespace end of a runner, D11's environment, D13's trims and D7's build match belong to later parts; until the first lands the runner's process group and the run's environment entry are the bound.

## Card Index

1 — farmwire-run-protocol — lease, run, queue and socket messages, protocol version 2, the run writer and Mux.Unregister
2 — gitrepo-tree-stream — the worktree's tar stream, its exclude patterns and an empty `git init` in `internal/gitrepo`
3 — buildvcs-stamp — a linker-set revision and modified flag that a build with no vcs settings reads
4 — gaterun-attempt — the runner entry `RunAttempt` and a stamped prebuild of `lym`
5 — farmserve-ram-root — the tmpfs RAM root at `/srv/lf`, its reuse, sweep and run directories, and the test-only root flag
6 — lymfarm-runner-mode — `lymfarm run`, which runs one attempt with its HOME, TMPDIR and slot pool and ends on closed input
7 — farmserve-runs — the farm's lease queue, the run session from tree to result, and the runner's end
8 — farmlisten-run-relay — one farm at a time, the queue report and the per-run relay with its 8 MiB buffer
9 — farm-lease-socket — the listener's unix socket, its drain, and the farm lease client in `internal/gateslot`
10 — gate-records-host — `Host` and transfer seconds in run records, the wait's host, and `lym gate report` by host
11 — gatecli-farm-attempt — the caller's farm attempt: rendered and rewritten commands, the tree, and the result counted locally
12 — gatecli-farm-routing — when a tier goes to the farm, the listener's single start, fallback and the one local rerun
13 — gate-status-farm — `lym gate status` with each holder's host and the farm up or down with its reason

## Shared Decisions

- The listener's socket carries `farmwire.SocketMessage` JSON, and the farm connection carries the new frame types 8 to 12; frame types 1 to 7 and every frozen message keep their shape.
- The caller renders and narrows; the farm runs; the caller's counter reads the farm's raw output, so a farm run's record, failure report and rerun decisions come from the same code as a local run's.
- A farm attempt holds no local lease; its rerun takes a local lease of its own (D17, `PATTERN-gate-slot`).
- Tests start a farm server only through `lymbin.StartFarm` with `-test-root`, in an unprivileged user and mount namespace (`PATTERN-test-isolation`); a farmserve test may start the runner mode `lymfarm run` itself or through the run session under test (card 6).
- D4's "unix socket under the hub's gate directory" is read as `lymdirs.FarmListenerSocketName` in the hub's farm directory, the path farm-core-connect declared for this socket beside the listener's lock and state record.
- Every failure on the farm side before a verdict (unpack, `git init`, runner start, a runner refusal such as a prebuild the farm cannot run) ends the run with no verdict, so the caller reruns the tier once locally, where a genuine fault of the code shows as it does today (D17).
- The lease request's expected run time is D15's, which farm-chooser computes; this part sends 0 in its place.
- A farm whose Hello carries another protocol version is held but given no lease, so a call never waits on a farm that cannot answer.
