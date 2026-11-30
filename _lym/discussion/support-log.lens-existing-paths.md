```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing code paths that each decision's state meets. I made 5 extra tool calls, listed at the end.

**Findings**

1. **MEDIUM — D7: the gate stall duplicates the dobby's existing gate-hold notice under a second bound.**
   - `internal/dobbyengine/gatehold.go` already reads the held gate slots on every probe tick.
   - It posts one line per hold of a driven run past `gateHoldBound`. That bound is `cfg.GateHoldFactor` times the largest tier timeout, measured on awake time and deduped in the run's watch memory.
   - D7 adds a second detector over the same holders with a different bound: the slot timeout plus `beam.halt_chase_min`. The orch would get two lines at two different times for one hold.
   - The record says D6 builds on the idle notice but is silent on the gate-hold notice.
   - Fix: D7 should promote the gate-hold notice's own condition and bound into a stall, as D6 does with the idle notice. It should also state what it adds for verify markers, which gatehold does not read.

2. **MEDIUM — D3: a hand-over reached from `arbitrate` keeps the escalation class, not `stale-build`.**
   - At an awaiting escalation the driver has already tracked the stop as `review-escalation` or `budget-escalation` before it calls `arbitrate`.
   - `goDriver.handOver` calls `ensureTracked`. That function returns early for a key it already tracks, and it keeps a recorded escalation class.
   - Only the rule-table route gets `stale-build`, through `classOf` with `driveActionHandOver`.
   - So under D3 as written, `recordHalt` stamps the old class. It counts a halt at the row (toward the third-halt operator case) and stamps `settle: orch`. The existing chase would then chase the hand-over if the successor is slow.
   - The record states the class result but not that the arbitrate route has to re-class the stop itself. Its acceptance test would catch the gap, but the design should say it.

3. **MEDIUM — D4: an attempt with an empty guid and no envelope, left at an earlier stop key, is chased forever.**
   - The record checks the newest attempt only for an empty `strand_guid` or a passed deadline.
   - Such an attempt gets an envelope only when a later `Settle` for the same stop key reaches `settleExisting`.
   - After D2, it can still be left by a driver that dies between the record write and `Shuttle.Start`, and by attempts written before this change.
   - If the orch then moves the run on (a `goto`, a resume, a circling verb), no call settles that key again. The attempt keeps no envelope, and D4 chases a run whose current stop it no longer concerns.
   - Fix: D4 should count only an attempt whose stop key equals the run's current stop key.

4. **LOW — D6: no stall when the idle notice is off.**
   - In `runnotice.go`, `judgeAgents` gates the quiet condition on `quiet > 0`, and "zero sends none".
   - D6 rides on that condition, so a hub that sets the quiet window to zero gets no idle stall either.
   - The record should say whether D6 inherits the off switch or measures idleness itself.

5. **LOW — D13: the triage watermark and the mailed set are lost when the prime owner machine changes.**
   - Both live in the dobby state record, which belongs to one machine's dobby.
   - When the prime's owner moves, the new machine's dobby starts a fresh watermark. Bug notes filed in between are never mailed.
   - The record is silent on what happens at an owner change.

6. **LOW — D11: unclear how the new key is layered.**
   - `p0-is-the-hub-beam-value` is changing how hub `beam.*` values are held: `hubdefaults.go` and `tasksetting.go` in its changed paths.
   - D11 adds the hub-level `beam.intake_interval_min`. The record does not say whether a task's or beam's settings can set it, or only the prime's.
   - Its open risk treats the overlap as a rebase matter only.

**Paths traced, per decision**
- D2: `ListArbiterAttempts`, which feeds the spawn budget, reads one attempt fewer after a render failure: survives. `settleExisting` no longer meets an empty attempt from a render failure: survives. Report and timing parsers of attempt records read only attempts that exist: survives.
- D3: the rule-table hand-over route checks `BuildChanged` against the last step's build, and `handedOver` against the settle records: survives. `ensureTracked` and `recordHalt` stamp the escalation class: breaks (finding 2). The successor driver spawned through `loomcli/drivewiring.go` re-runs `Settle` with no attempt left behind: survives.
- D4: `settleExisting` and its hand-on with cause missing, at the same key: survives. A run moved on by the orch: breaks (finding 3).
- D5: the existing `settle: orch` chase, the wait-reminder rows (`readWait`) and the park mark: survives, as far as traced. I did not verify that every awaiting stop with an empty class is one of the wait reminders' rows.
- D6: `judgeAgents` and its `waitLive` check: survives, except the zero-quiet case (finding 4).
- D7: the gate-hold notice in `gatehold.go`: breaks (finding 1).
- D8: the status is rewritten only by Shed's persist calls and `RecordHaltFacts`, with no periodic heartbeat found. A network-wait loop that persists transient marks would reset the clock, which is acceptable.
- D11 and D13: the state-record owner change (finding 5); config layering (finding 6).
- D15: `checkTaskCreation` is reached only from `board.go`, through `IsRunAgentSession`. The intake strand has no slug, so it passes both that check and `isOperatorOrOrchSession`. D15's extension is therefore needed, and it should be keyed on the role, not on `IsRunAgentSession`, so that function's other uses do not change.

**Tool calls**
- Read the head of `gatehold.go`, the wait functions in `waitreminder.go` and `shedengine/activity.go`: my context had only the subagent's one-line mention of the gate-hold tracking.
- Read the bound and notice lines in `gatehold.go` and the idle wait check in `runnotice.go`: needed the exact bound and the quiet gating.
- Grepped the shedengine status writers and the task guard's callers: needed to know what rewrites the status (D8) and where the guard runs (D15).
- Grepped the `SpawnSuccessor` wiring and the hand-over rule in `driverules.go`: needed the condition the successor and the rule table use (D3).
- Used one call on the `cd` and status checks folded into the first command; there was no separate read.
