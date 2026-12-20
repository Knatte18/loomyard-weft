# Name an exclusive lock's holder when a bounded wait runs out

Issue #526 asks what holds the Bolt checkout lock for 30 seconds.
Until now nothing could say: a lock file was empty, so a bounded wait that ran out could name the lock but not its holder.

An exclusive acquire in `internal/lock/oslock` now writes a holder record into the lock file: the holder's pid, its command line and the time it took the lock.
Release empties the file before it unlocks, so a released lock reads as unheld.
`lock.HolderNote` turns the record into a clause such as ``held by pid 4242 running `lym board sync` since 2026-12-20T10:00:00Z``.
These bounded-wait refusals now carry that clause:

- the Bolt checkout lock refusals of the heddle store's read (`heddleengine`'s `Renderer.read`) and save (`heddlecli`);
- the board write lock waits of the event record (`hubevents`) and the board sync (`boardengine`);
- the login renewal lock (`claudeengine`), tenting's probe lock and `lym orch stop`'s start lock.

This change does not find the holder from the issue itself.
It makes the next refusal of that wait name the holder.

## Design decisions

- The record sits in the lock file itself, not in a file beside it.
  Every lock path in the repository is a dedicated lock file that holds no other data, so no extra file appears in any directory.
- Only exclusive locks record a holder.
  A shared lock has many holders at once, and writes nothing.
- The record is best effort.
  A record that cannot be written leaves the lock held, and the refusal then says no holder is recorded.
  The record goes in through a file the lock keeps open, so release empties the file it locked even if the path was replaced meanwhile.
- A record whose pid has exited is stale, since the flock dies with its process.
  This happens when a process that writes no record holds the lock now: a shared holder, or a lym binary from before this change.
  The note then says no holder is recorded and names the exited pid.
- The command line has its control characters turned into spaces and is cut at 200 runes, so a long argument such as a message body stays out of the refusal.
- The record's sole parser is `oslock.ReadHolder`, and `pattern/PATTERN-sole-parsers.md` lists it.
- The batten producers' prime and land lock waits still name only the lock path.
  Their stuck reasons come through an injected acquire closure, and their tests pin the exact text.
  The comment on `battenshed.PrimeLock` no longer claims a lock file can carry no holder record.
- `TestAcquireWriteLockWithin` gained rows and assertions, not a new test.
  The held-lock row checks that the note names this process's pid.
  A new row checks that a lock held only by a shared holder, after an exclusive holder released it, names no holder.

## To check by hand

- Hold the Bolt checkout lock past a heddle render's wait and confirm the refusal names the holder's pid and command.

## Merge danger

**Door:** two-way
**Blast radius:** locks
