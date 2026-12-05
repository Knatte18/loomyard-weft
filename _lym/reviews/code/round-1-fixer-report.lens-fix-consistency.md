```yaml
lens: fix-consistency
outcome: reported
```

Task restated: the fix-consistency lens over the four edits to `docs/research/farm-build-store-timing.md`.

**Finding 1 (LOW): three added lines pass the 120-character limit.**
- Changed text, line 24: "Each run's record names the worktree it ran in, `fbst-before` for the two runs of `85bfd4c7d` and `fbst-after` for the two of `3bef79e21`,".
- Changed text, line 69: "`TestFarmListenerLifeCycle` ran faster in both after runs (8.60 s and 8.18 s) than in either before run (18.14 s and 25.81 s),".
- Changed text, line 70: "and `TestFarmRunSurvivesAStalledClientACutServerAndALostListener` slower (12.07 s and 11.94 s against 4.48 s and 7.66 s);".
- Evidence: `awk 'length($0)>120'` on the file reports 138, 126 and 121 characters for these lines.
- The same command also reports line 12, which is old, and line 40, a table row, which is exempt. Neither is part of the fix.
- Break line 24 into two sentences, one per worktree.
- Break lines 69 and 70 at the clause boundary, for example after "(18.14 s and 25.81 s)," and before "slower".

**Checked, no finding:**
- **Table and prose agree.** "Other runs shared Septim during three of the four calls" matches the table. Runs 1, 2 and 3 have other runs listed, and run 4 has none.
- **Trim sentence placement.** The new sentence about the trim hold sits before "The four runs therefore show…", and the added "a cache trim pending on the farm" in the table cell matches it.
- **Rounding.** "11.3 s" agrees with the means of 95.8 s and 84.6 s: the difference is 11.2 s from the rounded figures and 11.3 s from the unrounded ones. No other "11.2" appears in the file.
- **Rows 63–64.** The two rows "that cannot show the change" are `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and the root-mode test. The newly named rows, `TestFarmListenerLifeCycle` and `TestFarmRunSurvivesAStalledClientACutServerAndALostListener`, are different tests, so the two passages do not conflict.
- **Method.** "Each commit sat in a worktree of its own" agrees with the new sentence naming `fbst-before` and `fbst-after`.
- **Index entry.** `docs/research/README.md:251` says "no change stands above the spread of one commit's repeats". That holds at the level of wall and package elapsed, which is what the study's conclusion states, so I left it alone. The index does not mention the 11.2 s figure or the per-test rows.

**Tool calls (2 of 6, one command each):**
1. `grep` for the study's name and for "11.2 s" and "11.3 s" under `docs/research`: my context did not hold the index entry or any other cross-reference to the study.
2. `awk` for lines over 120 characters in the study: my context did not hold per-line lengths.

No throwaway repositories created.
