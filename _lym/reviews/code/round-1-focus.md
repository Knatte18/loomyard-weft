---
round: 1
focus:
  - "Every path that makes a key file (callers of ensurePeerKey, DiscoveryKey and any other, in peerengine and peerservice): for each one an unknown caller can reach, including a handshake broken off before or after the proof and every LearnVerdict other than admitted, is the file marked and therefore counted by a cap?"
  - "A known peer's key is never dropped: for each way an entry or block enters the record, or changes name (join, LearnPeer, relayed sighting, rename, proven-key match, forget and block), can a mark remain under its key name so that dropMarkedPastCap in lymnet/peerengine/pending.go removes it? Include marks already stored before this change, which carry no Proved field."
  - "Concurrency and partial failure in LearnPeer (lymnet/peerengine/learn.go): the pending lock, key creation, key removal and mark changes now run inside the record update. Check the lock order against every other holder of these locks, the race between DiscoveryKey's cap removal and an admission or refusal of the same name, and what is left behind when a later step or the record write fails."
  - "The refused-caller path: settleRefusedKey matches by key name against current.Peers and current.Blocked, and markProved gives an unmarked key no mark. Check both against what name the key file was actually made under, and whether repeated or alternating callers can keep a key uncounted or unmark one that no entry or block owns."
  - "Tests in pending_test.go and meeting_integration_test.go: does each new or renamed case fail without the change, does the integration case show that a known peer still links after more unknown callers than the bound through the proxy path, and are its waits and restarted machine free of timing dependence?"
  - "Claims in docs/security.md, pattern/PATTERN-peer-join.md and the doc.go files of peerengine and peerservice: check each against the code, including which keys can be pushed out, the consequence and way back for the other machine, what the greeting holds, and whether each WSL-bound rule sits under tested or review-only as the tests warrant."
  - "The second commit (internal/farmlive/ownfarmserver_integration_linux_test.go): does awaitSync address the root cause of the failure, and does the test still check what it said before?"
---

Seed for round 1: no plan exists, so the answer key is the decision record's Goal.
