```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with one concrete input each.

**Per function or branch: the case I ran, and whether it is correct**
- `runRule` with a nil runner set: a list with a non-wait kind errors before any action runs. Correct.
- `runRule` with `runnerMap` wrapping an old map: produces empty facts, keeps `Err`. Correct.
- `groupOutcomes`, prune pair "a" failing at its removal: the group ends after one outcome, `next=1`, and pair "b" is listed. Correct.
- `groupOutcomes` with no outcomes: `next=0`. Correct.
- `PruneEntries` / `judgePruneCandidate`, failed removal with detail "git refused": `Error` is set and `Removed` is false. Correct.
- Prune, absent records worktree with records root unresolved: the records prune fails with `resolve weft repo root: …`, the same text as the base. Correct.
- `runWorktreePrune` with Path `/hub/gone`, admin dir present then gone: records `KindWorktreeRemoved` at `/hub/gone`, same as base `removeStalePair`. Correct.
- `runWorktreeRemove` with Fallback, git declines and the registration has vanished: returns the no-delete error. With a gate refusal (no `GitError`): `git worktree remove: …`. Correct.
- `Removal`, local mode with no task worktree and no task branch: `[tag, prune code]`, reread, then `removalAfterWorktrees` → `removalTaskBranch` → `removalHandOver` → done. Correct.
- `Removal`, failed leftover removal: goes on to the task branch delete. `RemovalFailure` reports none, and `strayErr` comes back from the outcome. Correct.
- `Removal`, no sibling worktree but a sibling branch, records repository root unresolvable: the records prune fails and the removal ends. The base went on. **Finding 1.**
- `RemovalResult`, local tag producing `set-aside/pair/x`: `SetAsideTag` is set. Refused task delete: kept reason comes from `Refusal`. Correct.
- `runTag` Local with a records root failure: plain error. Non-Local: wraps `ErrArchiveFailed`. Correct.
- `runRefDelete` local, gate refusal under Undo: `Refusal` set, warning logged, error returned. `RefusalOf` unwraps the added `fmt` wrap. Correct.
- `runRefDelete` on origin, lease rejected: `Reached`, `LeaseLost`. Records root unresolved: `Reached=false`, so `TeardownFailure` ends the job, as in the base. Correct.
- `describeTeardownDeletes`, records lost lease and code non-lease failure: kept reason, and `TaskFailed=true`. Correct.
- `TeardownResult` with an unreached records delete: `RecordsRootError` is set. Correct.
- `describeOrphan`, failed tag with detail `archive failed: x`: `archiveFailed(detail)`, same text as base `ArchiveError`. Correct.
- `describeOrphan`, failed delete: `Error` is the delete detail, `Deleted=false`, and the seam job has `DeleteWeftOnOrigin=false`. Correct.
- `describeRemoteCandidate`, refused delete: the refusal text wins over the generic failure. Failed tag push: push detail. Correct.
- `EndedTeardowns`, a seam that returns a report with `Error` and a nil error: the outcome fails, the report is keyed by `Ref`, and the next run is asked. Correct.
- `reconcileEnded` on a runRule error: mutations are not appended. The only error source is the `FieldEndedRuns` read, which comes before any teardown, so nothing is lost. Correct.
- `SettleGonePair`, seam fails: the list stops before `PendingClear`, and `FirstFailure.Err` is returned. Correct.
- `runCodeSwitch` / `runRecordsSwitch`, Undo vs forward: the wrap and `Created` match the base `s.failure` logic. The delete of an adopted branch now runs in `RecordsRepoRoot`, the same repository. Correct.
- `runJunctionWire` with checkout Path `/hub/prime`: `WorktreeName` is unchanged and the `WorktreePath` round-trips. Correct.
- Reconcile `recreateRecordsWorktree`, failed prune: the error reads `recreate weft worktree: resolve weft repo root: …`, as in the base. A failed Undo delete is read past. Correct.
- Reconcile `codeLayout` vs `run.layout`: both `warpLayoutFor(l, path)`. `namedPair` vs `run.wired`: both `NamedWorktree(hub, slug)`. Correct.
- `addPairAt` / `AddRollback`, failure at the seam after an anchor move to "sub": the undo runs at fork prime, anchor "sub", matching the base `pairAt`. Adopted root anchor: `recordAdoptedWeftAnchor` returns a `NamedWorktree` anchor, "." for root and never "". Correct.
- `runAnchorMove`, not tracked: `runsRoot` is "", and `moveForkedWeftToAnchor` reads it only under `runRecordsTracked`. Correct.
- `runOriginRecordWrite` with `env.location`: `WriteOrigin` uses only `HubPath` and resolves the pair by slug. Correct.
- `runCommit`, add path with `SyncOptions{}`: `CommitRecordsPaths` reads only `SkipGit`, which the core now honours by not listing the commit. Correct.
- `runWeftBranchResolve`, add under SkipGit/SkipPush: origin is consulted (`consultOrigin=true`) where the base passed `probesOrigins()`=false. **Finding 2.**
- `runWorktreeAdd` code, adopted tip: `--track -b` from `origin/<branch>`, and tokens kept for the path and the branch. Rollback presents them. Correct.
- `runHookInstall` on the new code path: `NamedWorktree` needs no marker, and the hooks dir is the common one. Correct.
- `cloneError`, failed create, then teardown fails: `residualHubError(createErr, hub)`. Teardown succeeds: `createErr`. Same as base. Correct.
- `runHubTeardown`: the token comes from `tokens.path(HubPath)`, `worktree=false` → `ownedFreshlyCreatedPath`. The container `Dir(HubPath)` equals `Cwd` via `fabriclayout.HubPath`. Correct.
- `runRule` with a nil `env.location` in clone: no clone runner reads `location`. Correct.
- `runTakeoverLand` for the parent pair: `ParentSlug` is `Parent.WorktreeName`, and `NamedWorktree` gives the same pair as `req.Parent`. Retries are counted from `Produced.Landing`. Correct.
- `takeoverLanding.result`, last action is the entry drop: joins the last push's `Err`, as the base `pushErr` did. Correct.
- `discardSteps.run`, failed delete on origin: wrapped with the branch and origin. Failed tag push: not double-wrapped. Correct.

**Findings**

1. **Severity:** LOW. **Class:** design. **Location:** `internal/fabriccore/removal.go` (`removalWorktreeActions` / `Removal` / `RemovalFailure`).
   - **Summary:** a failed records `ActionWorktreePrune` ends the removal after the task worktree is already gone. It skips the task branch delete and the hand-over, which the base reached.
   - **Case:** a pair with no sibling worktree but a sibling branch, where `RecordsRepoRoot` fails. The base `removeSibling` ignored the prune's root failure. Its weft teardown error was read past because the sibling path was gone.
   - **Why it now ends:** the separate prune action fails (`runWorktreePrune` → `storeDir` error) and the list stops. `Removal`'s `siblingGone` holds only for `ActionWorktreeRemove`, so the rule returns empty and `RemovalFailure` reports the prune.
   - **Evidence:** diff 005 `removal.go`, added lines in `removalWorktreeActions` (records `ActionWorktreePrune`) and `case ActionWorktreeRemove, ActionWorktreePrune` (`siblingGone`). Diff 012 `remove.go`, removed `removeSibling` ("`if weftRoot, err := RecordsRepoRoot(l); err == nil`").

2. **Severity:** LOW. **Class:** design. **Location:** `internal/fabricengine/runners.go` `runWeftBranchResolve`.
   - **Summary:** the add's branch resolve always consults origin (`consultOrigin=true`). The base passed `opts.probesOrigins()`, which is false under SkipGit/SkipPush.
   - **Effect:** if the local records branch vanishes between the probe and the resolve, an add under `--skip-git` or `--skip-push` reaches origin and creates a branch tracking origin. Base behaviour would have reported it absent.
   - **Evidence:** diff 011 `runners.go` (`resolveWeftBranch(env.rec, layout, action.Ref, true, env.originRead())`). Diff 006 removed `add.go` `resolveRecordsBranch` (`s.opts.probesOrigins()`). `add.go:74` `probesOrigins` returns `!o.SkipGit && !o.SkipPush`.

Tool calls:
1. One grep of `addanchor.go` `moveForkedWeftToAnchor`, `anchormarker.go` `recordAdoptedWeftAnchor`, the `reconcileEnded` caller, `RefusalOf`/`surfaceRefusal` and core `CleanupOrphan`. My context lacked how `runsRoot`, the adopted anchor value, the ended-run error path and refusal unwrapping behave.
2. One read of `addanchor.go` lines 70–90 and `originreconcile.go` lines 410–430. My context lacked the guard on `runsRootRel` and what the caller does with `res` on error.

No throwaway repositories created.
