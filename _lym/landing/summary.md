# Rename the implementer row to Weave and show its implementer beside it

The tapestry and jacquard recipes' implementer row was named `Webster`, after one of the two implementers that can run it.
A run built by Weaver therefore showed `Webster` on the board and in the overview.
The row is now named `Weave`, the act both implementers do, and the run's active implementer is shown beside it.

## What changes

- The row constant is `loomshed.NameWeave` (`"Weave"`), and the recipe's row and its `Drift-Expect` edge use it.
  Drift's fix route (`lym loom goto --to Weave`), the interrupt policy, the drive wiring, the decision-record refusals and the implementer way-forward texts ("re-step the Weave row") follow.
- Timing reports place a history row named `Weave` under the implementer phase.
  A landed run recorded before the rename still names `Webster`, so `reportengine` keeps that name as `legacyImplementerRow` in the same phase.
- At the implementer row the board status reads `running · Weave · Weaver` or `running · Weave · Webster`.
  `boardengine.RunStatusShowing` composes it, and `RunStatusProducer` returns the producer field alone.
  So every decision that reads the producer, such as run holds, peers and plan-ahead, still sees `Weave`.
  The loom status seam reads the implementer through the advisory implementer seam, `weaverengine.ActiveOrSetting`, at the implementer row only.
- The batten overview draws a child at that row as `6.17 Weave · Weaver`.
  It reads the child pair's implementer through the same seam, now shared with the verify fixer's timeout as `pairImplementer`.
- `weaverengine.Implementer.Title` gives the shown name, `Webster` or `Weaver`.
- Specs, stencils, the overview doc, the board skill and both glossaries name the row `Weave`.
  `weaving` is marked taken by the row, and lym's glossary gains `Weave` and `implementer`.
  Mentions of Webster as an implementer are unchanged.

## Design decisions

- Row names are durable resume identities, and no migration table maps retired row names.
  A run parked at the old `Webster` row is restarted, not migrated, as earlier row renames did.
  No run stands at that row now.
- The implementer is a display field after the producer rather than part of the producer name.
  This keeps the row a single recipe row and leaves every producer comparison unchanged.
- The recipe config rename, `tapestry.yaml` to `jacquard.yaml` and loom's `discussion` block to motif, is left out.
  Moving keys across modules needs its own migration design.

## Merge danger

**Door:** one-way
**Blast radius:** loom
