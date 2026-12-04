# Board entries carry an operator park that holds their release and runs

A project whose body said it was parked still had a member released and run:
the park lived only in prose, so nothing refused the release.
This change makes a park a board field that the board, dobby and the full-autonomy bug triage honour.

## What changes

- **The field.** A task, note or project carries `parked`, the operator's reason, stored trimmed; empty means none.
  `boardengine.Parks` answers the park an entry stands under: its own, else that of its nearest parked project.
- **Only the operator sets or lifts it.** The board's write section refuses a write from a session with a strand name
  that parks an entry, changes or lifts a park, or removes a parked entry that is not done.
  Such a session can still edit a parked entry, prune a done one,
  and merge into a parked slug, which keeps its park unless the payload names `parked`.
- **No release under a park.** The write section refuses every write that releases a task under a park, the operator's included.
  What counts as a release is one helper, `releases` in `queue.go`, shared with the release stamp.
  The refusal names the park's reason, the parked entry and the `lym board upsert` command that lifts it.
- **Front tasks are held too.** A front task under a parked project cannot be released and stays a draft.
- **No run start.** dobby holds a released task that stands under a park, and starts it once the park is lifted.
- **No bug triage listing.** A parked bug note, or one under a parked project, is left out of dobby's full-autonomy triage line.
- **Full autonomy.** `role-autonomy.md` has the release pass skip a parked note or draft task,
  leave unbuilt whatever waits on a parked entry, and hold back a project with a parked draft member.
- **Listing.** `lym board list` carries `parked` and `parked_by` on each entry that stands under a park.
  `--text` ends a row with `parked: <reason>` for an entry's own park and `parked by <project>` for its project's.
  The `board` skill and the `upsert` help describe the field.

## Design decisions

- The release refusal sits in the write section rather than in `set-status` alone, so every verb that writes through it is judged.
- A replayed commit runs no park check: `parked` merges as a field, and dobby still holds a released task that lands under a park.
- The operator is the session with no strand name; every named session is refused a park change, the orch included.
- A park is no scope change, so a run-held entry takes it.
- The park is read at release and by dobby's starts; it does not stop a run already started.
- The rendered README shows no park; `lym board list` carries it.
- The merge helpers move unchanged from `store.go` to the new `merge.go`, and the file-length ratchet for `store.go` drops.

## To check by hand

- A front task under a parked project stands under the project's park in `Parks.Of` (`internal/boardengine/park.go`).
  Check that it can be neither released nor started;
  `TestParkGuards` pins the refused release and `TestListTasksBrief_CarriesPark` the inherited park.
- A fix task filed for a failed adopt check under a parked project (`failedEnd` in `internal/adoptcli/fixloop.go`)
  has its release refused and stays a draft, but the try is already counted.
  Repeated failed checks under the park can therefore use up the try limit although no fix run started.
  This change documents that on `fixFilingError` and leaves the counting as it is.

## Merge danger

**Door:** one-way
**Blast radius:** board
