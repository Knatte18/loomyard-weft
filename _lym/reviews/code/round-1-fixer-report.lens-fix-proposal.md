```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1–F4 as the fixer applied them in `88c640185`, through the fix-proposal lens.

1. **LOW**: `docs/research/farm-build-store-timing.md`, the F4 change on the line starting "The two runs of `85bfd4c7d` differ by 64.7 s of wall…".
   - The line now says "11.3 s between the means", while the sentence directly above it prints the means as 95.8 s and 84.6 s.
   - A reader who subtracts the printed figures gets 11.2 s, so the corrected number looks wrong on the page.
   - The reviewer's 11.3 s is right only from the records' unrounded walls (95.826 and 84.567).
   - The proposal never says to print those figures or to flag the rounding.
   - Fix: print the means to two decimals (95.83 s and 84.57 s), or add "from the unrounded walls".

2. **LOW**: the line limit of the prose rule (under 120 characters per line) is broken by three lines the F1 and F3 proposals dictated.
   - F3: "Each run's record names the worktree it ran in, `fbst-before` for the two runs of `85bfd4c7d` and `fbst-after` for the two of `3bef79e21`," is about 138 characters.
   - F1: "`TestFarmListenerLifeCycle` ran faster in both after runs (8.60 s and 8.18 s) than in either before run (18.14 s and 25.81 s)," is about 126 characters.
   - F1: "and `TestFarmRunSurvivesAStalledClientACutServerAndALostListener` slower (12.07 s and 11.94 s against 4.48 s and 7.66 s);" is about 122 characters.
   - None of these lines is a single code span that alone passes the limit, so the exemption does not apply.
   - I counted by hand, so the counts are approximate.
   - Fix: split F3 at "and `fbst-after`…", and split each F1 line at the clause boundary before "than" and before the parenthesis.

3. **No finding**: F1's new sentence. Its two named rows hold against the table.
   - `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` also has both after runs (22.28 and 11.07) above both before runs (10.44 and 9.66).
   - Its gap is 0.63 s, against a spread of 11.21 s within the after runs, so "the other rows move … by as much as between the commits" still holds for it.
   - The reviewer's "spread" criterion is what keeps that row out of the named pair.
   - A reader who applies "both after above both before" would flag it, so a few words saying the rule is the spread rather than the ordering would pre-empt that.

4. **No finding**: F2 and F3 hold.
   - F2's table cell and its "may" sentence are bounded, and the hold text itself sits in the placement record.
   - F3's `worktree` sign stays in line with F3's other claim, that each head was clean.
   - The check of each head was made after the runs, so "was" assumes the heads did not move during them, which is plausible and unrecorded.

Tool calls made: none. My context already held the review, the changed file and the commit message, and I created no throwaway repository.
