# At full the arbiter rules closed-scope decision findings and grants one extra round at the hard cap

`full-arbiter-rulings` · Task · feature, arbiter, burler, loom, shed, stencil, batten · starting · Worktree-Create

Decision record: [Sketch](decision-full-arbiter-rulings.md)

Depends on: [`full-wake-flush`](design-full-wake-flush.md)

Filed from the Sketch `full-autonomy-real-rules`.

Takes: D3 whole: the arbiter's ruling, its Decision for note naming the arbiter as the one who ruled, accept or continue --in-scope below the hard cap and accept at it, its hand-on cases. D4 as the added entry of 2026-12-05 on the arbiter's extra-round judgement replaces it: at the hard cap with an open BLOCKING finding the arbiter judges whether one extra round is worth it; yes records the grant once per review segment per run, read by every cap reader D4 names, and the arbiter runs continue below the raised cap; no goes to the orch, whose no makes the stop a knock-off (the term of the added entry, written here as the code's current severe halt until full-knock-off renames it). Every call the arbiter takes records a hub event with actor arbiter and class lym-settle, in loomcli's and battencli's settle wiring, per the added entry on naming the actor. The D4 and D5 criterion's raised-cap stop is the orch's knock-off, and its grant follows the arbiter's yes; full-landing-rerun carries that criterion.
Delivers: At full the arbiter closes a review segment with its ruling, and a capped segment with an open BLOCKING finding gets one judged extra round before the orch sees it.
Exports: the per-segment grant record in shedadapters and its reader, which every cap reader and the arbiter's eligibility use

The part changes these packages:

- internal/shedadapters (about 480 changed lines)
- internal/loomcli (about 300 changed lines)
- internal/arbiterstop (about 180 changed lines)
- internal/shedarbiter (about 370 changed lines)
- internal/sheddriver (about 250 changed lines)
- internal/battencli (about 20 changed lines)
- contracts/stencils/loom (about 70 changed lines)
