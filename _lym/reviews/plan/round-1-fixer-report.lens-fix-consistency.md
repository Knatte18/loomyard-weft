```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: checks that the changed plan text agrees with its sibling cards, rows and cross-references.

Unchecked list: none.

1. MEDIUM. Card 8, the new sentence "`TestOneRepositoryMerge_RefusesARecordsStoreThatLostItsFetchRefspecs` and `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace` are judged where cards 5 and 7 change them."
   The cross-reference is false on both counts, and one test is left with no judgment.
   - Card 5 does not change `TestOneRepositoryMerge_RefusesARecordsStoreThatLostItsFetchRefspecs`. It is not an Edit target, and card 5 only says it stays (05:59).
   - Card 7 changes `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace` only by removing its `InstallReplay` call and `boardkit` import (07:42-44). Card 7 gives no rule that the test alone guards.
   - So the reconcile/cleanup test is still neither cut nor justified. That is the gap F1's premise names: "a kept test needs a reason".

2. MEDIUM. Card 4, the new keep list puts "the move lock held with no record (the lock probe)" among the rows kept "unchanged".
   The sentence just before it, which this fix did not touch, says: "The held-lock rows assert the refusal and that nothing on disk changed, not its wording, which `TestAnchorRules`' move-record rows hold."
   - The no-record row (anchorchange_integration_test.go:406) is a held-lock row, and today it asserts the wording "is starting in another process".
   - So one sentence says the row stops asserting the wording, and the next says the row stays unchanged.

3. LOW. Card 4, the `AnchorChangeRefusal` bullet still opens "words, in today's order and text, the refusals `start`, `resume` and `integrate` make".
   - The fix moved the no-upstream case out of `AnchorChangeRefusal` and into the `FieldAnchorUpstream` read and `AnchorRollback`.
   - The remaining cases (another target, no committed marker, `.lym` already at the new anchor) are refusals of `start` and `resume`, so `integrate` should no longer be named.

4. LOW. Card 4, the `AnchorRollback` bullet still says "It runs under the same weft write lock, as today's `rollback` runs inside `moveWeft`".
   - The new lock-failure bullet runs `AnchorRollback`'s list "through `runRule` as its start answer with no lock".
   - The behaviour matches today, where `moveWeft` rolls back before it holds the lock. The sentence is now stale for that path.

5. LOW. Card 4's ImpactSummary still reads "`TestAnchorChange` sheds the rows the core table holds".
   - The fix keeps the three rows F4 named, adds the failed-weft-write-lock row, and adds the `weftLockFail` field to `anchorSeams` plus `SetAnchorWeftLockFailForTest`.
   - The summary mentions none of these.

6. LOW. The overview's Card Index entries were left as they were.
   - Entry 8 still says "run the live-state matrix at one anchor and drop a dead test alias". Card 8's Commit line changed to "drop dead and duplicate tests", and card 8 now also judges the one-repository and drop-local tests.
   - Entry 10 still says only "change `PATTERN-fabric-boundary`'s line and add `PATTERN-fabric-core`", while card 10 now also edits `cmd/lym#testOnlyCodeAllowed`.

Tool calls:
- One grep over `_lym/plan/09-import-guards.md`, `00-overview.md` and cards 01–07 for testOnlyCode, OneRepository, DropLocal, TrailerCommits and InvalidTag. My context held cards 01–08, 10 and 11 but not card 09, and I needed every sibling that mentions the changed tests.
