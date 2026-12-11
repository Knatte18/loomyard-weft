---
dispositions:
  - id: R1
    disposition: fixed
  - id: R2
    disposition: fixed-differently
    reason: "The fix asked for the reconcile spare only in a brokered op. The record-bound spare applies to every reed op instead, since every op loads the same tent-writable reed.json (internal/reedengine/spawn.go:380-405) and a host resume or start reaps through the same reconcile. D2 also no longer clears a record's binding at reed.json's conflict repair, which would otherwise unbind the record and let the reap kill the pane. The self-check added a resume restore of a record-bound strand's binding (internal/reedengine/lifecycle.go:814-818)."
  - id: R3
    disposition: fixed
  - id: R4
    disposition: fixed
  - id: R5
    disposition: fixed
  - id: R6
    disposition: fixed
  - id: R7
    disposition: fixed
  - id: R8
    disposition: fixed-differently
    reason: "The fix asked for the result to be recorded in the run directory. It is recorded in the broker run directory under the per-user lym state directory instead, which D7 guards. The run directory lies under the target worktree's .lym, which the tent can write (D5's Bound), so a tented agent could forge its own gate verdict there. Also, a done run's directory is removed (internal/shuttleengine/wait.go:2135-2145). The join reads the result through list, never from the run directory."
---

# Round 2 fixer-report — decision record

## Changes

Every change is in `_lym/discussion/decision-record.md`, plus a Round 2 entry and Q9/Q10 ledger lines in `_lym/discussion/support-log.md`.

- **R1 (D2).**
  - Each record is filed as `<socket key>/<guid>` under the identity directory, where the socket key is reed's `-L` name.
  - The broker finds a caller's record by scanning its server's key for the pane id and the pane's live pid. The pane options are no key.
  - A record holds the worktree of the engine whose add wrote it. Reed creates a record only at add. Reed sets or clears a binding only on a record of its own anchor and server.
  - Records are written by atomic rename under the owning engine's op lock and read without a lock. This settles the reviewer's unverified lock-order question by design.
  - New Bound: GUID swaps among a worktree's own strands stay within that worktree's scope.
  - New tmux-tier step: a GUID rewritten to another worktree's strand, then a resume, leaves the process unplaced.
- **R2 (D2, D3), fixed differently.**
  - The broker hands reed the record's binding as the end's pane and as the relaunch's previous pane. The previous pane is empty for an unbound strand.
  - Reconcile counts every pane bound by a live record as tracked.
  - The conflict repair leaves records alone.
  - D3's Bound now names `paneId`, `cmd` and `Held` as tent-writable, along with what they still reach within the session and the way forward.
- **R3 (Scope, D5).**
  - The gated kinds are recorded with what each reads and the code each answer rests on:
    - `webster` is `websterengine.Run`, and webster's batches are persisted in its state file. The reviewer's premise that they are held in memory is false (`partition.go:50-64`).
    - `loom-step` is `lym loom step`, which covers seat tables, burler's review and fix, and loom's master start through `runnerMasterStarter`.
    - `loom-arbiter` is new.
  - Each kind runs whole in the host runner, the way a fresh process runs it today, so its gate counters and `HoldDeferral` live there.
  - Loom's tackler is an ungated start.
  - A standalone `lym burler run` is refused inside a tent because it reads a caller-named profile file; burler under loom is served by `loom-step`.
  - Both unverified lines are dropped.
- **R4 (D5, criterion).** Added the `loom-driver` kind (`startLLMDriverArm`) and a served row in the broker-table criterion.
- **R5 (D5, D7, criteria).**
  - The prompt now lives in each brokered run's directory under a new `internal/lymdirs` broker run directory.
  - That directory is added to D7's guarded list, Scope, the D7 criterion's write-grant row and the lymdirs review row.
  - The prompt-size line is replaced by the 1 MiB `maxRequestBytes` bound and the daemon's refusal of a longer line (`server.go:268`).
- **R6 (D7, D5, criterion).**
  - The probes run at every check start outside a tent, whatever its caller: launch, revival with guarded paths passed, and code-run confinement.
  - D5's wording now reads "D7's check".
  - Added revival rows to the D7 criterion.
- **R7 (Goal, D7, criterion).**
  - The checking process lists the sockets in each checked directory, and the probe connects to each of them.
  - D7's Bound names a `TMUX_TMPDIR` lym's process does not see.
  - The Goal is narrowed to the directories D7 checks.
  - Added a criterion row for a grant on a single socket file.
- **R8 (D3, D5, D6, criterion), fixed differently.**
  - The runner records the outcome, the gate verdict and the kind's answer in the broker run directory. Shuttle's run record holds no verdict (`rundir.go:99-209`, `wait.go:2068-2076`).
  - `list` answers that result.
  - The join finds a run by run id or by output-file set through `list`, and treats it as finished only once a result is recorded.
  - Before an ungated start, the runner runs shuttle's attach probe, superseded-strand removal included.
  - Added a tmux-tier step for a failing gate.

No test was added or changed: the target is a decision record, so nothing was red-checked.

## Self-check

- fix-proposal 1, BLOCKING (resume relaunches a record-bound strand from `reed.json`, then the old pane is reaped): fixed. D3 has resume restore a strand's binding from a live, pid-matching record before it plans, and there is a tmux-tier step.
- fix-proposal 2, MEDIUM (a revival has no launch to compute guarded paths from): fixed. D7 names the paths a revival computes itself, and the Bound says a revival skips the provider account files.
- fix-proposal 3, LOW (the lookup could match a stale record): fixed. The lookup matches the pane id and the live pid.
- fix-way-forward 1, MEDIUM (gated callers cannot rejoin by id): fixed. A gated start that matches a running brokered run's kind, target and attempt gets that run's id.
- fix-way-forward 2, MEDIUM (a dead runner leaves a join waiting forever): fixed. `list` answers a run whose runner is gone without a result as ended with no result. The join fails with a way forward, and there is a criterion step.
- fix-way-forward 3, LOW (the `Held` way forward names no step): fixed. It now names `lym reed remove` and starting the strand again, plus a resume for a reaped strand.
- fix-way-forward 4, LOW (the revival row names no access): fixed. It now says "write grant".
- fix-way-forward 5, LOW (Open risks is stale): fixed. Added the identity and broker directory grants.
- fix-consistency 1, MEDIUM (D8 contradicts D7's host-side checks): fixed. D8 says only that no check runs with the switch off.
- fix-consistency 2, LOW (D1's Bound credits the launch check alone): fixed.
- fix-consistency 3, LOW (the `PATTERN-lym-files` constraint omits the broker directory): fixed.
- fix-consistency 4, LOW (two meanings of "directory"): fixed. The broker answers the shuttle run directory under `.lym`.
- fix-consistency 5, LOW (no criterion for the reconcile spare): fixed. Added a tmux-tier step, merged with fix-proposal 1.
- fix-consistency 6, LOW (`loom-step` carries an attempt): fixed. The request form names the attempt.
- fix-claims 1, LOW (the session-only kill citation was incomplete): fixed. Added `spawn.go:161-167` and `strand.go:815-824`.
- fix-claims 2, LOW (the pane options carry more than the name): fixed.
- fix-claims 3, LOW (the `loom-step` subprocess citation): fixed. It now names the process `RunUntilStop` spawns (`shedverbs/step.go:284-288`).

## Disputed

None.

## Deferred

None.

## Rulings

None.
