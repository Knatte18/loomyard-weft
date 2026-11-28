```yaml
lens: fix-affected-set
outcome: reported
```

The set check covered F21 and F22; both sets are covered except one leftover.

**Unchecked findings:** none. I reran the searches for F21 and F22.

**F21's set** is the hand-written stand-ins in the new tests of cards 7 and 9. Every member the review named is covered:
- Card 7 no longer creates `lockReadingResolver` or the tier0 `TestFinalize_QueueEntryAndOutcome`. Its rows, the backstop rows included, now sit in tier1 `TestFinalizeQueue_EntryAndOutcome` over `queueHub`.
- `queueHub` no longer builds on `newFinalizeAt`, and its reads now come from the real `Fabric` and `fabricengine.ParentHoldsTaskWork`.
- Ledger writes now go through `runpusher.RecordLanding`, and failures are provoked through `permkit.Chmod`.
- Card 9's `WriteLedgerLanding` closure now passes each call on to `runpusher.RecordLanding`, and its `RecordsToHold` failure now comes from an unreadable ledger.

**F22's set** is the rows that need an agent session turn. Every row is covered and each names the exception: card 7's conflict, needs-a-session and fixer rows, card 9's conflicting fast-forward row, and card 10's `finalizingSeats` and culprit-leader fixer rows. No other row in cards 7–12 runs a session turn.

Finding:
- **LOW.** Card 9, Create line `plan:internal/landingshed#recordingParentMerger.MoveCodeTo` and the Intent sentence "`recordingParentMerger` gains a recording `MoveCodeTo`" (`_lym/plan/09-finalize-batch-leader.md:13` and `:90`). This is one more member of F21's set, "card 9 ... stand in for other modules too", and the fix left it as it was.
  - The type `recordingParentMerger` is a scripted fake of what `*fabricengine.Fabric` fills in production. Its scripted `headSHA`/`headErr`, `results` and `midMerge` fields are at `internal/landingshed/finalize_test.go:30-42`.
  - Card 9 adds a new scripted method to it, and `PATTERN-test-stand-ins` says no change adds a stand-in.
  - The method may only be there because the `parentMerger` interface gains `MoveCodeTo`, which forces the fake to satisfy it. If so, the card should say that and state that no new row scripts it.

Tool calls:
1. A grep of cards 7–12 for fake, closure, recording, fixer and shuttle wording, to rerun both findings' searches over the whole plan. My context held only the cards' edited spans.
2. A read of the `recordingParentMerger` definition and the plan lines that use it. My context did not show whether card 9's `MoveCodeTo` extends a fabric stand-in.
