# creel: refuse wrong-strand replies, cut failed writes, catch id reuse

Fixes three faults in the creel daemon (`internal/creelengine`).

## A cross-hub reply must come from the strand the message went to

`Store.Deliver` checked a cross-hub reply only against the outbound message's receiving hub and `From`.
Any strand of the receiving hub could answer a message sent to another strand of that hub.
The wait then resolved with the wrong strand's text, and the real reply arrived later as plain mail.
The refusal in `receive.go` now also requires `sent.To == mail.Sender`, as the machine path already did.
The refusal reason now names the sender the message was never sent to, not just the hub.

Design decision: a reply from a strand that the replying hub forwarded the message to is refused as well.
That strand answers by posting anew.
The `Deliver` doc comment and the cross-hub reply line in `doc.go` say so.
A new `TestDaemon_CrossHubDeliver` row forwards the inbound message, replies as the forwardee and asserts the reply returns refused and the asker's wait stays open.
Accepting a forwardee's reply is left as follow-up work.

## A failed journal write is cut back off the day file

`journalWriter.writeLine` returned on a failed `Write` or `Sync` and left partial bytes on the file with no newline.
The next append merged with them into a line `foldJournal` refuses mid-file, so the daemon would not start until the line was repaired by hand.
A written but unsynced line also came back after a restart as a record the pool never applied, so a retried post appeared twice.

`writeLine` now stats the file before the write and truncates back to that size on any write or sync error.
When the truncate itself fails, the writer records the error in a new `failed` field.
It then refuses every later write and every day roll until the daemon restarts, since a newer day file would strand the torn tail mid-journal where the load refuses it.
On restart, `openJournal` cuts a torn last line as before.
`rotate` now forgets the day when the new file's high-water record fails to write, so the next roll reopens the file and writes the record.
The log lines and comments that blamed every torn last line on a crash no longer do.

The `FailJournalWrites` test seam now writes half the line before failing, as a short write on a full disk does.
A new `TestStore_Mail` row posts through that fault, posts again, reopens the store and checks every acknowledged post survives.

## Machine mail that reuses a held sending id for another message is refused

`DeliverMachine` treated any held message with the same sender and sending id as a repeat and answered accepted with its id.
When the sending machine's ids restarted within the retention window, a new message under an old id was settled as delivered and its text lost.
It now compares receiver, reply-to id, post time and body.
A mismatch is refused as an id clash, as the cross-hub path does.
The refusal names the held message, the retention in days and the highest sending id this hub holds from that sender.
Its way forward tells the sender to post anew once its sending id passes that one, so no later id clashes again.
A new `TestStore_MachineInbound` row changes body, reply-to and post time in turn and checks each is refused and nothing is stored.

The sessions bug-hunt study in `docs/research` records the three faults as fixed.

## Check by hand

- A reply from a strand the message was forwarded to is refused on the cross-hub path (`receive.go`, `Store.Deliver`).
  Confirm that refusing it, rather than accepting it, is acceptable until the follow-up lands.
- The machine-mail path (`machineinbound.go`) refuses a forwardee's reply in the same way, but its docs do not say so, and neither the forward help in `internal/creelcli/cli.go` nor the `Forward` doc warns a forwardee that its reply to cross-hub mail returns.

## Merge danger

**Door:** two-way
**Blast radius:** creel
