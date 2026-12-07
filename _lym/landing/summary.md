# Keep stops with nothing to settle away from the orch and the piecers

Under full autonomy the orch, and the piecers, were sent mail they had nothing to do with:

- a draft offer naming a task the orch had already released;
- a run post for each held turn end of an agent that the orch had just told to wait;
- a piecer for the quiet run notice of an idle episode the dobby's own nudge was about to take.

## What changes

- **Draft offers are checked as they are mailed.**
  The autonomy module reads the board again before it mails each draft offer.
  It drops an offer whose task is no longer a draft, or whose project has no draft member left, and records the drop as a hub event.
  A dropped offer is not stored as offered.
- **A waiting agent's held turns are batched.**
  When the module relays an answer to a run agent's question, from the orch or from its answerer,
  the relay record starts that agent's wait.
  While the wait lasts, a held-turn notice for that agent goes to the batched report as a `lym-settle` event instead of to the orch.
  A held-turn notice is a run post, signed by a program, that names the agent as held.
  If the agent posts or asks anything itself, the wait ends and any batched notice is dropped,
  since the agent's new post says where it stands.
  A wait still running an hour after the answer ends on the next tick, and the newest batched notice then goes to the orch as a run post.
  A wait whose run has left the dobby is dropped.
- `shuttleengine.HeldNoticeAgent` reads the held agent's strand name back out of a held turn end's notice.
  It sits next to the code that writes the notice.
- **The quiet notice is left to the nudge.**
  The dobby no longer gives a quiet run notice to a piecer, or sends it on, when its nudge will take the idle stall.
  That is the case when the run's level gives lym both the chase and the nudge, both nudge seams are wired,
  an agent was read, and no declared wait holds the idle stall off.
  The notice's episode key is still kept, so the notice is not raised again.
  The idle episode now reaches a piecer only through its stall's chase, after the nudge goes unheeded.
- The package docs of `autonomyengine`, `dobbyengine` and `shuttleengine`, and `docs/overview.md`, describe each behaviour.

## Design decisions

- The module does not read the words of the answer.
  Any answered question followed by silence from the agent counts as a wait, and the one-hour bound catches a real stall.
  This follows the dobby's nudge, which does not classify a reply either.
- The bound is a constant, `heldWaitBound`, not a config key.
- Only a post signed by a program can be batched as a held-turn notice.
  An agent's own post always ends its wait, so no agent can hide its own posts this way.
- The batched event is always delivered as batched.
  The module has no `beam.orch_wake_batched` reading of its own.

## To check by hand

- `nudgeTakesIdle` in `internal/dobbyengine/nudge.go` must agree with what `chaseStall` and `nudgeFirst` do with the idle stall.
  If they disagree, an idle episode could lose both its quiet notice and its nudge.
- A failed write of a wait in `startWait` is only logged.
  The relayed answer stands, and that agent's held turns then reach the orch as before.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy
