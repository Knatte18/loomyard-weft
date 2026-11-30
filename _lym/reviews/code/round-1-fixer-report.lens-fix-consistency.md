```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the round-1 fix change set against its surroundings.

1. **MEDIUM**: `_lym/landing/summary.md`, `## Not covered`, second bullet ("a window placed there closes"). The fix narrowed "a window there closes" to a condition the code does not hold. `RegridAfterClose` regrids the desktop the closing window's entry records as last seen, and uses the placement desktop only as a fallback (`internal/kwinplace/watch.go:37-40`). A window placed on B4, moved to B3 and recorded there regrids B3, not B4. A window placed elsewhere and since recorded on the desktop also counts. The accurate condition is that a placed window whose entry records that desktop closes.

2. **LOW**: `internal/kwinplace/recordings_test.go` file header, line 1. It still reads "runs the readers over every recording of KWin and kscreen-doctor", but the file now also plans placements over recordings (`TestRecordings_PlanPassesADesktopOverCapacity`).

3. **LOW**: `_lym/landing/summary.md`, "Each of B3's windows carried its entry's title in its caption, so each was counted", and the matching `## Design decisions` bullet; also the title loop in the new test. The entry titles in the test are literals copied from the recorded captions; the places file of that time was never read, and the current one holds none of those six entries. The `windowIn` assertion therefore matches by construction. The evidence supports only that each caption still has the launch-title shape `T# [..] slug`. The test's doc also does not say that its entries (titles, homes, order keys) are rebuilt rather than recorded.

I checked the summary's "the third and one of the four had closed" and it holds: neither window is in the 12:30:31 report.

Tool calls:
- One `journalctl` read of run 722e564bc4d0. My context showed that run filtered to B3 and B4 windows only, so it could not tell a closed window from a moved one.
