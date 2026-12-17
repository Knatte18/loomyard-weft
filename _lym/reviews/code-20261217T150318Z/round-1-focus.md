---
round: 1
focus:
  - "internal/tenderengine/stopped.go stateWayOut and resume.go reviveSession: enumerate every session state and cause, and every report bucket (skipped, refused, not landed, paused, sent with no turn start), and settle for each whether it is rightly listed or left out of `stopped`, measured against the Goal's cases (a draft in the box, a session not stalled on an API error, an expired login, a question held back for the operator)."
  - "Way-out texts in skippedStop and sendStop: settle for each state or send error that reaches them whether the named step is true and actually gets the session going (including `lym creel post <strand>` reaching a session in that state, and `lym tender revive <slug>` after the named pane action)."
  - "internal/tendercli/stopped.go tellParent: settle whether orchcli.NotifyRunFromHalt reaches the run's parent the Goal names for every kind of pair and session revive covers, what its false return and its added subject text mean, and whether the not_told reason is accurate for each way it can return false."
  - "reviveAndTell and both callers (the revive verb in cli.go, ReviveStalled in deps.go): settle what happens to the report and the mails on a partial failure, on repeated revives of the same stop, and for every automatic caller of ReviveStalled."
  - "Guard and input boundary: settle whether the change leaves revive's guard as it was and types nothing new into any pane, including through the creel mail it now posts."
  - "Text agreement: compare the help text in cli.go, both doc.go files, docs/overview.md, contracts/orchrole/orch-role.md (notice list and the relay rule for operator-only ways out) and the research record lines with what the code does."
  - "Tests: settle whether stopped_integration_test.go and the new resume_test.go cases exercise the changed paths, including the wiring from a revive to the mail and the way-out branches."
---

Seeded from the decision record, which holds only a Goal section, and the two commits of the diff.
The entries name questions to settle, not verdicts.
