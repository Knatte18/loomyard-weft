Task: check whether the change set to cards 2 and 5 agrees with its sibling cards and its own text (lens fix-consistency).

1. **MEDIUM — `00-overview.md:36` is stale.**
   - It says the engine "runs its two new action kinds". The fix gives the rule three new kinds: `ActionBoltSquashOwedPush`, `ActionBoltSquashImport` and `ActionBoltSquashPush`.
   - The fix also makes the rule list `ActionBoardPull`, which the engine already has.
   - The overview was not edited, and card 5 now says "three new runners".
   - The grep for the old wording (two runners, boltSquashRead, owed push and similar) matched only this line outside cards 2 and 5.

2. **MEDIUM — the `afterPull` hook has no owner.**
   - Card 5 step 2 now says "run by the existing `runBoardPull`... the `afterPull` hook runs after it when set".
   - `runBoardPull` is the shared hub-pull runner, and the plan adds no hook call to it.
   - Before the fix, the field reader ran the hook. Now no card says which code calls it.
   - The Diverged flow test depends on the hook running after the first pull and before the tips read.
   - Card 5 should say where the call sits: the tips field reader, or a wrapper runner registered for the squash's pull.

3. **MEDIUM — the owed-push action has no `Path` in card 2.**
   - Card 5 says `runBoltSquashOwedPush` calls `NewBolt(action.Path).PushRecorded(...)`.
   - Card 2 says the rule "lists one `ActionBoltSquashOwedPush`" and never says the action carries `Path`.
   - Card 2 does say the pulls use the existing `Path`, and the board path is a new `BoltSquashFacts` field.
   - Card 5's line on the first field the reader publishes names `SyncOptions`, `now` and the switch key but not the board path.
   - Card 2 should say both new-kind and pull actions take `Path` from the facts. Card 5 should add the board path to the first published field.

4. **LOW — card 5's Uses list omits the new action kinds.**
   - Card 5 lists `plan:fabriccore#BoltSquashRule` and `plan:fabriccore#BoltSquashVerdict`.
   - It does not list `plan:fabriccore#ActionBoltSquashOwedPush`, `ActionBoltSquashImport` or `ActionBoltSquashPush`, which its three runners and the registry entries key on.
   - This gap existed for the import and push kinds before the fix. The fix adds one more kind to it.

5. **LOW — the card 5 Intent opening still says the engine "reads the snapshot's fields and runs the rule's actions".**
   - That text is consistent with the fix. The new `BoltSquashFacts` wording in card 2 is consistent with card 5's pure-reads-only `boltSquashRead`.
   - Step 7's "told from the first by the push outcome" matches card 2.
   - No further finding.

Tool calls made:
- One `grep` over `_lym/plan/*.md` for the old wording, to find twins outside cards 2 and 5, which my context did not hold.

No throwaway repositories created.
