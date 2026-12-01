# Move the remaining fabric rules into fabriccore

`fabric-rules-core-rest` · Note · enhancement, fabric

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

## Idea

Move those rules into `internal/fabriccore` as table rows,
then delete the engine tests those rows cover, keeping one real-repository test per action kind and flow shape.
Only what a new row decides may lose its engine test, as PATTERN-fabric-core's Tests rule says.
