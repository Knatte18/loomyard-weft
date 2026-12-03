# Digest: merged notes join their task, gone entries show no reused handle

`digest-merge-and-gone-handles` · Task · bug, report · draft

Depends on: [`event-record-local-config-values`](design-event-record-local-config-values.md), [`gate-report-drift-config-fixes`](design-gate-report-drift-config-fixes.md)

## Seen (2026-12-03, a hand check of `lym report digest` after hub-event-writers landed)

### A merged note shows as its own group

The orch folded notes into darn tasks with `lym board merge`, removing the notes and upserting a task under a new slug.
The digest shows each removed note as its own group beside the task that took it in,
such as `fabric-colleague-branch-slug` beside `fabric-slug-and-broad-tests`.
A rename joins its events into one group; a merge does not.

### Reused handles head gone entries' groups

The digest heads a group for a removed or landed entry with the handle the entry held when its events were written.
Handles are reused once an entry leaves the board, so one digest shows `T17` for both `broad-tests-reedengine` and `broad-tests-reconcile-farm`,
and `T9` for both `reed-autonomy-button` and `reed-button-and-broad-tests`.

## Fix

- Have a merge's board-write event name the entry each removed slug was folded into,
  and have the digest put a removed slug's events under that entry's group.
- Show a handle only for an entry still open on the board, and head a gone entry's group by its slug alone.
