---
dispositions:
  - id: F1
    disposition: to-parent
    reason: "F1 asks each side of a discovery exchange to prove it holds the private key of the public key its offer names, and to key later frames with a secret derived from an ephemeral X25519 pair. No fix round builds it. It changes the frozen PeerHello and PeerOffer messages that lymnet/farmwire/doc.go declares never to change, so it needs new frame types or a bump of ProtocolVersion. It also needs a rekey step in lymnet/farmwire/conn.go, since Handshake starts a heartbeat goroutine on the connection and cannot run twice on one net.Conn. The review itself marks that second Handshake as unverified. It adds exported sign and verify functions to lymnet/peerengine, and it changes the exchange in lymnet/peerservice, the raw-peer helpers of lymnet/peerservice/discovery_test.go and meeting_integration_test.go, and the farmwire and peerservice docs. The parent must decide the wire design: new frame types or a version bump for the signed hello and offer, and whether the later frames are rekeyed in farmwire or the exchange moves to a new handshake. The parent records that decision, and a fix round then builds it. Until then D12's rule that a link stays open only between approved peers does not hold against a host that replays another machine's public key."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
---

# Fixer report, round 1

Every finding but F1 is fixed. F1 goes to the parent.
The final tree passes `lym gate test --guards --upto 1` over the changed packages.
The `lymnet` packages are a separate module, so the gate takes them by import path, as in `github.com/Knatte18/lymnet/peerservice`.
A target written as `./lymnet/peerservice` runs no test of them.

## Changes

- F2, F3 (`lymnet/peerengine/offer.go`, `lymnet/peerengine/peerengine_test.go`): `ReadOffer` refuses a hub origin with a rune `unicode.IsPrint` rejects, naming the offering machine, and stores the release key in its canonical encoding.
  `packageNamePattern` is `^[a-z0-9][a-z0-9+.-]*[a-z0-9+.]$`.
  The rows are in `HubsReadBackAndAPackageThatIsNoNameIsRefused`, which now loops over a shell package, an `openssh-server-` package and an origin with ESC and a newline.
  The self-check also found the same pattern in `internal/langtable/machine.go`, which now refuses a trailing hyphen as well.
- F9, F10, F11, F14, F18, F19, F22 (`lymnet/peerengine/record.go`, `lymnet/peerengine/pending.go`, `internal/peercli/approve.go`, `internal/peercli/verbs.go`, `internal/peercli/link.go`, `internal/peercli/cli_test.go`, `cmd/lym/hubfacts.go`, `internal/gateslot/farmfacts.go`):
  - `Approve` keeps a kept hub's recorded packages when the offer does not list it.
  - It removes every pending offer of the approved machine after a token approval too, and runs the pin, the unmark and the removal all before it returns, joining their errors.
  - `approvePending` trims each `--hubs` value and strips credentials. A plain yes keeps the hubs the record accepts, unless a farm-user key change revokes them.
  - The shown text lists each hub the yes stops accepting, and marks a kept hub the offer lacks.
  - `undeclinedHubs` compares packages sorted.
  - `runApprove` and `approvePending` call `SyncLinkLine` through `approvalFailure` whenever the failed `Approve` returned a record that holds the peer.
  - `runApprove` sets `release_note` when neither machine trusts a release key.
  - `gateslot.Config.OfferPackages` replaces `offerPackages` and `farmPackages`.
- F4 (`internal/peercli/cli.go`): the `--hubs` help names the default of each approval path.
- F12, F13 (`internal/peercli/join.go`, `internal/peercli/join_test.go`): `joinLacks` names a non-approving meeting whenever one exists, and the token flow only when none exists and this machine does not discover. `joinApprovals` takes the pending offers.
- F15 (`lymnet/farmwire/conn.go`, `lymnet/peerservice/exchange.go`): `Conn.SetSilence` and a one-minute `linkSilence` once the offers are traded.
- F16, F17, F23 (`lymnet/peerservice/discovery.go`, `lymnet/peerservice/link.go`, `lymnet/peerservice/doc.go`):
  - `refresh` closes each link the new status does not admit, and every link when no discovery runs.
  - `dialAll` takes an `again` flag. A Kick during a round makes the round run once more, and the timed read never sets the flag, so unreachable peers cost one round a minute.
  - `noteExchange` keys its warning by the peer's address.
- F5, F20 (`docs/gate-farm.md`), F6, F21 (`docs/overview.md`), F7 (`pattern/PATTERN-daemon-wakeups.md`), F8 (`pattern/PATTERN-peer-join.md`): the sentences the findings name.

Red-checks, each run with `lym gate test --tier 0` and the package's import path or path, a filter after `--`, and the report showing the test ran and failed:

- `TestOfferRoundTripsIntoTheApprovingRecord/HubsReadBackAndAPackageThatIsNoNameIsRefused` failed on the `APackageWithATrailingHyphen` and `AnOriginWithEscapesAndALine` rows with the old pattern and the origin check off.
- `TestPeerVerbs` failed on three subtests: the removal of pending offers by a token approval (`cli_test.go:272`), the no-release note (`cli_test.go:411`) and the plain-yes and padded `--hubs` test (`cli_test.go:380`, `:383`, `:394`), each with its code broken.
- `TestPeerJoin` failed on `AMachineThatDoesNotDiscoverNamesAMeetingThatDoesNotApprove` and `AnApprovedPeerWithAPendingOfferNamesTheApprovalHere` with the old switch order and the old approval condition.
- All breaks were restored, and `git diff` was empty before the next commit.
- The follow-up edits after the self-check (the "accepted before" mark and its assertion at `cli_test.go`) were not red-checked by a second break.
- F14, F15, F16, F17 and F23 have no test. None broke before, and none guards data loss under the test-economy rule.

## Disputed

None.

## Deferred

None.

## Handed to the parent

- F1, a `design` finding: see its `reason` in the frontmatter.

## Rulings

No ruling reached this round.

## Self-check

- fix-code-consistency, MEDIUM: `internal/langtable/machine.go` held the same package pattern without the trailing-hyphen refusal. Fixed with my own change, which keeps one-character names the table accepts.
- fix-code-consistency, LOW: `lymnet/peerservice/doc.go` omitted the status-change closes and the Kick during a round. Fixed.
- fix-proposal, LOW: a timed read set `redial`, so seven or more unreachable peers made back-to-back rounds. Fixed with my own change: only a Kick passes `again`.
- fix-proposal, LOW: a plain yes keeps a hub the peer stopped offering, and the text did not say so. Fixed with my own change: the text marks a kept hub the offer lacks, and the plain yes keeps it as the review asked.
- fix-proposal, LOW: after a farm-user key change the text showed recorded packages the approval resets. Fixed with my own change: the text shows none for a revoked peer's hubs.
- fix-proposal, LOW: no test covers the close on a status change (F16). Disputed nothing and added no test: the test-economy rule admits a test only for a case that broke before or guards data loss.
- fix-code-correctness: no findings.
