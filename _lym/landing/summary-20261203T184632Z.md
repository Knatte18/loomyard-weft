# gatecli: state when the stays-local line prints, and test both ways

`lym gate test` prints `gate test: <run label> runs on this machine, not the farm: <reason>` before a tier run that a rule keeps off the farm, when the call asked for the farm.
The package doc said a call asks for the farm when `beam.gate_host` names it and the farm is on.
The code reads `beam.gate_host` only when the call gives no `--host` and runs in the hub's own worktree with both farm keys set (`internal/gatecli/run.go`, where `placeOn` is resolved).
So a call with `--host auto`, or one in a plain worktree, stays silent whatever `beam.gate_host` says.
This change brings the text in line with that, and tests both sides of the condition.
No production behaviour changes.

## What changes

- `internal/gatecli/doc.go`: the sentence on the line now says a call whose `--host` names the farm prints it,
  and so does a call with no `--host`, in the hub's own worktree with the farm on, whose `beam.gate_host` names the farm.
- `internal/gatecli/farmroute.go`: the `asksForFarm` comment says the same.
- `internal/gatecli/run.go`: the `placeOn` field comment says it is empty unless the call runs in the hub's own worktree with the farm on, not only while the farm is off.
- `internal/gatecli/farmroute_integration_linux_test.go`: `TestRunFarmFallsBackAndRerunsLocally` gains two rows.
  - `a --host farm call with the farm disabled says why`: with `gate.farm.enabled` false and `--host farm`, stderr holds `runs on this machine, not the farm: gate.farm.enabled is false`.
    The existing row reaches the line only through `beam.gate_host`; this one reaches it through `--host`.
  - `a tier kept off the farm under an auto host stays silent`: a tier whose `farm` key is false, under an `auto` host, runs locally and prints no `not the farm` line.

## Design decisions

- The text is narrowed to the code, not the code widened to the text.
  Printing the line for a `beam.gate_host` of `farm` while the farm keys are unset would mean reading the setting in calls that never consider the farm.
- The rows pin existing behaviour, so they pass on the code before this change too.
- A plain worktree's tier run has no `farmBar` reason of its own, so with a listener another call started it may reach the farm.
  That is not changed here and is filed for separate work.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
