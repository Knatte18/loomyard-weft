---
round: 2
focus:
  - "In `lymnet/peerservice/localnetwork.go` (`hear`, `loginsTo`, the bound on the table of heard machines) and `lymnet/peerservice/discovery.go`, settle what a sender of forged or copied announcements, from one source address or many, can do to the found list and to the login attempts for a joined peer's new address, against what D17 allows a forged one; check that any state added there is guarded and pruned."
  - "In `lymnet/peerservice/relay.go` (`openRelayed`, `tryRelayed`) and `lymnet/peerservice/link.go` (`link`), settle whether two relays that introduce the same far machine can leave both ends with no link, and whether a far machine can be left untried when one relay's try fails."
  - "Settle whether `pattern/PATTERN-peer-join.md` (Discovery and learning, The WSL bound, Linking through a relay), `PATTERN.md`'s index line for peer-join, `docs/gate-farm.md` and the package doc in `lymnet/farmwire/doc.go` agree with what the code does for a peer introduced by a relay: how it is learned, and which frames and verdict fields a connection carries."
---

The first two entries cover the behaviour with concurrency and hostile input, where the review said no test covers the cases and nothing was reproduced by running. The third covers documents that describe relaying.
