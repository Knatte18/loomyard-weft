---
round: 2
focus:
  - "Hub identity of a farm connection: with two farm-enabled hubs of one machine that share an origin, does each get its own connection to a peer? Follow the key and the pairing through lymnet/peerservice/farmkeep.go (openFarms), lymnet/peerservice/farmconn.go (farmKey and its warning, takeFarmRequest, localEnd, dialFarm, sendingHub), farmwire.PeerFarm in lymnet/farmwire/messages.go and the farm server's own naming of hubs, and check which test drives two such hubs."
  - "Keeper wake and retry: in lymnet/peerservice, does every change that makes a farm connection possible wake the keeper, including a link frame that newly says the peer farms (link.go, takeFrame), and can the retries of many hubs whose connections all fail exceed the farm request bound in farmconn.go and end the peer link?"
  - "Server unit reload: in lymnet/farmserve/units.go, can the unit systemd has loaded differ from the file on disk after a failed daemon-reload, and what do Keep and the swap check then report for a start on a machine with swap on?"
  - "Records against the code after the forward and handoff socket were removed: do pattern/PATTERN-daemon-wakeups.md (unbounded waits), pattern/PATTERN-lym-files.md (file placement), pattern/PATTERN-sole-parsers.md, unboundedWaitFiles in cmd/lym/daemonwakeups_test.go, code comments and test-kit docstrings name only what exists, and does the commit range carry a Loosened-Check trailer or a remaining test for each test function it deletes whole?"
---

The first entry covers the round's gating area.
The others cover areas where a fix may add new text.
