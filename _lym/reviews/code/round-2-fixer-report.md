---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Built the board half (option a) with three differences. The hook is a FlagEntries field on configreg.Reinterpretation, run by applyReinterpretations behind the change's marker, not a separate step in hubreconcile/walk.go. Only open notes and plain projects are judged, since a note's triage never reads a task's or a beam's entry values. Run profile blocks, which the fix did not name, are flagged too by a new profiles-triage-batch-cap reinterpretation."
  - id: F2
    disposition: fixed-differently
    reason: "Read the state through runfsm (option a), with two differences. It uses pairteardown.NewRunListing over the board entries already read, and runfsm.Judge, rather than ReadRun and Derive per filer. A run whose records read NoRun stays in flight instead of being released, since a machine that lacks the batten record of a run another machine drives reads NoRun while the run is still driving."
---

# Round 2 fixer report

## What changed

- **F1** (`beam: fix F1`, two commits).
  `dobbyengine.FlagTriageBatchCapEntries` flags each open note and plain project whose `run_settings` set `beam.triage_batch_min` below 240.
  Each line names a `lym board upsert` command that carries the entry's whole `run_settings`, since an upsert replaces the field.
  `dobbyengine.FlagProfileTriageBatchCap` flags the same value in a run profile block.
  The sentence saying the board's `run_settings` are not read is gone from `FlagTriageBatchCap`'s doc comment.
  The package docs of `configreg` and `hubreconcile` and `_lym/landing/summary.md` name the new judgement.
- **F1, unverified fact.** The review left open whether the walk already had a marker-gated hook that reads the board.
  `applyReinterpretations` in `internal/hubreconcile/reinterpret.go` passed a `Rewrite` only the base file and the worktrees, so the field was added.
- **F2** (`triage: fix F2`, two commits).
  `beamcli.filingRunsInFlight` reads each filing run once through the run records; landed, cancelled, halted and paused release its notes.
  A run that does not read releases them and is logged once per episode.
  `boardengine.RunStatusState` is removed and `RunStatus`'s doc comment reads as before this change.
- **F2, unverified fact.** The cost of a run read was not measured.
  `runReader.read` in `internal/pairteardown/runread.go` was read whole: it pulls nothing from origin itself,
  but the bodies of the git reads it calls were not read.
- **Gate failure from the earlier round** (`boardcli: fix F3`).
  `internal/boardcli/cli.go` stood one line past its file-length ratchet entry, from commit `46f792a04`.
  The commit's subject wrongly cites `F3`, which is no finding of this round; it is a ratchet fix only.

## Red checks

Each test was run through the gate with its code broken, failed as stated, and was restored.

- `TestFlagTriageBatchCapEntries`: with the entry-kind filter disabled, the done note, the beam and the task were flagged too.
- `TestApplyReinterpretations_AppliesEachChangeOnceBehindItsMarker`, row `TheBoardsEntriesAreFlaggedBesideAnAbsentFile`:
  with the entry lines dropped, it got no lines.
- `TestLookup_BeamCarriesThePullRequestModesReinterpretationAfterThePerTaskOne`: with `FlagEntries` unregistered, it failed on the missing hook.
- `TestHubIntakeDeps_ReadsTheBoard` (tier 1): with `Running` as the only released state, the running, halted and paused rows flipped.
  With `NoRun` released, the remote-run row read not in flight.
- `TestFlagProfileTriageBatchCap`: with the value filter disabled, the block at 240 was flagged too.
- `TestLookup_ProfilesMovesTheJacquardBlocksLast`: with the new reinterpretation unregistered, its ID list failed.

## Self-check

- fix-code-consistency, MEDIUM (run profiles hold a short value unflagged): fixed as proposed.
- fix-code-consistency, LOW (commit subject cites `F3`): deferred, as a commit is not reworded here; recorded under What changed.
- fix-code-correctness, MEDIUM (`NoRun` releases a run driven elsewhere): fixed differently.
  `NoRun` now holds the notes, with no separate reading of the child record, since a halted or paused child already derives `Halted` or `Paused`.
- fix-proposal, MEDIUM (the same `NoRun` release): fixed differently, as above.

## Disputed

None.

## Deferred

None of the review's findings.

## Rulings

None.
