---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The blanked copy is made inside tableCells, and the list marker is blanked on a header row only: blanking it on every row shifts the columns of a pipeless table whose body row opens with a `-` cell, so a count is rewritten as a card number."
  - id: F5
    disposition: fixed-differently
    reason: "The underscores are replaced after the `card N` references are removed from the cell, not before: replacing first would remove `_card 5_` as a reference that the rewrite itself never sees, leaving it unreported. changesNumberIn and bareNumberRe get the same result otherwise."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Round 1 fixer report

Commits: `e4f49b489` (all findings, one group since they share files) and `32d4ad941` (self-check fixes).

## Changes

- F1: the number list joins over `, &`, `/`, `and/or` and `thru`.
  A joiner outside the list (`..`, `+`, `until`, `till`, `up to`, `then`, `plus`) followed by a changed number keeps the reference and reports it, also when the tail wraps.
- F2: a range word after singular `card` keeps the reference and reports it, and `dependency-undeclared` reads only the numbers before it.
- F3: a cell of numbers alone under any header is reported when a number changes.
- F4 (differently): quoted tables, list-item tables and quoted wrapped references are read.
- F5 (differently): a number in underscore emphasis is reported.
- F6: only `Card` or `Cards` heads a card column.
- F7: a Card Index intent holding a changed reference is reported, except on the line `insert-card` adds.
- F8: the `ProseMention` doc comment covers possible references.
- Docs: the plan spec, the checks spec, both verbs' help and the change description match the above.
  `lym loom validate-description` passes.

## Tests and red check

`lym gate test --guards ./internal/planparser ./internal/loomcli` passed on each committed tree.

With the fixed code broken, run through `lym gate test --tier tier0 ./internal/planparser`:

- `TestPlanRewrites/remove_rewrites_word_ranges,_mixed_lists_and_card_columns` failed.
  Its report showed `cards 15/16`, `cards 4, 5, & 6`, `cards 4..8` and `card 5 to 4` rewritten in part.
  The quoted and list-item tables, the quoted wrap, `_5_`, `5, 6` and the lone `5` were missing from it.
- `TestPlanRewrites/insert_in_the_middle` and `/remove_in_the_middle` failed on the missing Card Index mention.
- `TestUndeclaredDependencies/a_count_after_a_singular_card_is_no_range` failed with `[1 2 3]`, want `[1]`.
- After the self-check, with the list marker blanked on every row, the `remove_rewrites_word_ranges` row failed on the pipeless `- | 5` table.

F6 has no test: it narrows a header pattern, and no case of it broke a rewrite that a row guarded.

## Self-check

- fix-code-correctness, LOW, dash cell of a pipeless table shifts columns: fixed with own change (list marker blanked on header rows only).
- fix-code-correctness, LOW (outside its lens), garbled plan spec sentence: fixed.
- fix-code-correctness, LOW (outside its lens), description claims list-marker wraps are read: fixed.
- fix-code-consistency, LOW, `RenumberResult` and `rewriteCardMentions` comments stale: fixed.
- fix-code-consistency, LOW, garbled plan spec sentence: fixed (merged with the correctness one).
- fix-code-consistency, LOW, `thru` missing from the help texts and description: fixed.
- fix-code-consistency, LOW, checks spec lacks the singular rule: fixed.
- fix-proposal, LOW, `then`, `plus` and `until` also match ordinary prose: disputed, every fix worse.
  Dropping or narrowing them brings back a silent half rewrite of `cards 4 then 5`, while the cost of keeping them is one more line to check by hand (`unjoinedTailRe`, `internal/planparser/renumber.go`).
- fix-proposal, LOW, stale `RenumberResult` comment: fixed (merged).
- fix-proposal, LOW, garbled spec and help wording: fixed (merged).

## Disputed

None of the review's findings.

## Deferred

Nothing.

## Handed to the parent

Nothing.

## Rulings

None reached this round.
