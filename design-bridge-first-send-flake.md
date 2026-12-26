# Find why the relay once settled no accepted message at its start

`bridge-first-send-flake` · Task · bug, slack · starting · Worktree-Create

Depends on: [`flaky-tests-weekly-2026w52`](design-flaky-tests-weekly-2026w52.md)

## What was seen

`TestBridgeSend/RelaySettlesAcceptedMessagesBeforeAnyTakeAndPostsTheRest` in `internal/slackengine` failed once at the landing of 0f6e709bd on 2026-12-16 and passed when run again.
The landing commit names the test but not its failure text, and it passed on the code of 2026-12-26.

## What was found

- The relay makes one bridge round at its start.
  The test never advances the clock of the later rounds, so any error in that round leaves the test waiting until its 10 s bound.
- Nothing in the round was found that can fail in between:
  `settleAccepted` runs before the poll starts, the mailbox and Slack fakes answer at once, and one goroutine runs the round.
- `newBridgeSender` takes `netstate.PeerDirs`, so the test reads the machine's own peer links.
  A machine with an open mail link to one named `osl` holds the message back.
  That read is newer than the failure, so it does not explain it.

## Idea

- Hand the peer directories to the relay in `RelayDeps`, so the test reads none of the machine's own.
- On a new failure, keep its text: the relay logs a failed round as `bridge-send`.
