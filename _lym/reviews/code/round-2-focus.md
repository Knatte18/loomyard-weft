---
round: 2
focus:
  - "Settle whether a run agent's `lym gate test` call that runs a tmux tier and names no package, made without `--wait` and with a strand name set, is refused under the go scoper. Look at `cappedCall` and `frontDecision` in internal/gatecli/detachfront.go, `launchRunner`, which strips the strand name from the runner's environment, and `tmuxTierRefusal` in internal/gatecli/run.go, which reads `runAgent`."
  - "Settle whether `runplan.ParseVerifyRun` (internal/runplan/verifyparse.go) gives `VerifyFailure.Tail` the opening lines of a failure the report shows whole, and whether `gateslot.ReportedFailures` (internal/gateslot/runlog.go) leaves the hidden-lines marker out of `ReportedFailure.Lines`."
  - "Settle whether `TestReadTRXResults` in internal/gatecli/trx_test.go fails when the TRX reader (internal/gatecli/trx.go) keeps the wrong number of lines of a failure longer than `failureKeptLines`, or reports a wrong `dropped` count."
  - "Settle whether the change description's `## Merge danger` door matches the diff, which makes a call's `--filter` replace a tier's configured `filter` setting instead of being ANDed with it."
---
