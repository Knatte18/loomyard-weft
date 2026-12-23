---
round: 2
focus:
  - "internal/lock/oslock (oslock.go, recordHolderAt and writeHolder, with flock_linux.go and flock_other.go): does opening, truncating, writing and emptying the record file follow a link or accept a non-regular file at a lock path a tented session can write, and can the record land in a file other than the locked one? Weigh pattern/PATTERN-tent-git-writes.md."
  - "internal/lock/lock.go HolderNote and the oslock holder record: does the note identify the right process when the holder is in another PID namespace, when a pid has been reused, when the lock is free or shared, and on a platform where no record is written? Do the comments and _lym/landing/summary.md state the limits that remain?"
  - "Bounded lock waits that run out, in internal/fabricengine (coalesce.go, hubworkspace.go, handover.go, ownerarchive.go, takeoverwrite.go, pushanchored.go, teardownlock.go, remoteteardown.go), internal/hubreconcile/walk.go, internal/driftengine (capture.go, compare.go), internal/pairteardown (loop.go, cancel.go) and internal/battenshed (primelockwait.go, land.go): which refusals name no holder, is each omission disclosed in _lym/landing/summary.md, and does each named holder come from the lock that was waited on, with wrapped sentinels kept and import limits respected?"
  - "Readers of modification times under lock paths, now that an exclusive take writes into the lock file: internal/battencli/cleanup.go (the orphan scratch age in cleanupSlug) and internal/gateslot/priority.go (heldTickets). Is each result still right, and does each comment give a true reason?"
  - "Prose against code for the holder record: the comment on holderCommandLimit in internal/lock/oslock/oslock.go, the comment on Lock.record, the doc comment of HolderNote, oslock's package comment and _lym/landing/summary.md. Is each claim true of the code, and does each comment follow the repository's comment rules?"
---

Each entry names an area the round's fixes are expected to touch, to be judged against the code as it then stands.
