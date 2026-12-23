---
round: 1
focus:
  - "Writing into lock files (internal/lock/oslock: recordHolderAt, writeHolder, Release, and LockFile in flock_linux.go): find every caller of LockFile and of the exclusive acquires, and settle whether any keeps content of its own in the locked file, or reads its size, mtime, emptiness or git state, so that writing or truncating the holder record changes its behaviour."
  - "Record lifecycle under concurrency and failure (the oslock acquires and Release, lock.HolderNote): settle whether HolderNote can name a process that does not hold the lock or misdescribe the holder. Cases to trace: a killed exclusive holder followed by shared or unrecorded holders, a reused pid, a release between the timeout and the read, a partial read during a write, a replaced lock path, and each build platform's take path."
  - "Coverage of 'other bounded lock waits': enumerate every bounded or polled lock wait in the tree, including those that go through oslock directly, TryAcquire loops and ProbeGrace refusals, and settle whether each one's refusal names the holder or has a reason not to. internal/battenshed's PrimeLock is one to check: the diff changed its comment but not what its contention reason says."
  - "Recorded command line (holderCommand): the whole argv of the holder goes into the lock file and from there into refusal text. Settle where that text ends up (logs, hub events, stuck reasons, committed records) and whether an argument a lym process takes can carry something that must not land there."
  - "Tests (internal/lock/lock_test.go and the tests of each changed refusal): settle whether the new behaviour is pinned, namely the record emptied on release, the exited-holder clause, the LockFile path and the command cut, whether the new table case checks what its name says, and whether an existing test asserts on a changed message or on lock file contents."
  - "Prose against code: settle whether the comments changed or left standing (lock.go header and HolderNote, oslock package doc, LockFile, Release, PrimeLock) and pattern/PATTERN-sole-parsers.md describe what the code does, including who writes the record, and follow the repository's comment conventions."
---

Seed for round 1, taken from the two commits and the diff of `528af50ab061302fc19feaf5e7e885498db436dd..HEAD`.

The change makes every exclusive acquire write into its lock file, so its reach is wider than the refusals it edits.
The first two entries cover that reach, and the third covers the decision record's request to name the holder in other bounded lock waits.
