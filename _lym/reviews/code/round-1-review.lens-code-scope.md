```yaml
lens: code-scope
outcome: reported
```

Scope trace of the diff against the board entry's Goal points: most points are built, but two are only partly built and one new `gitrepo` method goes against a point.

**Decisions.** The answer key is the decision record alone, and it holds no `Added after Discussion` entries. Goal points under `## Goal`:
- G1: every verb runs through the runner registry.
- G2: `runRule` drops its runner map, and every steps struct, runner map, `keepingLastError` and `keepingFirstError` goes.
- G3: action kinds that run one git effect merge in `fabriccore`.
- G4: only `destroy.go` and `housekeeping.go` run git through `gitexec`.
- G5: only `destroy.go` calls `ResetHard`.
- G6: `gitrepo.New` is called only in the reader.
- G7: the registry takes the reader's handles, so a run opens each repository once per process.
- G8: `gitrepo` gains no destructive or `gc` method.
- D8 and D9 bound the change.

**Per change:**
- Pull, fast-forward, Bolt pull, hub pull and code-tip settle moved onto the registry, with their facts on outcomes (commit 9b2215f, `fabriccore` pull/boltpull/hubpull/codetipsettle/parenttips, engine pull/hubpull/codetipsettle/runners): G1 and G2.
- Commit, hand-over and replay moved onto the registry; `ActionSetAsideTag` merged into local `ActionTag` (3f68ea5): G1, G2, G3.
- Merge and its lifecycle verbs moved onto the registry; `ActionFastForward` merged into `ActionUpstreamFastForward` (6effc8e): G1, G2, G3.
- Anchor change moved onto the registry (2a26e3d): G1 and G2.
- Side push and pair push records landing moved onto the registry; `runRule` takes `*runEnv`; `runnerMap` and `keepingLastError` deleted (e9a04c4, `executor.go`, `pushclassified.go`, `pushanchored.go`): G1 and G2.
- Engine `doc.go` and the gitrepo doc text: forced by the traced changes.
- Prune, unstage, read-tree, checkout-index, ref delete, checkout and switch moved into `destroy.go`; porcelain parsing replaced by typed status entries; `IsPermanentRemoteRejection` moved to `gitrepo` (17ebfd2, a21ca0a, 1e26276): G4.
- New typed `gitrepo` writes and reads (setup, branch, ref, object, index-build, worktree, patch, tag push, `FetchUnderHeldRemoteRefs`) (50c24d5, 924253e, 1e26276): G4 and G8.
- `cmd/lym` pinned-method list and the dropped `remoterefslock` allowlist entry: forced by G4.
- Every helper takes a handle or a reader in place of `gitrepo.New` (86ebebd, fc4606b, 6a7d8a1): G6 and G7.
- `DropLocal` signature change: forced by G6.
- Codetipsettle verdict stop "committed nothing": forced by G1/G2; it is the old runner's error text, moved into the core.
- Hand-over's origin delete through the registry's gated delete: G1/G3.
- Comment line-break commit ab71382: forced, comment lint.
- No change traces to nothing.

**Per decision:**
- G1, G2, G3: built. A grep of non-test engine files finds no `keepingFirstError`, `keepingLastError`, `runnerMap`, `actionRunner` or `*Steps struct`.
- G4: built. A grep finds no `gitexec.Run*` call outside `destroy.go` and `housekeeping.go`.
- G5: built. `.ResetHard(` appears only at `destroy.go:2633` and `destroy.go:3214`.
- G6: partly built. See finding 1.
- G7: partly built. See finding 2.
- G8: contradicted by `UpdateRef`. See finding 3.

**Findings:**

1. **MEDIUM, scope.** `internal/fabricengine/pull.go:734`. G6 is not fully built: `weftEndedByOrigin` passes `gitrepo.New` as a function value to `weftEndedCandidates`. So the Bolt checkout gets a handle the reader never opened, outside the reader. Its caller at `internal/fabricengine/pushclassified.go:1060` also builds a bare `&Fabric{records: repo}`. A grep for the call form `gitrepo.New(` finds only `snapshotread.go:105`, so the summary's claim that the reader is the one caller hides this site.
   - Evidence: `pull.go:733-738`, `pushclassified.go:1060`.
   - Fix: hand `weftEndedCandidates` the caller's `reader.repo`, and thread a reader from `pushclassified.go:1060`.

2. **LOW, scope.** G7 is only partly built. Several helpers that a rule run reaches still build a fresh `newSnapshotReader` per call, so one run can open the same repository more than once per process. The change description's review notes admit this.
   - Sites: `PathTracked`, called inside `runRecordsFork` through `createWeftWorktreeDroppingRuns` (`forkrecords.go`); `CommitRecordsPaths`, `ExcludeAnchoredDir`, `HoldRecordsWriteLock`, `CommitShortname`; `Open(pair)` in `pullPairSide`, inside the hub pull's run.
   - Evidence: `internal/fabricengine/forkrecords.go:163`, `hubpull.go:774`, `gitexclude.go:221`, `recordsgit.go:532`.
   - Fix: pass the run's reader through those paths, or record why each keeps its own.

3. **MEDIUM, design.** `internal/gitrepo/refcreate.go:382-391`. G8 says `gitrepo` gains no destructive method. The new `UpdateRef` runs `git update-ref <ref> <target>` with no old-value check, so it overwrites any existing ref, branches included. Its one caller is the held-records ref write at `landing.go:233`.
   - Evidence: `refcreate.go:387`; the caller found by grep.
   - Fix: make it create-only (pass `""` as the old value, as `CreateBranchAt` does), or bind it to the held-records ref namespace. If overwriting the held ref is required, the move belongs in `destroy.go`.

Tool calls:
1. Grep of the engine for leftover runner maps, steps structs, `gitrepo.New(`, `gitexec` runs and `ResetHard`. My context held only the diff, not the landed tree.
2. `pull.go:728-742`, a grep for git-output parsing and for the ahead/behind read, and `destroy.go`'s `gitexec` sites. The diff pieces in context did not show `weftEndedByOrigin`'s body or the landed `destroy.go` call list.
3. Grep for `UpdateRef` callers and stderr matching in the engine. Needed to see what reaches the new ref write; it was not in the diff pieces I had read.

I created no throwaway repositories.
