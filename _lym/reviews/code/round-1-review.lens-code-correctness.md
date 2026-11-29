```yaml
lens: code-correctness
outcome: reported
```

**Task:** code-correctness lens. I traced each changed function and error path against concrete inputs.

**List: function or branch, case run, verdict**

| Function or branch | Case run | Verdict |
|---|---|---|
| `OwedTagPushes` / `TeardownChild` | leftover tag; failed owed push; unreadable origin tags; discard; records store without origin; empty records tip | correct |
| `teardownRecordsSteps` / `teardownTaskDelete` | refused branch push; diverged and ahead origin tips; leased deletes; failed task-tip lookup | correct |
| `TeardownResult` / `runRemoteTeardown` | tag clash; records-root failure; transport read failure | text correct, error chain lost (F1) |
| `teardownRun.read`, `readLocalSides`, `readRecordsTips`, `localOrFetchedBranchTip`, `readTaskTip`, runners | hold; empty tip; origin-only branch; listing failure | correct |
| `pushOwedTagsByRule` / `SettleGonePairTeardown` | refused listing; transport listing failure | refused is correct; transport loses the chain (F1) |
| `FailedTeardownSteps`, `PendingWayForward`, `archiveTagPushOf`, `noticeRemoteTeardown`, `keepFailedTeardown`, `pendingTeardownRecords` | empty tip; empty root; unknown kind | correct |
| `RefuseRemoval` / `refusals` / `removeRefusalError` | prime; not found; origin transport failure; merge record; dirtiness | F1, F2; the rest correct |
| `Removal`, `removeRun` readers and runners, `RemovalJob`, `RemovalResult` | local mode; held commit; no origin; failed commit, tag or task worktree; sibling failed with path gone and with path left; refilled path; branch found only on origin | correct |
| `refuseWhenNothingRemains`, `refusePrimeSlug` | empty prime name; stray path | correct |
| `readCleanup`, `cleanupOrphan`, `CleanupOrphan`, `describeOrphan`, `CleanupJob` | busy lock; live on re-read; no origin; empty tip; failed tag; failed delete; remote half failed | correct |
| `PrimaryWeftBranch` / `readPrimaryWeftFacts` | each failing read; unset, absent and non-records key; detached board | correct |
| remote-warp sweep (`readRemoteWarp`, `read`, runners, rule) | no origin; unknown PRs; busy lock; failed tag push; unlanded; refused delete | correct; the landed verdict is read on the empty `Reread` after the seam call |
| `readPrune` / `Prune` / `PruneEntries` / runner | unowned; dirty; absent path; unreadable hub | F3; the rest correct |
| owner archive rules and call sites | equal, empty and diverged origin tips | correct |
| `JudgeWeftLeftover`, `JudgeWarpLeftover` and probes | origin absent; tag on the tip; ancestor tag; diverged | correct |
| `DetachedPush`, `DetachedPushSkip`, `teardownLockRefusal` | pause; busy lock; gone worktree | correct |

**Findings**

**F1. Severity MEDIUM (arguably BLOCKING under D5). Class `design`.**
- **Location:** `internal/fabricengine/remove.go` (`removeRefusalError`, `refusals`); also `internal/fabricengine/remoteteardown.go` (`pushOwedTagsByRule`, `runRemoteTeardown`).
- **Summary:** a transport failure now loses its `*gitexec.GitError` chain, so it is no longer classified as transient.
- **Trace, origin read:**
  - The pair has nothing left locally and `ls-remote` cannot reach origin.
  - `recordTransportFailures` (`executor.go:74-88`) keeps only the `Detail` string.
  - `RefuseRemoval` returns `RemoveRefusalOriginUnread`, and `removeRefusalError` returns `errors.New(refusal.Text)`.
- **Base behaviour:** `refuseRemoval` returned `originPairBranch`'s error itself, and `firstOnOrigin` → `remoteHeadTip` wraps the git error with `%w` (`pairbranch.go:233-241`, `remoteleftover.go:266-275`).
- **Effect:**
  - `shedtransient.Class` marks a failure transient through `gitexec.IsTransportFailure(err)` (`shedtransient.go:34`).
  - `pairteardown` calls `RemoveRefusal` and `Remove` (`pairteardown/teardown.go:235, 293`), and run rows mark their errors with it (`battencli/arm.go:975`, `loomcli/arm.go:640`).
  - A teardown that hits an unreachable origin therefore stops as a hard failure instead of a transient one.
  - Only the transport case is affected, since non-transport errors keep their chain through `readError`.
- **Same loss elsewhere:** `fmt.Errorf("%w: %w", ErrArchiveFailed, errors.New(detail))` does this in `SettleGonePairTeardown` (through `pushOwedTagsByRule`) and in in-process teardown results. Base wrapped the git error there too.
- **Tests:** none checks the chain. `TestRefuseRemoval` compares text only.

**F2. Severity LOW. Class `design`.**
- **Location:** `internal/fabricengine/remove.go` (`readPair`).
- **Summary:** the merge probes now run before the nothing-remains and origin check, so their error can pre-empt `ErrPairNotFound`.
- **Trace:**
  - Nothing of the slug remains, and some other pair's `fabric-merge.json` is unreadable or corrupt.
  - `FieldPair` calls `mergeSourceInFlight`, which returns `read merge state …` (`mergestate.go:227-231`).
  - The verb returns that error.
- **Base behaviour:** `refuseRemoval` ran `refuseWhenNothingRemains` first and returned `ErrPairNotFound` or the origin error without reading any merge record. D5 asks for the same refusal order and no added reads.

**F3. Severity LOW. Class `design`.**
- **Location:** `internal/fabricengine/prune.go` (`Prune`).
- **Summary:** an applying prune whose hub `ReadDir` fails no longer regenerates the workspace file.
- **Trace:** `apply` is true, `List` succeeds and `os.ReadDir(l.HubPath)` fails inside `readPrune`. `Prune` returns before it registers `defer regenerateAfterVerb`.
- **Base behaviour:** base registered the defer right after `List`, before `ReadDir`, so that exit regenerated.

**Tool calls**
1. `refuseWhenNothingRemains`, `originPairBranch` and `mergestate.go`: the unchanged middle of the function and the merge probes' error behaviour were not in context.
2. `checkUnlandedRemoteTip` and a search for `IsTransportFailure`: to see whether the changed `what` string reaches output, and who classifies the error chain.
3. `shedtransient.go` and its callers: to see whether losing the chain changes behaviour.
4. `DiscardTaskBranch`, `originPairBranch`, `firstOnOrigin` and the `pairteardown` call sites: to confirm base kept the git error wrapped and who reaches `Remove`.
