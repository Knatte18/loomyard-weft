# Keep a queued session command from being read as a prompt and resent

A slash command such as `/compact` or `/clear` that is pasted just as a turn starts gets queued by Claude Code,
which shows `Queued · ctrl+x ctrl+s to send now` and runs the command when that turn ends.
The paste confirmation in `confirmPasted` took that turn's start as the provider reading the command as a prompt.
It failed the send with `ErrCommandTakenAsPrompt`, and the delivery worker requeued the command and typed it again,
so the session got a second `/compact` straight after the first had finished.

## What changes

- **Queued commands are recognised.**
  The new optional engine capability `QueuedInputReader` reports whether a pane shows a command queued behind a running turn.
  Claude implements it by matching the queued line under a message that opens with the command's name.
  `confirmPasted` asks for this reading before it would fail a command send on a turn start.
  Once the command is seen queued, no later turn start, box reading or window close fails the send,
  and a box that still holds exactly the command still gets its Enter.
- **A resend checks whether the earlier command took effect.**
  A command that fails as taken for a prompt now leaves a pending-send record, as an unlanded paste does.
  For a command with a landing source (clear and compact),
  the retry types nothing when a session start of that source lies past the recorded offset.
- The turn-start and session-start readers move from `send.go` to the new `sendsignals.go`, beside the queued-pane check,
  and the file-length ratchet entry for `send.go` drops to match.

## Design decisions

- A command seen queued is confirmed without waiting for it to run.
  The turn it waits behind can outlast any submit window.
  A compact still returns early when its `compact` session start arrives inside the window.
- `CompactedSince` is not used: it needs a turn end's transcript, which the send path does not hold.
- A skill load is sent as a prompt, so it never fails as taken for a prompt.
  Its resend stays guarded by the pending-send record's turn-start check.
- Only the command's name is compared with the queued message, since Claude Code draws the message as markdown and wraps it.
  A transcript quoting both the message line and the queued line also reads as queued.

## To check by hand

The queued reading is tested against pane text written in the tests; no live pane was exercised.
These limits remain:

- `internal/shuttleengine/send.go`, `confirmPasted`: a command seen queued returns success before it has run.
  A command that sits queued and is later taken as a prompt would go unreported.
- `internal/shuttleengine/send.go`, `retryLanded`: if the queued reading misses,
  a retry that lands after the turn ends but before the compact's session start is written types `/compact` again.
  Whether the pane reads as idle during a compaction is unverified.
- `internal/shuttleengine/send.go`, `retryLanded`: any session start of the landing source past the offset counts,
  including an auto-compact or an operator's own `/clear` or `/compact`, and the retry then types nothing.
- `internal/shuttleengine/session.go`, `ReloadPlugins` and `TurnOnRemoteControl`: neither command writes a session start,
  so if the queued reading misses, a resend is typed again without checking whether the earlier one ran.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
