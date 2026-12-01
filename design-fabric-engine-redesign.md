# Redesign fabricengine into a thin git adapter so fabric shrinks below its pre-restructure size

`fabric-engine-redesign` · Note · enhancement, fabric

Depends on: [`fabric-core-net-code-growth`](design-fabric-core-net-code-growth.md)

## Seen (2026-12-01)

After the fabric restructure, fabric's production code grew from 40 442 to about 54 800 lines: `fabriccore` and `fabriclayout` were added beside an engine that kept its size.
`fabric-core-net-code-growth` audited every `internal/fabricengine` file against its core counterpart and found only about 1 to 1.5k behaviour-neutral deletions.
The engine's remaining 35.7k lines are git reads, snapshot readers, locks, guards, the executor and error wording, with about 8.1k comment lines.
The operator holds the growth wrong: a move into the core must shrink the engine by about what the core gains.

## Idea

Redesign the engine rather than cut duplicates: find which of its layers (snapshot readers, guards, executor) could shrink to a thin git adapter under the core's rules,
and size the result before any run, so a task states a reachable line target.
