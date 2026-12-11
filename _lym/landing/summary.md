# autonomyengine: drop a mailbox message that keeps failing

The autonomy module's mailbox read handled messages in id order and returned the first handling error.
That left the whole read unread, so it was retried every tick with no bound.
`forwardPost` fails for good when a post carries no fallback and no orch is recorded, or when its forward file cannot be written.
While the read failed, `Tick` never wrote the tick record.
Every reply and post behind the failing message waited.
After `StaleAfter` the module read as down, so every run post fell back to the orch as at autonomy off, with no notice.

Now a failing message is retried for a bounded number of reads and then dropped with a hub event, so the read is acknowledged and the tick record written.

## Design decisions

- **The bound counts consecutive failed reads, not attempts per message.**
  `relayRecord.FailedReads` counts them; `maxMessageAttempts` is 3.
  Before the bound, a failure ends the read and leaves it unread, as before.
  On the last read the bound allows, every message whose handling fails is dropped and the read goes on.
  So the read is acknowledged within three reads however many messages fail under one shared cause.
  The count is shared, so a message first read on that last read is dropped on its first failure.
  A read that gets past every message, or a read of an empty mailbox, clears the count.
- **Every failure counts against the bound; none is dropped at once.**
  Creel's client turns daemon-side store failures into refusals, and the orch seam answers not recorded while the orch route fails to resolve,
  so neither error tells a permanent fault from a transient one.
  `forwardPost` now wraps `dobbyengine.ErrNoOrchStrand` for the no-orch case.
- **A dropped message is not handled twice.**
  `relayRecord.Dropped` lists each dropped id until its read is acknowledged, and a later read skips it.
  This matters when the drop's read fails to acknowledge.
- **A dropped orch reply ends its asker's wait.**
  `settleDroppedReply` settles the forward's held original unanswered and removes the forward's relay entry.
  A settle creel refuses is logged, and the entry is still removed, so the drop never blocks the read.
  Creel refuses it for an original no asker waits on, such as a question with no fallback or one already answered.
  A dropped question with a fallback stays open for creel's fallback sweep.
- **A failure after the message went out is reported as sent.**
  The `errSentUnrecorded` sentinel wraps a `markSent` failure after dispatch in `forwardPost` and an `addForward` failure after `Ask` in `send`.
  The hub event then reads `sent on <sender>'s message #<id> but could not record it` instead of `dropped <sender>'s message #<id>`.
- **The drop event is filed under the message's run**,
  then the run of a dropped reply's forward, then `agentname.TaskSlug(message.From)`, as `forwardPost` derives it.
- **The staleness bound now has a second threshold.**
  A dobby ticks at most the longer of `notice_probe_s` and one minute apart, and may tick a second apart after a wake.
  Three failed reads keep the module fresh only while `notice_probe_s` stays under `StaleAfter` divided by 3, 100 seconds.
  The `StaleAfter` comment in `paths.go` states both thresholds.

`TestModule_DropsAMailboxMessageThatKeepsFailing` covers the bounded drop of two posts under one cause,
the skip of a dropped question when the drop's acknowledgement fails,
and the drop of orch replies, one settled unanswered and one whose settle creel refuses.

## To check by hand

- **The bound is per read.**
  Confirm that a read reaching `maxMessageAttempts` drops every message failing on it,
  so several messages under one shared cause no longer hold the read for more than three reads (`mailbox.go`, `dropFailedMessage`).
- **The cadence claims match the dobby loop.**
  Compare the `maxMessageAttempts` comment in `mailbox.go`, the `StaleAfter` comment in `paths.go` and the paragraph in `doc.go`
  against the dobby loop's wait, `max(nextWait, probe, wakeFloor)`.
  At a one-second wake gap three failed reads span seconds, so a momentary fault can still drop a message.
- **A drop may leave an asker waiting.**
  Confirm that a dropped orch reply ends its asker's wait through `settleDroppedReply`,
  and that a dropped question needs no settle: one with no fallback never stands open in creel, and one with a fallback stays with the fallback sweep.
- **Transient faults are dropped after three reads.**
  Every failure counts against the bound, so a fault that outlasts three reads, which may span seconds after wakes, drops the message.
  Weigh whether creel refusals and `ErrNoOrchStrand` need a longer bound or a time-based one.

## Merge danger

**Door:** two-way
**Blast radius:** autonomyengine
