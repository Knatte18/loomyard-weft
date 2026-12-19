---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed premise and content stand, but both proposed lines passed the 120-character line limit: the first sentence now reads \"through tenter's proxy, which vets every address\", and the second is split into two sentences."
  - id: F2
    disposition: fixed
---

## Changes

- F1 (fixed differently), `docs/tenter-network.md`, "What the block bounds": the closing paragraph says no host loopback, LAN or metadata address is reached through tenter's proxy, and that `local_tcp: allow` opens TCP on the program's own `lo` alone, which holds none of the host's loopback services.
  Commits `bddc860e5` and `88d26c0cf`; the second shortens the first sentence after the self-check.
- F2 (fixed as proposed), `docs/hub-view.md`: the reason tenting keeps a run's agent from the view server names the host loopback and the program's own network namespace, with the line broken after the colon.
  Commit `37f52ce01`.

The review findings' fixes added or changed no test.
Each of their commits followed a passing `lym gate test --guards`.

### Gate finding, after the review fixes

The verify command failed `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending/RecordsOffersThatNeedApprovalAndGrantsNothing` with "alpha dialled no one after its timer fired".
It is a race in the test, not caused by this task's changes: a timed read starts no dials while an earlier round still runs, and the test fired the next read as soon as that round's connections closed.
`lymnet/peerservice/meeting_integration_test.go` now fires the read again, one second apart, until its effect shows, at each site that follows an earlier round.
`discovery.go` is unchanged.
Commit `2783b384d`, which carries a `Loosened-Check` trailer.

- Reproduced with a temporary 500ms sleep after the dial round in `discovery.go`: four subtests of that test failed (tier1).
- With the sleep still in place, the changed test passed (tier1); the sleep was then removed.
- On the restored code, `lym gate test --guards ./lymnet/peerservice` and `lym gate test --tier tier1 ./lymnet/peerservice` passed.
- Red-check: with the timed read's dial removed from `discovery.go`, four subtests failed, at "alpha dials: no fired read had its effect", "alpha dialled no one after its timer fired" and "each records the other's offer" (tier1); the line was then restored, and the tree showed no diff.
- The whole verify command was not rerun.
- This commit came after the self-check, so no fork checked it.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, fixed-differently: the first sentence of F1's paragraph passed the line limit.
  It is one shorter sentence rather than the two the fork proposed, in `88d26c0cf`.

## Disputed

## Deferred

## Handed to the parent

## Rulings
