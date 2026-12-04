---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Did not pass the retained history to localWait for every holder and waiter: older runs mixed into the latest-20 median can lower a figure the last day's runs give and make this machine look less busy. A holder or waiter now takes the bounded figure and falls back to the retained runs only when the bounded one is 0; the docs say so."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed sentence is unqualified and false for a holder or waiter, whose figure can still come from older runs; the sentence in doc.go now names the weighed run's own figure."
---

## Changes

Commits: `ff9ecf8c7` (F1, F3, F4) and `7dca02c74` (F3, F4, from the self-check).

- F1: `runHistory.expected` takes the host's runs of the key, then the other host's, then each host's runs of the tier under every key.
  `hostFigure` is gone, replaced by the two loops.
  The `ChooseMachine` doc and `internal/gateslot/doc.go` state the order.
  In `TestChooseMachine`, `RunsStartedOverADayAgoCountAsNone` now expects the farm to take the 350 s figure,
  `FewerThanThreeOfTheKeyTakeEveryKeyOfTheTier` has the farm's runs under `batch`,
  and the row `TheOtherHostsRunsOfTheKeyComeBeforeAHostsOtherKeys` is new.
  The unverified fact was read: no other row's expectations move, and the package's tier0 run passed with 0 failures.
  Red check: with the any-key step moved back ahead of the other host's runs of the key,
  `RunsStartedOverADayAgoCountAsNone` failed (farm figure 7 s, want 350 s)
  and `TheOtherHostsRunsOfTheKeyComeBeforeAHostsOtherKeys` failed (picked local at 7 s, want farm at 100 s).
  The break was restored and `git diff` was empty.
- F2: rewrote the Cause section of `_lym/landing/summary.md` after reading the run records for the farm's runs of 2026-12-02 and 2026-12-04.
  The 331–356 s local figures are the review's and the earlier summary's; the weighings were not rebuilt again here.
  Also reworded the opening line, which the 08:43 farm runs contradicted, and brought the Change and Design decisions sections up to F1 and F3.
  The summary passes `lym loom validate-description`.
- F3: `localWait` gives a holder or waiter the last day's figure, or the retained runs' figure when the last day has none.
  No row covers it: the finding is no coverage gap.
- F4: reworded the bound's effect in `internal/gateslot/doc.go`.

Final gate: `lym gate test ./internal/gateslot`, tier0, 395 discovered, 394 passed, 0 failed, 1 skipped.

## Self-check

- fix-code-correctness 1, LOW (retained history lets old runs outvote recent ones for holders): fixed.
- fix-consistency 1, LOW (the doc.go bound sentence is unqualified): fixed.
- fix-affected-set: no findings.
- fix-proposal 1, MEDIUM (F3's justification is false when recent runs exist; same defect as fix-code-correctness 1): fixed.
- fix-proposal 2: no further findings on F1, F2, F4.

## Disputed

## Deferred

## Rulings
