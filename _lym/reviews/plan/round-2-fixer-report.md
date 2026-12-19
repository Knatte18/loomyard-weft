---
dispositions:
  - id: F13
    disposition: fixed
---

## Changes

All changes are in `_lym/plan/15-planparser-findings-table.md`.

**F13, as proposed.** The premise holds: `validate_test.go` asserts `Reparse().Part` and the `Detail` text of several refusals, and the card's row rule kept neither.
The card now keeps the reparse subtest and requires each firing row to assert the `Detail` text its deleted case asserted.

The unverified point of the `fix` key, that each kept assertion still fails once its code is broken, stays unverified:
this round changes plan text only, so no test exists to red-check.

Additions beyond the proposal, for other assertions of the same deleted tests:

- the `Ref` assertions;
- the `Detail` assertions of `card-field-empty`, `resign-not-member`, `pattern-entry-line-cap` and `path-missing`'s absent path;
- the silent side of `ValidateFormat` on `plan-unapproved`;
- an exception to "get no row" for a case whose `Detail` text no other row asserts;
- a subtest for the root-filename canonicalization case, and `writePlanFiles` in `Uses:`.

## Self-check

- fix-consistency, LOW, the "own row" sentence did not cover cases that also differ in input: fixed.
- fix-claims: no findings.
- fix-proposal, LOW, the `pattern-entry-line-cap` values are not literals: fixed.
- fix-affected-set, LOW, the parsed `LICENSE#` and `Makefile#` targets had no destination: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
