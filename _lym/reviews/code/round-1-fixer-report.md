---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The premise holds. The proposed one-line replacement is over the 120-character comment line limit, so the same content is written as three shorter lines."
---

## Changes

- F1 (fixed differently), commit 5c310f367: the package doc in `internal/burlerengine/doc.go` now names all three spellings of a plan card: the file's stem, the stem without its number's leading zeros, and the stem without its number.
  The 4-character minimum is stated per spelling, as `namedByAmendment` applies it.

No code or test changed, so there was nothing to red-check.
`lym gate test --guards ./internal/burlerengine` and `lym loom lint-comments` passed.

## Self-check

No fork reported a finding: fix-code-correctness, fix-code-consistency and fix-proposal all returned "no findings".

## Disputed

## Deferred

## Handed to the parent

## Rulings
