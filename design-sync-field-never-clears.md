# The sync field counts from the last empty ledger, not the oldest unpushed work

`sync-field-never-clears` · Task · bug, fabric, cli · running · Code-Burler-Review

## Seen

On 2026-12-11 at 08:20 the loomyard hub's status bar read `sync: 1401m`, though Bolt was one commit ahead of origin
and origin's `main` held board commits from 08:13.
The hub's push ledger held a `board` entry with `first_owed` 2026-12-10T13:33:20+01:00,
and `clear.json` held 2026-12-10T08:59:25+01:00, which is the 1401 minutes the field showed.
One long-lived `lym loom pusher --board --round-window` process held the board push;
every other board pusher logged that it exits and leaves the push to the pusher holding the lock.

The board's pushes succeed, but its ledger entry never clears.
While runs are going, Bolt gains a commit every few seconds, so the board is owed again at once,
and the hub never reaches a moment with no owed target that `clear.json` records.

## Idea

The sync field measures how long the oldest owed work has waited,
so a push that carries a target's commits resets that target's `first_owed` to the first commit it did not carry, or clears it.
`clear.json` then never holds the field at a time all later pushes moved past.
Check first whether the round-window pusher settles its entry after a push that succeeded while new commits came in.
