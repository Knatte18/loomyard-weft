# Keep the orch watcher's events cursor until the tick's state is saved

A watcher tick that read the orch's turn end moved its events cursor past that event, in memory, before it saved the state it built from it.
That state includes a usage limit read at the turn end.
When the save failed, the tick returned the error, the next tick loaded the state from disk without the limit, and the cursor was already past the turn end, so nothing read it again.
`UsageLimitAt` stayed zero: the watcher did not hold creel deliveries to the orch, typed no wake line at the limit's end, and could start a cycle into a session that cannot answer.

## Change

In `Watcher.tick` (`internal/orchengine/watcher.go`) the cursor is now assigned after the state save succeeds, not before it.
A failed save leaves the cursor where it was, so the next tick reads the same events again and records the limit from them.

## Design decisions

- Only the cursor moves. The tick's other in-memory commits (`compactedAt`, the newest event, the phase's seen events) stay where they were.
  The save runs only in the idle phase, where the seen events are not touched, so a second read of the same events adds no duplicates.
  The compaction boundary and the newest event are set to the same values again.
- The session-restart path that returns before the save does not move the cursor.
  Every restart outcome rebinds the state to another strand or ends the watcher, and the next tick on a rebound strand sets the cursor up again, so the old strand's cursor is never read.
- The change adds no lines to `watcher.go`, which is at its file-length cap.

## Tests

`TestWatcher_UsageLimitSurvivesAFailedSaveOfTheTickThatReadIt` makes the state directory read-only while a tick reads a usage-limited turn end, then restores it.
It checks that the next tick records the limit at the time it was read and holds the orch.
On the old code that next tick reads no events and records no limit.

## Merge danger

**Door:** two-way
**Blast radius:** orchengine
