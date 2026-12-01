```yaml
lens: row-validity
outcome: reported
```

Lens row-validity: whether each planned test row reaches its branch, would fail if the code were wrong, and is needed.

1. **BLOCKING — Card 7, `TestSpawnStatusPush/AddStartsThePusherOfTheNewPair`: the rewrite to `Topology.Add` records no spawn, so the subtest fails.**
   - `Topology.Add` starts no pusher. The pusher is started by `fabriccli`'s add, which calls `spawnPairPush` after the verb (`internal/fabriccli/fabric.go:546`, `internal/fabriccli/spawn.go:19`).
   - `PATTERN-fabric-boundary.md:89-90` says the same: "`Add` leaves the new pair's branches committed locally; its callers push them through the detached `SpawnPairPush`".
   - So after the rewrite the subtest hits `t.Fatal("fabric add recorded no spawn…")` (`spawn_status_integration_test.go:~104`).
   - The behaviour this subtest pins belongs to `fabriccli`, so under D12 it moves to `internal/fabriccli`.
   - The spawned line for a pair is already held by `TaskPairNamesBothSides`, which calls `SpawnPairPush` directly (`spawn_status_integration_test.go:~82`).
   - The card's claim "the verb that spawns the pusher" is false.

2. **MEDIUM — Card 2, `TestCommitFlow`, the merge rows: the planned rows cannot reach the branches they name.**
   - The card has the engine's read return `*ErrMergeInProgress` and `*ErrForeignMergeState` as the read's error, which `runRule` returns.
   - A core row over made-up facts can neither build those engine types nor see a standing record. So "a recorded merge and foreign merge state refused" reduces to the existing "a read error returned" row.
   - The row "the foreign state not read when a record stands" checks an order that lives in the engine's `commitSteps.read`, not in `CommitRule`. No core row can fail when that order breaks.
   - No engine test is named that keeps the typed-error match or the read order. The tests named as kept (`TestCommit_ResultFields`, the partial-failure tests, the secret-path test) assert neither.
   - Either state those as fields of `CommitFacts` the rule decides on, or name the engine test that holds them.

3. **MEDIUM — Card 3, `AnchorTargetRefusal`: the planned rows do not cover the new read-order behaviour.**
   - The card has the engine read `fslink.IsLink` for every segment before it asks the core.
   - Today a reserved segment returns before any later segment's `IsLink` runs (`anchortarget.go:43-55`). After the change, an `IsLink` error on a later segment surfaces in place of the reserved-segment refusal, which is a D5 change.
   - The planned rows ("a reserved segment after a link", "a clean target") only feed booleans. No row covers an inspect error after a reserved segment.
   - Fix: read the links lazily, segment by segment, as today.

4. **LOW — Card 8, the anchors cut: references the card does not list.**
   - `livestate_verbs_test.go:825` still loops over the literal `{".", "backend"}`.
   - `livestate_verbs_test.go:63`'s doc ("both anchors") and `livestate_states_selftest_test.go:23` describe the "." anchor.
   - The `Expect` at `livestate_verbs_test.go:1030` iterates `anchors`, so its permitted roots shrink with it. That is harmless, but it should be checked.
   - The claim that `backend` "reaches every path the root anchor reaches" has no evidence on the card. Root-anchor hostile states, such as `_lym` directly at the worktree root, are no longer run by any cell, and no surviving test is named for them.

5. **LOW — Card 5, deleting `TestOneRepositoryMerge_RefusesARecordsStoreThatLostItsFetchRefspecs`.**
   - `TestOriginNamespaceAt` and the core row hold the message.
   - Neither holds that `MergeIn` reaches the refusal before acting.
   - Name the surviving test that holds the merge path's refusal, or keep it.

6. **LOW — Card 3, the move-lock rows are kept twice.**
   - `TestAnchorChange` keeps "held move lock of a live change and of a dead process".
   - The new `TestAnchorRules` rows hold the wording of those same answers, so the kept rows should assert only the lock and process effect, not the text.
   - As written, the same wording is held at two tiers, against the added entry "The restructure cuts fabric's test code".

Tool calls made:
- Read `originreads.go` `readCodeTipFromHistory` and `codetip_integration_test.go`. Context lacked whether a transition commit without a status record still reads a tip; it does, since `lastTransitionCommit` matches the trailer only (`handover.go:473`), so card 7's code-tip change holds.
- Grepped the livestate files for anchor uses and read the spawn subtest and the kept anchor tests' rows. Context lacked card 8's forced references and card 7's subtest body.
- Read `lastTransitionCommit`, the `SpawnPairPush` callers and two verb `Expect` blocks. Context lacked which code spawns the pusher after add, and how the verb tables use `anchors`.
- Read the `SpawnPairPush` callers and `spawn_status_integration_test.go:60-95`. Context lacked whether another subtest already holds the pair's spawn line.
