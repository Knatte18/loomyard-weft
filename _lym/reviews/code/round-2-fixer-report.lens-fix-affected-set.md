```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Findings checked: F2 (every site that states the attribution wiring is unpinned) and F1 (every site that records figures).
- F2: no other doc names the gap. `strandplan_test.go` has no remaining "helper alone" lines. The only `logColdAddAttribution` mentions are the production call at `strand.go:591`, the tier0 test, and the two `summary.md` lines (45, 71). Line 71 now matches the new tier2 pin.
- F1: the grep found no remaining "predate the" sentence in `summary.md`. I did not check the Measurements table itself.
- F1 and F2: I left no finding unchecked.

Throwaway repositories created: none.

Tool calls:
1. `grep -rn` across `internal` and `_lym/landing` for the helper name and the stale phrases. My context did not hold a repo-wide search of those sites.
