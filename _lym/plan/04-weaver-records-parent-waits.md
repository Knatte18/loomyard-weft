# Card 4 — weaver-records-parent-waits

**Edit:**
- `internal/weaverengine#endAttempt`
- `internal/weaverengine#runBatch`
- `internal/weaverengine_test#TestRun`
- `internal/weaverengine_test#TestRun_Reentry`

**Extends:**
- `internal/weaverengine/doc.go`

**Uses:**
- `plan:internal/runplan#BatchState.OpenParentWait`
- `plan:internal/runplan#CarriedParentWaits`

**Intent:**
Weaver records each wait of a batch on its parent in the batch record, as Webster does after card 3.

- `endAttempt`'s needs-parent verdict, where it sets `in.Record.Status` to `waiting`, also calls `in.Record.OpenParentWait(in.Clock.Now())`.
  `runBatch` sets `Clock` from `deps.clock()` on every record input, so the clock is always set there.
- `runBatch`'s resume of a waiting record, where it clears `record.Status`, also sets `record.ParentWaits = runplan.CarriedParentWaits(record, deps.clock().Now())`, closing the wait as the next attempt begins.
- A batch that turns terminal closes any wait still open through `MarkTerminal`, card 2.
- `doc.go` gains one sentence where it describes a needs-parent attempt: the batch record keeps the wait, opened at that attempt's end and closed when the next attempt begins.

Tests, tier0, extending existing subtests:
- `TestRun`'s "NeedsParentStopsAtOnceWithItsNeed" asserts the waiting batch holds one open parent wait.
- `TestRun_Reentry`'s "NeedsParentStartsOnTheAskingRungAndNeverRecordsDoneWithNoSpawn" asserts that after the second run the batch holds one closed wait whose `From` is not after its `To`.

Together they add under 0.1 s to one `tier0` run.

**ImpactSummary:** Weaver's needs-parent and resumed batch records now carry the batch's parent waits; attempts, stops and commits are unchanged.

**Commit:** 4: weaver records when a batch waits on its parent
