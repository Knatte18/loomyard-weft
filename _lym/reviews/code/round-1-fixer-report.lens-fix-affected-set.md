```yaml
lens: fix-affected-set
outcome: reported
```

Task: for each finding whose premise is a set, rerun its search and check the fix covers every member.

No findings.

- **F1 (rows that moved past their repeats' spread):** I compared all nine rows of the per-test table in the changed text. Only `TestFarmListenerLifeCycle` (before 18.14 and 25.81 s, after 8.60 and 8.18 s) and `TestFarmRunSurvivesAStalledClientACutServerAndALostListener` (before 4.48 and 7.66 s, after 12.07 and 11.94 s) have the after runs wholly clear of the before runs and the gap larger than the spread within either commit.
  - `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` is the nearest case: before 9.66 and 10.44 s, after 11.07 and 22.28 s. Its after runs sit just above its before runs, but the after spread (11.2 s) exceeds the gap, so "by as much as between the commits" holds for it.
  - The other six rows overlap.
  - The fix's two-row list is complete.
- **F2 (trim hold):** I searched all four run records for a `"hold"` field. Only `20261205T145603Z-tier2-200625` has one, with the text the fix paraphrases. The table cell and the added sentence therefore cover the full set.
- **F3 (worktree sign):** The sentence names both worktrees and both commits. I did not search for further sites, since the Method has no other claim about the reset.
- **F4 (rounding):** "11.2" appeared once, at the line the review named, and the changed text now reads 11.3 s there. Other figures in the paragraph (95.8, 84.6, 80.7, 67.5, 64.7) are unaffected.

Tool calls made:
1. `grep` for the `"hold"` field across the four run records, to check that no other run carries a trim hold. The context held only the review's claim about one record.

I created no throwaway repository.
