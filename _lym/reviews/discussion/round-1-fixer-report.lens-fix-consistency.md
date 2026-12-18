```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: I checked whether the changed text in `decision-record.md` and `support-log.md` still agrees with its siblings and twins.

1. **MEDIUM**, D7's first paragraph.
   - Summary: the before run is still placed "ahead of the part's first change", which contradicts the new rule that the before run is taken again on the new base after a catch-up.
   - Evidence: the paragraph says "the before run on the base the after tree sits on, ahead of the part's first change". The next sentence says that after a catch-up "the part takes the before run again on the new base". That second run comes after the part's changes exist, so it cannot also be "ahead of the part's first change".

2. **MEDIUM**, D2's `internal/battencli` criterion in the Acceptance criteria.
   - Summary: F5's base rule went into D7 but not into this criterion, which is its twin.
   - Evidence: the criterion now names `lym gate test --tier 2 --no-carry ./internal/battencli` but no base for the before and after runs. D7's catch-up rule covers only "the part's packages", and `internal/battencli` is not one of part 1's packages. If `git-lookups-in-process` lands between the two runs, `internal/battencli`'s figure falls. That fall can hide a rise from D2, so "the after figure is no higher" can pass falsely. That is the case F5 raised.

3. **MEDIUM**, D6's new rationale, which says a four-package change is one "the support log rejects as too large to review as one".
   - Summary: the support log rejects only one run over all seven packages, not a four-package part.
   - Evidence: the support log's Rejected alternatives read "**One run over all seven packages.** Rejected: too large to review as one change". Nothing in the log rejects a four-package part, so the only reason D6 gives for part 4 misstates its source.

4. **LOW**, the D1, D2 criterion after F8's change.
   - Summary: the row still builds "a two-origin registration of the same anchor and pairs in the same binary", but no assertion about it is left.
   - Evidence: the only reason for the two-origin registration was "each copy gets its own template", which was dropped. The criterion now asserts only on the one-repository copy, so building the two-origin registration beside it checks nothing.

5. **LOW**, support-log Q6, the twin of the Q3 and Q7 updates.
   - Summary: Q6 still describes the old D7 measurement.
   - Evidence: Q6 reads "as a fall in tier 2 `git_calls` from an uncached run of the part's merge base". D7 now runs with `--no-carry` on the base the after tree sits on, retaken after a catch-up. Q3 and Q7 were marked "changed in review round 1", but Q6 was not.

6. **LOW**, support-log Turn 2, which this fix left stale.
   - Summary: Turn 2 still lists a second clone among the auto-picks.
   - Evidence: Turn 2 reads "declaration through the existing registration plus a one-repository base and a second clone (D1 to D3)". D3 now keeps second clones built per test. The Round 1 entry records the change, but Turn 2 is still a summary of the picks and nothing marks it as superseded.

I made no further tool calls and created no throwaway repositories.
