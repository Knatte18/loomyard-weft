# Digest shows reused handles for gone entries

`digest-stale-handles` · Note · bug, report

## Seen (2026-12-03, a hand check of `lym report digest` after hub-event-writers landed)

The digest heads a group for a removed or landed entry with the handle the entry held when its events were written.
Handles are reused once an entry leaves the board, so one digest shows `T17` for both `broad-tests-reedengine` and `broad-tests-reconcile-farm`,
`T9` for both `reed-autonomy-button` and `reed-button-and-broad-tests`,
and `T2` and `T10` for landed entries whose handles open entries now hold.

## Idea

Show a handle only for an entry still open on the board, and head a gone entry's group by its slug alone.
