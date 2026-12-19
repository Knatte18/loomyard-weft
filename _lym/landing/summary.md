# Run testtiming -redundancy under a memory cap on any machine

`go run ./cmd/testtiming -redundancy` builds a coverage binary per package and runs each test alone.
Each test binary already ran under a 2 GiB memory cap, but the measurement's own process ran under no cap at all, and neither did the go builds and the timing `go test` run it starts.
A runaway parent therefore grew until the machine's swap filled, instead of being killed.

## What changes

- A `-redundancy` run now starts itself again, with the same arguments, under `proc.RunMemoryCapped` at 8 GiB (`redundancyRunMemory`).
  The restarted process carries `LYM_TESTTIMING_REDUNDANCY_CAPPED=1` and measures in place.
  It holds the machine-wide redundancy lock and writes the report, so one measurement at a time still runs on a machine.
- The cap is a systemd user scope with no swap where the host's user manager can cap one.
  Elsewhere, a headless farm host included, it is a limit on each process's data segment.
  These are the same means the per-test cap uses, so both caps hold on any machine that runs the measurement.
- When the capped run is killed, as at its cap, the outer process reports it and exits 1, and no report is written.
  A failing capped run's exit code is reported the same way.
- The package doc of `cmd/testtiming` describes the cap.

## Design decisions

- The cap covers the measurement's whole process tree: the parent, the module's go builds and the one timing `go test` run.
  It is sized at 8 GiB for that reason, the size an agent pane's cap has for the same kind of work.
  Each test run alone stays in its own capped scope, outside this one, so it does not count against it.
- Restarting the program under `proc.RunMemoryCapped` reuses the cap the test binaries already run under, with its fallbacks.
  Moving the running process into a scope would need a user bus, which a headless host lacks.
- `TestCappedRedundancyCommand` is a new top-level test.
  No test of the package covered how the mode starts, and it pins the restart's arguments, mark and streams, and that the capped run does not restart again.

## Check by hand

The peak RSS of a loomcli redundancy run was not measured, either before or after this change.
Measure both on a quiet machine, before at `dea5cc256` and after on this change:

```
/usr/bin/time -v go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/loomcli
```

Read "Maximum resident set size". After the change, the capped run's scope stays under 8 GiB, and a run that would exceed the cap is killed and reported.

## Merge danger

**Door:** two-way
**Blast radius:** testtiming
