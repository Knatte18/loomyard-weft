```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches.

**Findings**

1. **BLOCKING — D4 and D5: the plan gate exemption ends before the merge runs.**
   - D4 keeps the exemption on "only while the plan-ahead record names a dependency that has not landed".
   - D4's own bound and D5 say it ends "once D5's merge has run".
   - Counterexample: A lands while B is still in Plan-Write or Plan-Review. B's tree does not hold A's code yet, because Dependency-Await has not merged. The exemption is off, so every card that edits what A creates fails `path-missing`.
   - The gate halts B between A's landing and the Dependency-Await merge.
   - Fix: key the exemption on the plan-ahead record not being marked merged, not on the dependency's landing.

2. **MEDIUM — D3 and D5: Dependency-Await redoes the merge and re-align after a wait verdict.**
   - D3's wait path merges the parent and clears the mark. It does not say it marks the plan-ahead record merged; only D5 step 7 does.
   - D5 step 1 passes only with no record, or with a record whose dependencies were already merged. It does not check the verdict.
   - After a `wait`, B plans from the landed code and reaches Dependency-Await with an unmarked `wait` record. The row then merges again, runs the D7 fixer against stale snapshots of a plan B never planned from, re-captures the baseline and re-runs the gate.
   - This contradicts D3's "no re-align fixer runs".
   - Fix: D3 marks the record merged, or D5 step 1 also passes on verdict `wait`.

3. **MEDIUM — D5 step 6 and D7: the gate runs before the amendment is carried.**
   - D5 runs the plan gate over the merged tree, with the exemption off, after the fixer has recorded `--amends-plan` entries but before routing to Plan-Burler-Review.
   - The cards those entries will fix are still unfixed when the gate runs.
   - The constraints list "a gate failure after the merge" as a Stuck. So the routine case where A's landing differs from its plan halts for the parent instead of going through the Plan-Review ring.
   - Fix: when an amendment was recorded, skip the gate and let Plan-Bouncer's re-approval and its gate cover it. Or run the gate only when no amendment was recorded.

4. **MEDIUM — D6 and D1 (via Pending): a dependency that leaves the board never lands.**
   - `boardengine.Dependencies.Pending` counts a slug absent from the board as met, and D1 keeps that meaning.
   - D6 resumes only when every recorded dependency "has landed".
   - If A is cancelled and its entry removed, B's build condition is met, but D6 never resumes B. It stays parked with no timeout and no slot, so nothing surfaces it.
   - Fix: D6 resumes when Pending no longer lists the dependency, which is the same rule as the build condition.

5. **MEDIUM — D2 and D6: a yield at Ahead-Check holds a slot and a session indefinitely.**
   - Ahead-Check yields when the snapshot's plan lacks `approved: true`.
   - D6 derives `Parked` only from a yielded `DependencyAwait` row, so B keeps its run place, session and window while it yields.
   - A missing flag can mean an owed push, which is short. It can also mean A was sent back to Plan-Write after B's release, so its plan is rewritten and unapproved, which can last a long time.
   - Both D1 bounds ("does not stop B") and D2 ("yields and re-checks") are silent on this.
   - Fix: bound the yield. Treat a dependency whose status is back before the approval row as unready, and park at Ahead-Await, or snapshot the last approved version.

6. **MEDIUM — D5 and Parent-Align: the aligned tip.**
   - D5 reuses Parent-Align's merge record, but D7 does not say the ahead-align fixer advances `AlignedTip`.
   - If it stays at the fork point, the later Parent-Align fixer reads A's whole change as "what the parent brought in" again, and judges it against a record D7 already amended. That is double work and can produce contradictory entries.
   - Drift-Verify's parent judgement reads the same tip, while D5 has re-captured the baseline at the merged tip.
   - Fix: state that ahead-align sets `AlignedTip` to the merged tip, as the Parent-Align fixer does.

7. **LOW — D9 and D6: the board cannot tell parked from planning.**
   - D9 renders "parked ahead of" while the run is parked. But the board renders from board fields, and `Parked` is a `runfsm` judgement over local records.
   - The record does not say what the board reads to choose between the two words, whether a status producer that is a `DependencyAwait` row or a field written at park.

**Pairs checked**

- D1/D8/D9 (the mark gates counting): held.
- D1/D2 (release, then snapshot; dependency sent back): broken, see 5.
- D1/D6 (parked dependency counted as planned): held, because the mark excludes it.
- D2/D3 (verdict, then park before plan): held.
- D2/D6 (yield outside `DependencyAwait`): broken, see 5.
- D3/D5 (the record's merged state after wait): broken, see 2.
- D3/drift (Ahead-Await before Drift-Baseline): held.
- D4/D5 (when the exemption ends): broken, see 1.
- D5 step 6/D7 (gate against unapplied amendment): broken, see 3.
- D5/D7 re-entry through the amendment loop: held, provided step 7 runs before the routing.
- D5/Parent-Align and Drift-Verify (aligned tip): broken, see 6.
- D5 re-capture/Drift-Await: held.
- D6/Pending (absent dependency): broken, see 4.
- D6/D1 (slots and resume order): held.
- D7/scope close (decision add before Code-Review): held.
- D8/D5 amendment loop (mark cleared before re-approval; C waits on the approval row): held.
- D9/D6 (rendering source): unclear, see 7.

**Criteria and constraints**

- The D4 criterion ("after D5's merge reports `path-missing`") contradicts D4's "dependency has not landed" condition, see 1.
- The D3 criterion holds only if finding 2 is fixed.
- The D5 criterion "Done at once on re-entry" holds.
- The constraint making "a gate failure after the merge" a Stuck conflicts with D5 step 6's ordering, see 3.

Tool calls: none. My context held everything this lens needed.
