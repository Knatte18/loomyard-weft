# Announce the fixer's commit, report send figures, rerun vet crashes

This fixes three faults of `lym gate test`.

Closes #557
Closes #564
Closes #565

## The cold fixer's commit is announced

A red `--gate card` call could commit on the calling agent's branch through a cold fixer without the agent having been told,
so the agent distrusted the fixer's reply in the output.
The verb's help and the weaver's batch prompt now say that the fixer may commit, with the subject `fix: <summary>`.
The prompt also says to keep those commits, and to commit a fix left in a file the card's uncommitted work had touched.
The fixer's subject itself is unchanged: it is documented rather than derived from the card's subject.

## `lym gate report` shows what a farm run sent

The figures stood only in the run records.
Each `tier_runs` row of a farm run now carries `transfer_seconds` and `sent_dependencies`.

- A recorded farm attempt with no verdict that sent something now gets a row too, marked `no_verdict`.
  The totals of the report's grouped rows are unchanged.
- An attempt that falls back to the local machine leaves no record, and a run recorded after its call was cancelled
  is not listed, so what those sent does not appear.
- `transfer_seconds` leaves out the send of a budget re-run.

## A `go vet` crash on a farm machine is no verdict

Such a crash failed the call although it says nothing of the code.
It is now handled like a compiler crash: the run is repeated once and the output names the machine.

The vet tool is recognized by a `cmd/vendor/golang.org/x/tools/go/analysis/` stack frame.
Only the Go distribution's vendored copy has that prefix,
so a test binary that faults in `go/types` under its own import of the analysis module still fails.

## To check

The vet crash is covered by a trace written in `TestToolchainCrash`.
Check that the trace of the crash in #565 holds a `cmd/vendor/golang.org/x/tools/go/analysis/` frame,
since a trace without one still fails the call.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
