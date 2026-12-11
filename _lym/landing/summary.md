# Batch cards naming unparsed code symbols safely; keep stop error ends

Two defects stopped a run at its first batch on a plan whose cards name code symbols the plan's language cannot parse.
An example is `<project dir>#<Type>.<Member>(<parameter list>)` under the `none` language, which has no glyph alphabet and so passes the plan's glyph check unparsed.

## Estimating such a card failed the whole batching

`planparser.RefFile` read any ref it could not parse as a glyph as a path.
A symbol with a dot in its last segment looked like a file, so the estimator opened it.
A long parameter list then failed the open with `file name too long`, and `Batch` returned the error for the whole plan.

`RefFile` now reports no file for a glyph-shaped ref the plan's language cannot parse.
The new `planparser.UnparsedGlyph` makes that call, so the ref-shape decision stays in `planparser`.
The estimator therefore weighs such a ref as no file read, and the dag batcher's file affinity ignores it.

## A card could be batched ahead of a card it depends on

The dag batcher's dependency graph compares refs by glyph structure.
A ref it cannot parse matched only an identical string,
so a card using `src/Core#Casing.Configure(double)` showed no edge to an earlier card targeting `src/Core#Casing`.
The batcher then moved the later card up into the first batch, ahead of the card whose result it needs.

The graph now draws an edge between a card that names such a ref and every other card, earlier or later.
Overlap with an unreadable ref cannot be ruled out, so the batcher keeps plan order around that card.
It still groups it with its neighbours when budget allows.
A plan whose refs all parse batches as before.
`UnmetDependency` shares the graph, so a begun batch is checked by the same rule.

## The stop text cut off the underlying error

The weaver clipped a stop cause to its first 600 bytes, and a wrapped error carries its OS error at the end, so the error was lost.
`clipBytes` now keeps the first and last halves of its budget and drops the middle.

## Design decisions

- The fix skips an unparsed symbol in the estimate rather than refusing the card.
  The plan check already accepts these refs under a language with no glyph alphabet,
  so refusing at batch time would stop runs the plan gate passed.
- The batcher does not guess overlap from the text before `#`.
  Under a language with no glyph alphabet, that text has no defined meaning.
  Keeping plan order is the only grouping that is sure to be safe.
- A dependency the cards' refs do not show at all, with no ref the two cards share, stays invisible to the batcher.
  The plan format has no declared-dependency field to check against.

## Tests

- `TestRefFile` gains rows for a symbol and a path under `none`.
- `TestDAGBatchifier_KeepsDependenciesInOrder` gains rows where the later card, and where an earlier card, names an unparsed symbol.
- `TestPeakContext` estimates a card whose symbol exceeds the file-name limit, over a real directory.
- The weaver's failed-stop row asserts the end of an overlong error survives the clip.

## Merge danger

**Door:** two-way
**Blast radius:** batcher
