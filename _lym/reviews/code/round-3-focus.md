---
round: 3
focus:
  - "lymnet/peerservice/doc.go under `# Link`, after the sentence ending \"at most one per peer name.\": does it say a link and a release push go to whoever claims an approved peer's name and public key, which off WSL only the operator's own untagged tailnet machines reach, and that a received release still installs only once lymrelease.Install verified it against the trusted key, newer and probed? Does the file stay a doc comment only?"
  - "pattern/PATTERN-peer-join.md under `### The WSL bound`, before `Held by review alone.`: does it say that in WSL the claim-based link and release push is the reach the bound already concedes?"
  - "pattern/PATTERN-peer-join.md under `## Discovery`: is there one bullet saying the `lym farm peer-service` mode's test-only flags bind and dial loopback addresses alone, consistent with peerServiceTestFlags in lymnet/farmserve/peerservice.go, which refuses any non-loopback IP and port? Does the code stay unchanged?"
---

Only the documentation text the two rulings call for is open. Code findings from earlier rounds are settled.
