---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed loop and backticked count are in place, but the expected count reads the stencil's own quotes of the word from the stencil body instead of hard-coding one for the rule line, so the test does not pin the stencil's prose."
---

## Changes

- F1, `internal/sheddriver/tackler_test.go`, `TestTacklerCall_SpawnPath`:
  each non-empty log path is checked for in the prompt, and the absent ones are counted.
  The prompt must hold `` `none` `` that many times plus the number of times the stencil body quotes it.
  Fixed differently from the proposal, which hard-coded that number as one.
  The reviewer's unverified fact, that the assertion fails when `pathOrNone` returns another word, holds:
  with it returning `absent`, the rows `a_stop_with_no_report_yet_renders_it_as_none` (holds 1, wants 2)
  and `a_stop_with_no_log_paths_still_gets_its_verdict` (holds 1, wants 5) failed.
  The check was run on both forms of the assertion, and `pathOrNone` is restored.

Committed as two commits, both naming F1: the first as proposed, the second after the self-check.
`lym gate test --guards ./internal/sheddriver` passed before each.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, the hard-coded count pins the stencil's prose: fix as proposed, by subtracting the stencil body's own count.

## Disputed

## Deferred

## Handed to the parent

## Rulings
