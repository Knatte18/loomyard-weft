```yaml
lens: fix-consistency
outcome: reported
```

I checked the fixer's change set against its surroundings: the `_lym/landing/summary.md` edits and the reworded `outcome:` text in `report.md` and `docs/research/README.md`. I made no further tool calls.

**LOW — `_lym/landing/summary.md`, Measurements intro (lines 52–53).**
- The intro says the machine "was shared with other test runs throughout, at a load average of 14 to 21 on 12 cores", and that the rows are "in the order taken".
- The two new `tier1 | final` rows were taken after that intro's load figure was written, and the load during them is not recorded.
- The final rows are also listed before the tier0 base rows, so "in the order taken" may not hold. Their gate logs are `20261206T145632Z-tier1-2855729` and `20261206T145644Z-tier1-2879730`.
- The "single runs vary by a factor of two" caveat that the new wall-range sentence relies on is therefore not tied to these runs.
- A reader would notice, but no number is wrong.

Everything else agrees:
- Both `outcome:` copies read identically, open with `open;`, and say "go test time". That matches the summary, which shows a cut in go test time (9.5 s and 6.3 s against 9.7 s and 13.7 s) and no cut in wall time (overlapping ranges).
- Each new figure matches the gate output: 9.507 s and 17.0 s, then 6.251 s and 10.4 s.
- The "tier0 layer was left as it is" bullet is consistent with the study outcome's "without the full rewrite the study proposes".
- The perishable "290 tier0 cases" tally is gone, and no sibling text still cites it.
- The opening paragraph's 7.6 s and 6.5 s figures and the "five serial tests" text are untouched and unaffected by the new rows.

Throwaway repositories created: none.
