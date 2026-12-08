---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "gateWatched now calls followTaskHead for a watched gate of one member, which rewrites the leader's entry to the task head the locked merge-in left, so takeBatch, BuildChain and landPrefix's atEntryHead all see that head. BuildLandingChain merges it cleanly: HoldsWork(base, head) is false and MergeTree(base, head) has base as its merge base. The new phase ARunJoiningALoneLeaderWhoseLockedMergeMovedItsHeadLandsWithItInOneChainGate passes at tier1 with one gate run over the chain and both runs landed."
  - id: F2
    status: resolved
    answer: "ARunJoiningWhileABatchsChainGateIsYoungLandsInTheRebuiltChain stops a two-run chain gate with a third run. Without the fz.join.joined check in leadBatch, the cancelled gate's empty reason would pass and landPrefix would land the two-run chain. leadQueued would then land the leader as held, and chainlate would keep no outcome. The phase's requireOutcome(chainlate, landed) and its assertion of exactly one recorded gate run would both fail."
  - id: F3
    status: resolved
    answer: "Commit 95a93d7 carries a Root-Cause trailer that names the defect the diff removes: a lone leader's gate that no run queued seconds later could enter, and the waiting run pre-verifying against the tip the leader was about to move."
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
---

Round 2 reviews the fixes for round 1's findings over `git diff 662f724f226ffb5327d5ad0c52e0cf9f947bd34b..HEAD`, judged against the board entry for issue #404.
The diff does what the entry's Expected section asks: a run that arrives while the holder's gate is young joins the batch, and the gate restarts with the run in it.

Checks run on this tree:
`lym gate test ./internal/landingshed ./internal/landingqueue` ran tier0: 1170 passed, 0 failed.
`lym gate test --tier 1 ./internal/loomcli -- -run TestFinalizeQueue_LandsABatch` passed every phase, the three join phases included.

Focus entry 1 was driven, and its verdict is no defect.
For a lone leader, leadQueued sets `fz.join.watch` to the leader's slug alone.
The locked `mergeAndGate` then makes the merge commit, and `checkGate` hands the gate to `gateWatched`, which calls `followTaskHead` before the watch starts.
The entry then names the merged head.
After a stop, `landUnderLock` sees `fz.join.joined` and calls `leadQueued` again.
There `takeBatch` reads the moved entry, and `landPrefix`'s `atEntryHead` holds for the leader.
`BuildLandingChain` writes the leader's commit with the merged head's tree, since the base is that head's merge base with itself.
A parent that moved again since the locked merge is merged by merge-tree from the old tip, as for any member.

Focus entry 2 was driven, and its verdict is no defect.
The chain phase pins the `fz.join.joined` check in `leadBatch`, as the F2 answer above sets out.
The cancelled `sleep 60` shell dies before the recorder's `echo`, so a stopped gate leaves no line.
That is why the one-line assertion tells a completed gate from a stopped one.

## Rejected

- Not raised, under the incremental rule: in `leadQueued` (`internal/landingshed/finalize_join.go`), `if fz.join.joined { continue }` runs before the ending `leadBatch` returned is honoured.
  `gateChainCommit`'s deferred restore can set a halting ending after `gateWatched` reported a stop, such as a worktree that could not be put back or leftovers after the cancelled gate.
  That ending is then dropped, and the leader takes its batch again.
  The next chain checkout or clean most likely ends the call anyway, but with a less precise reason, so the defect is below BLOCKING.
  The hunk did not change this round.
  A later round could raise it, with this fix: continue only when the returned ending is nil.
- Not raised, under the incremental rule: `_lym/landing/summary.md` still says the leader marks "each gate it runs".
  The code marks only the first gate after each take of the batch.
  The summary's Tests section also says the tier-1 flow "gains a phase", where it gains three.
  The summary is outside this round's changed files, and the drift is below BLOCKING.
