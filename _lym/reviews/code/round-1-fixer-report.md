---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1: `TestAlphabetCodes_CoverEveryTableAlphabet` now reports each unset function field of an entry,
  and an empty `rejectedBodyWay` when `namesRejectedBodies` is false.
  It also reports an empty `displayName`, the field F3 adds.
  Red-checked: with Python's `resignWay` removed, the test ran and failed with "leaves resignWay unset".
  The code was restored and `git diff` was empty.
- F2: the blast radius in `_lym/landing/summary.md` is now `gate`, and `lym loom validate-description` accepted it.
- F3: `alphabetCode` has a `displayName` field, set to "Go", "C#" and "Python", which `createHandleGlyph` prints.

F1 and F3 are one commit. `lym gate test ./internal/planglyph` passed at tier0 before it.

## Self-check

- fix-consistency, LOW, the summary's test bullet did not mention partial entries: fixed.
- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
