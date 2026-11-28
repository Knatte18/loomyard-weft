# Raddle files parts under jacquard; glossary and docs name jacquard

A part that raddle files from a Sketch always carries its decision record.
The recipe that builds from a stored record is jacquard, so a part that names tapestry left whether Discussion runs again up to a flag.
This change makes jacquard the part recipe raddle names.

## What changes

- `internal/raddleparser`'s part recipe vocabulary is `RecipeJacquard` and `RecipeDarn`; `RecipeTapestry` is gone from it.
  The tapestry *shape* keeps its name.
- A part naming any other recipe, `tapestry` included, is a `recipe-invalid` finding.
  Its detail says a part filed from a Sketch is filed with its decision record, names jacquard as the recipe that builds from it,
  and gives the way forward: set the recipe to jacquard or darn, then run `lym loom raddle-propose` again.
- The loom raddle context lists the profiles that hold a block for jacquard and for darn.
- Filing already copies each part's recipe onto its board entry, beside its stored record and the discussed flag.
  The tests now pin that a filed jacquard part carries recipe jacquard.
- The raddle agent stencil, `contracts/specs/raddle-proposal-spec.md` and the raddle review rubric say jacquard where they named the part recipe tapestry.
- `internal/heddleengine/glossary.md` gains the jacquard term.
  `docs/reference/weaving-glossary.md` marks jacquard as taken and says tapestry is motif followed by jacquard.
  `docs/overview.md` lists jacquard among the recipes loom serves and batten seeds, and says what a jacquard child is for.

## Design decisions

- Filing re-runs the proposal check, so a proposal approved before this change with a tapestry part is sent back at filing.
  It has to be rewritten to jacquard and approved again; nothing is filed under tapestry.
- The refusal detail spells out "jacquard" and "darn" from the vocabulary constants rather than a separate message for tapestry,
  so every invalid recipe gets the same way forward.
- The overview's sentence on which board recipes batten's child bootstrap accepts no longer lists the set as tapestry and darn alone.
  It names the condition, a recipe the task worktree's `lym loom start` bootstraps, with examples.
- No nickname line and no `heddle.json` is written here.

## Tests

- `TestCheck` gains rows: a tapestry part is `recipe-invalid`, and a darn part with a darn profile passes.
  The fixture's parts now name jacquard, so the valid row covers jacquard.
- `TestCheck_DetailNamesTheWayForward` pins the tapestry refusal's detail.
- `TestRaddleFile` asserts each filed part carries recipe jacquard.
- The board's `FileRaddle` test files jacquard parts and asserts the entry's recipe beside its discussed flag and record.

## Merge danger

**Door:** two-way
**Blast radius:** raddle
