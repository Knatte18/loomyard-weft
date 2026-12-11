---
round: 2
focus:
  - "internal/loomcli/prepush.go skipsCheck and prePushCheckOf: after the Friction-Reflect row was dropped, a finished loom run's status is Finalize with state done (internal/shedengine/run.go, done-status handling). Settle whether the pre-push owner and ended-entry check still runs for a finished run, and whether the skip for Finalize applies only while Finalize has not finished. Check that the unit table in internal/loomcli/prepush_test.go covers both the running and the done state at Finalize."
---

Focus targets the fix to the gating finding of round 1.
