---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "Both added sentences say that callers which proved a key left the unmarked files, since a file left by a caller that proved none still has its mark and is counted."
  - id: F7
    disposition: fixed
---

## Changes

- F1: `copyPeerKey` runs inside the update of the pending store, so it takes the store's lock before the key's lock.
  The facts the fix left unverified: no test asserts that a machine has no pending store.
- F2: `keepPeerKey` makes the key and drops its mark in one update.
  `LearnPeer`, `AdmitPeer` and `Join` use it, and the earlier `unmarkKey` calls of the latter two are gone.
- F3: `dropMarkedPastCap` keeps the mark of a key it cannot remove and goes on to the next oldest.
  `DiscoveryKey` and `markProved` store the marks and then return the removal errors.
- F4: `pattern/PATTERN-peer-join.md` and `lymnet/peerengine/doc.go` state what a block does to a mark.
  `_lym/landing/summary.md` made the same claim and now agrees; `lym loom validate-description` passed.
- F5: the WSL bound names `TestLearningAPeerFollowsItsProvenKey` for both bounds.
- F6: `docs/security.md` and the pattern file name the key files that stay uncounted.
- F7: the comment on `PeerPendingName` says which keys the store holds.

No test was added or changed, so no test was red-checked.
`lym gate test` passed over `./lymnet/peerservice` and `./lymnet/peerengine` on tier0 and tier1 after the code fixes,
and `lym gate test --guards` passed before each commit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW: the F6 sentences overstated which old key files carry no mark; fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
