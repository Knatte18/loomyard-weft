---
round: 1
focus:
  - "internal/runpusher/parent.go unrecordedBlockers: the ledger entry, RunPastFinalize and RunLanding are read at different moments. Can a run that records its landing and finishes (or leaves StateRunning) between those reads still get a refusal recorded?"
  - "internal/runpusher/parentseams.go RunLanding: do StateRunning plus a held DriverLock or RunLock of the task pair match every way a run is landing (loom driver, batten-driven, stepped or resumed by hand) and exclude halted or dead-driver runs? Check which location each lock is taken at, and the doc comments' claim that the landing is recorded before the Finalize row ends."
  - "internal/runpusher/parentseams.go lockHeld: the probe takes the real write lock for a moment. Can it make a driver, resume or other non-blocking acquirer of DriverLock or RunLock fail or refuse as already running? Compare with how other code probes these locks, and whether an existing helper should be used."
  - "internal/runpusher/parent.go settleParent with only awaited causes: what happens to a refusal already recorded, to the retry cadence and to any notice or failed_pushes record an owed attempt raises over time? Compare with the answer key's 'waits and is retried without a notice'."
  - "Every other reader of unrecordedBlockers, pushParent, decideParentPush or the refusal type (SettleRefused, clearRecordedGap, DecideParentPushRead, StandingFailedPush, the landing's own read of its parent push, PushBeam, pairteardown): does each treat a still-landing commit consistently, and does any still tell the orchestrator to resume or drop it?"
  - "internal/runpusher/parent.go pushParent and holdWholeParentPush: trace an awaited blocker through each early return and through the no-candidate, newer-than-every-candidate, elsewhere-owned and no-recorded-landing cases. Is the cause kept, the owed retry returned, and nothing carrying the commit pushed?"
  - "internal/runpusher/parent_settle_test.go and run_test.go: is the real RunLanding seam (status state, absent lock directory, held and free locks) exercised by any test, and can a ParentDeps built without RunLanding now reach a nil call?"
---

Seed pass: no round has been judged yet. The entries follow the diff's three moving parts (the new seam, the lock probe and the awaited path) and the other readers of the same blockers. The decision record states the cause of the bug as inferred and not read from the code, so the root-cause claim in the commit message is worth checking against the landing code.
