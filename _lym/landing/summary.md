# Commit the card fixer's edits apart and class a Weave skew as build-skew

Two fixes: one to the card gate's cold fixer, one to how a Weave run halts on a build skew.

Closes #487
Closes #485

## Card fixer edits

A cold fixer could edit a file outside the card's work and leave it uncommitted, so the edit went into the card's commit.

The fixer now commits each edit to a file outside the card's uncommitted diff as its own `fix:` commit.
It leaves edits to files that diff already touches uncommitted.
The card fixer text in Webster's prompt says so, and tells the agent to read the fixer's commits before it commits the card.

After the fixer ends, `gatecli` compares the dirty paths of the worktree with those the failed run saw.
The call fails, naming the paths and the way forward, in two cases:

- the fixer left an edit uncommitted outside the card's work;
- card work that was uncommitted is now clean, because the fixer committed or reverted it.

The same check runs when a later call settles a live fixer that an earlier run left behind.

## Build skew in a Weave batch

A board stencil or hub config written by a newer lym build stopped a Weave batch as `blocked`, classed `escalation-to-human`.
The stop also offered a second, generic way forward beside the skew's own.

`weaverengine.Run` now returns such a stop as an error wrapping `ErrBuildSkew`, and `WeaverProducer` passes it on.
The Weave row so halts `failed`, classed `build-skew`, with only the skew's way forward.
This applies to a skew met anywhere in the run, the plan-level verify and its fixers included.
Every other stop is still a stuck result.

## Design decisions

- The subject, `_lym` path limit and `Pattern-Departure:` trailer rules of a gate fixer's commits moved
  into the new stencil `gatefix-fragment-commit-subject`, which the commit-rules fragment and the card fixer body include.

## To check by hand

- `contracts/stencils/gatefix/gatefix-body-card.md`:
  the card fixer body takes the shared commit rules, the `Pattern-Departure:` rule among them, by include and restates none.
- `contracts/stencils/gatefix/gatefix-body-card.md`:
  a fixer's edit to a file the card already changed is neither committed apart nor refused.
  It counts as the card's work and rides in the card's commit.
- `settleLiveFixer` in `internal/gatecli/detachfixer.go`, the dirty-path check of a fixer an earlier run left:
  - It also blames edits the implementer made after that run ended.
  - It runs once, since the fixer's record is marked terminal first.
  - It misses the fixer's own edits when that run died after it rewrote its tree record with the fixer's tree.

## Merge danger

**Door:** two-way
**Blast radius:** loom
