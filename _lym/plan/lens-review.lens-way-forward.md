```yaml
lens: way-forward
outcome: reported
```

Task: way-forward review of the plan's refusals, stops and recovery steps.

Findings:

1. **BLOCKING**, Card 7 (`TestSpawnStatusPush/AddStartsThePusherOfTheNewPair`): the planned replacement can never pass. `Topology.Add` spawns no pusher. The CLI's `add` starts it itself through `spawnPairPush` (`internal/fabriccli/spawn.go:19`), and `PATTERN-fabric-boundary` says "`Add` leaves the new pair's branches committed locally; its callers push them through the detached `SpawnPairPush`". Calling `Topology.Add` records no spawn, so the subtest fails at `spawn_status_integration_test.go:104` ("fabric add recorded no spawn"). The rule "add starts the new pair's pusher" belongs to `fabriccli`, so the fix is one of two:
   - delete the subtest, since `TaskPairNamesBothSides` already holds `SpawnPairPush`'s spawn line;
   - or move it to `internal/fabriccli`.

2. **MEDIUM**, Card 4 (D4, lock placement): the card does not say where the weft write lock is taken or released. Today `AnchorChange.moveWeft` (`anchorchange.go:436-457`) holds the lock across the old-anchor unwire, the move or integrate, and the rollback. The new-anchor wiring and the workspace regeneration run after it is released (`anchorchange.go:403`). D4 requires locks exactly where they are today, and nothing in the card stops `runRule`'s phase lock from also covering `ActionJunctionWire` and `ActionWorkspaceRegenerate`, or from leaving the undo list unlocked. The card should name the phase whose lock is the weft write lock, and which actions run inside it.

3. **MEDIUM**, Card 2 (`CommitVerdict`, partial-commit recovery): `fabriccore.Outcome` holds only `Action`, `Class` and `Detail` (`internal/fabriccore/action.go`). From the outcomes alone, `CommitVerdict` cannot tell two cases apart or report the SHA the result needs:
   - a weft commit that landed but whose correspondence record failed (today's `commitWeftLocked` returns `committed true` with an error);
   - a weft commit that never landed.

   `PartialCommitError`'s "landed but not recorded" message, which points to `RebuildIndex` as the recovery, depends on that split. The card should name where the landed SHA and the split are carried: a runner-held field on `commitSteps`, or an outcome field.

4. **LOW**, Card 2 (message text): the card says the rule refuses the never-committed bucket and the secret hits "with today's text". `fabriccore.Refusal.Error()` returns `Reason + "; " + WayForward` (`internal/fabriccore/answer.go`). Two things need stating to keep the text byte for byte:
   - today's secret message is split exactly at `"; way forward:"`;
   - the never-committed refusal, which has no way forward today, keeps `WayForward` empty.

5. **LOW**, Card 3 (`AnchorTargetRefusal`): the engine would now read `fslink.IsLink` for every segment before asking the core. Today the loop reads each prefix in order and stops at the first reserved segment or link (`anchortarget.go:43-55`). After the change, an `IsLink` error on a later segment returns an "inspect" error where today the earlier segment's reserved-segment refusal, with its way forward, wins. The read should stop at the first segment the rule refuses, or the card should accept the change in writing.

Calls made:
- `originreads.go` `readCodeTipFromHistory`: to check card 7's claim that no status record means no machine read.
- `fabriccli`/`fabricengine` spawn sites and the spawn test's lines 100-125: to check who spawns the pusher after `add`.
- `pushclassified.go` and `landing.go` ledger reads: to check card 7's claim that the landing tests need no replayer.
- `pushclassified.go` function spans, `runLedger` and `PushPrimeCodeTip`: to confirm which function reads the ledger at line 920.
