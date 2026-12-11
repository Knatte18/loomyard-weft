# Creel: wrong-strand replies, torn journal lines, machine id clashes

Three fixes in `internal/creelengine`.
Each commit carries the regression test that fails without its fix.

## A cross-hub reply from the wrong strand

`Store.Deliver` accepted a reply when the outbound message it named went to the sending hub from the reply's receiver.
It never checked that the message went to the reply's sender.
So any strand of the other hub could answer a wait meant for another strand.
The wait then resolved with the wrong text, and the real reply later arrived as plain mail.
The reply guard now also requires `sent.To == mail.Sender`.
The refusal names the sender the message was never sent to.
Mail across machines already checked this.

## A torn journal line after a failed write

`journalWriter.writeLine` returned on a `Write` or `Sync` error and left its bytes in the day file.
After a short write, the next append landed on the same line.
The fold refuses an invalid line that is not the newest file's last line, so the daemon would not start until someone repaired the line by hand.
If the merged line stayed last, the fold skipped an acknowledged record as torn.
A line that was written but failed to sync came back after a restart as a record the pool never applied.
`writeLine` now stats the file before the write and truncates it back to that size on any write or sync error.
The write and sync moved into `writeAndSync`.

## Machine mail deduplicated by sender and id alone

`Store.DeliverMachine` answered a held message's id for any delivery with the same sender and sending id.
It ignored the receiver, reply-to, post time and body.
If the sending machine's ids restart within retention, a new message under an old id is answered accepted, the relay settles it delivered, and its text is lost.
The whole message is now compared.
A difference is refused as an id clash, as the cross-hub path does.
The relay already treats a creel refusal as a skipped message with a channel notice, so the loss becomes visible.

## Design decisions

- The journal test seam `writeFault` now receives the day file and the line.
  It can write part of the line before it fails.
  `FailJournalWrites` writes the first half of the line before it fails, as a short write on a full disk does.
  The existing tests that use it still assert that a failed write leaves nothing in the pool.
- The torn-line regression test posts after a failed write, posts twice more and reopens the store.
  The reopened store must hold every acknowledged post.
- The machine id clash is compared under the store lock, before the reply-to check.
  So a reused id that also carries a bad reply-to is reported as the clash.

## Merge danger

**Door:** two-way
**Blast radius:** creel
