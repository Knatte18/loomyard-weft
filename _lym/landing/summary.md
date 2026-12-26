# Hand the relay its peer link directories

`slackengine.RelayDeps` has a new field, `PeerDirs`, which returns the directories of this machine's peer link.
Until now the relay's bridge sender called `netstate.PeerDirs` itself, so nothing that ran a relay could choose the peer link it read.
`internal/slackcli` passes `netstate.PeerDirs`, so the production relay reads the same directories as before.
`internal/slackengine` no longer imports `internal/netstate`.

## The test failure behind this change

`TestBridgeSend/RelaySettlesAcceptedMessagesBeforeAnyTakeAndPostsTheRest` failed once on 2026-12-16 and passed when run again.
No failure text was kept, and the failure was not reproduced, so this cause is read from the code:

- A starting relay takes its lock with a wait of 250 ms.
  At the time, `AcquireWriteLockWithin` made no attempt when that wait ran out before the first one, and reported a free lock as held.
- The relay then returns without an error, as it does when another relay runs.
  On a busy machine the test would so wait out its 10 s bound for a post that never comes.
- d961a20dc fixed that lock fault, so this change holds no further fix for it.

The peer link does not explain the failure.
The read is newer than the failure, and the package's `TestMain` already points the per-user state directory at a temporary one.

## Tests

- Each relay under test gets a peer link directory of its own.
- The test above is now `RelaySettlesAcceptedMessagesBeforeAnyTakeAndPostsTheRestButWhatItsPeerLinkCarries`.
  It also records an open mail link in that directory and checks that the relay leaves that machine's message to the link.
- When a relay test fails, it now logs whether `RunRelay` had returned by itself, what it returned, and the relay log.
  A new failure then tells a relay that exited early from a failed bridge round, which the log names `bridge-send`.

## Design decisions

- `PeerDirs` is required, like most fields of `RelayDeps`: a nil value has no fallback to the user's own directories.
  A fallback would let a test read them again unnoticed.

## Merge danger

**Door:** two-way
**Blast radius:** slackengine
