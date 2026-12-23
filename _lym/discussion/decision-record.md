## Goal

```markdown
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - lone-number-in-non-card-column-silent (class scope, severity MEDIUM, open in rounds 1)
  - singular-card-to-count-read-as-range (class design, severity MEDIUM, open in rounds 1)
  - unlisted-joiner-half-rewrite (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
