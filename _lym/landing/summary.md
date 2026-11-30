# loom: plan against the snapshots of dependencies that have not landed

A run that plans ahead of unlanded dependencies has their snapshots, but its Plan rows did not use them.
A card editing a symbol a dependency had not built yet failed the plan checks,
with `path-missing` or in the glyph resolve pass.

While `_lym/loom/plan-ahead.json` exists and is not marked `merged: true`:

- Plan-Write's prompt names each snapshot directory as design context, never scope.
  It tells the writer to cite a dependency's created symbol by its plain glyph or path, never by the dependency's `plan:` handle.
  The paragraph is the new stencil `loom-fragment-plan-ahead`.
- The Plan-Review rubric keeps this run's decision record as the answer key, with the snapshots as context only.
- The plan checks read what a snapshot plan creates as present, in `path-missing` and in the glyph resolve pass.
  A `Rename` of a snapshot-created member is the exception, listed below.
  This applies to the whole-plan check and to the part check.

Once the record is marked merged, the prompt names no snapshot and every ref is checked against the tree.

## Design decisions

- The exemption covers only what a snapshot plan creates: `Create` targets and `Rename` `New` sides,
  plus the files they name and the unit of each created Go member.
  What a snapshot plan only edits or uses is still checked against the tree.
- `planparser` holds it as `Plan.Ahead`, an `AheadScope` built by `AheadCreates`, which `Plan.Reparse` keeps.
  `loomshed` sets it before each check and clears it when there is nothing to read,
  so a scope from an earlier check does not carry over.
- `PlanContext.SkipAheadSnapshots` checks a plan against the tree alone while the record is still unmerged.
  No caller in this change sets it; it is there for a later re-alignment step.
- A snapshot with no plan files adds nothing.
  An unreadable record or snapshot, or a snapshot plan that does not parse, is an error that names the way forward.
- `PlanTable` takes the snapshot directories as a new argument.

## To check by hand

- A `Rename` whose `Old` side is a member that only a snapshot plan creates, and whose `New` side is a `plan:` handle,
  still fails with blocking `rename-old-unresolved`.
  `renameDeclSource` in `internal/planglyph/handle.go` needs the `Old` side to resolve against the tree,
  and it runs before the snapshot exemption applies.
  `contracts/specs/loom-plan-checks-spec.md` and `contracts/stencils/loom/loom-fragment-plan-ahead.md`
  state no such exception, so a plan written as they describe can be refused.
  This is left unfixed here.

## Merge danger

**Door:** two-way
**Blast radius:** loom
