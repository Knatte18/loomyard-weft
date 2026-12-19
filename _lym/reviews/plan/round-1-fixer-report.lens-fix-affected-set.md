```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set, checking that the fix covers every member of each finding's set.

Unchecked findings: none. I reran or re-checked the set behind each:
- **F1:** both attach branches, finished and respawning, are rewritten.
- **F2:** all cut cards (9, 14, 20) and the overview carry the bar.
- **F3:** the slice rows in the `TestBatchingNudge` table each have a home (kept, moved to `TestSliceReason`, or dropped by name).
- **F4:** every redundancy run in the plan (overview, cards 9, 14, 20) uses the new `-out` and stderr evidence. The search found no old `-before.md` or `-after.md` name.
- **F5:** `shuttle-reed.md:97` is the only inventory citation of a file or test card 13 removes. The other hits are measurement reports, which D8 leaves alone.

no findings

Tool calls:
1. `grep` over the plan cards for `redundancy`, `fewer test` and `The bar`, to see every run site and bar after the edits, including cards I had not opened.
2. `grep` over the repository's `.go` and `.md` files for the files and tests card 13 removes; my context only had the `shuttle-reed.md` hits.

No throwaway repositories created.
