# Let a piecer pause, hold, resume and revive the run it started for

A piecer could not hold a stalled run.
`refuseOutsideOwnReach` in `internal/tendercli/cli.go` let an agent pause only its own pair, and a piecer has none.
The settlement table's `piecer-hold` row gives the piecer `lym tender pause <run> --hold`, and its `respawn` verb names `lym tender revive`.
Both were refused, and the piecers handed their stops to the orch instead.
Three piecers hit this: two on `heddle-shared-operator-layer` and one on `area-trial-lyt`.
The cause is cause 5 of `docs/research/stall-watch-holes.md`.

## What changes

- A piecer may `pause` (with or without `--hold`), `resume` and `revive` the one run it was started for, and no other.
  A call that names another run, or the whole hub, is refused.
  The refusal says to write an escalate verdict, which hands the stop on to the orch.
- Every other caller keeps the reach it has today.
- The piecer's run is read from the state record of the dobby that started it, never from the slug the call names.
  `callerOf` marks a strand of the piecer role as a piecer, and the slug in its name locates the dobby's worktree.
  `dobbyengine.PiecerRun(path, strand)` then finds the run recorded for that strand name.
- A piecer the record does not name reaches no run.
  The same holds for a piecer whose entry carries an owed hand-on line, which means it has handed its stop to the orch.
- A run session of another hub that lists this hub in `creel.sandbox_hubs` can pause, resume and revive any pair.
  That permit never applies to a piecer, so a piecer's refusal is final.

## Design decisions

- `PiecerState` gains a `strand` field (`json:"strand,omitempty"`), the piecer's full agent name.
  The piecer's strand GUID cannot be compared with the name a session acts under, so the name has to be recorded.
- `PiecerRun` takes the latest entry carrying the name, since an ended piecer's unsettled entry can outlive its strand.
- Starting a piecer now goes through `StartNamed`, which returns the strand's full agent name beside its GUID.
  `PiecerDeps.Shuttle` is a new `NamedAgentShuttle`, the interface the triage agent already used under the name `TriageAgentShuttle`.
  The interface moved to `internal/dobbyengine/tidy.go` and `TriageAgentDeps.Shuttle` uses it too.
- `hubgeom.DobbyStatePath` returns the path of a worktree's dobby state record.
  It shares `namedDobbyBeamDir` with `TriageRecordPath`.
- A failed read of the record refuses the call with a re-run hint.
  It never falls back to the slug the caller names.
- Docs: `docs/overview.md` and the `tendercli`, `dobbyengine` and `sandboxhub` package docs state the piecer's reach.
  `docs/research/stall-watch-holes.md` is marked `acted-on` for cause 5 and the other four causes stay open.

## Tests

`TestPauseAndResume_ApplyTheCallerRules` runs a piecer through the real cobra commands over a recorded state.
The piecer holds, revives and resumes its own run.
It is refused on another pair, on a hub-wide pause, and on a revive of its run's parent beam.
It is also refused when its entry has handed its stop on, and when no entry names it.
`TestPiecer_RunNotice` checks that a started piecer is found by `PiecerRun`.

I ran none of these tests.

## To check by hand

- `docs/overview.md`: its tender caller rules gained one sentence for the piecer's reach and one exception to the sandbox-hub permit.
  Read that passage again for any other place that lists who may pause, resume or revive.
- `PiecerRun` in `internal/dobbyengine/piecer.go` decides by strand name alone and takes the latest entry carrying it.
  A strand name that a later piecer reuses, while an older unsettled entry for the same name remains, resolves to the later run.
  The test covers one such pair of entries.
  Check that a reused strand name cannot reach an earlier run.
- Run a piecer on a stalled run against a live dobby, to see `lym tender pause <run> --hold` and `lym tender revive <run>` succeed end to end.

## Merge danger

**Door:** two-way
**Blast radius:** dobby

A fault in the new start path or the `strand` field would stop piecers from starting or from being recorded.
A fault in the tender check would wrongly refuse or permit a piecer's pause, resume and revive.
