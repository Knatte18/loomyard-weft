# Plan gate: a Rename whose Old side a snapshot plan creates fails the glyph resolve pass

`plan-ahead-rename-old-side` · Note · bug, loom

Depends on: [`plan-ahead-plan-inputs`](design-plan-ahead-plan-inputs.md)

## Seen

Code-Review round 1 of `plan-ahead-plan-inputs` raised F4 (MEDIUM).
A Rename pair whose Old side names a member a dependency's snapshot plan creates still fails the glyph resolve pass with blocking `rename-old-unresolved`.
`CanonicalizeHandles` derives the new declaration from the Old side's found answer before the ahead exclusion runs.
That run's decision record covers only a Create target, a Rename pair's New side and a created file, so the Old side stayed out of its closed scope.

## Idea

When `plan.Ahead.Creates(oldRef)` holds, `renameDeclSource` derives the new declaration from the snapshot plan's own Create declaration for that member instead of from quarry.
That needs the snapshot plans' declarations carried in `planparser.AheadScope`.
Failing that, state the gap in `contracts/specs/loom-plan-checks-spec.md` and `contracts/stencils/loom/loom-fragment-plan-ahead.md`:
a card renames such a symbol only after the dependency merges.
