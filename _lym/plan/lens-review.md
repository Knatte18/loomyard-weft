# Lens review of the plan

All five forks returned a report. No finding is disputed.
Numbers are those of each lens's own report.

## coverage

- coverage 1, BLOCKING: fixed as proposed. Card 6 checks the block before the farm half, and the `TestAdmit` row has both facts.
- coverage 2, MEDIUM: fixed as proposed. Card 10 adds `tailnet.Reader`, which both the peer service and the join's round use.
- coverage 3, MEDIUM: fixed as proposed. Card 7's `LearnPeer` unmarks a proved key whatever its verdict, with a row.
- coverage 4, MEDIUM: fixed as proposed. Card 7's meeting row blocks a linked machine and asserts the ended link and `BlockedBy`.
- coverage 5, MEDIUM: fixed differently. Not kept in `Meeting.Cause`, since the next meeting overwrites it (`lymnet/peerservice#RecordMeeting`); card 7 keeps it in the entry's `Unbound` until a join names the list.
- coverage 6, LOW: fixed as proposed. Card 7 gains `pair.addThird` and a row; the overview no longer defers the criterion.
- coverage 7, LOW: fixed as proposed. Card 7 names the subtest as kept.
- coverage 8, LOW: fixed as proposed. Card 4 no longer names blocks; card 6's leave row asserts the kept block.

## row-validity

- row-validity 1, MEDIUM: fixed as proposed. Card 8 moves the row to the start test, over a seeded setup record.
- row-validity 2, MEDIUM: fixed as proposed. Cards 8 and 10 list `writeSetupRecordFile` and say what an absent member means.
- row-validity 3, MEDIUM: fixed as proposed. Card 5 lists `run`, which takes `ErrNotJoined` as a clean end; card 7's `startPair` waits for no timer of such a side.
- row-validity 4, MEDIUM: fixed as proposed, with coverage 1.
- row-validity 5, MEDIUM: fixed as proposed. Card 7 picks the answering key through a block too, and the row asserts `BlockedBy` on the caller.
- row-validity 6, LOW: fixed as proposed. Card 3 drops the new subtest and gives `ASecondRequestWaitsForTheRelease` two senders.
- row-validity 7, LOW: fixed as proposed. Card 9's key-line check moves to the rename row of `TestLearningAPeerFollowsItsProvenKey`, with both paths set.
- row-validity 8, LOW: fixed as proposed. `Sighting` loses the proved member.
- row-validity 9, LOW: fixed as proposed. Card 7 lists `meetingState`.
- row-validity 10, LOW: fixed as proposed, with coverage 7.
- row-validity 11, LOW: fixed as proposed. Card 10 names the `ownTailscale` seam and its harness value.
- row-validity 12, LOW: fixed as proposed. Card 9 adds the row for a new key.

## forced-edits

- forced-edits 1, BLOCKING: fixed as proposed. Card 7 lists the root step test.
- forced-edits 2, BLOCKING: fixed as proposed. Card 3 lists `TestOwnUserServerConfinesAPeersRun`.
- forced-edits 3, BLOCKING: fixed as proposed. Cards 2 and 3 list `TestDecodePairing`; card 2 names the new seam lines.
- forced-edits 4, BLOCKING: fixed as proposed. Card 10 lists the farm window test, which sets `Farm`.
- forced-edits 5, MEDIUM: fixed as proposed. Card 7 deletes the helpers and constants, each checked for other callers; `farmUserNote` and `poolNote` stay, since other verbs read them.
- forced-edits 6, MEDIUM: fixed as proposed. Card 9 lists `unboundedWaitFiles`.
- forced-edits 7, MEDIUM: fixed as proposed. Card 3 lists the four members and files.
- forced-edits 8, MEDIUM: fixed as proposed. Card 7 lists the members; card 5 renames the field to `PeerCovered`; the scheduler comment is on card 3.
- forced-edits 9, LOW: fixed as proposed. Card 7 renames the test to `TestPeerLinkServesOnlyALinkedSendersHub`.
- forced-edits 10, LOW: fixed as proposed. Card 5 lists `TestDownReason`.
- forced-edits 11, LOW: fixed as proposed. Card 6 gains `Uses` and `After`.

## guard-reach

- guard-reach 1, BLOCKING: fixed as proposed. Card 5 exits with `RunningExit`, which installed units already hold as final.
- guard-reach 2, BLOCKING: fixed as proposed. Card 6 disables the farm server's unit without stopping it, and the block is checked first.
- guard-reach 3, BLOCKING: fixed as proposed. Card 8's `Join` checks blocks and the cap, with a row.
- guard-reach 4, MEDIUM: fixed as proposed. Card 4 counts no entry of an unjoined record as linked, with a row.
- guard-reach 5, MEDIUM: fixed as proposed. Card 10 takes a joined record out of `Exception`, and the row asserts the started service.
- guard-reach 6, MEDIUM: fixed as proposed. Card 9 adds `PeerSSHOnly`, told by an SSH link with no node id.
- guard-reach 7, MEDIUM: fixed as proposed. Card 7 says an empty node id matches nothing, with a row.
- guard-reach 8, MEDIUM: fixed as proposed. Card 5's `runFarmPair` refuses on both bars before it reads a destination.
- guard-reach 9, MEDIUM: fixed as proposed. Card 6's leave runs on a machine not joined and finishes what is left.
- guard-reach 10, LOW: fixed differently. The proved member goes, but the branch for an unproven entry stays on card 7 with a seeded row, since D3 states the rule beside the others; card 8 takes the row's entry from `Join`.
- guard-reach 11, LOW: fixed as proposed. Both verbs take a context.

## way-forward

- way-forward 1, BLOCKING: fixed as proposed, with guard-reach 1.
- way-forward 2, BLOCKING: fixed as proposed. Card 5 adds `FarmForCommand`; cards 6, 7 and 12 and the overview follow it.
- way-forward 3, MEDIUM: fixed as proposed, with guard-reach 9.
- way-forward 4, MEDIUM: fixed as proposed. Card 6 names `--remove` first, and card 8's `Join` refuses a blocked machine.
- way-forward 5, MEDIUM: fixed as proposed. Card 10 stops on a setup record older than the feed's revision too.
- way-forward 6, MEDIUM: fixed as proposed, with guard-reach 6; `ownUserSenders` skips an entry with no destination.
- way-forward 7, MEDIUM: fixed as proposed. Card 7 states the steps of `PeerUnreachable`.
- way-forward 8, MEDIUM: fixed as proposed. Cards 6 and 7 name a block, or a leave on the unused machine. Card 9's refusal at 64 entries changes with them.
- way-forward 9, MEDIUM: fixed as proposed. Card 4 restarts a running peer service at every join.
- way-forward 10, LOW: fixed as proposed. Card 7 rewords the warning, and card 9 adds `--ssh`.
- way-forward 11, LOW: fixed as proposed. Card 8 names `lym machine name <name>` on one of the two.
- way-forward 12, LOW: fixed differently. Card 8 names the join on that machine and then this one again; `--ssh` is not named there, since card 9 brings it.
- way-forward 13, LOW: fixed as proposed. Card 10 names the scheduled task.
- way-forward 14, LOW: fixed as proposed. Card 5 names `gate.farm.peers` on the sender.
- way-forward 15, LOW: fixed as proposed. Card 9 adds `--ssh` to both texts.
