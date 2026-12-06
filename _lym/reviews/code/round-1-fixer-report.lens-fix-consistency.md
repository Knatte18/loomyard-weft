```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fixer's change set against its surroundings, through the fix-consistency lens.

**Finding 1 — LOW**
- Changed text: the new closing paragraph of "Which costs more" in `docs/research/speed/test-time-remeasure-2026-12-06/report.md`. It says "the six farm tests above ran 3.3 to 78.4 s within tier1".
- Summary: the 3.3 to 78.4 s range belongs to one test, `TestFarmStatusShowsAWaitThatMovesToThisMachineAndTheDownReason`, not to the six.
- Evidence: in the six-farm-test table, that test's four tier1 values are 78.4, 5.3, 47.0 and 3.3. The six tests together run from 3.3 s up to 122.9 s, the `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` first run. The wording follows the review's suggested phrase, but it misreads the table. The fix is to name the single test, or to say the six ran 3.3 to 122.9 s.

The rest of the change set agrees with its surroundings:
- The 11.8 s median is in both `report.md` and `_lym/landing/summary.md`, and the 12 s line that stays matches the earlier study.
- The 246 count is changed in both files.
- The tier2 medians 1.98 and 0.75 appear nowhere else.
- The F1 figures match the alone-and-beside table and the spread table (28.6 s at load 3.9).
- Moving the rewrite and cut sections left no stale "below" or "above" reference.
- The links `#the-gates-fixed-cost` and `#why-folding-…` still resolve.
- The summary's "ranked list ... four cuts" still matches the end of the report.
- The `## Method` bullet that links the fixed-cost section is unaffected.

Further tool calls: none, my context already held every file in its changed form.
