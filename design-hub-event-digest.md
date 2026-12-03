# lym report digest renders a span of the hub event record as a short summary grouped by entry

`hub-event-digest` · Task · feature, report · starting · Worktree-Create

Decision record: [Sketch](decision-hub-event-digest.md)

Depends on: [`hub-event-record`](design-hub-event-record.md)

Filed from the Sketch `intake-under-full-autonomy`.

Takes: hub-event-record's span reader over the event file, and the board.
Delivers: D10 whole: lym report digest --since registered in internal/reportcli/cli.go, --since taking an RFC 3339 time or a duration back from now and defaulting to 12h; a summary grouped by entry of what landed, what runs or stands halted and at which row, what was chosen and why, and what waits for the operator (held runs, severe halts, merge-ready beams and split approvals from the span's Slack posts still open on the board); events with no entry in a group of their own; a span older than the retention bound printing what the record holds and where it starts.
Exports: nothing new.

The part changes these packages:

- internal/reportengine (about 380 changed lines)
- internal/reportcli (about 80 changed lines)
