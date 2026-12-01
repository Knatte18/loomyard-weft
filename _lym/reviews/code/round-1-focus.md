---
round: 1
focus:
  - "internal/shuttleengine/usagelimitwait.go, wait.go, run.go: does the wait hold the turn end without counting or re-sending it, cap at seven days after the limit was read, end at a stop or pause, and survive the run's deadline?"
  - "internal/shuttleengine/accountrelaunch.go, loadturn.go: do both false-switch sites (switchAccountAtLimit via retryAPIError, switchAtLoadLimit via the load hold) wait, and does a true switch keep today's relaunch?"
  - "internal/shuttleengine Runner.HoldAtUsageLimit and gatefixer/await.go, strand.go, spawn.go: is the switch asked once per turn end, the wait recorded, and the fixer's timeout extended by it before classifying the fixer dead?"
  - "Callers in sheddriver/tackler.go (marker check on re-entry), shedarbiter/call.go, dobbyengine/describe.go and tidy.go, beamcli/dobbydeps.go: is the recorded wait added to each deadline before every deadline check, as a duration within an interval beside paused time?"
  - "Recorded wait format and reads: is the record written where callers read it, with overlapping or repeated waits neither double-counted nor lost across re-entry?"
  - "claudeengine/accountswitch.go: does SwitchAccount answer false for a fixed row and keep the shuttleengine/claudeengine seam (PATTERN-shuttle-provider-seam), including where usageLimitFallback lives?"
  - "Tests against the acceptance criteria: a fake clock pins no count and no re-send before reset, one re-send after, the year-out reset capped at seven days, the load-turn case, the deadline passing during the wait, and a stop during it, in all five packages; apply the test-economy rules."
  - "Added-after-Discussion entries on account registration, status line, retired keys and takeover: does the diff make changes the answer key does not license for this part?"
---

Seed focus from the decision record's D9 and the diff of the seven commits over the merge base.
