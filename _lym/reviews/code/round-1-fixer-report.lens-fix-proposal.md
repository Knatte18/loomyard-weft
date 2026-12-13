```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fixer carried out as proposed (F1, F2, F4, F5, F6, F7, F10, F11).

1. **LOW**: F4, `internal/fabriccore/boltsquash.go`, `boltSquashUnrealignedError`. The text "the next board pull realigns it" is promised unconditionally, and some closing-pull failures persist.
   - **Dirty-board skip:** `boltSquashPullError` returns the skip detail. The next pull skips again until the operator clears the dirt, so the promise holds only after they act on the wrapped detail.
   - **Folded read tip:** if the read tip folded and a board commit landed before the closing pull, `RealignVerdict` answers `RealignKeep`, because the head is past `LastHeld` and there is no twin. A replay conflict there repeats on every later pull and never realigns. This is F8's corner, which the parent holds.
   - **Possible wording:** "a later board pull realigns it once that is cleared".

2. **LOW**: F10, `internal/dobbyengine/boltsquash.go`, the `BoltSquashState.DoneDay` comment. The proposal corrected `OutcomeDay` and left its twin. `DoneDay` reads "the UTC day, as a date, on which an attempt pushed a squash or found nothing to fold", but `finishBoltSquash` stores `boltSquashDay(outcome.started)`. An attempt started at 23:59 that pushes after midnight stores the earlier day, so it should read "the UTC day an attempt that pushed a squash or found nothing to fold started on".

I found nothing against F1, F2, F5, F6, F7 or F11. I created no throwaway repositories.

Tool calls (1):
- `git grep` of the squash wiring in `internal/beamcli`: my context lacked the adapter that turns the verb's result into the dobby's report, which I needed to test F6's "stopped before its push".
