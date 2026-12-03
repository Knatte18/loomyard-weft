# Digest keeps a merged note apart from the task it joined

`digest-merge-joins-groups` · Note · bug, report

## Seen (2026-12-03, a hand check of `lym report digest` after hub-event-writers landed)

The orch folded notes into darn tasks with `lym board merge`, removing the notes and upserting a task under a new slug.
The digest shows each removed note as its own group beside the task that took it in,
such as `fabric-colleague-branch-slug` beside `fabric-slug-and-broad-tests`,
and `reed-autonomy-button` beside `reed-button-and-broad-tests`.
A rename joins its events into one group; a merge does not.

## Idea

Have a merge's board-write event name the entry each removed slug was folded into,
and have the digest put a removed slug's events under that entry's group.
