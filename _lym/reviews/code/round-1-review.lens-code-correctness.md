```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each production function and branch the diff adds or changes, plus the new core and test helpers, with concrete inputs.

**Functions, the case I ran, and the verdict**
- `landingdeps.go` `UpstreamLacks`:
  - `ErrNoUpstream` gives Absent, which returns true, nil. Correct.
  - `ErrRefNotFound` gives Pruned, which returns false, nil. Correct.
  - Any other error gives Present, and the `err` check returns false, err. Correct.
  - An `IsAncestor` failure returns `CommitLacksUpstream(Present,false)`, that is true, err, the same as the old `!onUpstream, err`. Correct.
  - Both errors at once: the order matches the old switch (no upstream first). Correct.
- `pullRequestRecordCommitter`:
  - A commit stopped by the pre-push check, wrapped or with `committed` true, gives Stopped, which returns nil. Correct.
  - Any other error gives Failed. Correct.
  - Uncommitted gives Unchanged. Correct.
  - A commit in a tent gives StaysLocal. Correct.
  - The subject's `slug` is `seedSlug(l.WorktreeName)` (`landingdeps.go:598`), the same text as before. Correct.
  - `tented()` is now evaluated when committed is true even with an error. The result is ignored because Failed or Stopped wins. No behaviour change.
  - The push stopped and owed together gives Stopped, as before. Correct.
- `parentLockDeps.PauseRequested`: a read error returns false, err; not found returns false, nil; `pause_after` naming the running row returns true. Correct.
- `holdsParentLock`: the same error twice warns once; a new error warns; a success clears `lastError` and returns `held`; an error returns false. This matches the old code. Correct.
- `loopLockOwner`: an unreadable record warns and is held as the calling process, and the alive probe never runs. Not found, or the teardown mark, gives the calling process. A live loop gives the loop. Correct.
- `rowEntry`, `failingTestsOf`, `commitRunStatus`: empty or nil history gives 0. Package failures are dropped, and an ID without the package prefix is kept whole. A kept directory with no file is left out. Correct.
- `wiring.go`:
  - `statusCommitPathspec`: nothing present gives only the status file; the order is unchanged. Correct.
  - `planCommitPathspecWith`: the closure is called inside the loop iteration. A failed tracked check keeps the path. Correct.
  - `amendmentPathspec`: a missing record asks the tracked check; a failed check adds nothing. Correct.
  - `finishesAsSketch` and `sketchFinish`: `refusal.Error()` gives the same text as `%v` for a non-nil error. Correct.
  - `segmentBounces`: not-exist gives Absent, which returns zeros and nil; any other error is returned; not found gives Absent. Correct.
- `aheadwiring.go`:
  - `StuckCount`, `LandingsOf`, `VerbRefusalText`: a nil history gives 0. A missing slug gives a nil key. Output that is not JSON, or has an empty `error` field, is returned trimmed. Correct.
  - `writeThroughDeferredPush`: a deferred push on attempt 4 of 4 returns; a write that was not deferred returns at once. Correct.
  - `aheadDependencies` and `countsAsPlanned`: a note, or an entry with `ahead_of`, gives false, nil. `RunStatusProducer` now runs before that check; it parses a string, so this has no effect. Correct.
  - `aheadSnapshot`: nested and sibling-directory files are left out. Correct.
- `pawlwiring.go`:
  - `landingDobbyWorktree`: a `RootDriven` error returns slug, err. Not root-driven gives slug. Root-driven with no driver gives the prime's name. A `DriverOf` error returns "", err, as before. Correct.
  - `landingDobbyStartCommand`: an unresolved worktree gives the beam's own start; the prime gives `root`. Correct.
  - `pawlRecheck`: a refusal together with blockers gives the refusal's ways only; no refusal gives the work line. The owner checks are now evaluated eagerly; they are pure. Correct.
- New `loomcore` functions (all of them): I ran each table's boundary values (empty, nil, zero, failed tracked check). Each matches the old inline code. Correct.
- `copyHubTemplate` and `waitForFixtureProcessesToExit`:
  - The cleanup is registered after the copy, so it runs (LIFO) before the copy is removed. Correct.
  - With the ticker, the first poll is immediate and later polls wait one tick; the ticker stops on return. Correct.
- New tier0 tests (`TestLandPrefix`, `TestJoinQueue`, `TestGateChainCommit`, `TestSettleParent_LandingCases`, `TestHasParentWork`, `TestClearRecordedGap`): no assertion error. In `TestLandPrefix`, nil moves against nil wanted moves passes. The `Carries` stub treats a commit outside the history as carried, but no row hits that case. Correct.

**Findings**
None. I found no wrong result, no swallowed or misreported error and no inconsistent state on a failure path in the changed code.

Tool calls: none.
Throwaway repositories created: none.
