---
round: 3
focus:
  - "D5 (outsider mark, `_lym/discussion/decision-record.md`): settle whether any path lets an intake strand's read print issue text, or write the board, while the write of that read's verdicts into the intake record has failed, for example on the record's lock; and whether each failing path names a retry as its way forward."
  - "D6 (held set, same file): settle whether a bug note that was never held escapes the hold when the prime reaches `full`, covering a note filed under a beam already at `full` while the prime sat below `full`, and a note filed while no dobby ran."
  - "D9 (loss events, same file): settle whether every replay of a local board write that can lose or refuse a change has a named writer for its loss event, covering the board pusher's push-rejection replay (`syncBoard` through `Bolt.Push` and `retryBoltPush` in `internal/fabricengine/pushclassified.go`) and the dobby's `pullBolt` in `internal/beamcli/dobbydeps.go`, besides the pulls `boardengine` runs. Read what `retryBoltPush`'s replay returns before judging."
  - "D8 (event-line commits, same file): settle whether any event line can stay uncommitted after the board write lock hold that wrote it is released, so that a later pulled write or a landing's `SetStatusPushed` in another process meets a dirty event file and is refused `BoltSkipDirty`; and whether the fabric seam D8 relies on exists, given that `Bolt.CommitWritten` (`internal/fabricengine/bolt.go`) takes the lock itself and `Bolt.Commit` stages the whole tree."
---

Round 3 re-checks the four open design areas of the decision record, D5, D6, D8 and D9.
Every other section is settled and out of scope unless the changes to these areas touch it.
