```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Per function or branch: case run, verdict**

- `dependencyAwaitDeps` stuck count: nil history gives 0. With entries {Dep stuck, repeats 2}, {other row stuck}, {Dep done}, {Dep stuck} it gives 4, the same as the old loop. Correct.
- `dependencyAwaitDeps` landings: slugs ["a","missing"] give a→commits and missing→nil, the same as before. Correct.
- `recordAheadAlignEntries` refusal text:
  - `{"error":"x"}` gives x.
  - Undecodable output gives the trimmed text.
  - `{"ok":true}` gives the trimmed text, the same as before.
  - Correct.
- `writeThroughDeferredPush`: attempt == max with a deferred push returns err; a non-deferred push on attempt 1 returns err; a deferred push on attempt 1 retries. The condition `!(deferred && attempt<max)` equals the old `attempt==max || !deferred`. Correct.
- `aheadDependencies`: dependsOn [a,b] with pending [a] gives a judged and b landed, in entry order. Correct.
- `countsAsPlanned`: a note with a producer, a task with ahead_of, and a status with no producer each give false. `RunStatusProducer` is now called before the kind check, but it is a pure parse, so no read happens earlier. Correct.
- `aheadSnapshot`: nil Files gives an empty plan map; a nested `plan/archive/x` is excluded. Correct.
- `landingDeps` TaskHead, FirstParent, TaskRemoteTip and ParentHolds ref strings: `refs/heads/<b>`, `<c>^1` and `refs/remotes/origin/<b>` are identical to the old strings. Correct.
- `UpstreamLacks`:
  - ErrNoUpstream gives true, nil.
  - ErrRefNotFound gives false, nil.
  - Another error gives false, err.
  - err nil with IsAncestor true gives false; with IsAncestor failing it gives !onUpstream, err, as before.
  - The precedence of ErrNoUpstream over ErrRefNotFound is kept.
  - Correct.
- `beamLandingRecordSeams` drop subject: identical text. Correct.
- `pullRequestDepsGuardedBy` TaskHasCommits ref: identical. Correct.
- `pullRequestRecordCommitter`:
  - The subject uses the local `slug := seedSlug(l.WorktreeName)` (landingdeps.go:598), the same as before.
  - A push stop wrapped in err gives Stopped.
  - A plain err with committed=true gives Failed. `tented()` is now evaluated in that case, but it is only an env read (`tenting.Inside`, tenting.go:210) and its result is ignored there.
  - committed=false gives Unchanged; tented gives StaysLocal.
  - Push stopped gives nil; push owed gives nil; any other push result returns err.
  - Correct.
- `rowEntry`: an empty history gives 0; [W,F,F] with row F gives 1. Correct.
- `parentLockDeps` PauseRequested:
  - A read error returns false, err.
  - No status file gives false, nil.
  - pause_after naming the current row gives true.
  - pause_requested alone gives false.
  - Correct.
- `holdsParentLock`:
  - The first error is logged and returns false, with lastError set.
  - The same error again is not logged.
  - A different error is logged.
  - A success clears lastError and returns held.
  - Correct.
- `loopLockOwner`:
  - An unreadable record is warned and taken as the calling process; the alive probe is not called, so the zero-value record is never touched.
  - No record gives the calling process.
  - The teardown mark gives the calling process.
  - A live loop gives the loop.
  - Correct.
- `commitRunStatus`: kept without a file gives the status file alone; kept with a file gives status plus kept. The subject is identical. Correct.
- `failingTestsOf`: an empty log gives nil; package identities are dropped; the prefix is trimmed. Correct.
- `landingDobbyWorktree`:
  - A RootDriven error gives slug, err.
  - Not root-driven gives slug.
  - A DriverOf error gives driver, err, the same as before.
  - A driver gives the driver; no driver gives the prime.
  - Correct.
- `landingDobbyStartCommand`: an error gives `lym beam start <slug>`; the prime's worktree gives `root`; any other worktree gives its name. Correct.
- `pawlDeps` start fallback: identical text. Correct.
- `dropForkedAccounts` subject: identical. Correct.
- `surfaceBeamUpWarnings`: nil warnings give no notice. Correct.
- `pawlRecheck` and `LandRecheckLines`:
  - A refusal with work remaining gives only the ways forward, the same as before.
  - With no refusal, remaining work gives one line.
  - Owned-elsewhere booleans are still computed by `boardengine.OwnedElsewhere`, so an empty owner is unchanged.
  - The order is kept.
  - Correct.
- `statusCommitPathspec`: every presence read is still made, as before, and the order is status, reviews, durable, driver records, settle, stop, usage, kept, PR, unchanged. Correct.
- `planCommitPathspecWith`:
  - A directory holding a file is staged without calling tracked, so it stays lazy.
  - An empty untracked directory is left out.
  - A tracked error keeps the path.
  - Correct.
- `finishesAsSketch`: neither row gives true; either row gives false. Correct.
- `sketchFinish`: `refusal.Error()` replaces `%v` of a non-nil error and gives the same text. Correct.
- `amendmentPathspec`: an existing record is kept without calling tracked; an absent, tracked record is kept; a tracked error adds nothing. Correct.
- The subjects of commitDiscussion, commitDescription, writeCarryOver, CommitWebster, CommitPlan, CommitParts and CommitPartsPlan, and the NotifyParent prefix, are all identical. Correct.
- `segmentBounces`:
  - ErrNotExist gives 0, 0, false, nil.
  - Any other error returns err.
  - err nil with no file gives nil.
  - A found file proceeds.
  - Correct.
- `waitForFixtureProcessesToExit`: the first scan is immediate and later scans wait on the ticker; `defer Stop` runs on every return path. Correct.
- `copyHubTemplate`: the cleanup is registered after the copy, so it runs before the temp dir is removed. Correct.
- New landingshed and runpusher tier0 tests (JoinQueue, LandPrefix, GateChainCommit, GitHub owed push, SettleParent, HasParentWork, ClearRecordedGap): each row's expectation follows from its inputs as written, and no assertion is tautological. Correct.
- Reworked loomcli flow steps, checked for state leaks from step order:
  - `readsGatherRunsStep` tolerates an origin record the peers step already removed.
  - The wiring pair-hub ordering reseeds the darn and gate configs before each step reads them.
  - No wrong expectation found.

**Findings**

None. Every changed function keeps its inputs, branch order, error and failure-kind branches, and read laziness, and every refusal and notice keeps its words. The one eager evaluation, `tented()` in `pullRequestRecordCommitter` (landingdeps.go:621), is a side-effect-free env read and changes no result, so it is not a defect.

**Tool calls**

None.
