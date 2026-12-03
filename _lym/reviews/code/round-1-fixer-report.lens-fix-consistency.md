```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fixer's change set against its surroundings.

1. **MEDIUM**: `internal/boardengine/doc.go` "# Event record" ("A replacement of an entry's stored decision record is part of that change, even when the entry stays as it was") and the new `Board.recordReplaced` / `boardWriteDraft` path. F1 was fixed in `UpsertTaskWithRecord` only, and its twin `StoreDecisionRecord` (`internal/boardengine/decision.go:47-70`) was left as it was.
   - It also writes through `boardCriticalSection`.
   - On an entry already flagged `Discussed` with an unchanged body, a different `record` rewrites the file. `Discussed` and `RecordBodySHA256` are set to the values they already hold, and `recordReplaced` is never set.
   - `boardWriteDraft` then finds no change and records no event, although the write is committed.
   - It has a production caller, `internal/loomcli/discussionrecord.go:30`.
   - So the new doc sentence states a behaviour the code does not hold, against D8/D9's one event per committed board write.

2. **LOW**: the comment on `TestBoltReplayByEntry` and the header of `boltreplay_integration_test.go` are stale after the new `EventRecordAppendsOfBothMachinesMergeByLine` row.
   - The comment says "over boards both machines moved. Each row names what the board's replayer or run ledger alone makes fabric do."
   - The header says "drives a Bolt pull of a board both machines moved", naming only the board's and heddle's replayers.
   - The new row moves no board. It pins the event record's replayer through `Push`.

3. **LOW**: the header of `internal/boardengine/events_test.go` still says it "covers the events the board's writes record in the hub's event record, with git skipped". The file now also holds `TestAppendReplayLossesNamesABoardEntryForTheBoardsFindingsAlone`, which covers replay losses, not board writes.

4. **LOW**: `_lym/landing/summary.md` was edited only on the blast-radius line, so its other sections lag the change.
   - "Board writes" does not mention that a decision-record replacement is named in the event.
   - "Replay losses" does not say that the event names the replayer, or that only the board replayer's findings are filed under a board entry.
   - "Tests" still says `events_test.go` "checks that an upsert with a why records one event and that a run's status write records none". It omits the new replay-loss test, the batch-order row in `hubevents_test.go`, and the new Bolt replay and board-sync integration rows.

No throwaway repositories created.

Tool calls (3 of 6):
- Read `StoreDecisionRecord` and grepped the decision-record writers in `boardengine`: `decision.go` was not in my context.
- Grepped the decision record for replay and one-event decisions, then read its D8 section (2 calls counted as the second and third): `decision-record.md` was not in my context.
- Read `raddlefile.go` and `decision.go` spans and grepped the callers of `StoreDecisionRecord` and `FileRaddle`: neither was in my context. This was a fourth call, so the total is 4 of 6.
