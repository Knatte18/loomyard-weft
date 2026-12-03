```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: trace each change in the diff to the board entry's goal points.

**Decisions.** The record has no `Added after Discussion` entries, so the four goal points are the only decisions.
- **D379**: let `lym gate test` run in a plain git worktree of a repository lym knows, or make its refusal name a way forward.
- **D380**: profile `lym report landed` and cut its time per call.
- **D382**: find who writes `_lym/kept/asks`. Exclude that directory from the judge-change check, or stop the judge writing there. Make a re-step open a new judge window.
- **D378**: worktree creation never removes a local override written after the worktree appears. Failing that, `lym config --layer local` refuses during creation and says when to retry.

**Per change:**
- gatecli `gateload.go` (`hubOfRepository`, the plain-root branch of `loadGate`), the `runTest` plain-root guards in `run.go`, `cardfixer.go`'s new call signature, `lymcwd.MainWorktreeRoot`, gatecli `doc.go`, and the new `TestGateTest_UnsetDirFollowsTheAnchor` steps: trace to D379.
- Moving `loadGate`/`resolveHub`/`configDirs`/`gateLoadRefusal` into `gateload.go` and dropping the `run.go` ratchet entry in `cmd/lym/filelength_test.go`: forced by the D379 change, which pushed `run.go` past its ratchet entry under PATTERN-file-length.
- reportengine `Options.joinOnly`, the `judgeFreshness` guard, `ListLanded`'s `joinOnly` call, `keptRecordsAtTag` through `FilesUnderDirAtRevision`, the `Reader` addition, the fake, `doc.go`, and the `TestListLanded` blame assertion: trace to D380.
- driftengine `keptAsksDir` with the whole-directory exemption, the removed `judgeAskCopies`/snapshot ask copy, the replaced `TestJudgeSnapshot` rows and `doc.go`: trace to D382 (exclusion).
- `resumeJudgeSession` always restarting the window, the reordering in `runJudgeSession`, the new `verify_test.go` case and `doc.go`: trace to D382 (a re-step opens a new window).
- hubreconcile `ownWrites`/`sameSnapshotBytes`, the second snapshot in `reconcileWorktree`, `doc.go`, and `TestEnsure_FailedPairCommitKeepsAConfigFileWrittenBesideTheWalk`: offered for D378, but see finding 1.
- Commits a105b3f63 (comment rewrap) and 82d71e8c5 (test expectation fix): forced by the traced changes.

**Per decision:**
- D379: built by the gatecli and lymcwd changes.
- D380: built by the reportengine changes (the claims lens covers the missing profile figures).
- D382: built by the driftengine changes.
- D378: only partly built. The diff fixes one restore path in hub reconcile, but the path that likely removed the override is untouched, and the fallback refusal is not built either (finding 1).

No change traces to no decision.

**Findings**

1. **BLOCKING · scope**, at `internal/battenshed/seamchild.go:146-169`, with `internal/battencli/wire.go:1556-1575`.
   - **Summary:** D378 is not built. The seed-child step of every run start writes each module's local override from the board task's run settings. It then calls `RemoveLocalOverrides(ctx, modules)`, which deletes every other registered module's `&lt;module&gt;.local.yaml` in the task worktree (`wire.go:1566-1572`). The diff leaves this path untouched.
   - **Why it matters:** this path matches what #378 saw. An operator sets `beam.local.yaml` and `drift.local.yaml` while the run is still at Worktree-Create. Seed-child runs later and removes or overwrites them. An override set after seeding, `judge_ask_parent`, survives. The diff instead changes only hub reconcile's failed-commit restore. The change description says, with no evidence, that "the restore was what removed the override". Neither of the issue's two asks is met: the override can still be removed after the worktree appears, and `lym config --layer local` does not refuse before seeding.
   - **Evidence:** `seamchild.go:164-169` writes the documents, then calls `RemoveLocalOverrides` with keep set to the modules written. `wire.go:1556-1575` removes every other `configengine.LocalFile` under the task anchor.
   - **Fix:** either keep a local override written after the worktree appeared through seed-child (for example, only remove files seed-child itself wrote earlier), or make `lym config --layer local` refuse in a task worktree whose seeding has not finished, naming when to retry. If the parent judges hub reconcile to be the real cause, that is a ruling for the parent.

2. **MEDIUM · scope**, at `internal/hubreconcile/walk.go:415-458`.
   - **Summary:** even on the hub-reconcile path the diff picked, D378 holds only for a failed commit.
   - **Why it matters:** the earlier failure paths still restore the whole `prior` snapshot: `ReconcileAll` failing, the anchor-relative path failing, `accountLettersForRename` failing, `RenameWorktreeValues` failing, and the second `snapshotConfig` failing. Each still removes a local override that another process wrote after `prior` was taken, because `prior` recorded the file as absent.
   - **Evidence:** `failRestoringConfig(prior, ...)` at the `ReconcileAll`, `filepath.Rel`, `accountLettersForRename`, `RenameWorktreeValues` and second-snapshot error returns in the `reconcileWorktree` text read above.
   - **Fix:** limit every one of those restores to the walk's own writes, comparing against the bytes on disk.

No throwaway repository was created.

Tool calls:
1. Grepped `restoreConfig`/`failRestoringConfig`/`LocalFile` and local-file removals across `internal`: the manifest held no other writer or remover of local overrides, which I needed to judge whether D378 is built.
2. Read `hubreconcile/beamdefaults.go:55-100` and `battencli/wire.go:1535-1580`: the two restore/remove sites the first grep found, which were outside the manifest.
3. Grepped `RemoveLocalOverrides` and its battenshed caller context: needed when the seed-child removal runs and what it keeps, which the manifest lacked.
