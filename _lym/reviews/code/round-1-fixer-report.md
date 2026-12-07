---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The table holds the top-level tests that took at least 1 s in either call, not every test, since the rest add rows with no time to split. A test with no subtests reads none instead of counting its whole time as setup, since the subtraction cannot separate it."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## What changed

- **F2** (`_lym/landing/summary.md`, `## Measurements`): added a per-test table of total time and time outside subtests.
  After is a new tier1 call of the whole package at `90b723859`; it passed in 39.9 s, starting at load 14.7.
  Base is the saved `-v` output of call 4.
  The Design decisions claim about the cost of a hub copy now gives the measured 0.09 to 0.62 s.
  The existing calls' after side is now named `dd3b091c1`, since F5 added a commit past it.
- **F4** (same section): deleted the clause on the slowest test bounding the package's time.
- **F5** (`internal/loomcli/parentpush_integration_test.go`, commit `90b723859`):
  the fixture swaps the done write only once `makeBoardOriginRefusePushes` has run.
  The review left open whether later steps need the swap: the hook is never removed, so they keep it.
  The summary's `## What changes` says the same.
  Red check: with `parentseams.go` passing `parentPath` to `BoardDoneWrite`, `TestParentPush_PlainRunsOnThePrime` ran at tier1 and failed,
  with `done = false; want ... the done write` in its earlier scenarios.
  The break is restored.
- **F6** (`## Merge danger`): blast radius is `hub`.

`lym loom validate-description` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, "added flows" names the wrong set for 0.09 to 0.62 s: fixed, now "split flows".
- fix-consistency, LOW, `TestResumeVerb` base cell clamped to 0.00: fixed, shows -0.03 with a note on rounding.
- fix-proposal, LOW, "added flows": fixed, same change.
- fix-affected-set, LOW, "added flows": fixed, same change.

## Disputed

## Deferred

## Rulings
