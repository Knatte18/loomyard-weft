```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed, which is F1 only. F2 was deferred, so it is outside this lens.

**MEDIUM — study outcome says "tier1 go test time was cut", but the summary's own figures don't support that**
- Changed text: `docs/research/speed/test-time-remeasure-2026-12-06/report.md` `outcome:` and the matching `docs/research/README.md:453` line, now reading "tier1 go test time was cut by…".
- Evidence: the final go test times are 9.5 s and 6.3 s, against base 9.7 s and 13.7 s.
  - Run 1 against run 1 is 9.7 s to 9.5 s, a 0.2 s difference.
  - The summary says single runs vary by a factor of two on the shared host (load average 14 to 21).
  - The "cut" rests on one run, 6.3 s against 13.7 s. The only non-overlap between the ranges is the 0.2 s gap between 9.5 s and 9.7 s.
  - The same summary says the wall "shows no cut beyond the host's spread", and the final run 1 wall (17.0 s) is worse than base run 1 (14.4 s).
- Why it is wrong: this is the case the reviewer's conditional covered. The new runs do not clearly show a cut, so the reword the review's `fix` asked for should not assert one.
- The fixer narrowed "time" to "go test time" instead of dropping the claim. The outcome now states a cut that the study's own noise note, in the summary, does not back. That is a stated behaviour the data does not hold.
- Suggested wording: say the serial phase was cut, which the summary supports (about 7.6 s at base, about 1.1 s now). Say the tier1 total moved within the host's spread. Keep both outcome texts identical and opening with `open;`.

**LOW — the "10 s target" has no source left in the summary**
- Changed text: `_lym/landing/summary.md` Measurements, "Both final runs meet the 10 s target on go test time, and neither meets it on wall."
- Evidence: the fix deleted the old sentence that gave the target, and no other part of the summary defines it.
- Why it is wrong: a reader cannot tell what the 10 s target measures, so the go test or wall split in the sentence cannot be checked.
- The sentence is also new text, so it is not covered by the review's instruction to restate the target from the new figures.

Every other part of F1 holds:
- The two deleted excuse sentences are gone.
- The tier1 rows now come from the record's command.
- The tier0 rows were correctly left.

No tool calls made. No throwaway repository created.
