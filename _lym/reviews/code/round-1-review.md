---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/events.go#boardWriteDraft
    summary: An upsert with --record-file that replaces the stored decision record and leaves the entry body unchanged records no event, though it is a committed write-section board write.
    fix: "Add an unexported field `recordReplaced string` to `Board` in internal/boardengine/board.go, beside `why` and `noEvent`. In `UpsertTaskWithRecord` (internal/boardengine/recordupsert.go), run the write section on a copy, as `SetRunStatus` does: `recording := *b; recording.recordReplaced = slug; result, err := recording.boardCriticalSection(...)`. In `boardWriteDraft`, when `b.recordReplaced` is set and no part already names that slug, append the part `replaced the decision record of <handle> <slug>` and count the entry as touched. The draft then reports changed for a record-only replacement."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/boltreplay_integration_test.go#TestBoltReplayByEntry
    summary: No test drives hubevents.Replayer through a real Bolt replay, so a missing registration or a mis-claim would send record commits to cherry-pick and stop the shared Bolt's replay on a conflict, with nothing failing.
    fix: "Add one row to `TestBoltReplayByEntry`: both machines append an event with `hubevents.Recorder{BoltDir: <board dir>}.Append(...)`, with git on, and push. Assert that the second push lands and that `hubevents.ReadSpan` on the merged checkout holds both lines. Unverified: whether this test's fixture registers `hubevents.Replayer` (through `boardkit.InstallReplay` or its own registration). If it does not, register it in the row's setup."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/boardengine/pushreplay_integration_test.go#TestPush_BoardReplay
    summary: Replay losses carried out of Bolt.Push and appended as replay-lost events have no test, so a dropped loss, a loss taken twice or a skipped append on a failed push would pass unnoticed.
    fix: "Add a case to `TestPush_BoardReplay` where the local commit and origin change the same field of the same entry, so the replay loses the local value. Assert that `Bolt.Push` returns one `ReplayLoss`, and that after `boardengine.Sync` the event record holds exactly one `replay-lost` line naming that entry. Unverified: that the existing fixture's board replay reports such a field as Lost and not as a conflict. The existing case at line 164 changes different entries, so it loses nothing."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/prerunseams_test.go:60
    summary: The pre-run guard test still requires only the board's and heddle's Bolt replayers, so removing the new hubevents.Replayer registration from main.go goes uncaught.
    fix: "Add `\"hubevents.Replayer\"` to the list `[]string{\"boardengine.FabricReplay\", \"heddleengine.Replayer\"}` at cmd/lym/prerunseams_test.go:60. Extend the doc comment at line 20 to name the event record's replayer too."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/holdwrite_integration_test.go:34
    summary: Several boardengine integration tests register FabricReplay without hubevents.Replayer, against the record's rule that the event replayer is registered wherever the board's is.
    fix: "Beside each `fabricengine.RegisterBoltReplayer(FabricReplay{})` at internal/boardengine/holdwrite_integration_test.go:34 and :445, ownerset_integration_test.go:166 and registrysetter_integration_test.go:20, add `fabricengine.RegisterBoltReplayer(hubevents.Replayer{})`, importing `github.com/Knatte18/loomyard/internal/hubevents`. boardengine already imports hubevents in events.go, so the import makes no cycle."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/events.go#AppendReplayLosses
    summary: A replay loss is filed under a board entry whenever its Entry equals a board slug, whichever replayer reported it, and the event text never names the record that lost the change.
    fix: "Carry the replayer name to the loss. In fabriccore's `ReplayVerdict` (internal/fabriccore/replay.go), record `answer.Replayer` for each Lost and Refused finding it gathers from `applied`, for example in parallel slices `LostBy` and `RefusedBy` on `ReplayResult`. Add `Replayer string` to `fabricengine.ReplayLoss` and fill it in `recordReplayLosses`. In `AppendReplayLosses`, name a board entry only when `loss.Replayer` is the board replayer's name, `boardengine.FabricReplay{}.Name()`. Have `replayLossText` name the replayer."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubevents/record.go#write
    summary: Every draft of one append gets the same time and a random id, so ReadSpan and the replay reorder a multi-loss append by id and lose the order AppendReplayLosses built.
    fix: "In `Recorder.write`, stamp each draft at `stamped.Add(time.Duration(i))` for its index i, in place of the shared `stamped`. time.Time marshals to JSON in RFC3339Nano, so the offset survives, and the lines keep their batch order under `sortLines`. A single-draft append keeps the clock's own time, so the existing assertions on `Time` still hold."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:68
    summary: "The change description's blast radius names the board, but the diff can break the whole Bolt: the new replayer runs in every Bolt replay, an Apply error there stops the replay and fails every Bolt push, and Bolt.Push changed for the hub-wide config reconcile too."
    fix: "Change the line `**Blast radius:** board` in _lym/landing/summary.md to `**Blast radius:** hub`."
---

### [MEDIUM] A decision-record replacement with an unchanged body records no event

**Location:** `internal/boardengine/events.go#boardWriteDraft`

**Issue:** `boardWriteDraft` diffs entry fields only.
`UpsertTaskWithRecord` writes the record file (`recordupsert.go:66`) and sets `RecordBodySHA256` from the entry body (`recordupsert.go:71`).
When the body is unchanged, that hash is unchanged too, `revised` is left out through `eventUnstampedKeys`, and the draft reports no change.
The write is committed through the write section, and D9 asks for one event per such write.

### [MEDIUM] The event record's by-entry replay through fabric is untested

**Location:** `internal/boardengine/boltreplay_integration_test.go#TestBoltReplayByEntry`

**Issue:** `TestReplayerMergesByLineID` calls `Replayer.Apply` directly.
No test reaches the path the record's constraint rests on: a record commit, alone or mixed with board files in a whole-tree sync commit, classified by entry because every path is claimed (`fabriccore/replay.go` `ClassifyReplay`).
A break there turns two machines' appends into a cherry-pick conflict.
That restores the starting tip, and the shared Bolt's push then fails.

### [LOW] The replay-loss record has no test

**Location:** `internal/boardengine/pushreplay_integration_test.go#TestPush_BoardReplay`

**Issue:** No test reaches `TakeReplayLosses` or `AppendReplayLosses`, nor the losses `Bolt.Push` now returns.
F22's delivery rules (once per loss, before a failed push's error returns) are held by reading the code alone.

### [LOW] The pre-run guard test does not require the event replayer

**Location:** `cmd/lym/prerunseams_test.go:60`

**Issue:** `TestPersistentPreRunE_InstallsSeams` requires one registration each of `boardengine.FabricReplay` and `heddleengine.Replayer`.
The new registration at `cmd/lym/main.go:184` is not in its list.

### [LOW] boardengine integration tests register the board's replayer alone

**Location:** `internal/boardengine/holdwrite_integration_test.go:34`

**Issue:** The record's constraint says the event replayer is registered in every process that registers the board's.
These test binaries drive pull-first writes and pushes that now append event commits, and they replay those commits through the cherry-pick fallback.

### [LOW] A replay loss can be filed under an unrelated board entry

**Location:** `internal/boardengine/events.go#AppendReplayLosses`

**Issue:** `ReplayLoss` carries no replayer name.
`ReplayVerdict` merges every replayer's Lost and Refused findings, so a heddle finding whose Entry equals a board slug gets that board entry's handle.
The event text says "the replay lost the local change to …" without naming which record.

### [LOW] One append's lines lose their order

**Location:** `internal/hubevents/record.go#write`

**Issue:** `write` stamps every draft with one `stamped` time.
`sortLines` breaks the tie by random id, so `ReadSpan` and `Replayer.Apply` put a multi-loss append's lines in random order, not the lost-then-refused order `recordReplayLosses` built.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:68`

**Issue:** `hubevents.Replayer` claims a Bolt path, so it runs in every Bolt replay that meets a record commit, mixed whole-tree sync commits included.
An Apply error there fails `runByEntryApply`, restores the starting tip, and fails the push of everything in Bolt: hub-wide config, heddle and stencils as well as the board.
`Bolt.Push`'s signature changed for the hub-wide config reconcile too.
`board` names one occupant of the Bolt; `hub` covers what the diff can break.

## Rejected

- code-correctness finding 4 (NIT, a failed `CommitPathsHeld` leaves the record dirty, so pulls skip): the failing path starts the pusher, whose `commitDirty` commits the record. That is the same transient state a dirty `board.json` leaves after any board write.
- code-correctness finding 5 (NIT, an undecodable local line is dropped from the merge): lym's only writer encodes every line it writes, and D8 bounds the record to what lym's verbs report, so a hand-edited line is outside it.
- code-tests LOW (`TestEventJSONKeepsUnknownKeys` is narrow): the test it names as covering, `TwoWritersPruneAndKeepAnUnknownKey`, keeps the unknown key through the raw-line rewrite and never reaches `Event.MarshalJSON`'s unknown-key branch, which only this test pins. The exact key order follows from asserting exact equality, not from a claim that readers rely on order.
- Handler check: the dropped `--board-path` sentence in the board command's long help. The help's byte cap (`cmd/lym/clitree_test.go`) forced it once the payload legend grew, and `boardcli/doc.go` still carries the sentence.
- Handler check: an extra event commit before a refused claim push. `shedtransient` treats `ErrClaimPushRefused` as transient and undoes no commit, so the extra commit changes no outcome.
- Handler check: an old `report.yaml` without `event_retention_days`. `configengine`'s load fills a template key the merge lacks, so the key resolves to 14 and `lym report cost` is unaffected.
