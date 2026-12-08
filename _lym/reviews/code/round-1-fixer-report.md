---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The entry's task head is followed inside gateWatched in internal/landingshed/finalize_join.go, not in gateAndFix in finalize.go: finalize.go sits at its line-length ratchet in cmd/lym/filelength_test.go, and gateWatched already knows the gate is a lone leader's (one member) and watched. It compares the entry's head with the task head directly instead of reading fz.mergedUpToDate. A failed read or write turns the watch off and keeps the mark, rather than clearing fz.join.watch, so the gate still runs and a joining run pre-verifies as before. The unverified fact holds: BuildLandingChain merges a head that already holds the base cleanly, since MergeTree(base, head) is clean and HoldsWork(base, head) is false (internal/fabricengine/landingchain.go)."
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
---

# Round 1 fixer report

## Changes

- **F1** (95a93d7bb, fixed differently): `followTaskHead` in `internal/landingshed/finalize_join.go` has the run's queue entry name the task head as it stands.
  `gateWatched` calls it before a lone leader's watched gate, so the batch taken again after a stop lands the head that the locked merge-in left.
  The new phase `ARunJoiningALoneLeaderWhoseLockedMergeMovedItsHeadLandsWithItInOneChainGate` in `TestFinalizeQueue_LandsABatch` moves the parent between the lock-free merge and the lock.
  Red-checked: with the call removed it failed with two gate runs (the chain gate, then the lone gate on the branch), and `mergelate.txt` was not landed.
- **F2** (95a93d7bb): the new phase `ARunJoiningWhileABatchsChainGateIsYoungLandsInTheRebuiltChain` stops a two-run chain gate with a third run.
  It asserts one completed gate run over the three-run chain commit, and all three runs landed.
  Red-checked: with the `fz.join.joined` check in `leadBatch` removed it failed with no completed gate run, the leader landed on the cancelled two-run chain, and `chainlate` not landed.
  The young-gate call and the stalling gate step move into the helpers `callJoiningWhileYoung` and `stallOnce`, which the existing lone-gate phase now uses too.
  `callJoiningWhileYoung` fails the phase if the call ends before its gate is young, instead of hanging.
- **F3** (95a93d7bb): that commit carries the `Root-Cause:` trailer the fix names.
- **F4** (dddee0131): the join watch entry in `pattern/PATTERN-daemon-wakeups.md` says the watch reads from the gate's start until `landing.batch_restart_min` has passed and once at that time.
  It also says the watch is listed like the batch wait, which its minutes bound, so its poll stays fixed.
- **F5** (820b2e49d): `internal/landingshed/doc.go` and `pattern/PATTERN-landing.md` say a leader marks the first gate it runs after each take of its batch.
- **F6** (df6eb42fb): the `LandingQueueDirName` doc names the gate mark.
- **F7** (c2aac8901): the overview's `internal/landingqueue/` line names the gate mark.
- **F8** (8c513f14d): the `.lym` cache list in `pattern/PATTERN-lym-files.md` names the gate mark.
- **Self-check** (c59c34ed7): the same narrowing as F5 in `docs/overview.md`'s Finalize paragraph and in `contracts/orchrole/role-landing-halts.md`.

Checks: tier0 over `./internal/landingshed` and `./internal/lymdirs` passed.
Tier1 `TestFinalizeQueue_LandsABatch` passed with every phase.
`lym loom lint-comments` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the overclaim F5 fixed also stood in `docs/overview.md` and `contracts/orchrole/role-landing-halts.md`. Fixed as proposed, in c59c34ed7.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
