---
round: 2
ledger:
    - key: parent-push-fold-drops-seam-coverage
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: summary-dropped-scenario-list-incomplete
      rounds:
        - 1
      status: resolved
    - key: measurement-shows-no-tier1-cut
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: late-seen-pusher-fails-cleanup
      rounds:
        - 1
      status: resolved
    - key: seventh-single-seam-test-unaccounted
      rounds:
        - 1
      status: resolved
    - key: pusher-row-one-minute-patience
      rounds:
        - 1
      status: resolved
---
`parent-push-fold-drops-seam-coverage` is still open at BLOCKING and still gates the loop.
In round 2 five steps were restored to `TestParentPush_FlowOverOneHub`:

- the hand-over retry
- the lost ledger re-recorded past Finalize
- RecordLanding over done, pruned and origin-lacking runs
- the two done-write failures

Five scenarios are still untested, and no Loosened-Check trailer covers them:

- a dropped landing under a newer one, refused until rebased (`droppedRefusal` through `payOwedSteps`' `!alone` branch and `pushParent`)
- a removed pair whose dropped landing is not recorded again
- a dropped run owned elsewhere, reset and handed over (`dropLanding`)
- the SettleRefused hand-over of a run taken over on origin alone
- the beam's dropped-landing refusal with its `lym fabric push` step

The fix stays design-wrong. The fixer must choose between restoring the steps and recording a trailer, and either result needs fresh review.

`measurement-shows-no-tier1-cut` is now a consistency finding. Arbiter ruling arbiter-r1-713d11 settled the decision. The summary still has to:

- retake the after figures at the final commit
- name that final commit
- reword "run alone on this machine"
- drop the lines saying the after figures predate the restored steps

The fix is mechanical, because the ruling already sets its result.

Resolved in round 2:

- the incomplete dropped-scenario list and the TestRun credit (F2 of round 1)
- the late-seen pusher patience renewal (F4)
- the six-versus-seven single-seam account (F5)
- the APusherAtOnce row's patience (F6)
