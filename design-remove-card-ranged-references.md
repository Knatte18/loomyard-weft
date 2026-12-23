# loom remove-card leaves ranged, listed and table-cell card numbers wrong

`remove-card-ranged-references` · Task · bug, loom, parsers · running · Code-Burler-Review

Depends on: [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md)

`lym loom remove-card` renumbers only part of the card references in plan prose, reports nothing, and `validate-plan` passes with the wrong numbers.

## Seen (issues #518, #531)

> `remove-card` rewrites only the first number of a range written `cards N to M`, or of a long comma list mixed with a range.
> Removing card 3 turned `cards 4 to 8` into `cards 3 to 8` (correct is 3 to 7), turned `cards 21 to 23` into `cards 20 to 23`, and left the tail of `cards 1, 4 to 9, 12, 13, 18, 20, 25 and 26` unrewritten.
> It reported no `prose_mentions` for any of them, and `validate-plan` passes with the wrong numbers, so they were found only by grepping every card reference afterwards.

It also leaves card numbers in table cells untouched.

## What to do

Rewrite every number of a range or list reference, and card numbers in table cells,
or report any reference the verb cannot rewrite in `prose_mentions`.
Cover `cards N to M`, comma lists mixed with ranges, and table cells in the verb's tests.

Provenance: test-cut-board-creel-slack/burler-plan-r1.md, test-cut-cli-misc/burler-plan-r1.md
