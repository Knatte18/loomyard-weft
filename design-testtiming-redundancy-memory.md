# Bound testtiming -redundancy memory and run it capped, one at a time

`testtiming-redundancy-memory` · Task · bug, tools, gate

## Problem

On 2026-12-19 at 18:34-18:37, `testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/loomcli` grew from 1.3 GB to 6.8 GB on Neve.
Up to five redundancy runs ran at once on Neve for the test-cut tasks.
The user slice hit its 16 GB swap cap, load rose to 134 and the desktop froze; the operator had to reboot.

Cause, from the code:

- `cmd/testtiming/redundancy.go` passes every package of the module as `coverpkg`.
- `internal/testcover/runner.go` `RunAlone` keeps the full parsed profile, zero-count blocks included, in `run.Profile`.
- `measurePackage` in `redundancy.go` holds one such result per test of the package,
  so memory grows with tests × blocks of the whole module.
- The memory limit bounds only the child test binary, never the `testtiming` parent.
- `withGateSlot` in `cmd/testtiming/resources.go` takes a local slot, so the run stays on this machine and any number run side by side.

## Scope

1. Per test run, keep only the covered positions of the measured package's blocks and drop the full profile at once,
   so memory grows with the package's own blocks, not the module's.
2. Run the redundancy measurement in a memory-capped scope, as the child test already is,
   so a runaway is killed inside its own cap instead of pushing the user slice into swap.
3. Allow at most one redundancy measurement at a time on a machine; a second waits for the first.

Measure the peak RSS of a loomcli redundancy run before and after, and state both in the change description.
4. The bounds hold on whichever machine runs the measurement, a farm host such as Septim included:
   a farm lease that runs it applies the same per-run cap and the same one-at-a-time rule there,
   so a farm with many slots cannot spawn as many of them side by side.
