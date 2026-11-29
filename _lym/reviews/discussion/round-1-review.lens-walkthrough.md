```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran each decision's mechanism end to end on one concrete case.

**Per decision: the case I used, and whether the purpose is met**

- **D1, not met.** Case: B is jacquard and depends on A, a tapestry run at `running · Webster` with no mark. dobby's second readiness check starts B, batten's first pass has no dependency check of its own, so B starts. That much holds. The waiting-list sentence describes nothing reachable, because `BuildView` only lists released entries.
- **D2, met.** Case: one dependency A at Webster, its plan approved on origin, and a verdict of `ahead`. The snapshot is taken, the record and the mark are written, and B goes on to Drift-Baseline.
- **D3, partly met.** Case: a `wait` verdict, then A lands. B parks, resumes, merges, marks the record merged and clears the mark. Drift-Baseline then runs on HEAD after the merge, and Plan-Write still gets the stale snapshots as design context.
- **D4, met for the gate.** Case: B's card edits `internal/x/y.go#Foo`, which A's snapshot plan creates. The gate passes while the record is not marked merged. The approval seam (`SetApproved`) does not re-validate, so approval also passes.
- **D5, not met.** Case: A lands, B resumes, the gate is clean and D7 records one amending entry.
  - Step 4's main capture is refused at Dependency-Await.
  - The resume's first pass meets a run still judged Parked.
  - Over-cap and crash re-entry repeat steps 3 to 6.
- **D6, not met.** Case: B parks, then the dependency lands. The run stays Parked until the row's step 3 clears the mark, but the row only runs once a pass drives it. Passes skip Parked runs, and D6 states no act-rule answer for Parked.
- **D7, partly met.** Case: two proposed entries naming three cards, under the cap. Go records them, but no `--by` label is given for a call Go makes. The way forward on an over-cap Stuck loops.
- **D8, met.** Case: C depends on B, and B is parked with `ahead_of` set. C is held. B's mark clears at Dependency-Await's Done after re-approval, and C then snapshots the re-aligned plan.
- **D9, met.** Case: a cancel of a parked B. The field is cleared on the cancel path.
- **D10, met.** No mechanism to run.

**Findings**

1. **BLOCKING, design: D5 step 4 and D3.** Step 4 re-captures the drift baseline through driftengine's main capture at Dependency-Await. `CheckMainCapture` refuses any main capture unless the current row is Drift-Baseline, or Drift-Await while blocked. It also requires HEAD to equal the branch point, which `pairMergeBase` gives as the merge-base with the parent. So the re-capture is refused with "drift capture refused: the run is at Dependency-Await".
   - Without a fresh capture, Drift-Await then goes Stuck with "HEAD … moved off the commit … the baseline was captured at".
   - D3 has the same HEAD-against-branch-point risk: Drift-Baseline captures after Ahead-Await's merge, unless that merge is a fast-forward. Neither Decision says whether it is.
   - The record changes neither precondition and does not pin how the merge behaves.
   - Evidence: `internal/driftengine/checkmain.go:24-39`, `internal/driftengine/await.go:85-95`, `internal/loomcli/driftwiring.go:137`.
2. **BLOCKING, design: D6 "How it resumes" against "How the dobby treats a parked run".** Only the row's step 3 clears the park mark, and the row runs only once a pass drives it.
   - D6 says pass planning skips a Parked run, and `planPass` gives no pass unless the verdict is `act`. D6 never says what `runfsm.Act` answers for `Parked`.
   - So the resume's first pass, batten's own act check included, reads a run that is still Parked.
   - As written, the resume either gets no pass or is refused. The run never reaches step 3.
   - The record states neither the act answer for Parked nor that the resume is exempt from the skip.
   - Evidence: `internal/dobbyengine/passes.go:151-157`, `internal/runfsm/act.go:112-140`, `internal/runfsm/state.go:67-103`.
3. **BLOCKING, design: D7 over-cap Stuck way forward (record the calls by hand), and D5 steps 3 to 7.** The over-cap Stuck ends at step 6, before step 7 marks the record merged.
   - After the parent records the calls by hand and resumes, the row re-enters at step 3. It merges, re-captures and gates again, the fixer spawns again and proposes again, and it is Stuck again over the same cap.
   - Nothing makes the hand-recorded entries stop the fixer, so this way forward cannot let the row pass.
   - The same re-entry after a crash between D7's recording and step 7 records every entry twice.
   - Evidence: the decision record, D5 steps 1 to 7 and D7's "Over the cap" paragraph.
4. **MEDIUM, design: D7 "Go records each entry through `lym loom decision add`'s writer".** The writer takes a closed set of `--by` labels: parent, operator and arbiter. The record names none for an entry Go records.
   - Evidence: `internal/loomcli/decision.go:70-73`, and `decisionWayArbiter` at `:81`.
5. **MEDIUM, design: D5 step 8, the first branch.** "Routes the run to the recipe's `amendment_target`" names no mechanism. A producer returns Done, Stuck, Yield or Reroute, so this has to be an `on_reroute: Plan-Burler-Review` edge, as Webster carries.
   - Without that, the step's output, a route, has no edge to take in the recipe.
   - Evidence: `contracts/recipes/jacquard-recipe.yaml:45-48,327`.
6. **LOW, design: D3 together with D4's first bullet.** On the `wait` path, B plans after A has landed, but Plan-Write still gets the snapshot directories as inputs.
   - Those are A's pre-landing record and plan, stale against the code just merged.
   - D4 does not limit the inputs to an unmerged record.
   - Evidence: the decision record, D3 and D4.
7. **LOW, consistency: D1 "The dobby view's waiting list shows an entry with a run status as running".** `BuildView` lists only released entries, those with an empty status, so an entry with a run status never appears in the waiting list. The sentence describes no reachable behaviour.
   - Evidence: `internal/dobbyengine/view.go:120-123`, `internal/dobbyengine/starts.go:62-64`.

**Tool calls**
- I grepped battencli and battenshed for a dependency check, because the context did not show whether batten's first pass refuses pending dependencies. It does not.
- I grepped fabric and landingshed for the merge arguments, to tell whether Parent-Align's merge fast-forwards. It found none, so D3's HEAD-against-branch-point case stays unpinned.
- I read `internal/planparser/approve.go` and the `ApprovePlan` wiring, to check whether plan approval re-validates paths outside the exemption. It does not.
