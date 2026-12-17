---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed comment was not used word for word: its single line runs past the comment line limit and a break at its comma fails the comment lint, so it is two sentences with the same content."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed second line runs past the comment line limit and a break before since fails the comment lint, so the reason is a sentence of its own."
---

## Changes

- F1: added the bullet on the cleanup verb's injected temp sweep under `## Design decisions` in `_lym/landing/summary.md`.
  `lym loom validate-description` passed after the last edit of the description.
- F2: renamed the hub test in `internal/tendercli/cli_test.go` to `TestPauseResumeAndRevive_WriteLiftRefuseAndTellOverTheHub`,
  and updated the change description's mention (commit cacf835a2).
  No assertion changed, so no red-check applies.
- F3: rewrote the doc comment of `sweepUserTemp` in `internal/cleanupcli/segments.go` on its own terms (commit aa88543fb).
- F4: the header of `internal/cleanupcli/cleanup_integration_test.go` now names the stand-in temp sweep (commit bf9ef2a09).
- Self-check: added the error contract to the `sweepUserTemp` comment (commit e229b2a40).

`lym gate test --guards` passed for the changed packages, `lym gate test --tier 1` passed 72 of 72 on
`internal/tendercli` and `internal/cleanupcli`, and `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW (`sweepUserTemp` comment dropped the meaning of its error): fixed.

## Disputed

## Deferred

## Rulings
