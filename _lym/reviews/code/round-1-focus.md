---
round: 1
focus:
  - "Stop mark against the runner (internal/actionengine stop.go, runner.go, record.go): is the mark read right before the script and before every outcome write, and what happens to the script, both locks and the outcome when a stop lands between a check and the next step, or before the runner has claimed its run or recorded the script's process group?"
  - "`lym action stop` (internal/actioncli stop.go, cli.go, hub.go): does it refuse a recorded outcome, another machine's entry and a run's agent, write the mark before ending anything, end only the named action's runner and script, and on Windows end the named job?"
  - "Settling rows (internal/actionengine keeper.go, internal/dobbyengine actions.go): is every D5 row for a stop mark and for a `replaces_lym` success decided as stated, including which of outcome, liveness and mark wins and the order in which they are read?"
  - "`replaces_lym` (config key, internal/selfexec, internal/beamcli, the dobby loop): does the dobby compare its own process image with the installed binary at that moment, settle at once on a host that cannot re-exec or after a failed re-exec, count the 30 minutes from the recorded success, and report the needed restart?"
  - "Report delivery (internal/dobbyengine actionreports.go and state.go, internal/actionengine report.go): does each done, failed and forgotten-draft line, operator knock-off and hub event go out exactly once per episode across dobby ticks, restarts, re-execs and a failed send or settling write?"
  - "Report content (internal/relayengine, contracts/stencils): does each line carry what D8 names, does an `operator_release` script name only the operator's release, can script output reach a knock-off or a hub event, and do the stencils meet the wording criteria?"
  - "Wait reason (internal/hibernatecli, internal/hibernateengine): do both hibernate and a hub pause name the action only while its runner holds the land lock, and not when a `Land` row or a stale record is what stands?"
  - "Tests (actioncli flow, actionreports, keeper, hibernate watch, selfexec): does each acceptance criterion of D5, D8 and D10 have a test that would fail without the change, and do the changed existing assertions still check what they say?"
---

Seed pass: the entries follow the decision record's Delivers list (D4, D5, D8, D10 and the wait-reason constraint) and the files of the committed diff. No artifact finding has been judged.
