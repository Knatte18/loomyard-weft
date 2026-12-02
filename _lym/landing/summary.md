# Rename the implementer row Webster to Weave, showing the implementer

The tapestry and jacquard row that implements the approved plan was named `Webster`, although it runs either Webster or Weaver.
While Weaver ran the row, the run status shown by the board viewer and the run overview named `Webster`.

The row is now `Weave`, the act both implementers do, and the implementer shows beside it: `Weave · Weaver` or `Weave · Webster`.

## What changes

- `loomshed.NameWebster` becomes `NameWeave` with the value `Weave`.
  Every use follows: the interrupt-policy table, the recipes, `loomrecipe`, `loomcli`, `websterengine`, `driftengine`, `reportengine`, tests and fixtures.
- The overview draws the child's row with its implementer, as `6.17 Weave · Weaver`, while the child stands at the implementer row.
  The stage number still resolves from the row alone.
- The board status at that row reads `running · Weave · Weaver`.
  `boardengine.RunStatusShowing` composes it; `RunStatusProducer` and `IsRunStatus` read the producer from the second field and leave the detail out.
  The board viewer's `isRunStatus` in `board.html` accepts two or more fields to match.
- `weaverengine.Implementer.Title` names the implementer for display.
  Both the status writer and the overview take it from the run's active implementer, and fall back to the setting's implementer, logged, when the active one is unreadable.
- `reportengine` maps both `Weave` and the legacy `Webster` row name to the same phase, so the history of runs recorded before the rename still reads.
- Contracts, specs, stencils, overview docs, the board skill and the sandbox suite use the new row name.
  `docs/reference/weaving-glossary.md` marks `weaving` taken by the row, and `internal/heddleengine/glossary.md` gains `Weave` and `implementer`.

## Design decisions

- One shared name for the row rather than a name that follows the implementer.
  `Weave` sits close to `Weaver`; the implementer shown beside it tells them apart.
- The shown implementer is display only.
  Nothing parses it, so a status with a detail is still one run status with the same producer.
- The recipe contract `contracts/recipes/jacquard-recipe.yaml` and the `loomrecipe` row fixtures take the new row name.

## Check by hand

- `isRunStatus` in `internal/boardengine/board.html` now accepts any status with two or more fields, while `IsRunStatus` in Go reads the first two and ignores the rest.
  A hand-set status with three parts that the Go side would take as a run status is treated the same way, but the viewer is not tested against it.
- Only history is read under the old name.
  A run's status file whose `current_producer` is `Webster`, and its board entry whose status reads `<state> · Webster`,
  are not mapped to `Weave`, and the diff holds no migration for either.

## Merge danger

**Door:** one-way
**Blast radius:** loomshed
