# Renumber word ranges, mixed lists and card columns in plan text

`lym loom insert-card` and `lym loom remove-card` moved only part of the card numbers in plan text.
A range written `cards 4 to 8` had its first number rewritten and its second left stale,
a long list mixed with ranges lost its tail, and table cell numbers with no `card` word before them were not read.
None of this was reported, and `validate-plan` passed on the wrong numbers.

Closes #518
Closes #531

## What changes

- Ranges written with `to`, `through` or `thru`, and lists joined by commas, `and`, `or`, `and/or`, `&` or `/`,
  are read whole, and their moved numbers are rewritten unless one of the cases below applies.
- In a table column headed `Card` or `Cards`, a cell that holds only numbers is rewritten.
  Quoted tables and tables inside a list item are read too.
- The following references and cells are left as they are, and their lines are listed under `prose_mentions`.
  The rest of such a line is still rewritten, so only the part left alone holds old numbers.
  - a reference that names the removed card;
  - a range the inserted or removed card falls inside;
  - a reference that wraps across a line break;
  - a reference in a Card Index line's intent, except on the line `insert-card` adds;
  - a reference with a range word after the singular `card`;
  - a reference carried on by a joiner that is not read: `..`, `…`, `+`, `until`, `till`, `up to`, `then` or `plus`;
  - a table cell whose changed number may or may not name a card.
- `dependency-undeclared` reads the same wider forms, so `cards 2 to 4` names cards 2, 3 and 4,
  and `through`, `thru`, `/`, `&` and `and/or` join numbers too.
  A plan that passed this check before can now be refused.

## Design decisions

- A range word after the singular `card` opens no range, because a count may follow it, as in `card 5 to 3 files`.
- The renumber reports instead of rewriting where a number may not name a card.
  This covers numbers alone under any header other than `Card` or `Cards`, so counts in such columns add lines to check.
- Everything in a `Card` or `Cards` column that is only numbers is taken as card numbers, even if the author meant counts.
  Each such rewrite is listed under `rewritten_refs`.
- `then`, `plus` and `until` also occur in ordinary prose.
  The cost is an extra reported line, never a changed number.

## To check by hand

- A lone card number in a column not headed as a card column (`cellReferences`, `internal/planparser/tablecells.go`):
  a cell of numbers alone is now reported,
  but a number beside other text under a header without the word "card", such as `after 5` under `Depends on`,
  is neither rewritten nor reported.
- A count after a singular `card N to` read as a range
  (`singularWordRangeRe`, `internal/planparser/renumber.go`, and `mentionedCardSpans`, `cardorder.go`):
  tests cover both the renumber and `dependency-undeclared`.
  What is left to judge is that a real range written `card 2 to 4` now names card 2 alone to that check.
- A half rewrite through an unlisted joiner (`numberListPattern` and `unjoinedTailRe`, `internal/planparser/renumber.go`):
  a joiner in neither pattern, such as `->`, still leaves the second number stale with no report.

## Merge danger

**Door:** two-way
**Blast radius:** planparser
