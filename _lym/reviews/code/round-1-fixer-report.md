---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Part (3) as proposed, ending the list in the core on a failed look, is not made: the look's error reaches the caller only through the failed outcome of the move (settleLymDirAfterLanding reads LastFailure, and a rollback reads its undo outcomes in undoError), so a list that ended before the move would drop it. The action carries the error in LookErr instead and the runner reads no snapshot facts. Parts (1) and (2) are made, with the action fields Path, Ref, SHA and Tracking."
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
    reason: "The row sits on the broad pair push test and asserts the tag after PushPairAnchored, not after a pull: a rejected records push replays, and that replay drives runTag's Local branch, as the red check shows."
  - id: F7
    disposition: fixed-differently
    reason: "No reader is threaded into CommitRecordsPaths, ExcludeAnchoredDir, HoldRecordsWriteLock or CommitShortname, because no rule runner reaches them: their non-test callers are internal/fabricengine/origin.go:171 (MarkBeam) and internal/fabricengine/commitweftpaths.go:84, internal/ideengine/spawn.go:260, internal/pairteardown/cancel.go:214 and internal/fabriccli/shortname.go:50. The PathTracked, pullPairSide and other sites a run does reach are threaded."
---

# Round 1 fixer report

## Changes

- **F1:** push-side, records-landing and anchor-change actions carry their runners' inputs.
  `runEnv` no longer holds the push job or the anchor change; it keeps the two seams `retryPush` and `pushSide`,
  which take the action's fields, and the anchor change's failure seams.
  After the self-check the remaining anchor runners (unwire, content move, integrate, record write, path restore,
  directory move) also read their action only, through the new fields `FromAnchor` and `MoveRecord`.
  The `fabricengine` package doc and `_lym/landing/summary.md` say the same; `lym loom validate-description` passes.
- **F2:** `gitrepo.Repo.UpdateRef` and its pinned name are gone; `updateLocalRef` in `destroy.go` writes the held-records ref.
- **F3:** `weftEndedByOrigin` takes a reader and opens the Bolt checkout through it; the replay passes its own down.
- **F4:** the remote-refs lock guard flags every use of `FetchUnderHeldRemoteRefs`, called or taken as a value,
  and the four deliberate sites are allowlisted with their reasons.
  The function names the review marked unverified are the ones the allowlist now matches with no stale entry.
- **F5:** a `ResetParentToOrigin` row in `TestDestructionGate_RefusesOrActsPerCheck`.
  The table could build the tracked-on act, which the review marked unverified.
- **F6:** a records-replay row in `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`,
  with a small run ledger registered by the test to mark the run ended on origin.
- **F7:** the ownership predicates, the fork records read, the origin record write, the hub pull's pair, the finalize reads
  and the pair push's side push open repositories through the run's reader.
- **Outside the findings:** `createArchiveTag` in `archive.go` is deleted.
  Tier 1 failed on it in `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`,
  and a grep of the merge base `ab4f5385a` shows no reference to it besides its definition.

- **Gate repair:** the gate found comment lines this round added that wrapped mid-sentence or reached 120 characters,
  so it ran no test.
  The listed comments in `cmd/lym/remoterefslock_test.go`, `internal/fabriccore` and `internal/fabricengine`
  are rewritten as shorter sentences, one per line.
  The change touches comments only.

- **Verify repair:** the verify command failed in `TestEnforcement_FabricVocabulary`,
  because the F4 allowlist keys in `cmd/lym/remoterefslock_test.go` name engine functions
  with the records side's internal term.
  The fetch guard's file is moved to `internal/fabricengine/remoterefslock_test.go`, where that term is allowed,
  with only its package clause changed.
  Both guards keep their reach: the keys still name single functions, and no vocabulary allowlist entry is added.
  The moved guard was red-checked with the unlocked fetch taken as a value in `archive.go`; it failed on that line.
  `go vet` and tier 0 with all guards pass for `internal/fabricengine`, `cmd/lym` and `internal/lymcwd`:
  tier 0 had 595 passed, 0 failed and 38 skipped, the tier 0 guards 274 passed,
  and the tier 1 guards 3 passed with 1 skipped.
  Paths under `cmd/lym` for this guard elsewhere in this report are its place before the move.

## Verification

Before the gate repair, tier 0 and tier 1 passed for `internal/fabriccore`, `internal/fabricengine`,
`internal/gitrepo`, `internal/fabriccli`, `internal/runpusher` and `cmd/lym`:
tier 0 had 0 failures with 127 skipped, and tier 1 had 3156 passed, 0 failed and 1 skipped.
After the repair, both tiers pass for the packages it touched, `internal/fabriccore`, `internal/fabricengine`
and `cmd/lym`: tier 0 had 2315 passed, 0 failed and 34 skipped, and tier 1 had 2403 passed, 0 failed and 1 skipped.
Every deliberate break below was restored and the tree checked clean.

Red checks:

- `TestPushSide`: with `SHA` dropped from the push, `Path` from the retry and `Tracking` from the ref delete,
  its rows failed on the listed action.
- `TestRecordsSideLanding`: with `Path` dropped from the push-side seam call, its rows failed on the listed action.
- `TestAnchorChangeFlow`: with `LookErr`, the regeneration's `Anchor` and the rewire's `Paths` dropped, its rows failed;
  again with `FromAnchor`, the record's tip, the unwire's `Paths` and the directory move's `Path` dropped.
- `TestRemoteRefsLock_FabricengineFetchesWritingTrackingRefsGoThroughGitrepo`: failed with the records probe's
  allowlist entry removed, and again with the method taken as a value in `archive.go`.
- `TestGitrepoBoundary_PinnedRunCallSites`: with `UpdateRef` put back and its name left out,
  it failed with `run-bound but not pinned: UpdateRef`.
- `TestDestructionGate_RefusesOrActsPerCheck`, the parent-reset row: with the tracked-on predicate inverted,
  it got git's `reset --keep` error in place of the dirtiness refusal.
- `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`, the replay row: with `runTag`'s Local branch
  returning without setting a tag, run with no other break in `fabricengine`, it failed on the missing set-aside tag.

## Self-check

- fix-code-correctness: no findings.
  Its note that the gate had not covered `internal/fabriccli` and `internal/runpusher` is closed by the final run.
- fix-consistency, LOW (`locationAt` existed twice): fixed; the method on the anchor change is gone.
- fix-proposal, LOW (the fetch guard missed a method value): fixed; the guard matches any selector of the method.
- fix-affected-set, MEDIUM (other anchor runners still read verb inputs from the env): fixed, as described under F1.
- fix-affected-set, LOW (the pair push's side push built its own readers): fixed.
- fix-affected-set, LOW (the finalize narrowing built its own reader): fixed.

The fix-proposal fork also remarked, outside its lens, that the new replay row uses the process-wide replayer registry
without saying so; the test's doc comment now says it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
