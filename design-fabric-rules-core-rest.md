# Fabric rules into core, engine kept to broad tests

`fabric-rules-core-rest` · Note · enhancement, fabric, pattern

Depends on: [`fabric-rules-into-core`](design-fabric-rules-into-core.md)

## Seen (2026-12-01)

`fabric-rules-into-core` moved part of the fabric rules into `internal/fabriccore` as table rows,
and its Code-Review round 1 (F3) found rules still in the engine, with top-level engine tests falling only from 472 to 462.
Its change description lists the rules left in the engine:

- origin target selection for a reconcile;
- the pushed-path filter of a records commit;
- the sibling junction census;
- the git output parsers;
- the seed-push outcome.

The same round (F1) asked to restore engine tests the cut had deleted, of edge cases no core row decides:
a SkipGit row, an error message's wording, a single reflog state, error-matching rows.
Many earlier attempts to cut `internal/fabricengine`'s run time have not moved it much.

## Operator decision (2026-12-01)

`internal/fabricengine` stops testing every corner.
It keeps a few broad tests that catch most breakage, over real repositories, one per action kind and flow shape,
and drops the narrow tests of single edge cases, error wording and single states, whether or not a core row covers them.

## Idea

- Move the rules listed above into `internal/fabriccore` as table rows.
- Cut `internal/fabricengine`'s tests down to the broad tests the operator decision names, and lower the builder call cap to match.
- Rewrite PATTERN-fabric-core's Tests rule to the operator decision:
  its bullet that the engine holds a test for each git effect, flow, guard, lock or interleaving becomes broad tests per action kind and flow shape,
  so a review no longer asks to restore a narrow engine test.
