```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked every bound, guard and claim about existing code in the decision record.

**Claims attacked**
- D1, an old loom driver's clean reflection archives its notes and `Land` hands none of them on: held. Archive siblings are excluded in D2.
- D1, a run at `Friction-Reflect` ends through the stub after a deploy: held.
- D2, the hand-off runs for every run that reaches `Land`: held, since it is placed first in `Call` (land.go:197-228).
- D2, the wait holds no other landing of the hub: held, since it runs before `acquireLandLock` (land.go:202).
- D2, the mark lets a goto's re-run child hand on its new notes: held. `friction.NotePath` gives a new name whenever the old one is still live (friction.go:146-152), and the copied notes stay live.
- D2, the mark bounds the hand-off to one copy per note: held, and the record states the lost-mark case.
- D3, a cache whose notes are all in the records archive: held.
- D4, a non-starter never stops, extends or clears while the starter's worktree exists: held. The runner is per worktree (dobbyagents.go:62-94).
- D4, `exitWorktreeGone` stops the reflection agent it started: broken, F-BB1.
- D4, the agent's window lasts at most `timeout_min` plus usage-limit waits, and a cleared record's agent "runs until its shuttle timeout": broken, F-BB2.
- D4, the record alone keeps one reflection in flight per machine: holds except in the overlap cases the Bound names. The 24-hour clear also fires while the starter is alive; that case is folded into F-BB2.
- D4, the retry backoff bounds how often issues are filed again: held for a cleared deadline. A start error leaves a record with no strand that settles at the deadline, which is also bounded.
- D4 settle, removing subdirectories that are empty or hold only temp files, against the hand-off's temp files: held, since both run under the lock.
- D6, the predicate holds after a goto: held, since it reads only the current row.
- D6, a window that stays open closes at teardown, as today: broken, F-BB3.
- D6 Bound, the verb runs only from `Close-Window`: broken, F-BB4.
- D6, the verb takes no server lock because it ends no session: held.

**Findings**

**F-BB1**
- Severity and class: MEDIUM, design.
- Location: `_lym/discussion/decision-record.md#D4`, lines 92-93 and Open risks lines 197-199.
- Summary: D4 calls it "unverified" whether the `exitWorktreeGone` stop reaches a beam's strand. The code already answers it: the stop never reaches it, so the line is a deferred research question with a known answer, and the claim that the exiting dobby "also stops the reflection agent it started" is false.
- Evidence:
  - `PrimeTidyShuttle` is a runner over the prime (dobbydeps.go:649).
  - `Runner.StopStrand` calls `FindRun` under the prime's anchor, which cannot find a run record kept under the beam's `.lym`. It then falls back to `removeStrandIfPresent(r.reed, guid)` (stop.go:184-186).
  - That reads `reed.Status()`, which is scoped to the prime's own session (`requireSessionLocked` and `SessionName()`, reedengine/lifecycle.go:1232-1238).
  - The beam strand is therefore untracked, the call returns nil (stop.go:292-294), and `exitWorktreeGone` logs "stopped the … agent" (loop.go:740) when nothing stopped.
- Fix: state that the prime-runner stop reaches no beam strand, citing these lines. Then either have the hub reed server's strand removal take the GUID directly, or drop the claim and keep the Open risk as stated fact rather than as unverified.

**F-BB2**
- Severity and class: MEDIUM, design.
- Location: `_lym/discussion/decision-record.md#D4`, lines 121 and 131.
- Summary: the shuttle timeout that is said to bound the agent is enforced only by `run.Wait` in a goroutine of the starting dobby's process.
- Evidence: dobbyagents.go:120-123. shuttleengine/doc.go:340 says the wait is bounded by the run's Timeout, so the bound lives in the process that waits.
- Counterexample:
  1. The starter dobby crashes or re-execs, which `CheckBinary` does on every deploy (loop.go:797-807).
  2. After that, nothing bounds the agent except the starter's own settle at the deadline.
  3. In the two cases where any dobby clears the record (starter worktree gone, or 24 hours past the raw deadline), nothing stops the agent at all. Line 131's "runs until its shuttle timeout" is false: it runs until it ends by itself.
  4. The 24-hour clear also fires while the starter's dobby is alive. Suppose the starter has moved the deadline out by a long usage-limit wait. A weekly limit can exceed 24 hours. A non-starter reads the raw deadline, clears the record, and on its next tick starts a second agent over the same notes.
- Consequence: the "may overlap the next reflection once" bound is not held.
- Fix: state that a cleared or orphaned agent is unbounded once its starter process is gone. Either have the clearing dobby remove the strand by GUID on the hub reed server, or measure the 24-hour clear from the starter's extended deadline written into the record.

**F-BB3**
- Severity and class: MEDIUM, design.
- Location: `_lym/discussion/decision-record.md#D6`, line 157 ("a window that stays open closes at teardown, as today").
- Summary: if a detached attach exits nonzero, which D6 itself leaves unverified, the window does not close at teardown. It becomes a permanent interactive shell, which is worse than today and is the very pile-up of windows the task exists to remove.
- Evidence: on a nonzero status, `attachLineWaiting` polls only `pairGoneWaitSeconds` (30 s) for the worktree's removal, then runs `exec bash` (termwindow.go:183-212). `Land` stands for minutes after `Close-Window`: the origin wait plus a deploy bounded at 30 minutes (land.go:41). The worktree is therefore still present when the 30 seconds run out.
  - Today, the attach ends only when teardown kills the session, just before the worktree is removed, so the wait catches the removal.
- Fix: state this failure mode in D6. Make the claim conditional on the 0 exit, or have the detach row run only once that exit status is pinned, for example by ordering the tmux-tier test before the row is turned on by default.

**F-BB4**
- Severity and class: LOW, design.
- Location: `_lym/discussion/decision-record.md#D6`, Bound, line 165.
- Summary: "the verb runs only from `Close-Window`" bounds the row, not the verb. `lym reed detach` is a new public CLI verb that the operator or any session's agent can run against any worktree at any time, and it detaches the operator's terminals.
- Evidence: D6 line 150 introduces it as a standalone verb. No guard or caller restriction is stated.
- Fix: bound the verb itself, for example by refusing it from inside a task session, or state that it is open to any caller and what that lets through.

**Tool calls**
- Read `internal/friction/*.go` for the note writer's file naming, to test D2's mark-by-name claim; the context did not hold the writer.
- Grepped `internal/shuttleengine` doc and `Wait` for who enforces a run's timeout, to test D4's agent-lifetime bound; the context did not hold the enforcer.
- Read `shuttleengine/doc.go:325-345` and `reedengine` `Engine.Status` to settle whether the prime runner's stop reaches a beam strand; the context did not hold `Status`.

I created no throwaway repositories.
