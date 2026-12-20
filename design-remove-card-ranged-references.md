# loom remove-card leaves ranged and mixed-list card references wrong

`remove-card-ranged-references` · Task · bug, loom, parsers · draft

Depends on: [`stale-branch-baseline-halt`](design-stale-branch-baseline-halt.md), [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`landing-batch-keeps-place`](design-landing-batch-keeps-place.md)

Imported from [issue #518](https://github.com/Knatte18/loomyard/issues/518).

## What happened

`lym loom remove-card` renumbers only part of a ranged or list card reference in plan prose.
From the friction note:

> `remove-card` rewrites only the first number of a range written `cards N to M`, or of a long comma list mixed with a range.
> Removing card 3 turned `cards 4 to 8` into `cards 3 to 8` (correct is 3 to 7), turned `cards 21 to 23` into `cards 20 to 23`, and left the tail of `cards 1, 4 to 9, 12, 13, 18, 20, 25 and 26` unrewritten.
> It reported no `prose_mentions` for any of them, and `validate-plan` passes with the wrong numbers, so they were found only by grepping every card reference afterwards.

## Why it is abnormal

The verb leaves the plan pointing at the wrong cards, reports nothing, and no validator catches it.

## What to do

Rewrite every number of a range or list reference, or report any reference the verb cannot rewrite in `prose_mentions`.
Cover `cards N to M` and comma lists mixed with ranges in the verb's tests.

Provenance: test-cut-board-creel-slack/burler-plan-r1.md
