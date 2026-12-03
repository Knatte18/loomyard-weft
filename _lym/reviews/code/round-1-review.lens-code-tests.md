```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour, name the test that would fail if it broke.

**Per critical behaviour, the test that pins it:**

1. Append under a held lock and append taking the lock, with time, machine, actor, entry, why and kind on each line: `TestRecorderAppends/TwoWritersPruneAndKeepAnUnknownKey` (hubevents_test.go:376). Pinned.
2. A bounded wait that runs out writes nothing: `TestRecorderAppends/AnAppendThatWaitsOutAHeldLockWritesNothing`. Pinned.
3. Pruning past the retention bound, with the one-day slack: `TwoWritersPrune…` and `ALinePastTheBoundByLessThanADayIsKept`. Pinned.
4. An unknown key kept through a rewrite: `TwoWritersPrune…`. Pinned.
5. The by-line-id merge, with prune, add, order, tie and empty second replay: `TestReplayerMergesByLineID`. Pinned at the Apply level. No test drives `Replayer` through a real Bolt push or pull replay, neither an events-only commit nor a mixed whole-tree sync commit: none.
6. One write-section event per changed write, and none for `SetRunStatus`: `TestBoardWritesRecordEvents` (events_test.go:365). Pinned for create and status change only.
7. Rename, removal, merge, intake import or fold, and a no-op write in `boardWriteDraft`: none.
8. Replay losses carried out of `Push` and `PushRecorded` across retries, and `TakeReplayLosses` handing each loss out once: none.
9. Replay losses appended by syncBoard, pushOwnerCommit, writePushed, SetOwners, PullBolt, commitBoardWriteAndPush, pullBolt and pullBoltForCatchUp, before a failed push's error returns: none. The grep finds no test outside the two new files that reaches `AppendReplayLosses` or `TakeReplayLosses`.
10. `CommitPathsHeld` commits the record alone and leaves other dirty files: none. Every new test runs with `SkipGit: true` or BOARD_SKIP_GIT.
11. The intake close event: none. `TestIntakeClose` passes the board but asserts no event. Single-case, so no finding.
12. The `why` payload key on each verb: covered for Use and declared-key parity by `TestPayloadUse_MatchesDeclaredKeys`. No test checks that `why` reaches the event past the engine. Single-key, so no finding.
13. `report.event_retention_days` default, hub value and a zero refused: `TestLoadConfig` rows. Pinned.

**Findings:**

- **MEDIUM, design.** `internal/fabricengine/bolt.go:128` (Push), `internal/fabricengine/mutation.go:52` (TakeReplayLosses) and `internal/boardengine/events.go:170` (AppendReplayLosses).
  The replay-loss record has no test. A replay's lost or refused local change is the only trace of local board data overwritten by origin, and nothing would fail if `reportReplay` stopped recording, `Push` dropped the losses, a retry recorded a loss twice, or a caller skipped the append on a failed push.
  Evidence: the grep finds no `_test.go` reaching `TakeReplayLosses` or `AppendReplayLosses`, and the diff adds no such test (010, 007 pieces).
  Fix: add rows to an existing broad replay test, such as `TestPush_BoardReplay` in pushreplay_integration_test.go:164 or `TestBoltReplayByEntry`. Assert that a replay losing a local field yields one `replay-lost` line, and that a second take returns none.
- **MEDIUM, design.** `internal/hubevents/replayer.go:813` and `cmd/lym/main.go:184` / `internal/testkit/boardkit/boardkit.go:34`.
  The by-entry replay of record commits through fabric is untested end to end. A missing registration, or a mis-claim that sends a record commit through cherry-pick, would make two machines' appends conflict. That is a replay stop on the shared Bolt, and no test would catch it.
  Evidence: `TestReplayerMergesByLineID` calls `Apply` directly (hubevents_test.go:490), and no integration test reaches `hubevents.`.
  Fix: add a row to `TestBoltReplayByEntry` (boltreplay_integration_test.go:523), in which both machines append an event and push, and assert the merged record holds both lines.
- **LOW, design.** `internal/hubevents/hubevents_test.go:513` `TestEventJSONKeepsUnknownKeys`.
  This narrow test pins JSON key order, which no reader relies on, since every reader decodes by key. Unknown-key keeping is already pinned by `TestRecorderAppends/TwoWritersPruneAndKeepAnUnknownKey` (hubevents_test.go:412).
  Fix: drop it, or fold an unknown-key encode assertion into `TestRecorderAppends`.

Tool calls: 1 grep of `_test.go` files for the new symbols, because the manifest did not show whether any existing test reaches them. No throwaway repository was created.
