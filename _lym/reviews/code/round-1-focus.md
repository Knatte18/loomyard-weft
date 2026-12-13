---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/command.go, KeepWarmFloorStamp and keepWarmFloor: can anything besides the linker (config key, flag, environment value) lower the floor, does the stamp string name the variable the linker actually sets, and is panicking on a bad stamp in line with the repository's rules? Check every reader of the 60-second floor now goes through keepWarmFloor."
  - "Floor lowered for one process but not another: in internal/creelcli/smoke_broker_test.go, does every process that validates or resolves claude.keep_warm_cap run the stamped lym binary? Include the test binary itself (hub.setConfig, any in-process config validation or in-pane broker helper) and any path that resolves a lym from somewhere else."
  - "internal/creelcli/smoke_broker_test.go: with a 5-second cap and brokerCallWindow = 3 caps + 30s, do the assertions still prove what the test claims (a call that outlasts the keep-warm cap and is rerun)? Does any other timing, comment or claim in the file still assume 60 seconds, and does the change meet the record's aim of fitting the tier's package budget? Weigh the now-compiled stamped build's cost against that budget, and check the commit message's claims."
  - "Plan-review half of the record: does the new bullet in contracts/stencils/loom/loom-rubric-plan-review.md make a plan reviewer check a card's config values against the key's own limits? Settle its wording against the stencil and wording criteria and its neighbouring bullets, including whether the named fix (a test seam such as a linker-stamped floor) is accurate, and whether any other rubric or plan-writing stencil needs the same rule."
  - "Consistency of the floor's description: command.go comments, claudeengine/doc.go, template.yaml's keep_warm_cap comment and pattern/PATTERN-daemon-wakeups.md. Check the new PATTERN paragraph's placement relative to the Rule and 'Held by review alone' lines, its wording, and whether it counts as a PATTERN change the answer key declares or allows."
---

The diff is small: one linker seam in the claude engine, its use in one smoke test, one plan-review rubric bullet, and doc and PATTERN text.
The record is the imported issue with empty Scope and Decisions sections, so its "What to do" list is the answer key for scope.
