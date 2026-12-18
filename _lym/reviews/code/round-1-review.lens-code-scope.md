```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. For each change I give the decision it traces to, and for each decision the changes that build it.

**Per change → decision**
- `lymnet/tailnet` (reader, `Discovers`, `Dials`, `Admits`, recording, contract test) → D12; the status-recording test seam is the plan's "tailscale boundary" decision.
- `lymnet/peerservice` (`discovery.go`, `wsl.go`, `exchange.go`, `hubfacts.go`, `meeting.go`) → D12 and D3. The `InWSL` kernel-release check traces to the ahead-align entry "InWSL also reads the kernel release".
- `lymnet/peerservice` (`link.go`, `release.go`), `farmlisten.HeldRelease` and `SendRelease`, `farmwire.SetSilence` → D16 and D12 ("a link stays open only between approved peers").
- `farmwire` frames `FramePeerHello`, `FramePeerOffer` and `FramePeerLink`, plus the `TestFarmRunRoute` admission → D12 and D2.
- `farmserve/peerservice.go` (discovery wiring, restart on install, `-test-*` flags) → D12 and D16. The `-test-*` flags are forced by D3's rule that release tests run through `lymbin`.
- `peerengine` `offer.go`, `OfferHub`, hostless offers, `OfferLogin`, `SSHDAnswers` → D12 and the D13 offers-with-no-release-key change.
- `peerengine` `pending.go`, `DiscoveryKey` and `unmarkKey` → D12 (caps, expiry, marked keys).
- `peerengine` `pairing.go` → D13.
- `peerengine` `record.go` (`Approve` from pending, pin on trusting none, hub packages) and `start.go` (packages in the setup script and `LackingRootSteps`) → D13 and D9, via "a hub's OS packages are approved with the hub".
- `peerengine` `Declined` hubs, `DeclinedHub` and `withDeclinedHubs` → none (finding S1).
- `peercli` `approve.go`, `verbs.go`, `cli.go`, `link.go`, `list.go` → D13 and D12 (the approve verb, the offer verb, the way-forward text).
- `peercli/join.go` → D15, plus the ahead-align entry "peer join reads lacking root steps through peercli's helper".
- `cmd/lym` `hubfacts.go` and its contract test, `farm.go`, `gateslot.OfferPackages` → D3 and F29. The `farm.go` wiring is forced.
- `gatecli` lacking lines, `farmpeer.go`, `farmserve/provision.go` text, and the doc comments in `gateslot`, `langtable` and `farmserve` → F29 and the ahead-align entry on `farmInstallCommand`, with the `farmpeer.go` text forced by D13's "no release trust needed". The same covers the plan's card 6.
- The `langtable` `debianPackagePattern` trailing-hyphen fix and the matching check in `peerengine` → none directly; it is a review fix that guards the root script (PATTERN-peer-join "a root step never runs…"). Forced, no finding.
- `docs/gate-farm.md`, `docs/overview.md`, `docs/languages.md`, `docs/rust-hub.md` and both glossaries → D18, and forced by the package-line change. The removal of the `gate.farm.slots` retirement text is in D18's criteria.
- `daemonwakeups_test.go` and `networkmodule_test.go` lists → forced.
- `PATTERN.md`, the new `PATTERN-peer-join.md`, the four shortened entries and their background files → declared PATTERN changes.
- Background edits to `PATTERN-daemon-wakeups`, `lym-files`, `lym-release`, `network-module` and `test-stand-ins` → forced by the new loops, files and stand-in.
- The `farmlive` two-service release test → D16.
- The creel machine-mail move → not built, as F14 requires. F15 asks for no code.

**Per decision → builders**
- D2: route test and layer-list edits.
- D3: `hubfacts.go` plus `netkit` `HubFactSets` and `StandInHubFacts`.
- D12: `tailnet`, `peerservice`, `pending.go`, the offer changes and the frames.
- D13: `pairing.go`, `Approve` and `approvePending`.
- D15: `join.go`.
- D16: `link.go`, `release.go`, `HeldRelease`/`SendRelease` and the `farmlive` test.
- D17: no new code; the token paths are kept, and the `--offer` rows of `TestPeerVerbs` cover it.
- D18: the docs and the glossaries.
- Every Added-after-Discussion entry has a builder or is record-only (F14, F15).
- No decision is left without a builder.

**Findings**

- S1. LOW, class `scope`. Location `lymnet/peerengine/record.go` (`Peer.Declined`, `DeclinedHub`, `withDeclinedHubs`) and `lymnet/peerservice/exchange.go:239-266` (`hubAnswered` over `Declined`). The peer record (`peers.json`) gains a persisted `declined` list, and discovery's re-pending rule reads it. No D12, D13 or Added entry asks for this. D12 says only that a pending offer is replaced, and D13 says the approval shows the hubs. The change is plausibly needed to stop a declined hub re-queuing every exchange, and it is tolerant-record-safe, but the record never settles it. Fix: either keep it and have the parent record the need with a ruling, or drop `Declined` and let a declined hub re-pend. Class `scope` is meant as unrequested scope, not a missed call site.

- S2. LOW, class `scope`. Location `lymnet/peerservice/link.go:398-425` (`frameRate`, `frameBurst`, `takeFrame` rate refusal and `credit`). Per-link rate limiting of offer and link frames, and ending a link on a faster peer, is not in D12 or D16. D12 asks only for the 64 and 8 caps, expiry and the one-per-address eviction rule. The limit does bound a flood from an approved peer, but no decision asks for it. Fix: have the parent rule it in, or remove it.

No other change lacks a decision.

**Tool calls:** none. My context already held every piece.

Throwaway repositories created: none.
