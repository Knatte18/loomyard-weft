# Gate fix reply

All listed failures are fixed in `d0a52eade`.
`lym gate test --gate darn-write` and `lym loom lint-comments --base 9ef51765f` pass, and the worktree is clean.

- `TestBeginProvisionRefusesWhatItCannotMeet/ARowKeptOff`: the test kit's policy writer (`internal/testkit/farmkit/peers.go`) dropped `KeptOff`, so the server admitted the row.
  The writer now makes the record keep off the rows the policy names.
- `TestAwaitPeers/AFarmRedialingIsWaitedForUntilItIsBack` and `TestPlaceTier_FarmRequestLostWithTheFarm/AFarmRedialingIsWaitedForAndAskedAgain`: `decideRoute` (`internal/gatecli/farmchoice.go`) matched an unnamed peer against an empty `keep`, and so counted a redialing farm as up with no wait on it.
  An empty `keep` now names no peer.

No failures were left, and no test was changed.
