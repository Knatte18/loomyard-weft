# Bound the triage strand's board writes to a create and a skip write

The triage agent works a dobby's listed notes into draft darn tasks.
This change adds the board guard that keeps the agent's strand to that job, the record the guard reads, and the role name.
Nothing starts a triage agent yet; the dobby that writes the record and launches the agent comes separately.

## What changes

- `agentname.RoleTriage` (`triage`) names the agent's role.
- `boardengine.TriageRecord` is the agent's record: `strand`, the strand's full agent name, and `listing`, the slugs of the notes it works.
  `boardengine.ReadTriageRecord(path)` reads it under its lock, beside the file.
  The file is `lymdirs.TriageRecordName` (`triage.json`) in the `.lym/beam/` directory of the worktree whose dobby starts the agent.
  `hubgeom.TriageRecordPath(location, slug)` resolves it, using the prime's directory for an empty slug.
- `boardengine.Config.TriageListing` hands the record reader to the board, as `IntakeListing` does for intake.
  `boardcli` sets it for a session whose name carries the `triage` role, reading the record of the worktree its name's slug names.
- `checkTriageStrand` (`internal/boardengine/triageguard.go`) judges the write's net change under the write lock.
  It runs after `applyDraftRule` and `stampReleases`, beside the intake guard.
  While the record names the strand, two writes pass:
  - A **create write** turns exactly one listed note into a task, through a merge or an upsert.
    The note must not be parked or carry `outsider_text`.
    The task takes recipe `darn` and profile `light` or `solid`, and must read `draft` after the write.
    Its body and labels may change, its priority may be cleared, and its project may stay or take a removed note's.
    The write may remove other listed notes without `outsider_text`, whose issues join the task's.
    A project order the merge rewrites to name the task in a removed note's place passes too.
  - A **skip write** sets `triage_skip` on a listed note that carries none, and changes nothing else.

  Every other change is refused, and each refusal names a way forward.
  The default way forward names the two writes.
  A listed note that is no longer a note is reported `gone`, and a parked or outsider-marked note is left out and reported `waits`.
  A status other than draft is to be left unset.
  Once the record no longer names the strand, every write is refused with the way forward to end the strand.
- `checkTaskCreation` takes the strand the triage guard passed, so the strand the record names may create its task.
  Every other run agent stays refused, including a triage-role name on a board with no record reader.
- `checkDiscussedPromotion` still runs after the triage guard, so a discussed note still promotes only to raddle.

## Design decisions

- The record lives in the dobby's own `.lym/beam/` directory, not the prime's, since each worktree's dobby triages its own notes.
  The board finds that directory from the slug in the strand's agent name.
- The merge's order rewrite moved from `Store.mergeOrders` into a pure `mergedOrder`.
  The guard compares a changed project order against that function, so it accepts the merge's own rewrite and nothing else.
- The guard compares every field the replay merges, so `created`, which a merge may move, is not judged.
  A note's own `depends_on` carries onto its task unchanged; the guard refuses a write that changes it.
- `boardcli`'s run-settings caller check would refuse a profile from a slug-carrying non-orch session.
  It now passes a `triage`-role session and leaves the profile to the board's guard,
  which allows only `light` or `solid`, and no `run_settings` or `account` change.

## Tests

`TestTriageStrandGuard` (`internal/boardengine/triageguard_test.go`) is one table test through the `Board` facade.
Its passing rows are a merge into a darn task in no project, and a merge that keeps a prioritised note and folds in an ordered note with issues.
They also cover an upsert with a null status in a live project and a skip write.
Each passing row checks the task reads draft, with the issues, project and order the write should leave.
The refused rows are each checked to name their way forward and leave `board.json` byte-identical:
an unlisted note, a bare remove, a status other than draft, a `depends_on` set, and a merge removing an outsider-marked note;
a task release, a project release, a cleared project, recipe `motif` and profile `wide`;
a promote of an outsider-marked or parked note, a skip over a set reason, a listed note that is gone,
and a missing record or one naming another strand.
`TestTaskCreationGuard` gains a row: a triage-role name with no record reader is still refused a new task.

## Merge danger

**Door:** two-way
**Blast radius:** board
