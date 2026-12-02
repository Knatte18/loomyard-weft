# Plan checks: rename a member a dependency's unlanded plan creates

A plan written ahead of an unlanded dependency can name what that dependency's plan creates as present.
A `Rename` pair whose `Old` side was such a member still failed the resolve pass with blocking `rename-old-unresolved`:
`renameDeclSource` derived the new declaration only from quarry's found answer for the `Old` side, and the tree does not hold that member yet.

## What changes

- `planparser.AheadScope` gains `Declarations`, which maps the glyph each snapshot `Create` declaration's handle names to its declaration head.
  `AheadCreates` fills it, and `AheadScope.Declaration` looks one up, safe on a nil scope.
- In `planglyph`, the new `renameOldSymbol` finds the `Old` side's declaration.
  When the ahead scope holds a `Create` declaration for it, the head becomes the symbol's signature under the `Old` glyph's own unit and owner;
  otherwise quarry's answer is used as before.
  The rest of `renameDeclSource` is unchanged, so Go types, methods and C# members all derive the same way.
- An `Old` side the dependency creates with no declaration head, such as a glyph `Create` target or a `Rename` `New` side, stays `rename-old-unresolved`.
  Its finding now says the dependency's snapshot plan creates it and to rename it once that dependency merges.
  `contracts/specs/loom-plan-checks-spec.md` and `contracts/stencils/loom/loom-fragment-plan-ahead.md` state that gap.

## Design decisions

- The snapshot's declaration wins over quarry whenever the ahead scope holds one, matching the resolve pass, which already keeps every ref the ahead scope creates out of the status check.
- The derived symbol carries no kind.
  A `Create` head declares exactly one symbol, so the var, const and C# field paths, which exist to cut a multi-name spec down to one name, are not needed.

## Tests

- `TestCanonicalizeHandles_RenameOldAheadCreated` renames a type and a method that a dependency plan's `Create` declarations create, and checks that both handles are rewritten to the `Old` side's unit.
  A subtest checks the finding for a member created with no declaration head.
  On the merge base the main case fails with two `rename-old-unresolved` findings.
- `TestAheadCreates` covers `Declarations` and `Declaration`, including a nil scope.

## Merge danger

**Door:** two-way
**Blast radius:** planglyph
