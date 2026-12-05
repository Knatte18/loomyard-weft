# Bound the triage strand's board writes to its record's two writes

A session of the new `triage` role now gets a board that reads a triage record and judges every write against it.
The strand may make only two writes, and every other change is refused with a way forward.
Nothing writes the record yet, so no strand is bound by it until a later change starts the agent and writes its record.

## What changes

- `agentname.RoleTriage` (`triage`) is the role of a triage strand.
- `lymdirs.TriageRecordName` and `hubgeom.TriageRecordPath` place the record, `triage.json`, in the `.lym/beam/` directory of the worktree whose dobby starts the agent, or the prime's when the strand name carries no slug.
- `boardengine.TriageRecord` has the JSON keys `strand` (the agent's full strand name) and `listing` (the slugs of its notes).
  `boardengine.ReadTriageRecord(path)` reads it under its lock; the record's later writer marshals the same type.
- `boardengine.Config.TriageListing` hands the record to the board, as `IntakeListing` does for the intake strand.
  `internal/boardcli` and `internal/retrocli` set it for a session of the triage role.
- `checkTriageStrand` in the new `internal/boardengine/triageguard.go` runs in the `Board` write path after the draft rule and the release stamp, beside `checkIntakeStrand`.
  It judges the net change from the loaded board under the write lock.

## The two writes

- **Create write.**
  It turns exactly one note of the listing into a task, through `merge` or `upsert`.
  The kept note must be loaded as a note, not parked, with no `outsider_text` and no `depends_on`.
  The task takes recipe `darn` and profile `light` or `solid`; its body and labels may change, and its project may stay or take the project of a removed note.
  The write may remove other listed notes, each loaded as a note without `outsider_text`, as the merge folds them in.
  The changes a merge makes by itself pass too: `issues` grown by the removed notes' issues, `priority` cleared, and a project `order` rewritten to name the kept slug in place of a removed one.
  The created task must read `draft`.
  A write that names no status, null or `""` passes, since the draft rule drafts a note made a task; any other status is refused.
  The strand sets no `depends_on` and releases nothing, so the task it makes stays draft with an empty `depends_on`.
- **Skip write.**
  It sets `triage_skip` on a listed note whose `triage_skip` is empty, and changes nothing else.

Refused, with a way forward that names the two writes unless a narrower one is given below: an entry outside the listing, a remove with no task made in the same write, a rename, a release, a cleared project or one no removed note had, another recipe or profile, a set `depends_on`, `run_settings`, `account`, `front`, `lane`, and an `order` change beyond the merge's own rewrite.
A listed note no longer loaded as a note is refused with the way forward to report it `gone`.
A note that is parked, carries `outsider_text` or carries `depends_on` is refused with the way forward to leave it out of the bundle and report it `waits`.
A strand the record does not name, or a missing record, writes nothing; the way forward is to end the strand.

## Design decisions

- A task made from an `outsider_text` note would carry the marker through `Store.MergeTasks`, so the guard checks every removed note as well as the kept one.
- `checkTaskCreation` takes the strand the record names and passes it; every other run agent stays refused.
- `checkDiscussedPromotion` still applies to the strand.
- The profile change passes the run-settings caller check in `internal/boardcli/runsettings.go` for a triage-role session, since the guard judges the profile itself.
- `mergedOrder` is split out of `Store.mergeOrders` in `merge.go`, so the guard computes the order a merge writes with the same code the merge uses.
  The guard does not compare `created`, which a merge may move.
- The guard lives in its own file because `store.go` is past the file-length cap.
- `PATTERN-lym-files` lists `beam/triage.json` among the lym caches.

## To check by hand

- Nothing starts the triage agent or writes its record in this change; the guard is exercised only by `internal/boardengine/triageguard_test.go`.
- The way-forward texts name `lym board merge` and `lym board upsert`; read them against the verbs' current flags.

## Merge danger

**Door:** two-way
**Blast radius:** board
