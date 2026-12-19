---
round: 2
cause: hard-cap
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Discussion-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `test-cut-landing-fabric` has stopped at round 2 and is `awaiting` a decision.
The cause is `hard-cap`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.



What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/reviews/discussion/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/reviews/discussion/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/reviews/discussion/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept test-cut-landing-fabric` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
