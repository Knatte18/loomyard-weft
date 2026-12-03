---
round: 2
focus:
  - "internal/boardengine/events.go `boardWriteDraft` and internal/boardengine/recordupsert.go `UpsertTaskWithRecord`: does an upsert with --record-file that replaces the stored decision record while leaving the entry body unchanged record a hub event, given `RecordBodySHA256` is derived from the body and `revised` is left out through `eventUnstampedKeys`?"
  - "internal/boardengine/boltreplay_integration_test.go `TestBoltReplayByEntry` and the fixture's replayer registrations: is `hubevents.Replayer` driven by a real Bolt replay, with two machines appending and pushing, so a missing registration or a mis-claim would fail a test?"
  - "internal/boardengine/events.go `AppendReplayLosses` and `fabricengine.ReplayLoss`: is a replay loss filed under a board entry only when the board's replayer reported it, and does the event text name the record that lost the change?"
  - "internal/hubevents/record.go `Recorder.write`: do the lines of one multi-draft append keep the batch order through `sortLines`, `ReadSpan` and `Replayer.Apply`?"
  - "internal/boardengine/pushreplay_integration_test.go `TestPush_BoardReplay`: does any test cover the replay losses `Bolt.Push` returns and `AppendReplayLosses` appends, once per loss, including on a failed push?"
  - "cmd/lym/prerunseams_test.go `TestPersistentPreRunE_InstallsSeams` and the boardengine integration tests that register `FabricReplay`: does each process or test binary that registers the board's Bolt replayer also register `hubevents.Replayer`, as the declared PATTERN-hub-events text implies?"
  - "_lym/landing/summary.md `## Merge danger`: does the `Blast radius` word cover what `hubevents.Replayer` in every Bolt replay and the changed `Bolt.Push` signature can break?"
---

Focus lists the sites round 1 found weak; fixes there are new text a fresh reviewer has not seen.
