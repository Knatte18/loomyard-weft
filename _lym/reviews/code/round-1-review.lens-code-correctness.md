```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the one line the diff adds, `boardkit.InstallReplay(t)` in `ALandedPairIsRestoredFromItsArchiveTagAndReadopted`.

**Cases run:**
- **First call in the process.** The subtest runs alone, or it is scheduled before `ARemovedPairBeforeLandFailsTheRunNamingTheCancel`.
  `installReplayOnce.Do` runs `fabricengine.RegisterBoltReplayer(boardengine.FabricReplay{})` (`internal/testkit/boardkit/boardkit.go:30-31`).
  The registry is swapped by CAS (`internal/fabricengine/boltreplay.go:47-59`), and the restore func is dropped, as the kit's doc says it should be (`boardkit.go:27`).
  Correct: the tier-1 run of this subtest alone passed, 2.31s.
- **Repeat call.** A sibling registered first, so the `Do` is a no-op and the registration stays in place.
  Correct: there is no double registration, and the same value is shared.
- **Order against the replays the subtest reaches.** The call sits after `t.Parallel()` (`readopt_integration_test.go:198-199`) and before `hubforge.CopyHub`, `AddPair`, `Topology.Remove` and both `ownerPreflight` calls (lines 242 and 267).
  So every `runLedger()` and `replayBolt` call those make sees a registered ledger.
  Correct: the registration covers every replay the subtest reaches.
- **Running in parallel with siblings.** `updateReplayers` is CAS-based and `registeredReplayers` loads atomically (`boltreplay.go:47-101`), so there is no data race.
  The siblings that do not register still pass when it is present: the full-package tier-1 gate is green with it present, and the package also passed with every registering test skipped.
  No battencli test asserts `ErrReplayerMissing`; the grep came back empty.
  Correct.
- **Failure path.** `InstallReplay` has no error return and cannot fail the test.
  Nothing is swallowed and no state is left inconsistent.
  Correct.
- **Replayer coverage.** Only the board's `FabricReplay` gets registered, not the `heddleengine.Replayer` that `cmd/lym/main.go:189` adds.
  The subtest run alone passed, so none of its replays needs a heddle claimant.
  Correct.

**Findings:** none.

**Tool calls:** none. My context already held the definitions and the run results.
