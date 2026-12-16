---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `internal/creelcli/smoke_broker_test.go`, the `brokerKeepWarmCap` comment, now records the measured figure and its load.
  I added a temporary log of step 2's wait for the broker-runner record, then removed it; the tree holds the comment change only.
  I ran `lym gate test --tier 2 ./internal/creelcli ./internal/reedengine` with `-v`: the new flow passed in 75.66 s, against 55.59 s alone, so the load was real.
  The runner record appeared 0.2 s after the call was typed, one `smokePollTick` poll, so 3 s leaves more than the review's 1 s margin.
  I did not raise `brokerKeepWarmCap`, so the package's run-alone time is unchanged.
- The commit comment says what was measured, the runner's registration, not the client's answer.
  I measured registration only; the client's answer time itself is not measured.
  Steps 2, 3 and 10 passed under that load, which is indirect evidence the answer arrived inside the cap.
- Commits: `creelcli: fix F1 — record the loaded time-to-answer ...` and a follow-up that rewords the comment to the measured quantity.
- No test was added or changed, so no red-check applies.
  The comment lint and `lym gate test --guards ./internal/creelcli` pass.

## Self-check

- fix-code-correctness, LOW: the 0.2 s figure is runner registration, not the answer naming the run; fixed, the comment now says registration.
- fix-code-consistency, LOW: a pinned measurement in a comment; the review's `fix` asked for exactly that record, so no change.
- fix-code-consistency, LOW: `_lym/landing/summary.md` was not checked; it is outside this write surface and the cap value did not change, so no change.
- fix-proposal, LOW: same proxy point as the correctness finding; fixed with the same rewording.
- fix-proposal, LOW: one loaded run is the review's own bar; no change.

## Disputed

None.

## Deferred

None.

## Rulings

None.
