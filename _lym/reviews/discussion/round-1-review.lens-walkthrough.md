```yaml
lens: walkthrough
outcome: reported
```

Task: the walkthrough lens. I ran each decision's mechanism end to end on one concrete case and checked whether it meets its stated purpose.

**Decisions walked (case → purpose):**
- **D1.** A run under `true` stands at a `settle: orch` halt; the new kinds join `severeRun`. Held.
- **D2.** Render fails on a stale driver at a review escalation. The call returns before `WriteArbiterAttempt`, `arbitrate` hands back, and the next call finds no attempt and still has the full budget. Met.
- **D3.**
  - Arbiter path: a stale driver at an awaiting escalation gets `NewerBoardCopyError`. It retracks the stop as stale-build, `handOver` runs, and a successor of the on-disk build re-arbitrates. Met.
  - Tackler path: reachable only when `LastStepBuildChanged` is false and the driver is older than the on-disk build. Met.
- **D4.**
  - Spawn failure: `Start` errors, so the attempt keeps an empty `strand_guid` and `prompt.md`. The driver hands back and frees the lock, and D4 chases. On `lym loom resume`, `settleExisting` attaches with an empty guid, hands on and writes the envelope. Met.
  - Driver-died case: not met (finding 4).
- **D5.** A halt with no `settle:` stamp, checked against D5's declared waits: not met (finding 2).
- **D6.**
  - Raddle split approval: not met (finding 2).
  - Ambiguous bound, quiet window against `beam.halt_chase_min` (finding 6).
- **D7.** A gate hold past its bound: met. A verify marker with no slot: the bound is unstated (finding 7).
- **D8.** A tapestry run at a Code-Bouncer row: not met (finding 3).
- **D9.** A D8 chase at row R, then a gate hang at row R: not met (finding 1). An attempt number in the D4 key: inert (finding 8).
- **D10.** The orch runs `lym board intake start`, then the dobby starts an agent: met.
- **D11.** A permanently failing issue: not met (finding 5).
- **D12.** The agent writes its report, then retries a close: not met (finding 9).
- **D13.** A note the intake agent filed after the watermark from an issue filed with the token: mailed once. Met.
- **D14.** Two bug notes in one package: merge, promote with recipe and `depends_on` in one write, set the profile, then release. Met; the order is consistent with `promoteTo`, which never releases.
- **D15.** The intake strand promotes: refused. It releases: refused, but the refusal names the wrong way forward (finding 10).
- **D16.** Glossary lines: met.

**Findings**

1. **MEDIUM**, design, `_lym/discussion/decision-record.md` D9 "Precedence".
   - Case: a running run at row R gets a D8 overrun chase. At the same row a gate hold then passes its D7 bound.
   - D7 is "at the same key", so it is recorded as covered and never chased. D8 never posts as severe, so the gate hang gets no severe post and no further line. That breaks the Goal: "no run stalls silently".
   - The same happens when D6 goes first, and when an existing question chase is followed by a dead driver past its cap at the same row.
   - Evidence: `severe.go:411-451`; `chaseStall` posts as severe only from the stall's own chase.

2. **MEDIUM**, design, decision-record D5 "declared wait" (used by D5, D6 and D8).
   - The wait reminders read a wait only for a *running* child at a reminded row (`waitreminder.go:117`), so a halted child never matches D5's first clause. The reminded rows are only PR-Review and Sampler-Session (`beamcli/dobbydeps.go:969`).
   - Case: a raddle run waits for the operator's split approval in its pane (`loomcli/raddleverbs.go:131`). Every agent is idle and the driver is alive. That row is not reminded and is no park.
   - Result: D6 chases after `beam.halt_chase_min` with the action "hold the run", and D8 later does the same. The role file says this wait is the operator's, never the orch's.
   - Beam-Await is excluded from the reminded rows (dobby `doc.go`) and is exposed in the same way.

3. **MEDIUM**, design, decision-record D8 bound.
   - Case: a tapestry run at a Code-Bouncer row. The webster phase sums Describe, every Webster card, every Code-Bouncer round, Drift-Verify and Drift-Recheck (`timingspans.go` `jacquardPhaseTable`).
   - So 3× that per-run phase median is many times one row's usual time, and a row stuck for hours is never flagged. The purpose, "longer than its row's usual time", is missed.
   - D8 also leaves out the window `ComputeTiming` is called with. The medians depend on `opts.Since` (`timing.go:162-175`), and a zero Since makes per-day buckets from year 1.
   - "As `reportengine.PhaseMedian` gives it" names a struct type (`timing.go:124`); the computation is `ComputeTiming`.

4. **MEDIUM**, design, decision-record D4 "chased at once".
   - Case: the driver dies between writing `attempt.json` and recording the strand. The lock is free and `strand_guid` is empty, so D4 chases on the next tick.
   - Batten's respawn takes the lock moments later and attaches to the arbiter, which may be live but untracked. The orch is then told to settle a stop that a live arbiter or the respawned driver is still settling.
   - The driver-dead notice has `driverStartGrace` for exactly this gap (`runnotice.go:46-50`); D4 has none.

5. **MEDIUM**, design, decision-record D11, which claims "spawned only when there is work".
   - Case: an issue whose import wrote the board but whose close failed twice stays open, with a `failed` line.
   - Every later import prints `recorded`, and the intake rules re-run a close only after an import that wrote (`role-intake.md`). So the issue is listed every interval forever.
   - Each listing spawns a model agent and posts the same `failed` line, unbounded.

6. **LOW**, consistency, decision-record D6.
   - The stall fires "once it has held for `beam.halt_chase_min`", yet "the notice's quiet window … apply to the stall too" (`RunNoticeDeps.Quiet`).
   - With quiet at 30 and the chase interval at 15, the record does not say whether the stall fires at 15, at 30, or at 30+15.

7. **LOW**, design, decision-record D7 verify clause.
   - The bound is the factor times "the largest tier timeout" of a gate hold, but a verify marker carries no tier (`verifytree/marker.go` `Marker`). An unslotted running verify therefore has no stated bound.
   - The start is also unstated: `Started` or `WaitStarted`.

8. **LOW**, consistency, decision-record D4 "stall key carries the attempt number, so a later attempt is a new stall" against D9 "one chase per stop key".
   - A second attempt at one stop key never exists: `Settle` returns the existing attempt for the key (`call.go:140-145`). Even if one did, D9 would mark it covered.
   - The clause is inert and contradicts D9.

9. **MEDIUM**, design, decision-record D12 "concludes the agent once its report exists".
   - Case: the agent writes its report, then re-runs a failed close payload as the intake rules require. The next probe tick sees the report and stops the strand mid-retry, so the dobby posts a report the agent was still changing.
   - The judges conclude on a gate plus outcome done (`call.go:270`, `VerdictGate`), not on a file merely existing.

10. **LOW**, consistency, decision-record D15.
    - The release refusal names `"kind":"note"` as the way forward. A release of an existing task has no note-filing way forward.
    - Today's guard only refuses task creation (`boardengine/taskguard.go:34-52`), so the release refusal is new and its way forward is wrong.

**Tool calls**
1. `BuildChanged`, `readWaits` and the arbiter Judge wiring: `BuildChanged`'s semantics and the reminder's running condition were missing from context.
2. Raddle approval wait, reminder rows and the intake created stamp: needed to know whether these waits count as declared.
3. `boardengine/intake.go` and `raddleverbs.go` spans: confirm where an imported note's created time comes from, and the raddle approval wait.
4. (Same call as 3; combined greps.)
5. None further.
