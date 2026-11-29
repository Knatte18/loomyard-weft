```yaml
lens: bound-breaker
outcome: reported
```

The bound-breaker review found 2 BLOCKING, 6 MEDIUM and 3 LOW findings.

**BLOCKING**

1. **D6 — `Parked` cannot be derived from a yield, because a yield leaves no record.**
   - Evidence: `internal/shedengine/doc.go:20-21` says of a Yield outcome that "Shed persists nothing, and Run returns RunYielded".
   - Evidence: `shed.go:94` says the run "stays at the same row, still running".
   - Counterexample: B yields at `Dependency-Await`. `pairteardown.ReadRun` sees state running at that row, which is the same reading as a run mid-merge or mid-fixer. `runfsm.Judge` therefore reads Running, B keeps its slot, and the dobby never closes its session.
   - Drift-Await already yields in the same shape (`driftengine/await.go`), so the record's own D6 acceptance test, "a yielded `DependencyAwait` row", matches nothing persisted.
   - D6 needs a persisted fact the record names: a park mark in the plan-ahead record, a new shed state, or the `ahead_of` board field together with the row.

2. **D4 and D5/D7 — the "A landed as planned, B goes straight on" path fails the plan gate in step 6.**
   - Counterexample: B's card edits a symbol A creates. Per D4, the card spells it with A's `plan:` handle or created path.
   - A lands exactly to plan, the fixer records no entry, and step 6 re-runs the plan gate with the exemption off.
   - Per `loom-plan-spec.md`, a `plan:` handle is a "plan-local draft spelling" valid only inside its own plan and only in `Create:`. B's Edit target spelled `plan:…` is malformed or a `bare-symbol-target`, and a glyph whose spelling differs from what A built fails the resolve pass.
   - Neither the fixer (D7 edits no card) nor the Plan-Review ring (reached only on an amendment) rewrites these refs. B goes Stuck on every plan that planned ahead.
   - D5 needs a step that respells refs against the merged tree, or a rule that a step-6 finding routes to the Plan-Review ring as an amendment.

**MEDIUM**

3. **D1 — "a producer the recipe places after the `approve_seam: plan` row" breaks for a tapestry dependency.**
   - A tapestry run's board status names an inner jacquard producer, such as `running · Webster`. Tapestry's own rows are only the Motif and Jacquard blocks, so Webster has no position in "its recipe".
   - The rule must resolve through block rows into the inner recipe, or a tapestry A, the common case, never counts as planned.

4. **D2 — the yield on a missing `approved: true` is unbounded and holds a run place.**
   - The record says the only cause is "the dependency's push is still owed". A second cause exists: A was sent back past approval (goto Plan-Write, or `--amends-plan`) between B's release and B's Ahead-Check. A's new overview then lacks the flag until it is approved again.
   - B yields at Ahead-Check, not parked, and holds a slot under `beam.max_runs` for as long as A's re-plan takes.
   - D2 needs a bound or a fall-through to Ahead-Await parking.

5. **D6 vs D3/D5 — "nothing the resume needs is read from origin" contradicts the merge.**
   - Counterexample: A lands on another machine (owner differs). Its landing reaches B's machine only through origin, so B's local parent branch lacks A's landing.
   - Dependency-Await then merges a parent tip without A, and the fixer and the drift re-capture run against a tree with no A.
   - The merge needs origin's parent, a fetch through fabric, and the landed-check should key on that tip rather than on the board's `done` alone.

6. **D7 — the cap counts decision entries, so a fixer can pass any amount of change under it.**
   - One `lym loom decision add` entry with `--amends-plan` can rewrite the whole design.
   - The bound "the cap bounds how much it changes before a human looks" does not hold as stated.

7. **D5 — the order of mark-clear and amendment routing opens a window for C.**
   - Step 7 clears B's `ahead_of` before the row routes B to Plan-Burler-Review. B's status then reads Plan-Burler-Review, before approval, so C is held, which holds.
   - When no amendment was recorded but step 6's gate failed, the order of steps 6 and 7 decides whether the mark clears before a Stuck. If the mark clears first, a later goto Plan-Write leaves B unmarked.
   - C can then plan from B's next approval with no realign. That is acceptable, but the record does not state the order for a failure in step 6.

8. **D8 — one parked run per chain does not bound fan-out.**
   - Counterexample: A has dependents B1…B5, and each is a separate chain, so all five plan ahead, park and take no slot.
   - Five pairs sit on disk unbounded by `beam.max_runs`, the per-task `beam.plan_ahead` is the only lever, and D6 states no bound on parked runs per machine.

**LOW**

9. **Constraints — "`NoSlot` is the one existing exemption" is wrong.** `OwnedElsewhere` and `EntryEnded` also take no slot (`dobbyengine/passes.go:69-81`). The conclusion that `Parked` must exempt itself still holds.

10. **D3 — "exactly as it would have after a later start" holds only in part.** The merge happens at Ahead-Await, before Drift-Baseline, so the baseline is right. B's fork point is unchanged, though, and drift and Parent-Align read the merge record's aligned tip rather than a fork point, unlike a fresh start. This is harmless but not "exactly".

11. **D2 — a dependency deleted from the board reads as met (`boardengine/dependency.go`: `!found` returns true).**
   - A parked B is then resumed and merges a parent with no A.
   - The fixer will need large changes, so this ends on the D7 cap. Given finding 6, the cap may not trigger.
   - This is not stated as a bound.

**Claims attacked**
- Held:
  - D1, `Dependencies.Pending` keeps its meaning.
  - D1, B continues after A goes back past approval (stated bound).
  - D2, verdict taken once before any plan.
  - D3, baseline lands after the merge on the wait path.
  - D4, exemption ends at the merge.
  - D5, baseline equals the parent tip because B has no code yet.
  - D5, re-entry passes at step 1.
  - D6, owner-only resume.
  - D8, chain bound by the mark, with no lag race since the mark is set at Ahead-Check.
  - D9, field as a run fact.
- Broken:
  - D1, the tapestry status read (3).
  - D2, the yield's cause (4).
  - D4/D5, the straight-on path (2).
  - D5/D6, the origin claim (5).
  - D6, the yield derivation (1).
  - D7, the cap (6).
  - D8, fan-out (8).
  - Constraints, the `NoSlot` claim (9).

Tool calls:
- grep of `internal/shedengine` for Yield, to check whether a yield persists any state; the context only held a subagent summary.
- read of `internal/boardengine/dependency.go` lines 40-80 and grep of `driftengine/await.go`, to check the met rule for absent entries and whether an existing await row yields; the context lacked both.
