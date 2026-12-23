# Renumber ranged, listed and table-cell card references in plans

`lym loom remove-card` and `insert-card` rewrote only part of some card references and reported nothing.
Removing card 3 turned `cards 4 to 8` into `cards 3 to 8`,
and left the tail of `cards 1, 4 to 9, 12, 13` as it was.
Card numbers in table cells were never read.
`validate-plan` passed with the wrong numbers.

The cause is the pattern that finds a card reference.
It knew commas, `and` and dashes, so a reference ended at the word `to`.

Closes #518
Closes #531

## What changes

- **Word ranges and mixed lists are rewritten whole.**
  A reference now also runs on over `to`, `through`, `or` and `&`.
  A range the inserted or removed card falls inside is still kept and reported, in words as with a dash.
- **Card columns of a table are rewritten.**
  Under a header `Card` or `Cards`, a cell that holds only numbers is a reference.
- **What cannot be rewritten safely is reported under `prose_mentions`.**
  New there are a reference that wraps across a line break and a table cell whose changed number may or may not name a card.
  Such a cell holds a number beside other text in a card column, a number under another header that says card,
  or a list of numbers under any other header.

The verbs' help, the plan spec, the plan checks spec and the `loomcli` package doc say the same.

## Design decisions

- `dependency-undeclared` finds references with the same pattern, so it now reads `cards 1 to 3` as naming card 2 and card 3 too.
  A pending card whose Intent names earlier cards that way must list each of them under `After:`.
- A wrapped reference is reported, not rewritten,
  since a number opening the next line can be the marker of an ordered list.
- A lone number under a header that does not say card is neither rewritten nor reported:
  it is most often a count, and nothing in the table tells the two apart.
- A `Cards` column that holds counts is rewritten as if it named cards.
  Each such change is listed under `rewritten_refs`.
- The table reading is a new file, `internal/planparser/tablecells.go`.
- The tests are one new row in `TestPlanRewrites` and one in `TestUndeclaredDependencies`.

## Merge danger

**Door:** two-way
**Blast radius:** planparser
