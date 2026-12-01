# Landing pusher settles a pruned run and pushes past an unsettled landing

A landing in the parent target's push ledger whose run's board entry had been pruned stalled every later push of the parent branch.
Its tip was already on origin, so the parent step tried the run's done write.
`Store.SetStatus` answered `task not found` for the pruned entry.
`settleOnOrigin` read that as owed, and `settleParent` returned before `pushParent` ran.
The retry was quiet, so nothing in the log named the stuck landing.
A Finalize that ran after the batch pusher had already pushed and settled its tip had recorded the stale landing again.

## What changes

- **The done write counts a pruned entry as done.**
  `boardengine` gains `ErrTaskNotFound`, which `Store.SetStatus` wraps; the message is unchanged.
  The parent step's `DoneWrite` seam returns nil for it, since a board sync prunes only a done entry.
- **An unsettled landing no longer blocks the push.**
  `settleOnOrigin` and `settleLandings` return the failures of landings left for a later pass separately from hard errors.
  `settleParent` goes on to `pushParent`, then returns the unsettled failures as owed after the push and the second settle.
  A standing refusal still wins over them.
  `SettleRefused` records or clears its refusal first and then returns them as owed.
- **A landing origin already holds is never a push candidate.**
  `pushParent` skips it before the removed-from-parent check.
  Without the skip, an unsettled landing whose tip origin holds behind newer commits would be pushed by SHA and refused as a non-fast-forward.
  `removedFromParent` is folded into that loop.
- **`RecordLanding` records nothing for a settled landing.**
  When the run's board entry is done or gone and origin's parent already holds the tip, it logs at Info and returns.
  The check reads the local board, then the parent's upstream ref.
  A failed read is logged at Warn and the landing is recorded as before.
  This covers a Finalize's local landing and the landing queue's move-mark writes alike, since both record through `RecordLanding`.
- **A stuck owed retry shows in the log.**
  `pushUntilLevel` counts owed attempts in a row that fail with the same error text.
  From the third on, each is logged at Warn with its cause and the attempt count.
  A landed push or a different cause starts the count again.
  Owed retries still leave no failed-push record and no notice.

## Design decisions

- The settled check sits in `RecordLanding`, not in the Finalize seam alone, so every writer of the parent's ledger gets it.
  It fails open: a read error records the landing, which the tolerant done write now settles anyway.
- An unsettled landing's error is returned only after the pass pushed, so the pusher still retries it on its owed interval.
  For a beam parent, that owed return skips the beam pair's own records push in that attempt; the retry makes it.
- The repeat threshold is a named constant, `owedRepeatsLogged`.
  The count lives in one `pushUntilLevel` loop, where a stuck owed retry stays.

## Tests

- `TestParentPush` gains four cases over a real hub with bare origins:
  - a landing on origin whose board entry was pruned is settled;
  - a done write that fails for one landing still lets a later landing's tip push, that run marked done and the failed one left standing;
  - recording a landing again after its done write records nothing;
  - recording a landing again after its entry was pruned records nothing.
- `TestRun_LogsAnOwedCauseThatRepeats` pins the Warn line:
  three owed failures with one cause log it;
  two failures, alternating causes or a landed push in between do not.

## Merge danger

**Door:** two-way
**Blast radius:** landing
