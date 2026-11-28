# Refuse a jacquard start with no stored record; name Record-Seed

A `jacquard` run builds from the decision record stored on its entry and writes none of its own.
Until now, an entry without one could start and only go Stuck at Record-Seed, after its worktree was made.

**Start refusals.**
Both start sites now refuse such an entry with
`<slug> runs the jacquard recipe, which builds from a stored decision record, and it holds none`,
each with its own way forward:

- `lym batten run` and `step`, on a run with no status file, refuse before a worktree is made.
  The way forward sets the entry's recipe to `tapestry` and runs it again.
  A slug holding a done run still meets the done-run refusal first.
- A first `lym loom start` or `step` made in a worktree refuses before the status file is written.
  Editing the entry does not change the recipe in the worktree's seed, so the way forward covers two cases:
  cancel and re-run a pair batten made, or re-seed any other pair as `tapestry`, keeping its driver and parent.

A resume, and a start over an existing status file, are not checked.

**Decision verbs.**
`lym loom decision add` and `replace` now treat a `jacquard` run's Record-Seed row as they treat Record-Write.
They refuse until that row has committed the record, and their ways forward name the row of the run's own recipe.
The message for a failed record read no longer says "darn run".

**Smaller changes.**
The `rm <seed path>` step is now single-quoted in the three messages that print it.
The `RecordWrite` engine name is now the constant `shedrecipe.LoomRecordWriteEngine`.

## Design decisions

- The refusal follows a recipe's rows, not its name:
  `loomrecipe.NeedsStoredRecord` is true when the expanded rows hold a seed row and no record row.
  Among the embedded `tapestry`, `jacquard`, `darn`, `motif` and `raddle` recipes, only `jacquard` qualifies.
  The message text does name `jacquard`, filled from `shedrun.RecipeJacquard`.
- The board is read once, at start.
  If the entry loses its record afterwards, Record-Seed goes Stuck only when it has yet to run
  and the run holds no decision record of its own.
- The two sites differ on a slug the board lacks: batten's guard passes it, and `lym loom start` refuses it.
- Batten gains no clearing of a done `motif` run for a `jacquard` start.
  A finished `motif` run makes its entry a Sketch, which only `raddle` takes.

## To check by hand

- The Record-Seed Stuck recoveries are not exercised end to end,
  in `internal/loomcli/jacquardrecord_integration_test.go` (`TestRecordSeedStuck_RecoveriesMoveTheRunOntoDiscussion`).
  For a `tapestry` run and a re-seeded `jacquard` run, the test stops before `lym loom resume`,
  so nothing shows Discussion running afterwards.
  No test follows the batten pair's sequence.
- The `RecordWrite` engine name in `internal/loomcli/decision.go` should come from its one declaration:
  confirm it reads `shedrecipe.LoomRecordWriteEngine` and declares no name of its own.
- In `internal/loomcli/sharedbootstrap.go` (`refuseMissingStoredRecord`),
  no test reaches the way forward of the status-file probe failure or the board open failure.
  Only the record read failure has one.

## Merge danger

**Door:** two-way
**Blast radius:** runs
