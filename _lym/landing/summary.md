# Digest: merged notes join their task, gone entries show no reused handle

The hub digest showed two kinds of misleading group.
A note folded into a task by `board merge` kept a group of its own beside the task that took it in,
because the merge's board-write event worded each removal as a plain removal and named no entry.
And a group for a removed or landed entry was headed by the handle the entry held when its events were written,
though the board gives a gone entry's handle out again, so one digest could show `T17` for two different entries.

## What changes

- **Merge events** (`internal/boardengine`): a merge's board-write event now words each removed entry as
  `merged <handle> <slug> into <slug>`, in place of `removed <handle> <slug>`, and names the upserted entry as the event's entry.
  `MergesInWriteText` reads that wording back, beside the existing `RenameInWriteText`.
  The write section learns that a write is a merge from an unexported `mergeResult` the merge returns; `Board.MergeTasks` still returns the plain `Task`.
- **Digest grouping** (`internal/reportengine`): `ComputeDigest` follows a slug a later merge in the span removed to the entry the merge folded it into,
  the same way it already follows a rename.
  A group's `Handle` is set only from the board, and only while the board holds the entry open (on the board and not done).
  A removed or done entry's group is headed by its slug alone.

## Design decisions

- A done entry still on the board keeps its handle there, but the digest now heads its group by slug too:
  the requirement was to show a handle only for an entry still open on the board.
- Events that name a handle but no slug, where the board no longer holds that handle, still form a group headed by that handle, since they carry nothing else to head it by.
- Events already in the record keep the old `removed …` wording for past merges, so the digest joins only merges made after this change.

## Tests

- `TestBoardWritesRecordEvents` adds a note and merges it into a new task, pinning the merge event's text and entry, and that `MergesInWriteText` reads the slug pair back from it.
- `TestComputeDigest` adds a note's creation and its merge into a task; both events now land in the task's group.
  The removed entry `gone` and the done entry `beta` are now expected with no handle.
  Both assertions fail on the old code.

## Merge danger

**Door:** one-way
**Blast radius:** report

The event record is pushed and shared across machines: merge events written with the new wording stay in it after a revert, and an older binary's digest reads them as events with no removal link.
