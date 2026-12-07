```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F4 change set.

1. **LOW**: `_lym/landing/summary.md`, Findings, "About 160 to 175 s of test work".
   - The range stops below the figure its twin now states.
   - `report.md` Findings says "That sum averages 176 s before and 164 s after", and `calls.tsv` gives a before mean of (200.18 + 157.22 + 170.40) / 3 = 175.9 s.
   - "About 165 to 175 s" has the same problem. "About 164 to 176 s" agrees with the report.
   - The wording came from the review's `fix` key.

I found no other disagreement. The new `calls.tsv` columns match the report's step and flow ranges, and the search of `docs/` found no stale copy of "about 160 s", "16.2 s", "9.7 s" or "under 1 s" for this study.

Calls made:
- One grep over `docs/` and `_lym/landing/` for the old figures and links to this study, because my context did not hold the README index or the earlier study's preamble.
