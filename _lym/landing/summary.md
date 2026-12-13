# Keep a queued session command from being read as a prompt and resent

A slash command such as `/compact` or `/clear` that is pasted just as a turn starts gets queued by Claude Code, which shows `Queued · ctrl+x ctrl+s to send now` and runs the command when that turn ends.
The paste confirmation in `confirmPasted` read any turn start after the paste with no instruction as the provider taking the command for a prompt.
It failed the send with `ErrCommandTakenAsPrompt`, and the delivery worker requeued the command and typed it again.
The session then compacted a second time right after the first compact finished.

## What changes

- **Queued commands are recognised.**
  The new optional engine capability `QueuedInputReader` reports whether a pane shows input queued behind a running turn.
  Claude implements it by matching the `ctrl+x ctrl+s to send now` hint over the whole capture, the same way it matches the running-turn hint.
  When a turn start would fail a command send, `confirmPasted` first asks that reading.
  If the pane shows the command queued, the turn start does not belong to the command, and no later turn start in the same send fails it.
  The send then confirms as before, on its landing session start or on the empty box.
- **A resend checks whether the earlier command took effect.**
  A command that fails as taken for a prompt now leaves a pending-send record, as an unlanded paste already did.
  `retryLanded` used to treat every command that starts no turn as not landed.
  For a command with a landing source (clear and compact), it now reads the command as landed when a session start of that source lies past the recorded offset.
  The retry then types nothing, so a clear or compact never runs twice.
- The turn-start and session-start readers move unchanged from `send.go` to the new `sendsignals.go`, beside the queued-pane check.
  This keeps `send.go` shrinking under its file-length ratchet, and its entry drops to the new length.

## Design decisions

- A compact is confirmed through the `compact` session start the hook writes when compaction completes, the signal the paste confirmation already uses for compact and clear.
  `CompactedSince` needs a turn end's transcript, which the send path does not hold, so it is not used here.
- A skill load is sent as a prompt rather than as a command that starts no turn, so it never fails as taken for a prompt.
  Its resend is already guarded by the pending-send record's turn-start check, and that check is unchanged.
- Reload-plugins and remote-control write no session start, so a resend of either cannot tell whether the earlier one ran.
  Both keep their former retry behaviour.
- Once a send has seen its command queued, it does not fail on a later turn start.
  A command that sits queued and is later taken as a prompt would then go unreported.
  The queued hint names input the provider holds to run as typed, so this case is not expected.

## Tests

- `TestQueuedInput` (claudeengine) checks the queued hint below a running turn, a running turn with nothing queued, and an idle box.
- `checkPastedSessionCommand` has a new row: a turn start with no instruction while the pane shows the command queued leaves the command confirmed.
  On the old code this row fails with `ErrCommandTakenAsPrompt`.
  The row for a command taken as a prompt now also asserts the pending-send record.
- `checkLandingStartConfirmation` has a new row: a pending record of the command, with a session start of its landing source since, types nothing and confirms at once.
  On the old code the command is pasted again.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
