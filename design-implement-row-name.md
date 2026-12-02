# Rename the implementer row Webster to Implement, showing the implementer beside it

`implement-row-name` · Note · bug, shed, loom, webster, weaver

## Operator decision (2026-12-02)

The implementer row gets one shared name that fits both implementers, rather than a name that changes with the implementer.

## Seen (2026-12-02)

`keep-landed-run-records` was implemented by Weaver, but the board and the run's overview showed its state as `Webster`.
Tapestry's implementer row is named `Webster` (`NameWebster` in `internal/loomshed/loomshed.go`),
while the row runs either Webster or Weaver (`internal/weaverengine/doc.go`).

## Idea

- Rename the row `Webster` to `Implement`, which says what happens, as `Plan-Write`, `Darn-Write` and `Finalize` do.
- The overview and the board show the implementer beside the row, such as `Implement · Weaver`.
- The rename is a task of its own: mechanical, by script, run alone with no other run in flight,
  since the row name sits in status files, recipe config, history and stencils.
