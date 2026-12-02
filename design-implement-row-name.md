# Rename the implementer row Webster to Weave, showing the implementer beside it

`implement-row-name` · Task · bug, shed, loom, webster, weaver · running · Code-Burler-Review

## Operator decisions (2026-12-02)

- The implementer row gets one shared name that fits both implementers, rather than a name that changes with the implementer.
- The name is `Weave`, from `docs/reference/weaving-glossary.md`: the act both Webster and Weaver do.
  It sits close to `Weaver`, and the operator took it anyway, since the implementer shown beside it tells them apart.

## Seen (2026-12-02)

`keep-landed-run-records` was implemented by Weaver, but the board and the run's overview showed its state as `Webster`.
Tapestry's implementer row is named `Webster` (`NameWebster` in `internal/loomshed/loomshed.go`),
while the row runs either Webster or Weaver (`internal/weaverengine/doc.go`).

## Idea

- Rename the row `Webster` to `Weave`.
- The overview and the board show the implementer beside the row: `Weave · Weaver` or `Weave · Webster`.
- `docs/reference/weaving-glossary.md` marks `weaving` taken by the row, and lym's glossary gains the row's term.
- The rename is a task of its own: mechanical, by script, run alone with no other run in flight,
  since the row name sits in status files, recipe config, history and stencils.
