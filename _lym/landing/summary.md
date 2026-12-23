# Name the lock's holder when a bounded lock wait runs out

A wait on a lock file that ran out could not say which process held the lock.
This came up with the Bolt checkout lock being held for 30s (#526).
An exclusive holder now records itself in the lock file, and the refusals name it,
so the next occurrence shows what holds the lock.
This change does not find or fix what held it for that long.

Refusals now carry a clause such as ``held by pid N running `<command>` since <time>``, or `no holder is recorded`.
They include the Bolt checkout waits in heddle, the board write lock, fabric's push, teardown and hub workspace locks,
batten, hub reconcile, drift, kwinplace, pair teardown and `lym orch stop`.

`lym batten cleanup` now leaves lock files out of an orphan scratch directory's age.
Taking a lock rewrites its file, which would otherwise keep a regularly cleaned orphan young forever.

## Design decisions

- `internal/lock/oslock` writes the record on every exclusive acquire and empties it on release.
  Shared holders write none.
  `lock.HolderNote` words it for a refusal.
- The record holds the pid, PID namespace, process start time, command line and take time,
  so that an exited holder or a reused pid is not reported as holding the lock.
- The record file is opened without following a symlink and only if it is a regular file,
  since a confined session can write some lock paths that host processes take.
- A record that cannot be written leaves the lock held with no holder to name.
- The command line is cut to a bounded length, and may still show the start of an argument.
- `oslock` now imports `internal/proc`.
- `battenshed` may not import `internal/lock`, so `PrimeLock` takes an optional `Holder` func that `battencli` fills.

## To check by hand

- Bounded waits without a holder: `internal/sheddriver`, `internal/shedengine`, `internal/shedverbs`, `internal/hubview`,
  `internal/creelengine`, `internal/dobbyengine`, `internal/slackengine`, `internal/gatecli` and `internal/runpusher`
  have waits that report another driver or daemon, or give up, without naming it.
  So does the records write lock that `internal/pairteardown/cancel.go` takes through `HoldRecordsWriteLock`.
  The push lock wait in `internal/fabricengine/pushanchored.go` still names its holder from the push lock's own record.
- Orphan age reset by the lock write, in `internal/battencli/cleanup.go`:
  check that leaving lock files out of the age is the wanted rule for when an orphan is emptied.
- Holder PID namespace and pid reuse, in `lock.HolderNote`:
  a holder inside a confined session's PID namespace was not tried by hand.
- No holder is recorded on Windows or any other non-Linux platform, in `internal/lock/oslock`.
  The refusals there say `no holder is recorded`.
  This was not run on Windows.

## Merge danger

**Door:** two-way
**Blast radius:** locking
