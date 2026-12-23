---
round: 2
focus:
  - "SSH links this side opened (lymnet/peerservice/link.go takeFrame and readPeerOffer, exchange.go): does every later word from the peer leave a usable recorded destination, given that an SSH link has no remote address?"
  - "Closing an SSH link (lymnet/peerservice/sshlink.go sshConn.Close, and endLink): does a blocked verdict written just before the close reach the peer, and does the close still return in bounded time and reap the ssh process?"
  - "Operator-facing way-forward messages (internal/gatecli/farmssh.go, lymnet/farmserve/peers.go, internal/peercli): does each command they name exist with those flags, and does running it keep the roles the machine already has, including a machine joined with --farm-for all?"
  - "State kept across failures and stale input: do the key files and the peer record still agree when a write fails during a peer rename (lymnet/peerengine/learn.go), and does a recorded destination survive a stale status feed (lymnet/peerservice/exchange.go)?"
  - "lym peer list and the run listing (internal/peercli/list.go, runs.go): do the link kind shown and the runs said to be possible match the link actually open, when the peer entry holds both a node id and an SSH login?"
  - "lymnet/peerservice/meeting_integration_test.go block subtest: does the two-service flow cover a blocked machine that comes back under a new name on the same node, and would that assertion fail if the block did not hold?"
---
