---
format: 5
approved: false
language: go
---

# Plan: the peer service finds tailnet peers, pairs them by code, carries releases, and lym peer join

The peer service that `lym peer start` starts (peer-start-root-steps) gains discovery on the tailnet: it reads `tailscale status`, listens on its tailnet addresses alone, answers only its own tailnet user's untagged machines, and exchanges offers that carry the hubs D3's hub facts reader returns, holding them as pending offers that grant nothing (D12).
`lym peer approve <machine>` approves a pending offer by one yes at a terminal after both machines show the same pairing code, pinning the peer's release key on a machine that trusts none (D13).
Between approved peers the link stays open and carries signed releases both ways (D16), `lym peer join` names each side's lacks for the orchs (D15), the token flow stays for machines off a tailnet (D17), and the docs, glossaries and `PATTERN-peer-join` follow (D18).

## Card Index

1 — tailnet-status — `lymnet/tailnet` reads `tailscale status --json` over a recorded boundary and holds discovery to its own user's untagged peers
2 — offer-public-data — offers carry hubs and packages, may carry no release key and no host; the destination rule moves into peerengine
3 — pairing-code — both machines derive the same 26-character pairing code from the two offers
4 — pending-store — pending offers with per-address and total caps, expiry and marked keys
5 — approve-from-pending — Approve takes the pending offer, pins only where no key is trusted, records hub packages for the root step
6 — package-lines-name-peer-start — lines that send a hub's lacking packages to a hand-run apt-get name lym peer start, whose peer setup script now installs them
7 — hub-facts-reader — the hub facts interface in `lymnet/peerservice`, lym's reader in cmd/lym, netkit's stand-in and their contract test
8 — offer-exchange — discovery listens, dials and exchanges offers over farmwire; the route test admits the peer service
9 — peer-service-discovers — the peer service mode runs discovery with lym's hub facts reader
10 — release-link — a link stays open only between approved peers and carries verified, newer, probed releases both ways
11 — approve-by-pairing-code — `lym peer approve <machine>` shows the code and asks one yes at a terminal
12 — peer-join — `lym peer join <machine>` names each side's lacks and the approvals, starting only a peer service started before
13 — docs-glossary-pattern — gate-farm and overview docs, both glossaries, and `PATTERN-peer-join` with its background

## Shared Decisions

### Decision: package split

- **Decision:** discovery, the offer exchange, the link and the hub facts interface live in a new network-layer package `lymnet/peerservice`; the tailscale reader in a new network-layer package `lymnet/tailnet`; the pending store and the pairing code in `lymnet/peerengine`, beside the record and the offer.
  The peer service mode itself stays in `lymnet/farmserve`, where peer-start-root-steps put it, and calls `peerservice` as a farm-layer package may call the network layer.
  `cmd/lym#networkLayerPackages` gains both new packages, and `TestFarmRunRoute` admits `lymnet/peerservice/` as a farmwire speaker that carries no tier run (D2).
- **Rationale:** D2 places the peer service's discovery, pairing codes and release channel in the network layer and leaves the split to Plan; the network layer never imports the farm layer, so the farm-layer mode holds the network-layer service, never the reverse.
- **Applies to:** cards 1, 7, 8, 9, 10

### Decision: the tailscale boundary and its tests

- **Decision:** `tailscale` is an outside boundary reached by `lymnet/tailnet` alone, recorded from this machine's `tailscale status --json` (tailscale 1.106.4), whose parse a tier0 test runs over the recording and a tier3 contract test holds to the real program.
  This machine's tailnet holds no tagged node and no node of another user, so those states cannot be recorded here; the decisions over a status (`Discovers`, `Dials`, `Admits`) are a pure core, and their tier0 tests hand it built `tailnet.Status` values, the parsed form, with loopback addresses for the sockets a test binds.
  The tier1 meeting test runs over the recording itself, parsed by `tailnet.Parse`, with its addresses replaced by loopback ones, D12's recorded tailnet status.
- **Rationale:** PATTERN-test-stand-ins: one stand-in per outside boundary, recorded, below the one module that reaches it; a parsed value handed to a pure core is no recording of the outside answer.
- **Applies to:** cards 1, 8, 10

### Decision: offers, trust and the pairing code

- **Decision:** an offer may carry no release key; the code hashes both machines' names and public keys, ordered by key, and the one release key the offers name, so a pin by the first yes leaves the second machine's code unchanged.
  Pinning happens only in `Approve`, on a machine `lymrelease.Trusted` reports as trusting none, so a machine with its own release key never pins.
- **Applies to:** cards 2, 3, 5, 11

### Decision: test tiers

