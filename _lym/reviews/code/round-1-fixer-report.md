---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Farm.Machine can differ from the approved name (the farm user has its own machine file), so the pairing carries the sender's name for the farm and the Hello echoes it. The listener also closes a farm naming another peer, since a held old farm would otherwise block the chosen one. The rig needs no machine name of its own."
  - id: F2
    disposition: fixed-differently
    reason: "The paired destination is taken when gate.farm.peers is empty, without also requiring PeerNoneApproved: that extra condition refused a second hub on a linked machine, whose choice is PeerSSHUnmatched."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Comparing the grant's share.slots to answer.Slots let a small queued request pass a lowered cap beside leases already held, so the peer's total holdings are compared with the current cap."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The way forward does not name gate.farm.peers' order: an --ssh match already counts first, so the two differ only when the asked machine is no approved peer. It names passing the chosen destination, or approving the asked machine."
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
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
---

# Fixer report, round 1

## What changed

- **F1.** `Pairing.Farm` and `Hello.PeerName` carry the sender's name for the farm.
  `listenerLeaser.Farm` and `startFarmOverSSH` compare it with the chosen peer.
  The listener holds the chosen peer's farm, or one that names none, and drains once another peer is chosen.
  A farm that names none gets no run; the server reconnects once a pairing names it, and a background start is due.
- **F2, F9.** `pair` and the background join take the paired machine only with `gate.farm.peers` empty.
  An `--ssh` other than the chosen peer's destination is kept and starts nothing.
- **F3.** A farm-user machine with a policy directory writes the file in every mode; `serve on --help` says so.
- **F4.** The RAM root sweep removes a tree store at `trees/<hub>`.
- **F5.** `farmkit` writes records and policies through `MakeOffer`, `Approve`, `Revoke` and `SetServing`.
- **F6.** The policy recheck wakes on the file, backs off to a minute, and is listed in the pattern and its test.
- **F7, F11, F17.** A queued grant is judged against the peer's holdings and the policy as it then reads.
  A refused peer's report holds 0 slots.
- **F8.** A report of 0 slots weighs as no free slot, and the pick line names no wait for it.
- **F10, F18, F25.** The peer causes name steps that can be followed.
- **F12, F13, F14, F15.** Docs, help text and comments.
- **F16, F19, F20.** `peercli` refuses an unusable offer destination, lists an approved peer once and uses `ParseDestination`.
- **F21, F22, F23, F24.** Exclusion reason, grant deny, stripped origin credentials, redundant test deleted.
  F24 carries a `Loosened-Check` trailer.

## Verification

The gate over the changed packages, tiers 0 and 1 with guards, was green.
`TestNextestJUnitContract` was skipped there, since cargo is not on PATH.
After the last commit, which only adds a step to `TestFarmPair`, that test passed alone and `./internal/gatecli` passed tier0 with guards.

## Red checks

Each test below failed with the code it covers broken, and passed once restored.

| Test | Failure seen |
| --- | --- |
| `TestSweepRemovesATreeStoreAnEarlierBuildKept` | `cacheItems()` returned `not a directory` |
| `TestChooseMachine` no-slot row | farm wait 0 |
| `TestPeerVerbs` new rows | unusable offer accepted, revoked entry listed, no several-match line |
| `TestRows_PatternsDenyAndAllow` new row | `serve --envelope on` not denied |
| `TestPolicyFileFollowsEveryChange` new row | `PolicyInRecord` for a farm-user machine |
| `TestOfferRoundTripsIntoTheApprovingRecord` | credentials kept in the origin |
| `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads` | grant above the policy; refused peer reported slots |
| `TestALeaseThatWaitedUnderACapSinceLoweredStaysQueuedUntilItFits` | two holders under a cap of 1 |
| `TestAPairingThatRenamesTheFarmClosesTheHeldConnection` | connection stayed open |
| `TestAListenerOfOnePeerHoldsItsFarmAndOneThatNamesNoPeer` | unnamed farm not admitted |
| `TestListenerLeaserFarm_AFarmOfAnotherPeerThanTheChosenOneIsRefused` | no error, and no unnamed-farm cause |
| `TestLocalPickLineOfAFarmWithNoSlotNamesNoWait` | the sentinel wait printed |
| `TestListenerDrain`, `TestListenerDrainCause` new rows | no drain |
| `TestFarmPair` new steps | unlisted farm written, `--ssh` overridden, second hub refused |
| `TestPeerLinkDecidesWhichRunsReachAFarm` cap step | second run never queued |
| `TestPeerLinkDecidesWhichRunsReachAFarm` other-peer step | the farm was not turned away |

## Self-check

| Lens | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| fix-code-correctness | 1, old farm turned away before its update | BLOCKING | fixed-differently: an unnamed farm is held, and also reconnects once named |
| fix-code-correctness | 2, lowered cap passed by a queued grant | MEDIUM | fixed |
| fix-code-correctness | 3, `--ssh` way forward cannot be followed | MEDIUM | fixed |
| fix-code-consistency | 1, `farmdoc.go` pair text stale | MEDIUM | fixed |
| fix-code-consistency | 2, paired-machine fallback text stale | MEDIUM | fixed |
| fix-code-consistency | 3, SSH session still said to go to `gate.farm.ssh` | MEDIUM | fixed |
| fix-code-consistency | 4, listen and drain contracts incomplete | MEDIUM | fixed |
| fix-code-consistency | 5, `farm start` help stale | LOW | fixed |
| fix-code-consistency | 6, `farmlisten` state record doc stale | LOW | fixed |
| fix-proposal | 1, same as correctness 1 | BLOCKING | fixed-differently, as above |
| fix-proposal | 2, second hub no longer paired | MEDIUM | fixed |
| fix-proposal | 3, same as correctness 3 | MEDIUM | fixed |
| fix-proposal | 4, same as correctness 2 | MEDIUM | fixed |
| fix-proposal | 5, sentinel wait printed | LOW | fixed |

Every lens returned a report.
The consistency lens left three sets unchecked; a search of `docs`, the peer CLI and the hub view afterwards led to the `serve on` help change.

## Disputed

None.

## Deferred

None.

## Rulings

None.
