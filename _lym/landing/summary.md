# Digest: join merged notes to their entry, head gone entries by slug

`lym report digest` showed two wrong things after a hand check of a day's events.

A note folded into another entry with `lym board merge` appeared as its own group beside the entry that took it in.
A rename already joins its events into one group; a merge did not.

A group for a removed or landed entry was headed by the handle the entry held when its events were written.
The board gives a handle out again once its entry leaves, so one digest headed two different entries with `T17`, and two with `T9`.

## What changes

- A merge's board-write event now names each removed entry as `merged <handle> <slug> into <slug>`, in place of `removed <handle> <slug>`.
  The event's entry is the entry the merge upserted, when the merge removed anything.
  `boardengine.MergesInWriteText` reads the text back into the removed slugs and the target slug.
- `ComputeDigest` follows a slug that a later merge in the span removed to the entry the merge folded it into, the way it already follows a rename.
  Renames and merges chain: a target renamed or merged again later leads on to its final slug.
- A group carries a handle only while the board holds its entry open.
  A gone or done entry's group is headed by its slug alone.
  An event that names a handle and no slug, for a handle the board no longer holds, now joins the group of events with no entry.

## Design decisions

- `Board.MergeTasks` returns the upserted entry through a private `mergeResult` in the write section, so the event builder knows the merge's target.
  The result is re-read from the store after the write, as a rename's is.
- The merged part of the event text names the removed entry by its handle, then its slug.
  `MergesInWriteText` accepts an empty handle, and a slug holding spaces or looking like a handle when the entry held none.
- A merge that removed nothing takes no merge target: its event is named like any other write, by the entry when exactly one was touched.
- Events written before this change say `removed`, so a merge recorded earlier still shows its removed note as its own group.
  Only merges written from now on are joined.

## To check by hand

- Run `lym report digest` on a hub whose span holds a merge after this lands, and confirm the removed note's events sit under the task that took it in.

## Merge danger

**Door:** two-way
**Blast radius:** report
