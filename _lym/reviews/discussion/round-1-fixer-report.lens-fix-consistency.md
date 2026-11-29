```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: I checked whether the changed decision record still agrees with its own decisions, criteria and cross-references, and whether each change's twin elsewhere was updated too. I found four problems.

1. MEDIUM. D7's fixer-failure Stuck ("a goto to Plan-Write") brings back the over-cap defect that F5 fixed.
   - On that path the fixer fails before step 7, so the record is not marked merged.
   - D4 says the snapshots are inputs, and the exemption holds, "while the plan-ahead record exists and is not marked merged".
   - So a goto to Plan-Write from this Stuck plans against the stale pre-landing snapshots with the exemption still on.
   - The over-cap path was changed to mark the record merged before it stops, so the goto there plans with the exemption off. This sibling way forward was left unchanged.
   - Evidence: D7 "The row is then Stuck, with the way forward `lym loom resume`, which runs the fixer again, or a goto to Plan-Write." Compare D7's over-cap path ("marks the plan-ahead record merged … The goto plans with D4's exemption off") and D4's first bullet.

2. LOW. D5 step 5 still says the exemption is off "for this run only".
   - The text reads: "The record is not yet marked merged, so the exemption is off for this run only".
   - The changed step 8 and D7 over-cap text now re-run step 5 on a resume, and by then the record is already marked merged.
   - So the premise "not yet marked merged" is false on that re-run.
   - Evidence: D5 step 8 "A resume finds the record merged and not settled, so it re-runs step 5's gate and step 8 alone", and D7 "The resume re-runs only D5's step 5 gate and step 8".

3. LOW. D9 does not list Ahead-Check's entry among the paths that clear `ahead_of`.
   - The changed D2 says Ahead-Check's entry "removes the plan-ahead record a former Ahead-Check wrote, whole, and clears B's plan-ahead mark (D9)".
   - D9 still reads "Ahead-Check sets it, and D3's or D5's clear step clears it" and "Every path that clears an entry's run status clears it too: cancel, discard and landing". Neither names that clear.
   - Evidence: D2 first bullet compared with D9's second and third bullets.

4. LOW. D3's first bullet keys Ahead-Await's immediate Done on "marked merged", while every Dependency-Await re-entry now keys on "settled".
   - D3's merge now writes both marks, so the two agree on D3's own path.
   - On D5's paths the record can be merged but not settled: D7 over-cap, or step 8's Stuck. A goto to Ahead-Await from either finds it Done at once, skipping D5's pending gate and routing step.
   - Nothing in D3 or D5 says whether that skip is intended.
   - Evidence: D3 "When the plan-ahead record is absent, its verdict is `ahead`, or it is marked merged, the row is Done at once" against D5 step 1 "With no plan-ahead record, or one marked settled".

Calls made:
- grep of `_lym/discussion/support-log.md` for stale twins (`plan-ahead.yaml`, `Parked`, `NoSlot`, `ahead_of` and others). The log was not in my context in full. It holds only historical round notes, so it raised no finding.
