```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: tracing the code paths that already write or read the state each decision changes, and whether the decision survives them.

**Findings**

1. **BLOCKING — D4: the hard-cap continue is refused by an existing path the record does not mention.**
   - `internal/loomcli/circling.go:133` says "`continue` also refuses a round at or past its perch's hard cap, whoever asks".
   - At :197-204, `latest >= hardCap` refuses and names two ways forward: accept, or raise the hard cap.
   - `perchHardCap` (:388-393) resolves the cap from the seed and recipe config. It does not read a per-run grant.
   - So D4's "driver records a continue for one further round" is refused by the circling path. The review loop's own cap check (`loomengine` `Caps`, `reviewbudget`) and `driverules.go:301` (`AwaitsOperator`) also see the round as past the cap, and would hold it again at once.
   - The arbiter's eligibility reads "at or past the hard cap" the same way, as the fabric-slug attempt-2 verdict shows.
   - Fix: D4 must say that the grant raises the segment's effective hard cap by one, and that every reader of the cap reads the grant from the run records. Those readers are the circling verb's `hardCap` dep, the loom review loop's cap, the driver's `AwaitsOperator` fact and the arbiter's eligibility. Otherwise D4 changes nothing.

2. **MEDIUM — D5: the existing landing route never resumes, and its trigger has no structured cause.**
   - `stopclass.go:155` gives `ClassLanding` `lymBound: 0`.
   - The driver rule hands a blocked landing halt (`stop.HandBack`) straight back ("only the orch's resume lifts it") before any table row is asked. D5 must say that this rule asks `landing-rerun` first. As written, the new row has no caller on the path that runs.
   - Second problem: "only failures are budget findings or a memory-pressure stop" is known today only from the halt's reason text ("landing gate's only failures are test packages over their time budget…").
   - `driverules.go:6` says only the budget-exhausted and precondition-unmet rows read reason prefixes. A third prefix reader also conflicts with PATTERN-sole-parsers.
   - Fix: D5 should name a structured Stuck cause, or a landing-halt kind that `landingshed` records, for the transient set.

3. **MEDIUM — D1: the landing notice already has its own key and retry memory, and the record does not reconcile them.**
   - `internal/dobbyengine/landnotice.go` decides each run's notice from `beam.land_notice` (:4, :25). It keeps an owed `Line` that is posted again every tick until a post succeeds (:30, :164-177).
   - A landed motif run's Sketch line goes out "whatever beam.land_notice reads" (:4, :143).
   - D1 adds a `landing` class in `beam.orch_wake_batched` over the same notice. That gives two keys for one event, with no stated precedence.
   - It also leaves open whether a batched landing clears the run's owed memory. If it does not, the line stays owed and the notice posts anyway. If it does, a failed flush loses nothing only because the event record keeps the landing, and the record says nothing about the motif Sketch line, which no other path follows up.
   - Fix: say which key wins, that a batched landing clears `landnotice`'s owed line, and whether the motif Sketch line is ever batched.

4. **MEDIUM — D9: the existing board task guard does not bound the triage agent, so the bound the record implies is new code, not an admission.**
   - `boardengine.IsRunAgentSession` (`taskguard.go:15`) is true only for a strand name that carries a task slug under a non-orch role. `checkTaskCreation` refuses only such strands.
   - A triage agent whose strand is slug-free, like the intake agent's, passes that guard already: it can create any task.
   - The Constraints line "D9 admits the triage agent's strand … through its record" misreads the path. The guard has to be added, as `boardcli/cli.go:204`'s `intakeagent.IsStrand` branch does for intake. It must refuse writes outside the batch, and project, profile and queue changes.
   - The acceptance criterion's refusal test is right, but the decision should state that the refusal is a new guard keyed on the triage record.

5. **MEDIUM — D9: the triage tick record and a dobby restart can start a second agent on the same batch.**
   - `triage.go` records `LastTick` (Covered and Read) after the post (:231, :259-263, :318).
   - The record does not say when the tick is recorded once an agent takes the batch. If it is recorded at the agent's start, a failed agent's fallback line must still cover those notes. If it is recorded at the end, a dobby restart mid-agent re-reads the notes as fresh and starts a second agent.
   - The intake agent avoids this with its record standing from start to conclusion.
   - Fix: D9 should say that the triage record stands for the agent's life, and that the tick is recorded when the agent concludes or when the fallback line posts.

6. **LOW — D3: the arbiter's note filing survives the board guards (checked).**
   - The arbiter's strand `ly:<slug>:arbiter` is a run agent, so `checkTaskCreation` lets it write notes. `UpsertTaskWithRecord`'s refusal applies only to `--record-file`, which D3 does not use.
   - No change is needed. D3 should just not pass a record file.

7. **LOW — D5 with the third-halt class.**
   - `operatorThirdHalt` on `ClassLanding` counts halts at the row. D5's first halt and its re-run halt count as two, so a third halt at Finalize from any cause is severe.
   - This holds, and the record's bound says so. No finding beyond confirming it.

**Paths traced**
- D1: `landnotice` owed line and `beam.land_notice` break, as finding 3. Hub event readers (digest) survive, since the field is optional.
- D3: circling settler admission survives. Board note write survives. `resumePrecondition` survives.
- D4: the circling continue cap check, `perchHardCap`, `driverules` `AwaitsOperator` and arbiter eligibility break, as finding 1.
- D5: the `ClassLanding` table and landing hand-back rule break, as finding 2. Parent lock wait survives.
- D6 and D7: stencil and text only. No running path reads them differently.
- D8: `timingstops` and digest are read-only additions and survive.
- D9: board task guard (finding 4) and triage tick record (finding 5) break as written.

**Tool calls**
- Grepped `loomengine/caps.go` for cap semantics. My context had only the subagent's one-line summary of the cap.
- Grepped `landnotice.go` and `triage.go` for retry state and tick marks. I had not read either file.
- Grepped the `boardcli` and `boardengine` guards on agent writes. My context lacked how the board judges a strand's task creation.
- Grepped the hard-cap checks in `circling.go`, `shedadapters` and `driverules`, to confirm who refuses a continue past the cap.
- Grepped `driverules` and `stopclass` for the landing class bound and the prefix reading. I needed the landing route's existing rule.
- Read `recordupsert.go` and `taskguard.go` spans, to confirm whether the arbiter and triage strands pass the task guard.
