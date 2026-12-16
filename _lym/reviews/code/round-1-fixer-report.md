---
dispositions:
  - id: F3
    disposition: fixed-differently
    reason: "The proposed change (add the probe's time to waited) was made. It also subtracts the probe's time from remaining, since the unchanged check waited+remaining > longest would otherwise count the probe twice and over-refuse. The Gate.Wait doc comment states the rule, and a new row pins it."
  - id: F4
    disposition: fixed-differently
    reason: "The bullet was added, but it says a taker that waits for the lock waits out the host wait first, since TryHoldRemoteRefs takes no such wait, and that the refusal applies only when the host does not answer the probe."
  - id: F5
    disposition: fixed
---

## Changes

- F3, `internal/hostwait/hostwait.go`: `Gate.Wait` reads the clock before and after an unanswered probe and adds the difference to `waited` and subtracts it from `remaining`.
  A wait that ended during the probe re-reads the record and returns.
  The doc comment says an unanswered probe's time counts as waited and so against the limit.
  `_lym/landing/summary.md` now says the refusal comes after one probe of at most 20 seconds; `lym loom validate-description` reports ok.
  That file is untracked, so no commit holds it.
  Commits `6903879ee` and `175fa8ebc`.
- F3, `internal/hostwait/hostwait_test.go`: a `probeTakes` field and the row `TheTimeOfAnUnansweredProbeCountsAsWaited` in `TestGate_AProbeTheHostAnswersEndsTheWaitForTheWholeMachine`.
  Red-checked: with the `waited += probeTook` line removed, the gate (`--tier 0`, filtered to that test) ran it and failed it on the new row; restored, and `git diff` was empty.
- F4, `pattern/PATTERN-gitrepo-client-boundary.md`: a bullet under "Remote-refs lock" after the pause-gate bullet, commits `0a1622c5f` and `0dc1d0f3a`.
- F5, `internal/gitexec/hostgate_integration_test.go:50`: the failure message names `RemoteHostForTest`, commit `b899f3de4`.

The `decision`-class findings F1 and F2 went to the parent and are left out.

## Self-check

- fix-code-correctness, LOW, probe time counted twice in the limit check: fixed.
- fix-code-correctness, LOW, no test for the probe-time accounting: fixed with the new row.
- fix-code-consistency, LOW, `Gate.Wait` doc comment stale: fixed.
- fix-code-consistency, LOW, no test for the probe-time accounting: fixed with the new row, duplicate of the above.
- fix-proposal, LOW, F4 bullet overstates `TryHoldRemoteRefs`: fixed.
- fix-proposal, LOW, F4 bullet omits that a call runs when the host answers: fixed.
- fix-proposal, LOW, extra `Now` reads and a backwards clock in F3: disputed, not reported as a dispute because it needs no change: the gate passes with the extra reads, and a backwards step only lowers `waited` in a clock production never gives.

## Disputed

None.

## Deferred

None.

## Rulings

None.
