---
dispositions:
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

F1, F2 and F3 are `decision`-class findings held by the parent; this report leaves them out.

## Changes

- F4, commit `e23181ea5`: `Status.Discovers` and `Status.ownUntagged` in `lymnet/tailnet/status.go` return false when `Self.UserID` is 0.
  Row `StatusWithNoUserIDAdmitsAndDialsNoPeer` added to `TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers`.
  Red-checked: with both guards removed, the row failed on `Discovers() = true`, `Dials() = [100.64.0.2]` and `Admits(100.64.0.2) = true` (tier 0, `lym gate test --tier 0 ./lymnet/tailnet`).
- F5, commit `884c726cf`: `debianPackagePattern` in `internal/langtable/machine.go` is now `^[a-z0-9][a-z0-9+.-]*[a-z0-9+.]$`.
  No langtable test row or shipped language row names a one-character package; the gate passes.
- F6, commit `a8e6e8159`: `ownOffer` in `lymnet/peerservice/exchange.go` leaves out a hub whose packages are not valid names and warns once under `hub-packages:<origin>`.
  `ValidPackageNames` is exported from `lymnet/peerengine/offer.go`.
  A step added to the first subtest of `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`: an invalid hub is added and a valid hub's package changes, wanting the changed valid hub pending on the peer.
  Red-checked: with the filter disabled, the step failed with `an invalid hub left out: pending offers of beta = 0; want 1` (tier 1, `./lymnet/peerservice`).
- F7, commits `a8e6e8159` and `a92d6aff6`: `MakeOffer` in `lymnet/peerengine/offer.go` calls the new `ensureUnmarkedKey` in `lymnet/peerengine/pending.go`, which makes the key and clears its mark in one `records.UpdateJSON` on the pending lock, then calls `BuildOffer`.
  `unmarkKey` stays: `Approve` in `record.go` still uses it.
  No test provokes the window, as the review noted; the sequential case stays covered by `PastTheCapOnMarksTheOldestUnusedKeyGoes`.
  The follow-up commit answers a self-check finding: `MakeOffer` checks the packages first through `checkRequestPackages`, so a refused request makes no key.

Gate: `lym gate test --guards` over the changed packages and `--tier 1` over `lymnet/peerengine`, `lymnet/peerservice` and `internal/peercli` passed on the final tree.
`lym loom lint-comments` passes.

Flake seen, unrelated to a changed line: `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` failed in 2 of about 8 tier-1 runs, once at `meeting_integration_test.go:376` ("alpha dialled no one after its timer fired") and once at `:434` ("beta records alpha's fresh offer: the awaited record did not appear"), both steps this round did not change; the same runs pass on rerun.
I did not run the test at an earlier commit, so I cannot say whether the flake predates this round.

## Self-check

- fix-code-correctness, LOW, `MakeOffer` made a key and wrote the pending store before refusing an invalid request: fixed-differently — the packages are checked first, so a refused request makes no key; the pending store is still written, see the next line.
- fix-code-correctness, LOW, F7's lock hold has no test: fixed-differently — no test added, since the window has no deterministic trigger and the review listed it as unverified; no change.
- fix-proposal, LOW, same key-before-refusal finding as the first line: merged into it, fixed as above.
- fix-proposal, LOW, `ensureUnmarkedKey` always writes the pending store: disputed, `every fix worse` — reading the store first to skip the write is the read-then-update that left the window F7 names, and `DiscoveryKey` writes the same store (`lymnet/peerengine/pending.go:159`).
- fix-code-consistency: reported, no findings.

## Disputed

- Self-check finding, fix-proposal LOW, `ensureUnmarkedKey` always writes the pending store. Ground: `every fix worse`.
  Skipping the write needs a read of the store before the update, which is the separate read and update F7 removes.
  Evidence: `lymnet/peerengine/pending.go:159` (`DiscoveryKey` writes the same store under the same lock).

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
