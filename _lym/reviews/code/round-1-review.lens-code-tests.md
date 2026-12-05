```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour, find the test that would fail if it broke, and flag redundant or narrow tests.

**Critical behaviours and the tests that pin them**

1. **A note's `triage_skip` is stored, kept, cleared and dropped across every write.** Pinned by `TestUpsertFieldAllowlist/upsert_triage_skip_is_stored_trimmed_cleared_and_dropped_by_a_task` (`internal/boardengine/store_test.go:426`). Losing it on replay is pinned by `TestFabricReplay/TriageSkipOnlyTheCommitChangedLandsOnOrigin` (`internal/boardengine/replay_test.go:673`).
2. **At `full`, triage leaves a flagged note out and takes enhancement and feature notes; below `full`, triage is unchanged.** Pinned by `TestTriageStep_ListsCoveredNotesByCadenceAndLevel/AtFullTheSkipFlagLeavesANoteOutAndEnhancementAndFeatureNotesComeIn` and `/BelowFullTheSkipFlagIsIgnoredAndEnhancementNotesStayOut` (`internal/dobbyengine/intake_test.go:551`, `:571`).
   - The existing row's off-type note moved from `enhancement` to `docs` because `bugNoteAt` sets `Level: AutonomyFull` (`intake_test.go:222`). The off-type check still holds, so nothing was loosened.
3. **An append renders `digest.md` from the record and keeps only important events from the last day.** Pinned by `TestRecorderAppends/AnAppendRendersTheDigestOfTheLastDaysImportantEvents` (`internal/hubevents/hubevents_test.go:152`). It runs with git off, so nothing checks that `digest.md` is committed with the record. A failure there leaves an uncommitted file that the board's sync commits later; it loses no data, so I raise no finding.
4. **The replayer claims `digest.md` and renders it from the merged record.** Pinned by `TestReplayerMergesByLineID`: the `Claims` assertion and the `Stat` of `digest.md` (`hubevents_test.go:226`, `:245`).
5. **The importance mark by kind, class and actor.** Pinned by `TestImportant` (`hubevents_test.go:256`), with literal expected values.
6. **A flush event's ids read back exactly.** Pinned by `TestReportFlushIDs` (`hubevents_test.go:290`) and by the flush-event assertion in `TestReportFlush_AtFullTheDefaultKeysBatchIntoOneMailPerInterval` (`internal/dobbyengine/reportflush_test.go:196`).
7. **Wake, batched and reported counts per class, and the `--important` filter.** Pinned by the new `TestComputeDigest` rows (`internal/reportengine/digest_test.go:363` to `:393`).
8. **Orch settles per stop class, over-chase count and median.** Pinned by the `TestCompute_Weeks` row "orch settles tally the hand-backs…" (`internal/reportengine/weeks_test.go:226`). Nothing tests the batten-source path or the unstamped next entry. These are report figures that corrupt no record or run state, so their absence is no finding.
9. **Moving the settle-record read into run selection.** Timing still sees settles on landed runs: the existing timing settler tests (`internal/reportengine/timing_test.go:1558` to `:1610`) would fail if `selectRuns` stopped reading them. Pinned.

**Findings**

- **LOW, consistency** — `internal/reportengine/digest_test.go:363`. The new row "a landing that woke the orch and one that was batched count as one wake and one batched event" duplicates what the next new row already covers. "a report flush makes a batched event reported…" (`digest_test.go:381`) asserts `{Class: "landing", Wakes: 1, Batched: 1, Reported: 1}` (`digest_test.go:306`) over the same wake landing and batched landing. Evidence: `digest_test.go:298-307`, `:363-379`. Fix: drop the first row, or fold its point into the second row's name.

No other finding: every critical behaviour the diff adds has a test that would catch its break.

Tool calls:
1. Read `bugNoteAt`'s default level and the timing settler fixtures. My context had neither, and I needed them to judge the changed off-type row and whether moving the settle read is covered.

No throwaway repositories were created.
