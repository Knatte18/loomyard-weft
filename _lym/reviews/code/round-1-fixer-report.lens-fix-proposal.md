```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal as the fix carried it out.

I built these cases against the one-second floor and found nothing broken in the code:
- `DrainWait` above one second now gets a one-second file-event floor, which still meets the rule.
- A zero or negative `-test-backoff` still leaves the production backoff.
- Probe mode only adds the warning on stderr, so stdout still holds the version alone.
- The search in context showed no other sub-second user of the three seams.
- `DrainWait` is floored without a Warn, but its one production writer, `TestWait`, has already warned and floored.

**LOW**: `_lym/landing/summary.md`, Measurements: "The after runs ran at a lower load, and their times rose with it."
- "It" reads as the lower load, which says the times rose as load was lower.
- The table shows the times rising run by run as the after runs' own load rose: 64.8, 72.1 and 99.1 s, with load after each run at 11.4, 18.7 and 32.3. The sentence should say that.

Note, not a rubric finding: part (5) of the proposal had the three timed after runs repeated. The decision record's added entry grants three runs on the finished branch plus at most one rerun, and the writer had already made three. The fixer-report could state that these were a second set of three.

Tool calls made: none, since the context held everything this lens needed.
