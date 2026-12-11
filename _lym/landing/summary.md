# Drop an autonomy mailbox message that keeps failing, not block the read

The autonomy module's mailbox read handled messages in id order and returned the first handling error.
That error left the whole read unacknowledged, so the same message failed again on every tick with no bound.
Every reply and post behind it waited, and the tick record was never written.
Once `StaleAfter` passed the module read as down, and every run post fell back to the orchestrator as at autonomy off, with no notice.
A post with no fallback while no orchestrator strand is recorded fails this way for good, as does one whose forward file cannot be written.

## What changes

`readMailbox` in `internal/autonomyengine/mailbox.go` now settles a failed message through `dropFailedMessage`:

- A failure that repeats on every retry drops the message at once, and the read goes on past it.
  Those failures are a forward with no orchestrator strand to receive it, now wrapping `dobbyengine.ErrNoOrchStrand`, and a post or question creel refuses.
- Any other failure ends the read as before, and the relay record's new `attempts` map counts it against the message.
  On its third failed read (`maxMessageAttempts`) the message is dropped.
- Each drop is logged and recorded as a lym-settle hub event, `dropped <sender>'s message #<id>`, whose reason quotes the error.
- A read that succeeds clears the counts, so a message that recovers, or leaves the mailbox, keeps no stale count.

## Design decisions

- The bound counts reads, not time.
  A dobby ticks at least once a minute, so three failed reads span less than the five-minute `StaleAfter`, and the module stays fresh through them.
- A failure the module cannot class as permanent, such as a forward file it cannot write, is retried up to the bound rather than dropped at once.
  A momentary fault then costs no mail.
  A relay record the module cannot update also fails the count, so the read ends and nothing is dropped while the record is unwritable.
- A dropped open question that carries a fallback stays a fallback candidate in creel, so creel's fallback sweep can still move it to its fallback strand.

## Tests

`TestModule_DropsAMailboxMessageThatKeepsFailing` drives the module over a real in-process creel store:

- A post whose forward file cannot be written fails the first two ticks, which leave the tick record at the earlier tick.
  The third tick drops it, succeeds and writes the tick record.
- A post with no fallback while no orchestrator is recorded is dropped on its first read.
  The post behind it is forwarded in the same tick.
- Both drops are recorded as hub events.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy
