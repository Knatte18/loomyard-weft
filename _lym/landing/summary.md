# Peer service finds tailnet peers, pairs by code, carries releases

## What changes

The peer service, a `lym farm` mode started by `lym peer start`, now finds peers itself, pairs with them by a code, and carries releases.

- **Discovery.**
  A new `lymnet/tailnet` package reads `tailscale status --json`.
  The service re-reads it each minute and whenever the last read failed.
  It listens on the machine's tailnet addresses alone and dials each online peer of the same tailnet user.
  It answers a connection only from an address that status lists for a peer of its own `UserID`.
  Tagged nodes are neither dialled nor answered, since a tagged node's `UserID` names its creator, not the identity it runs as.
  A machine without `tailscale` runs no discovery and keeps the token flow.
- **WSL.**
  A distribution cannot run the Windows host's `tailscale`.
  It listens on the address the host's port proxy reaches and dials no one.
  Its offer leaves the host out, and the machine that dialled it fills in the address it dialled.
  `lym peer offer` with no `--ssh` puts the SSH destination in its token, and in a distribution says that `--ssh` must give the host.
  `peerservice.InWSL` detects a distribution by `WSL_DISTRO_NAME`, the `WSLInterop` file, or `microsoft` in `/proc/sys/kernel/osrelease`.
- **Offer exchange.**
  Two services that meet exchange offers, which carry the hubs each machine has with `gate.farm.enabled` on,
  each hub's origin, peers and OS packages, and the machine's SSH destination.
  A hub's packages are its `gate.farm.packages` plus the system packages of its farm language and its `gate.farm.toolchains` languages.
  Each side records the other's offer as pending.
  An offer grants nothing and never changes an approved peer's entry.
  An offer under an approved peer's name with other keys waits for a new approval.
- **Pending store.**
  It is keyed by machine name and public key, and a newer offer replaces the older one.
  It holds at most 64 offers and at most 8 per source address, and an offer expires 7 days after it was last exchanged.
  An address at its cap loses its own oldest offer, and a full store refuses another address's offer.
  A key made by discovery carries a mark, which an approval or a `lym peer offer` for that peer removes.
  A key outlives an expired or evicted offer; past 256 marked keys the oldest with no pending offer goes.
- **Approval by pairing code.**
  `lym peer approve <machine>` with no `--offer` takes the pending offer for that machine.
  It refuses with no terminal, inside a tent, under a strand, and while two pending offers name the machine.
  It shows the pairing code, the hubs it opens by origin, the slot cap, each hub's OS packages,
  and the peer's release key when this machine trusts none.
  One yes approves and pins that key.
  The code is the first 130 bits of a SHA-256 over both machines' names and public keys, ordered by key, and the shared release key.
  It is shown as 26 base32 characters, and both machines derive the same one.
  An offer may now carry no release key.
  An offer whose release key differs from the trusted one is still refused.
  `--offer <token>` keeps the manual path.
- **`lym peer join <machine>`.**
  It reports what each side lacks, root steps included, and names the approval to give on each machine.
  It starts the peer service here only when a `lym peer start` started it here before.
  It approves nothing and writes no policy, runs under a strand, and refuses inside a tent.
- **Releases.**
  Linked peers carry signed releases both ways.
  The service pushes a newer verified release it holds.
  It installs one only when verified against the trusted key, newer and probed, then restarts on it once idle.
- **Hub facts reader.**
  `lymnet/peerservice` declares an interface, which `cmd/lym` implements on `hubregistry` and `configengine`.
  The service asks it at each exchange and approval.
  A test double in `lymnet/testkit/netkit` stands in for it, and `cmd/lym/hubfacts_integration_test.go` holds the two together.
- **Route test.**
  `farmwire`'s route test admits the peer service as a speaker that carries no tier run.
- **Off-tailnet paths.**
  `lym peer offer`, `lym peer approve --offer`, the SSH transport and `gate.farm.ssh` are kept and tested.
- **Docs.**
  `docs/gate-farm.md`, `docs/overview.md` and both heddle glossaries describe the above, and add the network module, pairing code and peer service terms.
  `pattern/PATTERN-peer-join.md` is new.
  Four existing entries in `PATTERN.md` are shortened to make room, with the dropped detail moved to their background files.

Creel's machine mail stays on its Slack relay; this change adds no mail channel.

## Design decisions

- The pairing code covers the release key both machines trust once approved, so the first yes may pin it without changing the code the second machine shows.
- Only a machine that holds neither a pin nor a release key of its own pins on the yes,
  since `lymrelease` trusts a machine's own key and a pin would otherwise replace its own trust root.
- A link and a release push go to whoever claims an approved peer's name and public key, and no proof of key possession is built.
  Off WSL only the operator's own untagged tailnet machines can reach the service.
  In WSL the port proxy hands the service every connection, so the user check cannot hold, and all sources share the one 64-offer cap.
  A flood there can push out a genuine offer, and later its key, so an approval then needs repeating; the token flow with `--ssh` avoids it.
  A received release still installs only once verified, newer and probed.
- The peer service mode keeps `-test-listen`, `-test-peer` and `-test-recheck` flags, which bind and dial loopback addresses alone.
  They let a test run two peer services on a production `lym`.
- After a failed tailnet status read other than a missing `tailscale`, the last good status, its listeners and its links stand until a read succeeds.

## To check by hand

- Run `lym peer start` on two tailnet machines, one of them a WSL distribution, and confirm that they list each other as pending,
  that `lym peer approve` shows the same pairing code on both, and that `lym peer join` names the right lacks.
- Push a newer release from one linked machine and confirm that the other installs it and restarts once idle.

## Merge danger

**Door:** one-way
**Blast radius:** lymnet
