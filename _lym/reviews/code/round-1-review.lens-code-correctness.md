```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes against the code it replaced.

**Per function or branch: the case I ran, and whether the result is correct**

- **`walkOutcome.stampStale`, `carriesRunSettings`, `runsMachineCarries`** (`decide.go:303-318`): all four flags were run as zero, and each one set alone. Each result equals the old inline `skipped` expression and the old `!hubWideSkipped` guard in `walk.go`. Correct.
- **`walkHub` filling `outcome`** (`walk.go:147-193`):
  - Case 1: `reconcileHubWide` returns skipped. Its `beamDeferred` is false, so the carry does not run, nothing else is skipped, and the stamp is stale. This matches the old `skipped`.
  - Case 2: the prime is not skipped and a later pair is skipped. The flag is ORed across the pairs, the machine carries are suppressed, and `true` is returned.
  - Case 3: `reconcileHubWide` errors. `err` is the named return and is returned before `outcome` is read.
  - Correct.
- **`classifyCommitFailure`** (`decide.go:336-346`):
  - Case 1: committed=true with an `ErrMergeInProgress`. Returns `keepCommitted`, as the old code did, because the committed check came first.
  - Case 2: committed=false with a wrapped `ErrForeignMergeState`. Returns `restoreAndSkip`.
  - Case 3: committed=false with any other error. Returns `restoreAndFail`.
  - Correct.
- **`reconcileWorktree` switch** (`walk.go:495-507`): `restoreAndFail` falls out of the switch into `failRestoringConfig(ownWrites(...))`, which is the old trailing path. The other two cases return exactly as the old branches did. Correct.
- **`missingAccountLetters`** (`decide.go:350-358`):
  - Case 1: `renamed` is nil. Returns nil.
  - Case 2: list `[A]` with renamed `[B A C]`. Returns `[B C]`.
  - Case 3: a nil list. Never reached, because `addRenamedAccountLetters` returns early when `len(letters)==0` (`accountletters.go:81`).
  - Correct.
- **`primeTakesBeamMove`** (`decide.go:365-373`): ran all four input pairs. They give the old results: midMerge gives (false,false), uncommitted alone gives (false,true), and neither gives (true,false). Correct.
- **`planBeamMove`** (`decide.go:389-405`):
  - Case 1: empty settings. Gives a zero plan, and that path is unreachable anyway because of the `len(settings)==0` return at `beamdefaults.go:37`.
  - Case 2: one waiting move plus one refused setting. Gives drops false, waiting `[autonomy]`, and reported `[autonomy]`. This matches the old `DeleteFunc(Refused)` followed by the `Reported()` filter.
  - Case 3: all settings refused. Waiting is empty, so every `Reported()` setting is kept, matching the old early return.
  - Correct.
- **`moveBeamDefaultsToPrime`, early return when every setting is refused** (`beamdefaults.go:42-44`): the output equals the old filter, as in the last `planBeamMove` case. Correct.
- **`moveBeamDefaultsToPrime`, mid-merge branch** (`beamdefaults.go:50-70`):
  - Case 1: `MergeBlocked` errors. Returns the same wrapped error as before.
  - Case 2: midMerge=true. `filepath.Rel` now runs before the hold. Both paths are absolute worktree paths, so `Rel` cannot fail, and the result is the same. The `RecordsFileUncommitted` call is skipped as before, and the function returns (false,false,nil,nil) as before.
  - Correct, apart from the log value in finding 1.
- **`moveBeamDefaultsToPrime`, uncommitted branch**:
  - Case 1: uncommitted=true. Returns (false,true,nil,nil), as before.
  - Case 2: `RecordsFileUncommitted` errors. Returns the same wrapped error.
  - Correct.
- **`moveBeamDefaultsToPrime` tail** (`beamdefaults.go:108-119`): the drop condition is `Leaves` on any setting, and the `waiting` list feeds both `deferred` and the log. Both are identical to the old code. Correct.
- **`moveLines`** (`beamdefaults.go:124-130`): its only callers now pass `plan.reported`, which already holds only `Reported()` settings, so dropping the filter loses nothing. With nil input it returns nil. Correct.
- **`carryMovedRunSettings` passing a nil `afterSave`** (`walk.go:549`): `RewriteEntrySettings` runs `afterSave` only when it is non-nil (`boardengine/runsettings.go:30`). Correct.
- **`addRenamedAccountLetters`** (`accountletters.go:88`): the call to the extracted helper returns the same result as the old loop. Correct.
- **New tests, traced for wrong expected values:**
  - `stamp_test`: all four rows. The running-build row returns before the lock, because every per-worktree default is present (`walk.go:49`).
  - `reinterpret_test`: all seven rows against `reinterpret.go:54-91`, including the marker with empty bytes in the already-marked row, and an absent file in the rows that do not run without a file.
  - `snapshot_test`: both restores against `ownWrites` and `restoreConfig`.
  - `decide_test`: `planBeamMove` rows against `hubdefaults.go:65-83`.
  - Every expected value matches what the code produces. Correct.

**Findings**

1. NIT · design · `internal/hubreconcile/beamdefaults.go:66-68`: on a mid-merge prime, the merged log line reports `"uncommitted", false` for a file it never checked. `uncommitted` keeps its `false` default because `RecordsFileUncommitted` is skipped when `midMerge` is true (`beamdefaults.go:59-64`). The log then states the prime's `beam.yaml` is clean when nothing read it. Fix: omit the `uncommitted` field when `midMerge` is true, or log the two holds separately.

No other wrong result, swallowed error or inconsistent failure state found.

Tool calls: none. Throwaway repositories created: none.
