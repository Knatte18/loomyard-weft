# Add the groundwork profile, whose run ends as a dossier note

A study of whether something can and should be built now has its report stored on the board, and lands no code.
`research` stays the profile for a report that keeps its value after the decision, and is the choice when in doubt.

## What changes

- A new darn-only profile, `groundwork`, turns on a new `darn.dossier` config key and turns code review off.
- The darn writer of such a run writes its report to `_lym/landing/dossier.md` and commits nothing on the task branch.
  The rules on how to run a study moved to `darn-fragment-study.md`, which `research` runs get too.
- A new darn recipe row, `Dossier-File`, makes the run's entry a note of the new built-in type `dossier`,
  handle letter D, whose body is the whole report. `PR-Review` and `Finalize` are skipped for such a run.
  The row halts the run when the report is missing or blank, the task branch changes a path, or the board refuses.
- A dossier never runs: `lym batten run` refuses it, it takes no run status, and it cannot carry `recur`.
  Triage, the sweep and the board tidy leave it alone, so only the operator judges it.
- The orch gets a line when a run leaves a dossier, whatever `beam.land_notice` reads.
  `lym board entry-types` says what to do on a yes or a no.
- A `groundwork` writer may make its own bench pairs, as a `research` writer may.

## Design decisions

- With `darn.dossier` on, the red-first check and the writer's bug passage are off, even for an entry labelled `bug`:
  the run lands no fix.
- A dependency on a dossier holds until the dossier is off the board.
  Closing it done ends the wait only once a prune removes it.

## To check

- A dossier can still become a task in two writes.
  `checkDossierLabel` in `internal/boardengine/dossier.go` refuses one write that does it, label swap included,
  but a write that only relabels the note is accepted, and a later write can then make it a task.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, whose ratchet entry this change lowers,
  was not run. Run it with `go test ./cmd/lym -run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.
- No whole `groundwork` run was driven end to end.

## Merge danger

**Door:** one-way
**Blast radius:** board

A revert leaves behind any dossier already on the board, whose type the reverted code does not know,
and the new keys written into a hub's config.
