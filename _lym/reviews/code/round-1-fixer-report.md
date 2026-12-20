---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The test removes the shortname record from fabriclayout.BoltDir, not BoardDir: FixedStrandName reads it from BoltDir (internal/orchroute/walk.go:77), and BoardDir is another directory (internal/fabriclayout/hubpaths.go:52-61)."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed line says the ratchet test was not run. The `lym gate test --guards ./internal/orchroute` call of this round ran it and it passed, so the summary says it passes."
---

# Changes

- F1: `TestAsker` (`internal/orchroute/asker_integration_test.go`) now asserts, after its table, that `FixedStrandName` over a hub with no shortname record fails with both `no usable shortname record` and `lym fabric shortname`.
  The stubbed row in `TestStart_Refusals` stays.
  Red check: with the `!found` refusal disabled in `walk.go`, `TestAsker` failed in tier1 on the agent-name error in place of the missing-record one.
  With the line restored it passed.
  Commit `f1d14701b`.
- F2: added the design bullet on `FixedStrandName` against `StrandOf` to `_lym/landing/summary.md`.
- F3: added to `## Tests` of the summary that the ratchet test passes, and a line on the new `TestAsker` assertion.
  `lym loom validate-description` passes.
- Self-check finding: the test file's header names the refusal too.
  Commit `4b3b9ccfb`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, test file header stale: fixed.
- fix-proposal, LOW, test file header incomplete: fixed, the same change as the finding above.

## Disputed

## Deferred

## Handed to the parent

## Rulings
