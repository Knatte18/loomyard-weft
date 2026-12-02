---
round: 1
focus:
  - "internal/gatecli/tierrun.go `finishTierRun`: does every path that writes a tier run's record, local, farm, first run and rerun, reach the `GuardKills` copy? Check that `stops` holds only that run's kills, so the rerun's record does not repeat the first run's."
  - "internal/gatecli/farmattempt.go and internal/farmserve/runner.go: do the wire-to-record and record-to-wire conversions carry every `GuardKill` field both ways, including `HeldMB` and `SlicePressure`? Check that a farm of an older build, sending none of the new fields, still yields a usable record, and that `SlicePressureOnly` still reads the moved field."
  - "internal/gaterun/memoryguard.go `killTree`: is `HeldMB` (`kill.tree.held >> 20`) the same figure the log line and `logger.Warn` report? Check `Dir` and `Filter` against the values the printed line uses."
  - "internal/gateslot/runlog.go and internal/farmwire/runmessages.go: does the `guard_kills` JSON schema stay readable by older records and binaries? Check the `omitempty` choices (`held_mb`, `binary` and `pid` always present, the rest omitted when empty) against the doc comments, and the Merge danger door and blast radius the change description calls against this format change."
  - "Test changes (memoryguard_test.go, tierrun_test.go, stops_test.go, pairing_test.go, runner_integration_linux_test.go): does any existing assertion loosen, and does any new test duplicate coverage or compute its expected value the way the code does? Is the new behaviour, a kill landing in the record, covered by one broad test rather than several narrow ones?"
  - "internal/gatecli/doc.go: does the new prose match what the record carries, and does a repository doc that the diff should have updated for the new record field go unchanged?"
---

Seed focus only; the decision record holds only the board entry under `## Goal`, so the scope check is against that entry's Idea.
