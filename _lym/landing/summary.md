# planglyph: rename a member a snapshot plan creates

A `Rename` pair whose `Old` side names a member a dependency's snapshot plan creates failed the glyph resolve pass with blocking `rename-old-unresolved`.
The tree does not hold that member yet, so `renameDeclSource` found nothing to derive the new declaration from.
The plan gate now derives it from the snapshot plan's own `Create` declaration.

## What changes

- `planparser.AheadScope` gains `Declarations`, which maps the glyph each `Create` declaration's handle names to that declaration's head.
  `AheadCreates` fills it, and the new `AheadScope.Declaration(ref)` reads it, nil-safe like the scope's other readers.
- `planglyph` splits the Old-side lookup out of `renameDeclSource` into `renameOldSymbol`.
  When the plan's ahead scope holds a declaration for the Old ref, `renameOldSymbol` builds the symbol from it:
  the declaration head is the signature, the glyph comes from `planparser.ParseRef`, and the kind stays unset.
  Otherwise it returns the resolved answer's symbol, with the same findings as before.
- `renameDeclSource` then derives the new declaration as it did, taking the Old side's unit, for a type and a method alike.
- A member the snapshot plan creates with no declaration head stays unresolved.
  That covers a glyph `Create` target and a `Rename` `New` side.
  Its `rename-old-unresolved` detail now says to rename it once that dependency merges, except when the resolved answer is ambiguous, which keeps its own detail.
- `contracts/specs/loom-plan-checks-spec.md` and `contracts/stencils/loom/loom-fragment-plan-ahead.md` state which Old sides a card may rename and which wait for the merge.
  The `planglyph` and `planparser` package docs and the affected comments in `planparser/handle.go` name both sources of the old side.

## Design decisions

- The declaration comes from carrying the snapshot plans' declarations in `AheadScope`, not from only stating the gap in the docs.
  The docs still state the part that stays a gap.
- The ahead scope is checked before the resolved answer, so a declaration the snapshot plan gives wins over a tree result for the same ref.
- `renameOldSymbol` now holds the fail-closed status check, so the `status_enforcement_test.go` allowlist moves that entry from `renameDeclSource` to `renameOldSymbol`.
  `renameDeclSource` keeps an entry for its `glyph.Glyph.Unit` read, which is no resolve status.

## Tests

- `TestCanonicalizeHandles_RenameOldAheadCreated` covers a type and a method renamed from a snapshot plan's `Create` declarations, and the two no-head cases.
- `TestAheadCreates` covers `Declaration` for a declared member, an undeclared one and a nil scope.

Nothing is listed to check by hand.

## Merge danger

**Door:** two-way
**Blast radius:** plan-gate
