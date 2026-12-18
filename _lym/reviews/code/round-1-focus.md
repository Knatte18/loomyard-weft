---
round: 1
focus:
  - "lymnet/peerservice/discovery.go, wsl.go and lymnet/tailnet/status.go: do the bind and admit rules of D12 hold at every point in time, including a failed or changed status re-read, an address that leaves the list, a tagged self or peer, and the WSL case; does discovery ever bind or dial outside what the decision allows?"
  - "lymnet/peerservice/exchange.go and lymnet/peerengine/offer.go, pending.go: what can a received offer do before any approval? Settle whether every field from the other machine is bounded and validated, whether a pending offer can change an approved entry or policy, and whether the per-address cap, total cap, expiry and marked-key rules of D12 hold under replacement and under a `lym peer offer` or approval."
  - "Follow the hub package names from a received or token offer through the approving record to the root step and the peer setup script: can text from the other machine reach a command that runs as root, and does the yes show every package that step installs?"
  - "internal/peercli/approve.go and lymnet/peerengine/record.go, pairing.go: is what the yes approves exactly what was shown, even if the service replaces the pending offer between the show and the answer; is the pairing code the same on both machines in every release-key case; is a key pinned only on a machine that trusts none; do the refusals of D13 all hold?"
  - "State shared between the running peer service and the peer verbs (pending store, peer record, keys, policy): are concurrent reads and writes safe across processes, and do the service's goroutines, listeners and links end and recover cleanly?"
  - "lymnet/peerservice/link.go, release.go and lymnet/farmlisten/update.go: does a link open and stay open only between approved peers, including after a peer is removed or its keys change, and is a release installed only when verified against the trusted key, newer and probed, with the restart only once idle (D16, PATTERN-lym-release)?"
  - "Ruling F29: do the two places that fill an offer's hub packages (discovery's hub facts reader and `lym peer offer`) give the same set, and is every line that tells the reader `lym peer start` installs a lacking package true for that package in each flow, the token flow included?"
  - "internal/peercli/join.go: does `lym peer join` name each side's lacks from facts it can actually read, start the peer service only where a `lym peer start` started it before, and approve or write no policy (D15)?"
  - "Card 13: do PATTERN-peer-join and the four shortened PATTERN lines match the record's declared text, is each dropped clause present unchanged in force in its background file, and do docs/gate-farm.md and the glossaries describe what the code does (D18)?"
  - "The tests named in the plan's acceptance-to-test decision and the three Loosened-Check trailers: does each test still assert what its name and criterion claim, and is each loosening forced by a decision in the record?"
---

Seed pass: no round has been judged.
The focus follows the record's security bounds (D12, D13, D16), where a received offer and a long-lived listener are the new exposure, then the rulings and documentation the diff has to match.
