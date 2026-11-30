```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on a concrete case and checked the end state against the decision's purpose.

**Findings**

1. **MEDIUM — D4: a slow start is chased as a missing arbiter.**
   - Case: the arbiter's `Shuttle.Start` is still inside the start's load-turn API-error hold, which backs off from 30 s up to 5 min (`PATTERN-daemon-wakeups`, `internal/shuttleengine/loadturn.go`).
   - The attempt's `strand_guid` stays empty past the 3-minute bound while the driver still holds its lock and is legitimately starting the arbiter. D4 chases it at once as missing, which is a false "missing" line plus a severe post later under `full`.
   - After D2, a render failure leaves no attempt at all. An attempt with an empty guid then means one of two things: a `Start` error, after which the driver has handed back and released its lock, or a start still in progress.
   - Fix: count an empty guid as missing only once the driver lock is no longer held. While the lock is held, leave the attempt to its deadline check.

2. **MEDIUM — D4 with the existing chase: one stop gets two chases.**
   - Case: `Shuttle.Start` fails. `settleFresh` returns "start the arbiter agent" with `attempt.json` and `prompt.md` but no guid. The driver hands back, and `recordHalt` stamps `settle: orch` on the review-escalation class.
   - D4 chases it at once, and the existing chase chases the same halt again after `beam.halt_chase_min`. Each has its own stall key, so the stall leads to two chase lines and possibly two severe posts. That breaks D9's "one severe post per stall".
   - Fix: say which kind wins. For example, D4's stall supersedes the halt chase for the same stop key, or the halt chase skips a halt D4 has already chased.

3. **MEDIUM — D5: the condition takes in `settle: operator` halts.**
   - Case: a third halt at a row, stamped `settle: operator`, which lym has already posted to Slack. Its driver has exited and nothing is live.
   - D5's condition is "no `settle:` stamp the existing chase already covers". The existing chase covers only `settle: orch`, so D5 chases this halt to the orch.
   - That contradicts `role-autonomy.md`, which says never to relay a `settle: operator` halt. It also opens a second severe post for the same halt under `full`.
   - Fix: D5 should take only halts with no settle stamp at all.

4. **MEDIUM — D6, D8 and D9: the orch has no settling action for idle or overrun stalls, so the operator gets paged.**
   - Case: a row-overrun stall on a run that is simply slow, or agents that are idle.
   - The chase line has to name "the verb or step the orch can take", but D9's list (`lym loom resume`, `goto`, `lym batten`, the hand-back's way forward) holds none that fits a running, unhalted run.
   - The orch cannot settle it, and one interval later the stall is posted as severe on Slack, which mentions the operator. Under `full` that pages the operator for slowness, against the rule that only severe halts reach them.
   - `role-autonomy.md`'s Chases section lists only the three existing kinds, and no decision updates it for D4 to D8, so the orch does not know these lines.
   - Fix: name the orch's action per kind (for example, a creel nudge to the run's agent, or `lym batten` restart of the driver), add the new kinds to the role's Chases section with a `Review:` criterion, and decide whether D6 and D8 escalate to severe at all.

5. **MEDIUM — D10, D11 and D12: the intake agent's liveness and end are not tracked across processes.**
   - Case: the dobby starts the agent through `Runner.StartGated`. Its loop must not block, so it never calls `Wait`.
   - D12's trigger, "when the intake agent's strand ends", is never produced. A gated interactive strand does not end by itself when it writes its report; `Wait` and finalize are what conclude it.
   - D10's verb has to refuse "while an intake agent is live" from a separate process, but no record of the live intake strand is named. The arbiter uses an in-flight marker for this.
   - Fix: name an intake record kept by `internal/intakeagent` under `.lym`, holding the strand GUID, start time and report path. The verb and the dobby both read it. The dobby concludes the agent when the report appears or the 30-minute timeout passes, stops the strand through shuttle's stop, and then posts the D12 line.

6. **LOW — D13: the triage watermark has no stated home.**
   - "Created after the triage first ran" needs the first-run time to survive a restart, or a restarted dobby could move it forward and skip notes.
   - Only the per-note mailed set is said to live in the dobby state record. Name the watermark there too.

7. **LOW — D14: `lym board promote` does not set recipe and profile.**
   - Its payload is slug plus `depends_on`, so recipe `darn` and profile `light` come from an upsert before or after the promote.
   - The rule should say which happens first, so the dobby does not start the task under the recipe's default before the profile is set.
   - Darn's default profile is `light`, which limits the harm.

**Held**

- **D2:** with `Prompt` failing, no attempt is written and the next call has the full budget. Purpose met.
- **D3:** the seam returns `Judge`'s error unwrapped (`seam.go`), and `Prompt` wraps the stencilstore error with `%w`, so `errors.As` reaches `NewerBoardCopyError`. The hand-over runs and the successor re-judges on the new build. Purpose met.
- **D7:** `gateslot.Holder` carries `Worktree` and `Started`, so the dobby can map a slot to its run. Purpose met.
- **D8:** phase medians exist, and the bound is computed as stated. Purpose met.
- **D11:** listing, then starting when none is live. Purpose met, given finding 5.
- **D15:** the guard is extended by role. Purpose met.
- **D16:** prose only.

**Tool calls**

1. `internal/shedarbiter/seam.go` and `drivewiring.go`: whether the Judge seam keeps the error chain for D3, which my context had not shown.
2. `Runner.Start` and `StartGated`: when the strand is created relative to the start, for D4's 3-minute bound (the doc was inconclusive, so I read `run.go` directly in call 4).
3. `internal/dobbyengine/waitreminder.go` rows and `gateslot.Holder` fields: how D5 defines a wait row and how D7 maps a slot to a run, neither of which my context held.
4. `internal/shuttleengine/run.go` lines 555–579: Start's doc comment, to confirm `StartGated`'s start-then-block shape for D4 and D12.