- **Decision:** each acceptance criterion's test sits at the lowest tier its modules run in, per PATTERN-test-speed, as peer-start-root-steps decided: the pending caps, the pairing code, the bind and admit rules and the peercli verbs run at tier0 over temp state and seams; meeting over real sockets, the hub facts contract over real hubs and the release flow over real `lym` builds run at tier1; the tailscale contract at tier3, by hand.
  The record's tier1 criteria for `lym peer approve`, `lym peer join` and D17 are met at tier0 by `TestPeerVerbs` and `TestPeerJoin`, which drive the cobra commands over the same engine a tier1 test would; the real terminal check behind the no-terminal refusal is `TestTheTerminalCheckTellsATerminalFromAPipe`'s, over a real pseudo-terminal.
  The guard that every production function is reached from a main runs only at upkeep, so a function a card creates for a later card's caller (cards 1, 7 and 8 for card 9) needs no allow-list entry.
- **Rationale:** a criterion's tier names where its slowest part must run; a verb over temp directories and recorded systemd needs no process of its own.
- **Applies to:** all cards

### Decision: acceptance criteria to tests

- **Decision:**
  D2: `TestFarmRunRoute` (card 8).
  D3: `TestFarmJobs_TheStandInAnswersAsTheGateDoes` (exists) and `TestHubFacts_TheStandInAnswersAsTheReaderDoes` (card 7).
  D12 meeting, re-read, no lease and dialled address: `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` (cards 8, 10), whose unchanged policy the farm server admits by alone, as `TestAdmitNamesTheShareOrTheCauseAndWayForward` holds.
  D12 caps, expiry and marks: `TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys` (cards 4, 5).
  D12 bind and refusals: `TestDiscoveryBindsOnlyTheTailnetAddressesItReadAndAnswersOnlyItsOwnUser` (card 8) over `TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers` (card 1).
  D13 code: `TestBothMachinesDeriveTheSamePairingCode` (card 3); D13 verb: `TestPeerVerbs` and `TestTheTerminalCheckTellsATerminalFromAPipe` (card 11) and `TestOfferRoundTripsIntoTheApprovingRecord` (cards 2, 5).
  D9 and D13 packages: `TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps` (card 5) and the reworded lines' tests (card 6).
  D15: `TestPeerJoin` (card 12).
  D16: `TestAPeerServiceInstallsOnlyAVerifiedNewerProbedReleaseAndPushesTheOneItHolds` (card 10).
  D17: `TestPeerVerbs`' offer-then-approve row with `--offer`, approving both ways (card 11).
  D18: read in review (card 13).
- **Applies to:** all cards

### Decision: tier0 budget

- **Decision:** the new and widened tier0 tests add about 1.9 s to one tier0 run: card 1 0.1 s, card 2 0.1 s, card 3 0.05 s, card 4 0.3 s, card 5 0.3 s, card 6 none, card 8 0.3 s, card 11 0.35 s, card 12 0.3 s; within the 60 s budget.
- **Applies to:** cards 1, 2, 3, 4, 5, 8, 11, 12

### Decision: PATTERN headroom

- **Decision:** card 13 fences `PATTERN-peer-join`'s declared line verbatim, after the four shortened lines the parent's `changes` decisions of 2026-12-18 declare.
  `PATTERN.md` is 15,522 bytes at the merge base and the headroom line is 15,564 bytes (95 % of the 16 KiB cap); the new line and its newline add 355 bytes, 313 past the line.
  The four `changes` entries, `PATTERN-gitrepo-client-boundary`, `PATTERN-owner-machine`, `PATTERN-agent-addressing` and `PATTERN-tent-exits`, save 368 bytes, and card 13 fences them ahead of its own line, so the card's own step never grows the overview past the headroom line.
  The detail each shortened line drops moves, unchanged in force, into its entry's background file on the same card.
- **Applies to:** card 13

## PATTERN changes

- `PATTERN-peer-join` — adds: Joining a peer: discovery only on tailnet addresses, granting nothing; only the operator's yes to `lym peer approve`'s pairing code approves, per hub; farm keys only via sshd's `AuthorizedKeysCommand` for the farm user; a root step never runs a file the farm user can write. (test)
- `PATTERN-gitrepo-client-boundary` — changes: Running git or writing remote-tracking refs: via gitexec/gitrepo; lym hooks only, no repo programs; only gitrepo/dotgit parse git output; fetch/pull/push under the remote-refs lock. (test)
- `PATTERN-owner-machine` — changes: Starting, resuming, pushing or landing a run, or picking a pair's parent: only on the entry's owner machine, read via hubgeom's `ParentOf`; after absence, a catch-up from origin first.
- `PATTERN-agent-addressing` — changes: Naming or messaging an agent: names via `internal/agentname`, messages only through creel; authority only for a trusted hub's or approved machine's orch. (test)
- `PATTERN-tent-exits` — changes: Reaching out of a tent: network only via tenter's proxy; no lym credential readable; Slack within creel's daily budget; mail to untented strands only to its own hub's orch; no GitHub write but the host's `webster-reset` push. (test)
