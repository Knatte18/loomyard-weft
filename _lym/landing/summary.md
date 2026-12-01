# runpusher: a pruned run no longer blocks the push of the parent branch

A landing whose board entry a sync had pruned stopped every later push of the prime's `main`.
Each later landing then stalled at its deploy with "HEAD <sha> is not on origin/main" until the ledger was cleaned by hand.

## Cause

A run's landing reached `main` and was marked done, and a board sync then pruned its entry.
The run's own Finalize afterwards recorded a landing with the same tip in the push ledger again.
Origin already held that tip, so the parent pass called `DoneWrite` on it.
`DoneWrite` ends in `Store.SetStatus`, which returned `task not found` for the pruned entry.
That error was read as owed, and `settleParent` returned before `PushTip` ran.
The retry was quiet, so nothing in the log named it.

## What changes

- `DoneWrite` succeeds for a run whose board entry is gone.
  A sync prunes only a done entry, so a missing entry was settled already.
  `Store.SetStatus` now wraps the new `boardengine.ErrTaskNotFound`, and `DoneWrite` tests for it with `errors.Is`.
  Any other failure of the write, such as a board origin that refuses the push, is still returned.
- One landing's failed done write no longer stops the parent push.
  `settleOnOrigin` and `settleLandings` return the failures of the landings they leave for a later pass,
  and `settleParent` pushes first, then returns them as an owed retry.
  A held-back push's refusal still takes precedence over that retry.
  `SettleRefused` returns the retry only while the refusal stands and is recorded.
- A landing origin's parent already holds waits on its settle alone.
  `pushParent` skips it, so no push of its tip behind origin's head is attempted and no failed-push record is made.
  `dropLandedElsewhere` skips it too, since its work under that tip is no other commit's.
  `removedFromParent` is gone; `pushParent` reads `OriginHolds` and `Carries` itself.
- `RecordLanding` records nothing when origin's parent holds the tip and the run's board entry is done or gone.
  This is the Finalize path that wedged the ledger.
  A failed board read is logged at Warn and the landing is recorded as before.
- `runpusher.Run` logs an owed failure at Warn once three attempts in a row fail with the same cause (`owedStreak`).
  A landed push or a changed cause resets the count.

## Design decisions

- A missing entry counts as done rather than as an error, because a board sync prunes only a done entry.
- `boardengine` gains the exported `ErrTaskNotFound`; the error text of `SetStatus` and `SetStatusPushed` stays `task not found: <selector>`,
  so a caller matching the text is unaffected, and the blast radius names `runpusher` as the module that acts on it.
- `RecordLanding` skips by the board entry's state and by origin's holding the tip, not by the ledger's history,
  so a done run whose tip origin lacks is still recorded.
- The repeat threshold is the constant `owedRepeatsLogged`, and the retry interval is unchanged.

## To check

- `TestParentPush` in `internal/loomcli/parentpush_integration_test.go` fails a done write for one run
  by replacing `deps.Parent.DoneWrite` in `AFailedDoneWriteHoldsBackNoPushOfALaterLanding`.
  Check that this stand-in is acceptable there.
  The sibling cases provoke the failure through a board origin that refuses pushes.
- The existing case in `finalize_queue_integration_test.go` that records a standing landing for run `other`
  now registers `other` on the board first, so its landing is not skipped as settled.
- Nothing was run against a real hub: the stuck-ledger scenario is covered only by the fixture tests above.

## Merge danger

**Door:** two-way
**Blast radius:** runpusher
