```yaml
lens: interactions
outcome: reported
```

Interactions lens: I ran each pair of the record's decisions that share state against the other's paths. Two pairs break, both after a goto out of Dependency-Await that leaves its merge behind.

**Pairs checked**
- D3 × D5 step 1 (Ahead-Await's merged and settled record, then Dependency-Await's re-entry): held.
- D3 × D4 (Plan-Write after Ahead-Await's merge reads no snapshots, exemption off): held.
- D3 × D5 step 4 (Drift-Baseline's branch point after Ahead-Await's merge reads the merged tip mark, which D3 writes "as D5's step 3 does"): held.
- D3 × D9/D1/D8 (`ahead_of` set on a `wait` verdict, cleared at D3's merge; a C cannot count B as planned meanwhile): held.
- D2 goto refusal × D5 step 3 refusal (both rest on B holding no code commit of its own): held.
- D2 entry removal × D6 park mark (removing the record whole also clears the mark): held.
- D2 entry removal × D5 step 4 branch point, on a goto from a Dependency-Await past step 3 to Ahead-Check: broken, F-A.
- D2 yield re-call × D2 entry removal (a record with no verdict is kept, so the first-yield time survives): held.
- D4 exemption × D5 step 5 (set aside in-process) and step 7 (marked merged before the Plan-Review ring's gate): held.
- D5 step 8 reroute × D5 step 1 re-entry × Plan-Bouncer's settle: held. `removeSettledAmendment` (`internal/loomcli/wiring.go:187-199`) removes the record once the ring's round starts after it, so step 1 then finds settled with no amendment and is Done.
- D5 reroute cap × D5 step 1 Done (the count resets at the row's Done, `internal/shedengine/reroute.go:16-31`): held.
- D5 step 8 third branch × D7 over-cap (the resume re-runs only step 5 and step 8; the realigned and merged marks skip steps 3, 6 and 7): held.
- D6 goto clause × D5 step 7 / D3 aligned tip, on a goto to Plan-Write from D7's fixer-failure Stuck: broken, F-B.
- D6 Parked × Paused order × resume skipping a covered run: held.
- D6 resume × D3 and D5 step 3 (Ahead-Await resumes at D3's merge, Dependency-Await at step 3): held.
- D6 cancel and discard × D9 `ahead_of` clear: held.
- D6 plan-ahead start bound × D9 `ahead_of` count × D1 criterion: held.
- D7 `ahead-align` label × the `decision add` `--by` check: held, given the new constant.
- D5 step 1 (settled, so Done) × D6 "a dependency added to `depends_on` after Ahead-Check is waited on": partly broken. A dependency added after step 3 (for example during the reroute ring) is never waited on, because step 1 skips step 2. Today a running run is not held for a dependency added mid-run either, so this is outside my severity bar and reported as a note only.
- Criteria and constraints against the decisions they touch: held, except the D6 Tier1 criterion "A goto from a Stuck Dependency-Await to Plan-Write after the merge…", which does not assert the aligned tip (part of F-B).

**Findings**

F-A — MEDIUM, design, `_lym/discussion/decision-record.md:85` (D2 Bound) with D5 step 4 at lines 153-157
- Summary: D2's goto back to Ahead-Check removes the plan-ahead record whole. When Dependency-Await has already merged (step 3 wrote the merged tip mark), that removal also drops D5 step 4's override of the branch point. Drift-Baseline and Drift-Await then read `pairMergeBase` while HEAD sits at the merged tip.
- Case: Dependency-Await merges at step 3, step 4's re-capture fails and the row is Stuck, then the parent runs a goto to Ahead-Check. That goto is allowed, because B's code branch holds no commit of its own, only the parent's commits brought in.
- Ahead-Check finds every dependency landed and writes no record. Drift-Baseline's capture then compares HEAD (the merged tip) with the merge base against the local parent. D5 step 4 itself states that this lags HEAD when the local parent is behind origin.
- Result: `CheckMainCapture` refuses with "HEAD … is not the branch point". Or, if an earlier passed capture stands at the fork point, Drift-Await is Stuck at "HEAD moved off", with defer as its only way forward.
- Evidence: `internal/driftengine/checkmain.go:36-38`, `internal/driftengine/await.go:92-93`, `internal/loomcli/driftwiring.go:137`, `internal/loomcli/darnwiring.go:65-76`.
- Fix direction: either refuse a goto to Ahead-Check once the record holds a merged tip, or have Ahead-Check keep the merged tip as the branch point when it removes the record.

F-B — MEDIUM, design, `_lym/discussion/decision-record.md:210` (D6's goto clause), touching D7 at line 266
- Summary: D6's goto to Plan-Write "once the record holds a merged tip" marks the record merged and settled, but never sets the merge record's aligned tip to the merged tip. That is the other half of D5 step 7.
- Case: D7's report fails Go's check, so the row is Stuck at step 6, before step 7. The parent takes the named way forward, a goto to Plan-Write.
- Result: the record is settled and the next Dependency-Await is Done at step 1, so no step 7 ever runs. The merge record keeps no aligned tip, and Parent-Align reads the parent's changes from the fork point, re-reading A's whole landing as brought in. This is the F13 defect again, on a new path.
- The D6 Tier1 criterion for this goto does not assert the aligned tip either.
- Evidence: `internal/landingshed/fixer.go:55-57`, `internal/landingshed/parentalign.go:327-332, 351-354`.
- Fix: in D6's goto clause, also set the merge record's aligned tip to the merged tip, as D5 step 7 does, and assert it in that criterion.

Tool calls
1. Grepped for where the plan amendment record is removed; my context lacked which code removes it, which D5 step 1's re-entry after a reroute depends on.
2. Read `internal/loomcli/wiring.go:185-200,1150-1170`; my context lacked the Plan-Bouncer settle condition that removes the record.
