---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1** — `_lym/landing/summary.md`, `## Merge danger`: `**Door:** two-way` is now `**Door:** one-way`.
  `lym loom validate-description` passes.
  The file is under `_lym`, so it is left uncommitted for the loop.
- **F5** — same file and section: `**Blast radius:** plan` is now `**Blast radius:** loom`.
  Grouped with F1, since both change the same file.
  The `## Checks` bullet for `dependency-undeclared` now says an earlier pending card, matching F2.
- **F2** — commit `e7d997b70`.
  `undeclaredDependencyFindings` (`internal/loomshed/plancontext.go`) builds a set of the numbers in `cards` and skips an earlier card outside it.
  `ValidatePlan` passes only pending cards, so done cards drop out there; `ValidateReworkPlan` and `checkPartPlan` pass `plan.Cards` and keep today's behaviour.
  The `dependency-undeclared` entry in `contracts/specs/loom-plan-checks-spec.md` now says an earlier pending card.
  New row `DependencyOnDoneCardPasses` in `TestValidatePlan_CardChecks`.
  The review's unverified fact holds: `done: true` saves a state whose only batch is done and holds `01-first-card`, so card 2 stays pending.
  Red-checked: with the skip disabled, the row failed in tier0.
- **F3** — commit `221dd561f`.
  `mentionedCardSpans` (`internal/planparser/cardorder.go`) runs `cardIDTokens`, `maskCardIDs` and `cardMentionRe` over the whole text once.
  New row `a list wrapped across lines names each card in it` in `TestUndeclaredDependencies`, with Intent `Builds on cards 1 and\n3.` wanting `[1 3]`.
  Red-checked: with newlines replaced by NUL before masking, so no reference crosses a line, the row failed in tier0.
- **F4** — commit `b3b366c90`.
  `contracts/specs/loom-plan-spec.md` gains the sentence after the After-rewrite line: an entry naming the card `remove-card` drops stays as written, and `after-card-unknown` refuses it until the entry is dropped.
  Read first: `movedSlugs` (`renumber.go`) leaves the removed card out of `moves`, so `rewriteCardIDs` leaves its id alone.

Gate: `lym gate test ./internal/planparser ./internal/loomshed`, tier0, 1598 passed, 0 failed, 12 skipped, after every change.
`lym loom lint-comments --base 33ee5cfb9` passes.

## Self-check

- fix-code-correctness, LOW: reading the Intent whole lets a range dash or comma opening the next line extend a card reference, so a bullet like `- 5 files` after `card 3` reads as a range — fixed differently (merged with the fix-proposal finding below).
  Commit `dacde532e`: the range separator in `cardMentionRe` (`internal/planparser/renumber.go`) takes `[ \t]*` before the dash, so a dash opening the next line extends no reference, while `cards 2–` wrapped before `4` still reads as a range.
  The bare-comma half is left as is: `cards 1, 2,` wrapped before `3` is a list a plan writer wraps, and a line ending in `card N,` followed by a line opening with a number is far rarer than a bullet.
  The renumber verbs read references one line at a time, so the change does not alter them.
  New row `a list bullet on the next line extends no reference` (Intent `Builds on card 1\n- 3 rows change.` wanting `[1]`); red-checked: with `\s*` restored before the dash, the row failed in tier0.
- fix-proposal, LOW: the same finding as above, on the F3 proposal — fixed differently, as above.
- fix-code-consistency, LOW: `_lym/landing/summary.md` `## Tests` bullets were stale after the new rows — fixed.
  The `TestUndeclaredDependencies` bullet now names wrapped references and the next-line bullet, and the `TestValidatePlan_CardChecks` bullet names a failing and two passing rows, one for a declared card and one for a done card.
  `lym loom validate-description` passes.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
