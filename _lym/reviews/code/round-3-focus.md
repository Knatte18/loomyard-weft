---
round: 3
focus:
  - "`beam.triage_batch_min` now caps a note's whole wait, its filing run's included. Check how PATTERN-config-layers' reinterpretation requirement is met for a value set in a board entry's `run_settings` on a note's chain (the note's own entry or its plain project's), as well as in the hub's and worktrees' `beam.yaml` files handled by `internal/dobbyengine/reinterpret.go#FlagTriageBatchCap` (`beam-triage-batch-cap`). Check that any flag names a way forward and is mailed once per hub, and that FlagTriageBatchCap's doc comment and `_lym/landing/summary.md` say what the code does. A ruling in the decision record's `## Rulings` section may settle this; check for one."
  - "`internal/beamcli/dobbytriage.go#filingRunInFlight` decides whether a note's filing run has stopped. Check which source it reads the run's lifecycle state from, against PATTERN-run-fsm (`internal/runfsm` over the inputs `pairteardown.ReadRun` reads), including a run paused by a pause intent alone, and the doc comments of `RunStatus` and `RunStatusState` in `internal/boardengine/runlock.go`. Check that landed, cancelled, halted and paused release a note and that starting, running and landing hold it, that a failed read has a defined outcome, and that the tests build their states through what the code reads. A ruling in the decision record's `## Rulings` section may settle this; check for one."
---

Both entries cover the two places where round 2's gating findings sit.
