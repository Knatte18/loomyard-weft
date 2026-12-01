# Move fabricengine rules into fabriccore rows, then cut their engine tests

`fabric-rules-into-core` · Note · enhancement, fabric, testkit

Depends on: [`fabric-engine-tests-collapse`](design-fabric-engine-tests-collapse.md)

## Seen (2026-12-01)

`fabric-engine-tests-collapse` deleted only the engine tests whose rule a `fabriccore` row already covers:
29 of 499 top-level tests, far short of one real-repository test per action kind and one per flow shape.
The rest assert rules that have no `fabriccore` row, so deleting them would lose coverage.

## Idea

Move the rules that still live only in `internal/fabricengine` into `internal/fabriccore` as table rows,
then delete the engine scenario tests those rows now cover,
down to about one real-repository test per action kind and one per flow shape.
