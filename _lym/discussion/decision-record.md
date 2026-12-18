## Goal

```markdown
Two webster fixes.

## Cold fixer leaves an edit uncommitted (issue #487)

A card gate's cold fixer edited a file outside the card's work (`choicePeriod` in `farmchoice_test.go`) and left it uncommitted,
so the edit went into the card's commit.
In another card of the same run the fixer's change was committed separately, as `16: farm-packages-move (fix)`.

After the cold fixer returns, commit what it left uncommitted as the card's `(fix)` commit before the card's own commit is made,
or refuse to go on while its edits are uncommitted.

## A build skew in a Weave batch is classed escalation-to-human (issue #485)

A run halted `blocked` at Weave with anomaly `escalation-to-human` for a stencil build skew:
the stencil was written by a newer lym build than the running one.
lym has a `build-skew` anomaly kind, and the driver hands such a run to a fresh driver when a newer build is on disk,
but `loomengine.ClassifyHalt` gives that kind to a `failed` state only.
The stop also carries two ways forward: the skew's own (restart the driver) and the generic "fix what the stop names, then re-step the Weave row".

Carry the skew class through weaver's batch stop, so a stencil or config skew in a batch is classed `build-skew`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-05fe1b -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 1 at Code-Bouncer of run weave-batch-skew-misclassed: Accept the gap. A cold fixer's edits to files the card's uncommitted diff already touches count as the card's work and ride in the card's commit, as the change description's design decision says; only edits outside that diff are committed apart or fail the card gate call.
<!-- /lym:ruling arbiter-r1-05fe1b -->
