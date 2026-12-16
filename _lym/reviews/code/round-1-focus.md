---
round: 1
focus:
  - "internal/creelcli/smoke_broker_test.go, smoke_broker_hostruns_test.go, smoke_broker_gitshim_test.go, smoke_helpers_test.go: since the settled patch, do the three tented flows (caller reaches reed only through the broker, merge steps on the host, git through the shim) still each run and assert their path, now as steps of one flow over one hub, one tenter approval and one daemon?"
  - "internal/creelcli keep-warm cap handling (open carry-over short-keepwarm-cap-unmeasured-margin): is the shortened cap or test seam still backed by a measured margin, and does any fixed wait remain in the changed tests?"
  - "internal/creelcli/goclient_test.go, hookread_test.go, slackbridge_test.go, tenting_test.go: after folding narrow tests into broad ones, does each folded test still check what its name says, with no assertion dropped or loosened?"
  - "Changes outside internal/creelcli in the amendment diff (beamcli, dobbyengine, pairteardown, battencli, pattern/*.md, cmd/lym/filelength_test.go): are they this task's own work or parent changes brought by a merge, and if they are the task's own, do they fit the decision record's scope?"
  - "Commit messages and any departures from the decision record's Change and Acceptance sections, including that no package_budget_exempt entry exists for internal/creelcli."
---

Seed focus for an amendment round: review only what changed since the settle record, with the creelcli smoke restructure as the core and the open carry-over finding as a named check.
