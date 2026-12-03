```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, to confirm the fixes cover every member of each set a finding rests on.

Findings left unchecked: none of the set-premise ones (F1, F2/F5, F4, F6, F7). F3 and F8 have no set premise.

**1. MEDIUM: F1 misses a second writer that replaces a record**
- Changed text: `internal/boardengine/events.go#boardWriteDraft`, the `b.recordReplaced` field set only in `recordupsert.go`, and the new `boardengine/doc.go` sentence "A replacement of an entry's stored decision record is part of that change, even when the entry stays as it was."
- `Board.StoreDecisionRecord` (`internal/boardengine/decision.go:47-69`, called from `internal/loomcli/discussionrecord.go:30`) also writes through `boardCriticalSection`.
- On an entry already `Discussed` whose body stamp matches, a call with different record bytes writes the file and saves. No entry field changes and `recordReplaced` stays empty, so `boardWriteDraft` reports no change and no event is recorded.
- This is F1's defect on another path. D9 asks for one event per committed write in the write section, and the new doc sentence claims behaviour this path does not have.
- Setting `recordReplaced` there when an existing record's bytes differ would close it.
- The other record writers in `raddlefile.go` already produce events: `fileRaddleEntry` creates an entry, and `convertRunEntry` changes the entry's kind and body.

**2. LOW: the change description is stale after F1 and F6**
- `_lym/landing/summary.md`, "What records an event": the board-writes bullet lists entries "created, renamed, removed or changed" and omits a replaced decision record.
- The replay-losses bullet does not say the event names the replayer, or that only the board replayer's findings are filed under an entry.
- The "Tests" section describes `events_test.go` as covering only the upsert why and the run status write. Only the blast-radius line was edited.

Other sets are covered:
- Every site that registers `FabricReplay` (`cmd/lym/main.go`, `boardkit`, and the `holdwrite`, `ownerset` and `registrysetter` tests) now has `hubevents.Replayer` beside it, going by the search and the files in context.
- I saw no test outside the gated packages that compares a replay verdict's findings in a way the new `Replayer` field would break. This rests on a grep: the gate runs did not include `internal/fabricengine`, `internal/heddleengine`, `internal/beamcli` or `internal/battencli`.
- `Recorder.write` is the only place a batch is stamped.

No throwaway repositories were created.

Tool calls (5):
1. Read `StoreDecisionRecord` and searched for record-file writers. My context lacked `decision.go`.
2. Searched replayer registrations and finding comparisons in tests. This reran the F5 and F6 sets against the changed tree.
3. Read the `raddlefile.go` writers and searched for `StoreDecisionRecord` callers. Neither was in context.
4. Searched the decision record for D9's event rule. My context had only the review's paraphrase.
5. Searched Go files for tests and strings affected by the new finding field. The gate runs covered only some packages.
