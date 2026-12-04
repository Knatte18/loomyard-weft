# Board entries carry an operator park that holds their release and runs

A project whose body said it was parked still had a member released and run:
the park lived only in prose, so nothing refused the release.
This change makes a park a board field that the board, dobby and the full-autonomy triage all honour.

## What changes

- **The field.** A task, note or project carries `parked`, the operator's reason, stored trimmed; empty means none.
  `boardengine.Parks` answers the park an entry stands under: its own, else that of its nearest parked project.
  A front task stands under its own park alone, so the upkeep tasks filed for a beam's worktree keep running.
- **Only the operator sets or lifts it.** The board's write section refuses a write from an agent session, one with a strand name,
  that parks an entry, changes or lifts a park, or removes a parked entry that is not done.
  The orch can still edit a parked entry, merge into it (a removed slug upserted again keeps its park) and prune a done one.
- **No release under a park.** The write section refuses every write that releases a task under a park, the operator's included.
  A release is judged by the same rule the release stamp uses, now one helper `releases` in `queue.go`,
  so `set-status`, an upsert with a null status, a promote that releases and a project release of its draft members are all covered.
  The refusal names the park's reason, the parked entry, and `lym board upsert '{"parked":"","slug":"<slug>"}'` as the way forward.
- **No run start.** `TaskView.Parked` holds the park of a released task, and `heldByEntry` holds such a task like an adopt hold:
  it keeps its queue place and starts once the park is lifted.
- **No triage listing.** `NoteView.Parked` keeps a parked bug note, or one under a parked project, out of the full-autonomy triage line,
  so the orch is never asked to bundle and release it.
- **Listing.** `lym board list` carries `parked` and `parked_by` on each entry.
  `--text` ends a row with `parked: <reason>` for an entry's own park and `parked by <project>` for its project's.
- The replay merges `parked` as a field, and a park is no scope change, so a run-held entry takes it.

## Design decisions

- The release refusal sits in the write section rather than in `set-status` alone, so no write path releases a parked task.
- The operator is the session with no strand name, as the existing task-creation guard reads it; the orch is refused too.
- A dobby-held parked task posts no notice: the park is the operator's own call.
- The README render shows no park line: `render.go` is at its length cap, and the listing carries the park.
- `store.go` is at its length cap, so the merge helpers move unchanged to the new `merge.go` and the cap entry drops to 1364.

## Tests

- `TestParkGuards` (boardengine) drives the Board facade: the orch parking, lifting, removing, editing, merging and pruning;
  the operator parking, releasing a parked task, releasing a parked project's members, releasing a front task under a parked project,
  and lifting a park while releasing in one write. A refused write leaves `board.json` byte-identical.
- `TestListTasksBrief_CarriesPark` pins `parked` and `parked_by` for own, inherited and front-task cases.
- `TestReadyToStart` gains a parked row, and `TestIntakeStep_UnderFull` a parked note the triage leaves out.

## Merge danger

**Door:** one-way
**Blast radius:** board
