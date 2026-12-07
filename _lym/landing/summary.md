# Stop mailing the orch and piecers about stops with nothing to settle

Under full autonomy, agents were woken for stops that needed no action:

- The autonomy module planned draft offers from one board read and mailed them after the orch had released the drafts.
- An agent that had its question answered with "wait" ended turns while waiting,
  and each held-turn notice reached the orch as a `run-post`.
- The quiet run notice of an idle episode went to a piecer before the dobby's nudge had its turn.

## What changes

- **Draft offers.** The module reads the board again as it mails each offer.
  An offer naming any task no longer in draft is dropped whole, and the next tick plans what is left of it.
- **Waiting agents.** An answer the module relays to a run agent starts that agent's wait, kept in the relay record.
  For an hour after the answer, the agent's held-turn notices go to the batched report instead of the orch.
  When the hour ends, the newest batched notice goes to the orch.
- **Quiet notices.** While the dobby's nudge will take the idle stall,
  the quiet notice goes to no piecer, is not posted and is not batched.
  The episode reaches a piecer through its stall once the nudge has gone unheeded.

## Design decisions

- The module does not read the words of an answer.
  Any relayed answer, from the orch or from the answerer, followed by silence counts as a wait,
  and the one-hour bound (`heldWaitBound`) catches a stall.
- A notice is batched only where the autonomy-route row gives lym the item at the run's level.
- These also end a wait and drop its batched notice:
  a post or question of the agent's own, a held-turn notice mailed at another level or past the hour,
  and the run leaving the dobby.
- `shuttleengine.HeldNoticeAgent` reads the held agent's strand name back from the notice text.
  `holdNotice` builds that sentence from the same constants.
- An offer is dropped rather than narrowed to the remaining drafts,
  because the module-label waits on its line were computed while the released task was still a draft.
- A held-back quiet notice records no episode key, so it goes on at the first probe tick that reads the nudge
  as no longer taking the stall.
  A failed level or declared-wait read keeps a held notice held.
  `RunNoticeState.NudgeHeldKey` only limits the log to one line per episode and marks which notice is held.

## To check by hand

- No test covers these paths:
  the level condition on batching, a project offer with only some members released,
  a held-turn notice arriving past the hour, and a held-back quiet notice going on after the level drops
  or staying held over a failed read.
- `internal/autonomyengine/wait.go`, `batchHeldNotice`: confirm that at `off`
  a waiting agent's held-turn notice reaches the orch.
- `internal/autonomyengine/wait.go`, `startWait`: every relayed answer starts a wait,
  not only one that tells the agent to wait, including an answer from the answerer.
  An answer such as "go ahead" therefore batches that agent's held turns for up to an hour.
- `internal/autonomyengine/release.go`, `offer`: the line and fingerprint of an offer come from the first board read.
  An offer naming a released task is now dropped; other board changes between the two reads do not update the line.
- `internal/dobbyengine/piecer_test.go`: the quiet notice must still go on when the nudge will not take the stall.
  A row of this test covers the declared-wait case; none covers the no-agent case or the unwired-seam case.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy
