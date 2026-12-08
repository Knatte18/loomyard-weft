```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I mapped each critical behaviour the diff adds to the test that would fail if it broke, and checked whether any new narrow test belongs in a broad one.

**Per critical behaviour, the test that pins it**

1. **An expired tag is dropped only when origin holds it.** Losing the only copy of a tip is data loss.
   - Pinned by `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown/WithRemote`, in its `expiredPushed`/`expiredUnpushed` rows (`internal/fabricengine/broadflows_test.go:204-212`).
   - Also pinned by `TestExpiredAndDroppableArchiveTags`, in its `unpushed` row (`internal/fabriccore/housekeeping_test.go:135-139`).
2. **An expired tag that origin holds at another commit is kept.** That is data loss too.
   - Pinned only by `TestExpiredAndDroppableArchiveTags`, in its `moved` row (`housekeeping_test.go:128,135`).
3. **A tag younger than the retention is kept.**
   - Pinned by the broad test's own fresh tag row, `wantArchiveTag(slug, recordsTip)` (`broadflows_test.go:208`).
   - Also pinned by the fabriccore `young` row.
4. **Origin's copy of a dropped tag stays.**
   - Pinned by the broad test's `{h.RecordsBare, expiredPushed, expiredPushedTip}` row (`broadflows_test.go:206`).
5. **Nothing is pruned while another pair is live; the geometric repack runs instead of gc.**
   - Pinned by the broad test's assertion that the multi-pack index exists (`broadflows_test.go:214-218`).
   - A plain `git gc` deletes that index, so switching to gc under a live probe fails the test. I confirmed this with a scratch run: the index was gone after gc.
6. **The geometric repack leaves every reachable object readable.**
   - Pinned by `requireReachableObjectsReadable` on both stores (`broadflows_test.go:219-220`).
7. **The full gc on the idle path keeps every reachable object.** This is the one compaction step that deletes objects.
   - No test pins it.
   - The nil-probe `Remove` calls in the same test (`broadflows_test.go:278, 314, 335`) do reach the full gc, because every fresh hub has no compaction record. None of them asserts that reachable objects survive it.
8. **An unreadable origin keeps every tag.** Not critical: with no origin answer, `DroppableArchiveTags` drops nothing (`internal/fabriccore/housekeeping.go:64-72`), so a break here cannot lose a tag. No test, no finding.
9. **The delete refuses a tag that moved, through `update-ref -d` with the expected old value.** Not critical in practice: an archive tag's name embeds its commit (`refnames.go:47-48`), so a moved tag is not a reachable case. No finding.
10. **The once-a-day rule and its record.** Not critical: it controls cost, not data. Pinned by `TestCompactionDue`.

**Findings**

- **MEDIUM, class `design`.**
  - **Location:** `internal/fabricengine/broadflows_test.go:314` (or `:335`), inside `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown`.
  - **Summary:** No test asserts that reachable objects survive the idle-hub full `git gc`, the one compaction step that deletes objects. The nil-probe `Remove` subtests reach it but assert nothing about the store afterwards.
  - **Fix:** In one nil-probe subtest, add an expired tag that origin holds and call `requireReachableObjectsReadable` on both stores after `Remove`.
  - **Evidence:** `internal/fabricengine/housekeeping.go:146-153` and `broadflows_test.go:195`, where the only probe the test sets is the live one.
- **LOW, class `design`.**
  - **Location:** `internal/fabriccore/housekeeping_test.go:92`.
  - **Summary:** `TestCompactionDue` is a separate test for a behaviour that neither broke before nor guards data; it only controls how often compaction runs.
  - **Fix:** Fold its rows into the package's one housekeeping-rules test, or keep only the `NeverCompacted` and `CompactedADayAgo` rows.
  - **Evidence:** `housekeeping_test.go:92-116`.

I added no finding for narrow tests a broad test could hold. `TestExpiredAndDroppableArchiveTags` repeats the broad test's `old`, `unpushed` and `young` rows, but it is the only test of the `moved` case, which guards data loss. It is also the cheap tier-0 test of the pure core that `PATTERN-fabric-core` asks for.

Tool calls:
- Searched `broadflows_test.go` for its tests, `Remove` calls, probe settings and fsck assertions. My context did not show which `Remove` calls run with a nil probe, and so reach the full gc.

I created no throwaway repository.
