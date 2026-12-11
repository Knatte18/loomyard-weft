# Batch cards naming unparsed code symbols safely; keep stop error ends

Two defects stopped a run at its first batch on a plan whose cards name code symbols the plan's language cannot parse.
An example is `<project dir>#<Type>.<Member>(<parameter list>)` under the `none` language,
which has no glyph alphabet and so lets such a ref through the plan's glyph check unparsed.

Closes #439
Closes #440

## Estimating such a card failed the whole batching

`planparser.RefFile` read any ref it could not parse as a glyph as a path.
A symbol with a dot in its last segment looked like a file, so the estimator opened it.
A long parameter list then failed the open with `file name too long`, and `Batch` returned the error for the whole plan.

A glyph-shaped ref the plan's language cannot parse now names no unit, so no file, directory or test seed comes from it.
The new `planparser.UnparsedGlyph` makes that call, backed by a new `unparsed-glyph` entry in the ref-kind ledger,
so the ref-shape decision stays in `planparser`.
The estimator therefore weighs such a ref as no file read and, as a target, adds no package context for it.
The dag batcher's file and directory affinity ignore it.
`RefCovers` alone still compares it by its spelling, through the new `comparedScope`,
so a card that deletes or renames it, or a directory it is spelled under, still starts a new batch.

## A card could be batched ahead of a card it depends on

The dag batcher's dependency graph compares refs by glyph structure.
A ref it cannot parse matched only an identical string,
so a card using `src/Core#Casing.Configure(double)` showed no edge to an earlier card targeting `src/Core#Casing`.
The batcher then moved the later card up into the first batch, ahead of the card whose result it needs.

`buildCardGraph` now draws an edge between a card that names such a ref and every other card, earlier or later.
Overlap with an unreadable ref cannot be ruled out, so the batcher keeps plan order around that card.
It still groups it with its neighbours when budget allows.
A plan whose refs all parse batches as before.
`UnmetDependency` builds the same graph, so a begun batch is checked by the same rule.

## The stop text cut off the underlying error

The weaver cut an overlong stop cause after 600 bytes, and a wrapped error carries its OS error at the end, so the error was lost.
`clipBytes` now keeps the first and last halves of its budget, on rune boundaries, and puts the ellipsis in the middle.

## Design decisions

- The fix skips an unparsed symbol in the estimate rather than refusing the card.
  The plan check already accepts these refs under a language with no glyph alphabet,
  so refusing at batch time would stop runs that passed the plan check.
- The batcher does not guess overlap from the text before `#`.
  Under a language with no glyph alphabet, that text has no defined meaning.
  Keeping plan order is the only grouping that is sure to be safe.
- A dependency the cards' refs do not show at all, with no ref the two cards share and no unparsed ref, stays invisible to the batcher.
  The plan format has no declared-dependency field to check against, so a check that rejects undeclared dependencies is left as follow-up work.

## Tests

- `TestRefFile` gains rows for a symbol and a path under `none`.
- `TestRefCovers` gains rows for an unparsed symbol covered by the same ref and by a directory it is spelled under.
- `TestDAGBatchifier_KeepsDependenciesInOrder` gains rows where the later card, and where an earlier card, names an unparsed symbol.
- `TestPeakContext` estimates a card whose symbol exceeds the file-name limit, over a real directory.
- The weaver's failed-stop row asserts the end of an overlong error survives the clip.

## To check by hand

- The new edge at `internal/batcher/dag.go:217` orders only cards that name an unparsed glyph ref.
  Whether card 7 of the plan in issue #440 named such a ref is not established, since that plan was not available.
  If its dependency on cards 2 to 6 showed in no ref, this change would not have kept it out of the first batch;
  confirm that against the original plan, or treat #440 as fixed only for dependencies an unparsed ref signals.

## Merge danger

**Door:** two-way
**Blast radius:** planparser

`refUnit` feeds `RefFile` and `RefScope`, which test seeding, nested-module lookup and the `loomshed` doc checks also call,
so the ref change reaches past the batcher.
The `clipBytes` change touches every overlong stop cause the weaver records.
