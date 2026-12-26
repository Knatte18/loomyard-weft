# slackengine: keep relay tests off the machine's own peer links

The relay now takes the function that locates its peer link from `RelayDeps.PeerDirs`.
`runRelay` in `slackcli` passes `netstate.PeerDirs`, so production reads the same directories as before.
The relay tests pass a temporary directory.
Until now they read the links of the machine they ran on,
where an open mail link to a machine named `osl` would hold back a message a test expects to be posted.

This came out of a single failure of `TestBridgeSend/RelaySettlesAcceptedMessagesBeforeAnyTakeAndPostsTheRest`,
which passed when run again.
Its cause was not found.
The machine-dependent read is newer than that failure, so it does not explain it, and this change is not a fix for it.

To help with a new failure, a failed test that uses the relay test harness now logs the relay log,
and, if the latest relay run has returned, what it returned and whether it did so by itself.

The test is renamed to `RelaySettlesAcceptedMessagesBeforeAnyTakeAndPostsTheRestButWhatItsPeerLinkCarries`.
It now also checks that the relay leaves alone a message the peer link carries.

## Merge danger

**Door:** two-way
**Blast radius:** slack
