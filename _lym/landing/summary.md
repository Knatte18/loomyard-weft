# Let a piecer pause, hold, resume and revive the run it was started for

A piecer's prompt names `tender pause <run> --hold` for its `hold` verb and `tender revive <run>` for its `respawn` verb,
but the tender caller check refused both every time.
`refuseOutsideOwnReach` in `internal/tendercli/cli.go` read a piecer as an agent of its dobby's worktree and gave it an agent's reach, its own pair,
and a piecer has no pair of its own.
Each refused piecer then handed its stop on to the orch.
This is cause 5 of `docs/research/stall-watch-holes.md`.

## What changes

- **The dobby records each piecer's strand name.**
  It now starts a piecer through `StartNamed`, as it already did for the triage agent,
  and keeps the strand's full agent name in the piecer's `PiecerState` entry of its state record, under the new `strand` key.
  The shared shuttle interface that names its strand is now `NamedAgentShuttle` in `internal/dobbyengine/tidy.go`, used by the triage agent and the piecer.
- **`dobbyengine.PiecerRun` reads a piecer's run from that record.**
  It returns the run of the one piecer at work whose strand carries the given name.
  A piecer that has handed its stop on to the orch is no longer at work, and a name that no entry or more than one entry carries finds nothing.
- **The tender check gives a piecer the reach of that one run.**
  `callerOf` reads a name of the piecer role, numbered forms included, as a piecer of the dobby whose worktree its slug names.
  `refuseOutsideOwnReach` lets it pause, hold, resume and revive the run `PiecerRun` finds for its strand name,
  read from that dobby's state record through the new `hubgeom.DobbyStatePath`; the slug the call names never decides it.
  Any other slug, a hub-wide call, and a call by a piecer the record does not name are refused,
  with the way forward of writing an escalate verdict, which hands the stop on to the orch.
  A failed read of the record refuses the call naming the failure, as a failed beam-chain read does.
- **Every other caller keeps its reach.**
  The orch, a beam's orch, an external caller, any other agent and a sandbox-owning run are judged as before.

`hubgeom.TriageRecordPath` and `DobbyStatePath` share one helper for the `.lym/beam/` directory of a named worktree.
The study's preamble and its index entry now record cause 5 as fixed and causes 1 to 4 as still open.

## Design decisions

- The run comes from the dobby's own record, keyed by the strand name reed injects, never from the call's argument,
  so a piecer cannot widen its reach by naming another run.
- A piecer keeps no reach over its dobby's worktree as a pair: its reach is the run it was started for, and no other.
- An entry with an owed line is skipped, since its strand was stopped and reed may hand its name to a later piecer.

## Tests

- `TestPauseAndResume_ApplyTheCallerRules` gains a piecer section over a prime dobby's state record:
  the recorded piecer holds, revives and resumes its run,
  and is refused for another pair, a hub-wide pause and the run's parent beam;
  a piecer that handed its stop on and one no record names are refused for the run.
- `TestPiecer_RunNotice` checks that a started piecer's record answers `PiecerRun` with its run.

## Merge danger

**Door:** two-way
**Blast radius:** tender
