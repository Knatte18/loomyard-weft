---
round: 2
focus:
  - "internal/creelcli/smoke_broker_test.go, the step that runs a tented loom step expecting exit 1 and the step that starts a second strand and then reads the listing: the test's lowered keep-warm cap of 5 seconds is also the join cap of a tented caller (internal/shuttleengines/access.go, and join in internal/shuttleengine/brokered.go). Do these steps depend on how fast a host runner starts, records its result or lists its strand, and if their waits changed, does each step still fail when the broker path it covers is broken and stay within the tier2 package time budget?"
  - "contracts/stencils/loom/loom-rubric-plan-review.md, the bullet on checking a config value: can a Plan-Review agent apply it on a hub whose repository is not lym's own, where the code validating a lym config key is not in the reviewed tree, and is every command or source the bullet names one the reviewer can actually read?"
  - "_lym/landing/summary.md, the `## Merge danger` section: does the stated blast radius cover everything the diff can break, the claude engine's keep-warm cap and the Plan-Review rubric alike?"
---

The first entry covers the only open item that gates convergence.
The other two settle smaller open points on the same diff.
