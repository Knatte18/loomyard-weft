Lens fix-affected-set, applied to F16: do the plan cards still describe the owed push or a pull as a field reader?

One finding:

- **LOW**, `02-squash-fold-rule.md` lines 74 and 80, with `05-bolt-squash-verb.md` step 2 (about line 81). Card 5's `runBoltSquashOwedPush` calls `NewBolt(action.Path).PushRecorded(...)`, so `action.Path` must hold the board path.
  - Card 2 says the pulls "use the existing `Path`". It never says `ActionBoltSquashOwedPush` carries `Path`, and its bullet at line 80 lists the action with no `Path`.
  - Card 2 does put the board checkout's path in `BoltSquashFacts`, so the rule can set it. As written, a rule that lists the owed push without `Path` matches card 2 and breaks card 5's runner.
  - Fix: in card 2's `Action` sentence and the line-80 bullet, say the owed push also carries `Path` set to the board path.

Everything else in the set is covered. A grep of `_lym/plan` for owed push, closing pull, `boltSquashRead`, memo, field reader, read flag, `runBoltSquash` and `ActionBoltSquash` finds no stale reader wording in any card but 2 and 5.

- **Registry count:** card 5 now says "three new runners", matching the `ImpactSummary`. The old "two runners" appears nowhere else.
- **New symbols:** `ActionBoltSquashOwedPush` and `runBoltSquashOwedPush` are listed under Create in cards 2 and 5. `ActionBoardPull` and `runBoardPull` are under Uses.
- **Removed symbols:** card 5's Create list still holds `boltSquashRead`, now described as pure reads with no memo.

Tool calls:
1. `grep -rniE` across `_lym/plan` for the reader, memo and action-kind terms, to check every card for stale wording. My context held only cards 2 and 5.

I created no throwaway repositories.
