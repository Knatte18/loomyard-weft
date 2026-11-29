# validate-plan: name slow stages on stderr and bound the gate-slot wait

`lym loom validate-plan` could run for minutes on a loaded machine and print nothing,
so a slow run looked the same as a hung one.

- A run that lasts past three seconds now names on stderr the check it is in, with the elapsed time,
  as `validate-plan: <elapsed>: <stage>`.
  Later stages are named as they start, and a stage still running is named again every 15 seconds.
  The wait for a gate slot and the `go list` subprocess are named as such. Stdout still carries only the envelope.
- The caller-uncovered type load now waits at most one minute for a gate slot, where the wait had no bound.
  Past that, caller-uncovered and delete-before-reference are answered by the import-path scan,
  as they already are when the load fails.

Closes #305

## Design decisions

- The slow run in the issue was not reproduced or timed.
  The unbounded slot wait is bounded because gate test runs can hold every slot for many minutes.
  The `go list` load keeps its three-minute bound, and nothing is cached.
- The bound applies to every `planglyph.NewSlottedIndex` caller that has a slot pool,
  so the hub plan gates of loom, webster and weaver change too.
  Those pass a nil progress callback and print no stage lines.
- The scan is the weaker answer, so on a busy machine a plan gate can now give it where it used to wait for typed results.
- Stages travel through `planindex.Progress`, a nil-safe callback,
  which keeps `loomshed` and `planglyph` free of any knowledge of stderr or timing.
- `stageReporter` writes nothing when stderr and stdout are the same writer, as under `clihelp.Execute`.
- Its ticker is listed as an unbounded wait in `PATTERN-daemon-wakeups`.
  The new timer test sleeps on a `testing/synctest` fake clock and is listed in `allowedLongSleepers`.

## Check by hand

- The slot-wait bound changes every hub plan gate, not only `validate-plan`
  (`internal/loomcli/wiring.go`, `internal/webstercli/wiring.go`).
  Confirm that falling back to the scan after one minute is acceptable for each.
- Production wiring of the stage reporter (`wireLightweight` in `internal/loomcli/wiring.go`):
  a test asserts that the reporter is set with its production durations, but none runs the built binary.
  Run `lym loom validate-plan` so that it lasts past three seconds, and confirm the stage lines appear on stderr.
- Timer behaviour of the stage reporter (`internal/loomcli/validateprogress.go`):
  confirm that `TestStageReporter_NamesARunningStageOnItsTimersUntilTheRunEnds` covers the first line after the quiet period,
  the repeat, and silence after the run ends.

## Merge danger

**Door:** two-way
**Blast radius:** plan-gates
