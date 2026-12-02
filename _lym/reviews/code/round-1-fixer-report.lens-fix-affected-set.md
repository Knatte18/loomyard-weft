```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- F4: a rerun of the search finds no remaining "loom or tapestry config" or "tapestry config" prose. The other tapestry hits are legitimate history: test names, a testdata comment, and comments on the retired module.
- F1 and F5: every caller of `movedAcrossName`, `refuseMovedAcross` and `refuseMovedKeys` uses the new signature, and none was missed.
- F2: the review's two named rows are covered by the trailers. I did not search for other loosened rows.
- F3: I checked nothing beyond the one added row.

Throwaway repositories created: none.

Tool calls:
1. Grep for stale tapestry config prose across repo files. Needed to re-run the F4 search and confirm nothing beyond the four named sites remains.
2. Grep for the call sites of the three changed functions outside `internal/configengine`. Needed to confirm every caller of the changed signatures was updated.
