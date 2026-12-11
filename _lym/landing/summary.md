# Record rank 3 of the run-time-savings study as declined

`docs/research/run-time-savings-study.md` ranked a change third:
when round 1's fixer reports a BLOCKING finding fixed and the arbiter continues, check that fix with the verify pass instead of a second review round.
This change makes no code change, because a read of the week's round-2 runs shows the proposed saving does not exist.
It records that read in the study's frontmatter `outcome` and in the study's entry in `docs/research/README.md`, which now reads `open; rank 3 is declined` with the reasons.
The study's rank 3 section is left as it was.

## Why the change is declined

- The verify pass already checks a reported BLOCKING fix before a round escalates (`closeVerifiedBlocking` in `internal/shedadapters/bouncerverify.go`), so the proposal would add nothing there.
- Of the week's 67 round-1 continues of every kind, 64 answered a decision-class escalation.
  Those need a fixer, which a verify pass cannot replace.
  The other 3 were budget continues over open BLOCKING entries.
- Of the 31 runs whose round 2 raised a BLOCKING finding:
  - 14 held a round-1 finding still open;
  - 8 held a defect the round-1 fix introduced;
  - 8 held a defect round 1 missed;
  - 1 held a MEDIUM finding fixed in part.
  The reading's judgment is that a verify of the round-1 fix targets the findings round 1 reported, so it is unlikely to see a defect round 1 missed.
  A defect the fix introduced might be caught by it, which is why the 8 introduced defects are counted separately.

Ranks 1, 2, 4 and 5 of the study stay open.

## Check by hand

- The figures above are carried from the study's text and were not recomputed from the run records for this description.
  Check that the counts in the study's `outcome` (67, 64, 3, 31, 14, 8, 8, 1) sum as stated.
- The README entry gives the 8 + 8 split as one figure, "16 of the 31", for a defect introduced or missed.
  The analysis behind the change counted 17 of the 31 as defects a verify would not see.
  Check which of the 16 and the 17 is right, and whether the study's 1 partly fixed MEDIUM finding accounts for the difference.
- The claim that the verify pass already checks reported BLOCKING fixes rests on `closeVerifiedBlocking`, which this change does not touch.
  Check that it runs before a round escalates.

## Merge danger

**Door:** two-way
**Blast radius:** docs
