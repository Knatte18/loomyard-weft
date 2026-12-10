---
round: 1
ledger:
  - key: parent-push-fold-drops-seam-coverage
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: summary-dropped-scenario-list-incomplete
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: measurement-shows-no-tier1-cut
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: late-seen-pusher-fails-cleanup
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: seventh-single-seam-test-unaccounted
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pusher-row-one-minute-patience
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so no keys carry over from an earlier ledger.

The gating key is `parent-push-fold-drops-seam-coverage` (F1).
The fold of the parent push tests into `TestParentPush_FlowOverOneHub` removed the only real-git tests of several paths:

- `payOwedSteps`' hand-over retry
- `RecordLanding` over done, pruned and origin-lacking runs
- the lost-ledger re-record past Finalize
- the done-write failures
- the SettleRefused and dropped-run hand-overs
- the beam's dropped-landing refusal

runpusher's `TestDecideParentPush` and `TestRun` hold none of these, and no Loosened-Check trailer names the removal.
Its fix is marked design-wrong because the fixer has to choose between restoring the steps, pinning them at tier0, or recording a trailer, and the result needs fresh review.

The other open keys:

- `summary-dropped-scenario-list-incomplete` (F2): the change description's list of dropped scenarios is incomplete, and it wrongly credits `TestRun` with pinning the failed done write.
- `measurement-shows-no-tier1-cut` (F3): the measured tier1 time of internal/loomcli rose under a concurrent tier2 run. The parent must rule whether per-test drops are enough evidence. "run alone on this machine" needs rewording.
- `late-seen-pusher-fails-cleanup` (F4): `waitForFixtureProcessesToExit` can fail falsely for a pusher killed in the same scan as the deadline.
- `seventh-single-seam-test-unaccounted` (F5): the description folds six single-seam tests where the goal names seven.
- `pusher-row-one-minute-patience` (F6): the APusherAtOnce row waits a minute before it fails.
