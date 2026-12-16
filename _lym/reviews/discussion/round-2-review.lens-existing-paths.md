```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens over the sandbox-verb decision record, tracing the running code that each decision's state meets.

**Paths traced, per decision**

D1, D2
- `sandboxhub.Permits` and `RunMayWrite`, read by the config, board, tender and (new) drift guards: survives.
- Creel's request cap (1 MiB) and response cap (64 MiB) against D7's two 8 MiB outputs: survives.
- `afterAcceptWayForward` names `lym shuttle join` for every broker verb but git. D7 states its own text for the new request: survives.

D3
- `board upsert`, `upsert-batch` and `promote` through `checkTaskCreation`, whose sandbox-owner exception lifts the refusal: survives.
- `board set-status`, `set-deps` and `remove` through `checkRunLocks`, which judges the entry and not the caller, bar a body correction: survives.
- `board upsert` of `recur` or `parked` through `checkRecurChanges` and `checkParkChanges`: refused for a task strand. This is a field-level refusal that names its way forward, so the row still works: survives.
- `board queue` through `Board.MoveInQueue`: **breaks** (finding 1).
- `tender pause`, `resume` and `revive` through `refuseCaller`: survives.
- `drift defer` through `callerBy`, with the new permit: the admission survives.
- `drift defer` through `driftengine.Defer`, the record write: **breaks** the record's claim (finding 2).
- `loom resume` through `refuseRestart` and the park wait with `--no-wait`: survives.

D4
- `hubWriteRefusal`: survives.
- `refuseTaskStrandCellWrite` reads `beam.autonomy_cells`, which is a Guard key D4 already refuses: survives.

D5
- `Config.TentingState` is read per request. Launches, revivals and code runs read the same switch: survives.

D6
- `.lym` is a link to the records sibling's `.lym`, and `logs/`, `loom/` and `shed/` exist there: survives.

D7
- `spawnDetachedDrive`, also reached from `start.go` and from the driver's hand-over: survives. The strip is conditional, and the successor inherits an environment already stripped.
- `startPusher` on resume, `SpawnSync` on board and config writes, and the pushers a `tender resume` lift starts: they keep the foreign strand name (finding 3).
- `notifyPrime` under a foreign strand claim: creel refuses the claim as outside the pane, and the post falls back to the program sender: survives.
- The reed server booted by the resume's status-pane restore: `StripSpawnIdentity` removes the strand name: survives.
- The creel daemon's exit once its binary is replaced: D7 states that it ends its children: survives.

**Findings**

1. **BLOCKING, design**, `_lym/discussion/decision-record.md`, D3, Writes list (`board queue`) and D3's Rationale.
   - Summary: D3 admits `board queue`, but `Board.MoveInQueue` refuses every session that is neither the operator nor an orch, and it has no sandbox permit. D7 sets the caller's task strand name in the child, and D2 admits only task strands. So every brokered `board queue` is refused and the row is dead. This is the same defect as the prior F1 on `drift defer`. The record names a guard change for `drift defer` alone.
   - Evidence: `internal/boardengine/queue.go`, `MoveInQueue` (the `isOperatorOrOrchSession(b.strandName)` check near line 130). `internal/boardengine/taskguard.go:42`, `isOperatorOrOrchSession`. The `board queue` help in `internal/boardcli/cli.go` near line 515: "every agent session but the orch's". By contrast, `checkTaskCreation` at `taskguard.go:59` does take `sandboxOwnerRun`.
   - Fix: either drop `board queue` from D3's Writes and say queue order stays with the sandbox's orch or the operator, or add a Decision sentence that `MoveInQueue` also admits a session `sandboxOwnerRun` permits, put `internal/boardengine/queue.go` in Scope, and cover it in the smoke criterion.

2. **MEDIUM, design**, `_lym/discussion/decision-record.md`, D3: "The deferral record names such a caller as the run's parent, as `callerBy` records every named caller."
   - Summary: The premise is false, because a deferral records no caller. `deferCmd` discards the name `callerBy` returns, and `driftengine.Defer` writes only `AwaitedAt` and `Deferred`. Only `amend` records who made it. A plan writer would either look for a field that does not exist or add one the design never decided.
   - Evidence: `internal/driftcli/cli.go`, `deferCmd` (`if _, err := w.callerBy("defer"); err != nil`). `internal/driftengine/verbs.go:63-66`. `internal/driftcli/amend.go`, where `By: by` is set for the amend request alone.
   - Fix: replace the sentence with one saying the deferral record names no caller, so it needs no change.

3. **LOW, design**, `_lym/discussion/decision-record.md`, D7: the sentences on the detached driver and on what outlives the child.
   - Summary: D7 accounts only for the driver among the processes a row leaves running. `loom resume` also starts the run's detached pusher, each board or default-layer config write starts the board pusher, and a `tender resume` lift starts a pusher per pair. Each is started with no `Env` set, so each keeps the other hub's `LYM_STRAND_NAME` and outlives both the child and the daemon's stop. I found no reader that goes wrong: the notifier falls back to the program sender, and internal commands skip the host-wait limit. The record's account is incomplete, but no behaviour breaks.
   - Evidence: `internal/loomcli/resume.go:107`. `internal/loomcli/wiring.go:1437`. `internal/runpusher/start.go:330-340`. `internal/boardengine/spawn.go:63-68`. The fallback is `postSigned` in `internal/orchcli/notify.go:303-317`.
   - Fix: add one sentence to D7 that the pushers the admitted verbs start also outlive the child and keep the caller's strand name, which no decision of theirs reads.

**Tool calls (6)**
1. Grep of strand-name uses in `boardengine` and `boardcli`: the manifest held only `runsettings.go` and `cli.go`, not the engine's own session guards.
2. `internal/creelcli/goclient.go` and `internal/orchcli/notify.go`: how a process with a foreign strand name posts mail was not in context.
3. `internal/creelcli/spawn.go`, the daemon's exit in `server.go` and `proc.Detach`: the daemon's environment and lifetime were not in context.
4. `queue.go`, `recur.go`, `runlock.go` and the `board queue` help: the guard bodies that call 1 pointed to.
5. `notifyPrime`, `runintents.go` and the `startPusher` wiring: one hop past calls 2 and `resume.go`.
6. Creel's request and response line limits: needed to check D7's 8 MiB cap against the existing transport.

I created no throwaway repository.
