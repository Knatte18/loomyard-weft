---
round: 1
focus:
  - "internal/planparser/renumber.go numberListPattern and mentionNumberRe: `to`, `through`, `or` and `&` now join numbers. Which ordinary plan prose (a card number followed by one of these words and a count or other quantity) does the pattern now swallow, and what does a renumber rewrite or report there, and what does dependency-undeclared read there through UndeclaredDependencies?"
  - "The answer key asks that every number of a range or list reference and every card number in a table cell be rewritten or reported. Which written shapes of such a reference (serial comma with `and` or `or`, other range words or separators, repeated `card` word, table header spellings) end up neither rewritten nor listed in prose_mentions?"
  - "internal/planparser/tablecells.go tableCells and cellSpans: how do they read tables inside fenced code blocks, blockquotes or nested lists, rows with and without outer pipes, pipes inside inline code, adjacent tables, and lines that skip excludes?"
  - "internal/planparser/tablecells.go cellReferences and cardColumnRe/cardWordRe: for each kind of cell and header, does the rewrite or the report match what loom-plan-spec.md, the remove-card and insert-card help text and doc.go say, including the lone-number case and a `card N` reference beside another number in the same cell?"
  - "internal/planparser/renumber.go blankWrappedMentions: check which wraps are detected, what counts as a wrap across a blank line, list item or table row, and whether a reported line or blanked span can hide another reference that should have been rewritten."
  - "Frozen plan text: with batches begun, do word ranges, mixed lists, wrapped references and card column cells land in frozen_mentions correctly, with nothing frozen rewritten and nothing also listed in prose_mentions or rewritten_refs?"
  - "internal/planparser/renumber_test.go and cardorder_test.go: do the tests cover insert-card as well as remove-card for the new forms, and does each new branch (wrapped reference, table cell classes, frozen text) have a case that would fail without it?"
---
This is a seed, not a judgement: no finding has been confirmed. The entries point at the places where the diff (commit d0f1477d8) widens the reference pattern or adds a new table reader.
