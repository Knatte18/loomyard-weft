---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Both lead paths named, the mergeNeedsSession branch at finalize.go:667 and the conflicted-leader branch at finalize_batch.go:319, now return through freeLeaderLock, which calls keepOutOfBatches before freeLock when holdsFixerChange reports true. The retry loop's mergeNeedsSession branch at finalize.go:691 does the same, and leadsBatch's doc names the restore."
  - id: F2
    status: resolved
    answer: "finalize.go:241-242 now read that a fixer-change run joins no batch and leads one only once this pass's pre-verify passed at its task head."
  - id: F3
    status: resolved
    answer: "PATTERN-landing.md:30 now carries the fix text verbatim, naming outcome failed."
  - id: F4
    status: resolved
    answer: "summary.md:10-11 names the earlier pair and says its cause is not established, which is the finding's own fallback."
---

## Review range

`git diff 843bbefc04b5c3f924ad2e5ff5bc436c4d4c7bb7..HEAD`, read through the four diff pieces, plus `git log` over the same range.
The first commit carries a `Root-Cause:` trailer naming the refusal in `landUnderLock` that the diff removes, so the bug-fix trailer rule holds.

## Focus verdicts

- **Lock-freeing exits of leadBatch and the lead path.**
  Not a defect.
  Every exit that frees the lock through `freeLock` while the run goes on leaves a fixer-change run with the failed outcome.
  The mergeNeedsSession branch (finalize.go:667) and the conflicted-leader branch (finalize_batch.go:319) go through `freeLeaderLock`, which calls `keepOutOfBatches` first.
  The bisection culprit path sets `OutcomeFailed` on the culprit at finalize_batch.go:410 before `failAsCulprit` reaches `runFixer`.
  `runFixer` (finalize.go:1378) and `judgeFixerChange` (finalize.go:1462) call `keepOutOfBatches` before `freeLock`.
  The paths that land (`landHeld`, `landPrefix`, the alone merge) remove the entry or mark it landed.
- **The doc.go rule that an entry with no outcome gets failed before its fixer or fix review.**
  Kept on every such exit: the bisectBatch culprit path sets failed itself, and the alone path's fixer and fix review runs go through `keepOutOfBatches`.
- **Finalize doc comment and the PATTERN Leader and Batch bullets.**
  Consistent with the code and the declared text.
  The Batch bullet at PATTERN-landing.md:33-34 carries the declared `PATTERN-landing` change, and the Bisection bullet adds the leader-first order the code implements in `chainBisection.next`.
  The Leader line names outcome failed.
- **Summary's opening section.**
  It accounts for the 13:40 incident and says the earlier pair's cause is not established.

## Rejected

None of these is BLOCKING, so this incremental round raises none as a finding:

- An ending that releases the lock through the deferred `guard.release` rather than `freeLock`, such as a `fail` or `halt` from `takeBatch`, `BuildChain` or `gateChainCommit`, leaves a fixer-change leader's entry with no outcome after `leadsBatch` cleared it.
  If the process lives on through a transient error, or a resume rejoins before a prune, another leader may take the entry into a chain and gate it.
  `judgeMember` still leaves the run out at `landPrefix` through `holdsFixerChange`, so nothing wrong lands; the cost is a wasted batch gate.
- summary.md:26 says `finalize.go` shrinks by five lines; it goes from 1722 to 1716 lines, six, which matches the ratchet entry.
- The comment at finalize_batch.go:317-318 says the conflicted leader "sets no outcome on its entry", but `freeLeaderLock` sets failed for a fixer-change leader.

I did not run `lym gate test`, because the verify gate ran on this tree and a failing test belongs to it.
