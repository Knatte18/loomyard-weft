---
round: 2
focus:
  - "Restart of the peer service as another build (lymnet/peerservice/drain.go, lymnet/peerservice/discovery.go, lymnet/farmlisten, cmd/lym/hubfacts.go): the decision record's D7 says the service first takes no new run and waits until no run it relays is active. Does this hold for the runs this machine's hubs send, including a further run under a held lease, hubs whose runs overlap, and an older listener? Are the holds released on every exit of the drain?"
  - "Failed put-in release record (lymnet/farmserve/serverkeeper.go, lymnet/farmserve/peerruns.go, lymnet/peerengine): when a server takes longer than the start bound and serves afterwards, what do the record, lym peer list and the start after a reboot say and do, and is a record ever lifted that should stand?"
  - "Operator-facing texts about a farm that is down (DownReason in lymnet/farmlisten/state.go and the lym peer list farm lines): does each command a text names show what the text promises, in farm-user mode and in own-user mode?"
  - "Descriptions left behind by deleted or moved code: do PATTERN.md, the files under pattern/, docs/ and package docs still name a function, file or responsibility that the diff e23122cbec35e5e6fc74e300f4b206daa790ddb1..HEAD removed or moved, the farm lacking-package notice and farmcore's server starts among them?"
---
