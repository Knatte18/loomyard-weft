# The autonomy module stops mailing the orch stale draft offers and waiting agents turn ends

`autonomy-mail-noise` · Task · bug, dobby · draft

Depends on: [`nudge-reply-read-by-lym`](design-nudge-reply-read-by-lym.md)

## What was seen (2026-12-07)

Under full autonomy the orch got two kinds of mail it had nothing to do with.

- **Stale draft offers.** The orch promoted six notes and released each task at once with `lym board set-status`.
  The autonomy module still mailed a `draft-offer` for each, and for their projects, after the release:
  each offer named a task that was no longer a draft.
- **Run posts for an agent that waits on purpose.** The writer of `pyt-septim-farm-trial` asked the orch for another hub's results,
  got the answer "wait, I will forward them", and ended its turns while waiting.
  Each turn end without output files became a LOOM shuttle notice, and the module mailed it to the orch as a `run-post`
  with "settle this yourself", three times, though the orch had nothing to settle.

## Work

- The module checks a draft offer against the board as it mails it, and drops an offer whose task is no longer a draft
  or whose project has no draft member left.
- A held agent whose last expected reply from its parent told it to wait, and that has no new question,
  is not mailed to the orch again as a run post: the module records it as batched,
  and it reaches the orch only when the wait outlasts a bound or the agent posts again.
- One broad test covers both: a released draft yields no offer, and a held waiting agent yields no orch mail within the bound.
