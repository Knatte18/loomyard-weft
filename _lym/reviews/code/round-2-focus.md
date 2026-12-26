---
round: 2
focus:
  - "Lock order in lymnet/peerengine: list every path that holds two or more of the peer record lock, the pending store lock and a peer key lock, including copyPeerKey and unmarkKey in pending.go, DiscoveryKey, markProved, LearnPeer, AdmitPeer and Join. Do any two paths take the same pair in opposite orders, or does any path take a lock it already holds?"
  - "Marks and key files in lymnet/peerengine (pending.go, learn.go, join.go): under concurrent connections, a refused AdmitPeer or Join, or a failed write, can a key end up with neither a mark nor a record entry, or can the key of a machine the record holds stay marked and be removed by a cap?"
  - "dropMarkedPastCap in lymnet/peerengine/pending.go and its callers DiscoveryKey and markProved: when removing an old key file fails, what happens to the marks, including the mark of the key just made, and is the error still reported?"
  - "Do pattern/PATTERN-peer-join.md (section The WSL bound), lymnet/peerengine/doc.go, docs/security.md (item Peers behind a Windows port proxy) and the comment on PeerPendingName in lymnet/netdirs/netdirs.go match what the code does, in regard to blocked machines, the tests that hold each bound, key files left from before the change, and what the pending store holds?"
---
