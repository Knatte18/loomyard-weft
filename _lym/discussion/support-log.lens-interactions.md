```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked every pair of decisions in the record that share state, a key or an ordering.

**Pairs checked**
- D2 × D3: held. A render refusal returns before any attempt record exists, the hand-over spends no spawn, and the successor arbitrates afresh.
- D2 × D4: broken. See F1.
- D3 × D5: held. The hand-over halt is stamped stale-build, whose verdict is orch, so the existing chase owns it.
- D3 × the existing stop tracking (`ensureTracked`): partly broken. See F5.
- D4 × D5: unclear. The two disagree on what "in flight" means. See F4.
- D4 × D9: held. D4 chases at once, and the severe post follows one interval later.
- D5 × D6: held. D5 needs no driver lock and D6 needs a live driver, so they never meet.
- D5 × the existing `settle: orch` chase: held. Stamped halts are excluded, and `recordHalt` turns `settle: lym` into orch.
- D6 × D8, D7 × D8, D4/D5 × D8: broken. One stall gets several chases and severe posts. See F2.
- D6 × the idle notice: held. They share the same condition and the notice is unchanged.
- D8 × D9 pause/sleep handling: held.
- D10 × D11 × D12 (who owns a live intake agent and its report): broken. See F3.
- D11 × D13: held. Notes the intake agent files are new, so triage picks them up.
- D13 × D14: held. A note left for the operator is mailed once, and notes folded by `lym board merge` leave harmless state entries.
- D14 × D15: held. The guard refuses the intake role and admits the orch.
- D14 × the `true` rule and severe class 2: held.
- D1 × D11/D13 (prime dobby on the prime owner machine): held.
- AC D2, D4–D9, D11–D16 against their decisions: consistent, except AC D3 (F5) and AC D10/D12 (F3).

**Findings**

F1 — MEDIUM — D4 (with D2). The 3-minute rule for an empty `strand_guid` can chase a healthy arbiter that is still starting.
- After D2, an attempt record with an empty `strand_guid` exists only while `Shuttle.Start` is running, or after a driver died during the spawn.
- `strand_guid` is filled only after `Start` returns. A start blocked behind a failed skill-load turn retries from 30 seconds up to 5 minutes (PATTERN-reed-panes, "An API error holds the prompt").
- So D4 would chase an arbiter that is starting normally. D9 would then post it as severe, while the driver still holds its lock waiting on that attempt.
- The driver-died case is already covered by the dead-driver chase. The #319 case, a render failure, leaves no attempt under D2.
- The record does not say what D4's empty-guid case still catches. Its bound does not allow for start time, and the orch action it names ("settle as a hand-back") collides with a driver that is still waiting. The orch's `lym loom resume` or goto would be refused as driver-not-parked.

F2 — MEDIUM — D9 across D4–D8. One stall raises several chases and severe posts.
- An idle run whose status is unchanged triggers D6 after `beam.halt_chase_min` and D8 after at least 60 minutes.
- A gate past its budget triggers D7 and D8.
- An empty attempt may trigger D4 and D5.
- D9 gives one line per stall key, so a single stuck run produces two chases and, under `full`, two severe posts. That breaks the existing invariant that one halt gets one severe post, which role-autonomy.md states.
- The record sets no precedence between kinds, for example "a run with an open chase of any kind gets no new kind until it changes".

F3 — MEDIUM — D10, D11 and D12. The live intake agent and its report have no owner across processes or restarts.
- D11's "none live" check and D10's live refusal need a persistent record of the live agent. The dobby re-execs on every binary change, so an in-memory one is lost on each deploy. Without it, a restarted dobby can start a second agent or never post D12's line.
- When the orch starts the agent through the verb, which is the only path under `true`, nothing delivers the report to it.
- D12 has only the dobby read reports, and only under `full`. role-intake.md keeps "handle the report's `failed` lines", but the orch has no way to get the report.
- AC D10 and AC D12 test neither the restart case nor the case where the orch started the agent.

F4 — LOW — D4 vs D5. "An arbiter attempt in flight" is not defined.
- If an attempt past its deadline, or one with an empty guid, does not count as in flight for D5, the same halt gets both a D4 line and a D5 line.
- If it does count, D5 depends on D4 having fired. Either way the record should say which.

F5 — LOW — D3 and AC D3. The stale-build class D3 promises will not appear without retracking the stop.
- At an awaiting escalation the driver already tracks the stop as review-escalation, and `ensureTracked` keeps that class.
- `handOver` calls `ensureTracked`, so the stamp stays review-escalation. The hand-over would then count as a halt toward the third-halt severe case.
- D3 should state that the stop is retracked as stale-build before the hand-over is recorded; otherwise the plan can satisfy D3 and still fail AC D3.

No further tool calls were made.
