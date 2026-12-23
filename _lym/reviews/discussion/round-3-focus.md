---
round: 3
focus:
  - "D3 key proof in _lym/discussion/decision-record.md: can a process on a listed node that passes messages between two known peers count as either of them, or read or change what follows the proof, on the link or on a farm connection between the two peer services (lymnet/farmwire/proof.go SessionKeys, lymnet/peerservice/exchange.go)? Do D3's Bound, D6's Rationale, the first Constraint, D15's added fields and the D3, D4 acceptance bullet agree with the proof as D3 now states it?"
  - "D15 upgrade: for each place a new release can be installed or first run (the peer service, a hub's farm listener in lymnet/farmlisten/release.go, an own-user farm server in lymnet/farmserve/ownrelease.go, and the deploy in tools/deploy/main.go, including a deploy that returns before its last step), does today's peer service come to run the new build, can the code at that place do the restart (user systemd from inside a namespace, PATTERN-network-module layering), and where is a failure to restart reported?"
  - "D7 swap back: is the kept copy always one the farm user's login accepts and one that has served, including on the signing machine after a deploy whose release gate failed and after two installs before the farm server took the first (tools/deploy/main.go, lymnet/peerengine/login.go LoginScript, lymnet/lymrelease/install.go storeRelease)?"
---

Each entry covers a mechanism of the design that is open after this round.
