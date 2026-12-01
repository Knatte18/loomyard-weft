# A mid-round parent ruling turns a plan burler fix round into a plan rewrite

`ruling-turns-fix-into-rewrite` · Note · enhancement, burler, loom

Imported from [issue #331](https://github.com/Knatte18/loomyard/issues/331).

## What happened

During a plan review fix round (round 1), the parent's ruling on one finding arrived while the other findings were being validated.
The ruling changed the design shape of several cards.
Most of the round went into redesigning those cards from the engine code instead of fixing the review's findings,
and fixes for other findings had to be rewritten into the new card text.
The fixer's self-check then caught two design faults that the rewrite introduced, one of them a deadlock.

## Why it is abnormal

A burler round is sized for fixing findings, but here it carried a plan rewrite.
The rewrite got the fixer's self-check where a fresh plan would have gone through plan writing.

## What to do

When a ruling recasts several cards, route the run back to a fresh Plan-Write pass instead of finishing it inside the burler round,
or give the fixer a way to ask for that.

Provenance: task `fabric-core-pull-replay`, note `burler-plan-r1.md`.
