```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covered every member of each finding's set (fix-affected-set).

Unchecked findings: F4 (its call sites were not re-searched; the `hubs` verb below turned up incidentally), F5 (decision class, left to the parent), F6 (a single line, not a set).

**1. MEDIUM: other loops over hubs still scan once or more per hub (F2's set)**
- Changed text: `_lym/landing/summary.md`, "Design decisions": "The bound is one scan per walk or per pass over the records, not one per creel daemon operation." The fix covered only the relay loop the review named.
- `internal/machinecli/hubs.go:140-145` (`hubsToSweep`) calls `d.areaEntry` for each candidate. `internal/machinecli/start.go:240` (`startHub`) does the same for each entry. For an entry not marked `Area`, `areaEntry` goes to `isAreaHub` (`hubs.go:68-75`), which runs `openRecords()` and `records.IsAreaHub`, a fresh judge each time. That is one `/proc` scan per hub with no area file.
- `internal/creelcli/hubsverb.go:97-103` calls `directory.Geometry` and `directory.RepositoryName` for each live hub. Each goes through `recorded`, `Find` and `Live`, so the verb makes two records passes, and so up to two scans, per hub.
- The description names only a cross-hub receive and an outbound attempt as multi-pass operations. A reader would take it that no per-hub multiplication remains.

**2. MEDIUM: nothing pins one reading per ancestor walk (F3's set)**
- Changed text: the new `EachReadOrWriteJudgesEveryHubByOneCheck` row, and the Root-Cause trailer of `d21cf46e5`.
- F3's summary names four members: "Live, Record, RecordArea or findAreaHub". The row covers the first three.
- After the F1 correction, `findAreaHub` (`internal/areacli/hub.go:79-81`) is the loop recorded as the root cause of the survey's count. If `judge.IsAreaHub` there reverted to `areaengine.HostProc().IsAreaHub`, no test would fail.
- `findAreaHub` builds its judge from `HostProc()` and has no seam, so closing this needs one, or the gap should be stated as accepted.

The other sets are covered:
- Every caller of `SlackGeometryOf` and `areaStanding` passes a judge.
- No stale "once per hub" or "stale entries" claim about this change remains outside the corrected outcome lines.
- No other header or doc places the moved judgement in `file.go`.

Tool calls (no throwaway repositories created):
1. grep for `SlackGeometryOf`, `areaStanding` and `IsAreaHub` callers: the search after the signature change was not in context.
2. grep for the stale claims and for `file.go` and `IsAreaHub` doc mentions: not previously searched.
3. `internal/machinecli/hubs.go` span and loop grep: that file was not in context.
4. `areaEntry` call sites and the `internal/creelcli/hubsverb.go` loop: neither was in context.
