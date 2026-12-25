# End agent sessions whose start was cut off before it finished

A session opens before its task is sent.
When the process starting an agent was killed in between, such as a stopped `lym board intake start`,
the session stood live and idle, no record named it, and nothing reported it.
The shared start now marks such a run, and only the callers under "Who ends the session" end it.
Other users of the same start, such as the orch and the run driver, do not.

## Detection

- A start now holds `start.lock` in the run directory, and the run record reads `startPending`, until the start has finished.
  A pending record with a free lock belongs to a start that died midway.
- `Runner.CutOffStarts` lists such runs of the given roles while their strand still stands,
  including one whose earlier removal failed.
- A start that cannot clear the mark tears its run down and is not launched again,
  since the session may already have the prompt.

## Who ends the session

- Every dobby does so for its cold agents (intake, triage, board tidy, beam describe, piecer, reflection and answerer),
  in its own worktree and in that of each root-driven beam it drives.
  On a probe tick it first sends the nearest live orch one `[dobby cut-off start]` line,
  and ends the session only once that line has gone out.
  For the intake agent the line asks to start it again, and the orch's notice stencil covers that case.
- The Sampler-Session and PR-Review rows end their own cut-off sessions right before they start a new one,
  and log a warning.

## Design points

- The dobby ends the session instead of the start finishing without its caller,
  since a start that never returned is recorded by nobody.
- A cut-off session may already have its task, because a launch line can carry the prompt.
  It is ended all the same, and the dobby's line says it may have begun.
- A kill between adding the strand and writing the first run record still leaves a session that is not found.
- Sessions left by a start from before this change carry no mark and are not found.

## To check by hand

- No test covers the answerer role in `cutOffStartRoles`.
- No test covers `internal/beamcli/dobbycutoff.go`, which looks in the root-driven beams' worktrees.
- No test covers the PR-Review row's call of `endCutOffSessions`.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` was not run against the lowered limit for `run.go`.
  Run `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
