```yaml
lens: fix-affected-set
outcome: reported
```

Checked the set-based findings for sites the fix may have missed (`fix-affected-set` lens).

Unchecked findings: none. F4 and F6 were covered by the run-record recompute, and F7 has one member (the new report's index line).

No findings.

- F1 and F5: no "13 packages", "only tier1" or "tier2 keeps its flags" claim remains in the report, summary or index. The search hits for `13` and "unchanged" are unrelated.
- F3: each tier1 gain site (report lines 10-12 and Reading, the summary, commit `9e2ebf813`) names the study as the source of the runs without the flag, or points to where that is said.
- F2, F4 and F6: overlaps recomputed from the run records match the load table. Run 2 had about 38 of its 82 s overlapped and run 3 all of its time. Only run 1 ran alone. The only failed run beside a measured run is the `finalize-tier0-merged-scope` tier0 run beside run 4.

Tool calls:
- grep of the report, summary and index for stale claims: my context had no search of the changed files for leftover wording.
- recompute of overlaps from the gate run records: my context had a table of records, but no per-run overlap and failure calculation.
