```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff changes, I ran one concrete case through the code.

**Per function or branch: the case I ran, and the result**

- **`lymcwd.MainWorktreeRoot`**
  - Linked worktree: the `commondir` file resolves to `&lt;main&gt;/.git`, so it returns `&lt;main&gt;`. Correct.
  - Main worktree: `CommonDir` is `&lt;root&gt;/.git`, so it returns `&lt;root&gt;`. Correct.
  - A bare common dir (`repo.git`), a submodule (`.git/modules/x`) or a separate git dir: the base name is not `.git`, so it returns `ErrNotAGitRepo`. Correct.
  - A path that does not exist: `EvalSymlinks` fails and it returns `ErrNotAGitRepo`. Correct.
- **`hubOfRepository`**
  - A main root that is in no hub, or whose hub has no board: not found, and the caller keeps the old behaviour of reading the worktree's own `gate.yaml`. Correct.
  - A main root in a records worktree: `CodeLocation` maps it to the paired code worktree. Correct.
  - A `resolveHub` error: swallowed, and the caller falls back to the old path. Acceptable, since the old refusal still applies.
- **`loadGate`, plain branch**
  - A hub config that is absent or broken: refused at `loadStepHubConfig` with the hub's refusal text. Correct.
  - `location` set to the hub worktree and `plainRoot` to the plain worktree root: checked below.
- **`runTest` with `plainRoot` set**
  - No targets: refused. With `--gate`, `--all`, `--base` or `--card` and no targets, `flagShapeRefusal` already allows one scope form only, so these are refused too. Correct.
  - With targets, `computeScope` returns `scopeTargets` and touches no `location` state. A marked `--gate` key scans `request.root`, which is the plain root. Correct.
  - `green` is nil, which skips the carry path in `green.go`. Correct.
  - The prebuilt store is the hub's, but `PrebuildLym` keys each binary by its content, so nothing crosses over. Correct.
  - The farm is skipped. Correct.
  - Slug and priority come from the hub worktree, as documented.
- **`detachfront.frontDecision` for a plain worktree under a strand:** see finding 3.
- **`cardfixer` new tuple:** the `inHub` gate before `loadGate` keeps a plain worktree out of this path. Correct.
- **`judgeFreshness` with `joinOnly`:** skips the blame and still runs the second loop, which joins each run to its landing. `ListLanded` reads only `Tag`, `Commit` and `Committed`. Correct.
- **`keptRecordsAtTag` via `FilesUnderDirAtRevision`:**
  - Nested files: paths come back relative to the directory and are joined to `kept`, then sorted. Correct.
  - An absent directory: empty result, no error. Correct.
  - Executable or symlink entries: `IsRegular` filters them the same way the old `FilesInDirAtRevision` did (`blobread.go:185`). Same result.
  - The fake matches, using a `CutPrefix` on `dir+"/"`. Correct.
- **`judgesnapshot` exemption via `keptAsksDir`**
  - With `JudgeParent` nil, `keptAsks` is empty and nothing is exempt. Correct.
  - `_lym/kept/index-row.json` is not under `_lym/kept/asks/`, so it is still named. Correct.
  - See finding 4.
- **`resumeJudgeSession` with a kept snapshot, called after `settleOpenSession` found the session clean:** see finding 2.
- **`resumeJudgeSession` with a lost snapshot:** clears the flag, restamps and takes a new snapshot. Same as before the diff. Correct.
- **`askToRepeat` reading the stale `rec`:**
  - With `SnapshotLost` set in the old `rec`, it returns false, as it did before the diff. Unchanged.
  - With `Open` false, it returns false, so running `openJudgeSession` (which calls `removeJudgement`) first changes nothing. Correct.
- **`ownWrites`**
  - A file only the walk wrote: restored. Correct.
  - A file another process wrote after the second snapshot: kept. Correct.
  - An empty file: `os.ReadFile` gives a non-nil empty slice, so `sameSnapshotBytes` treats it as present. Correct.
  - A file another process wrote between the two snapshots: removed. See finding 1.
- **The failure paths before the second snapshot:** they still restore the whole of `prior`. See finding 1.

**Findings**

1. **MEDIUM, design.** `internal/hubreconcile/walk.go`, `reconcileWorktree` / `ownWrites`: an override written during the walk's own writes is still removed when the commit fails.
   - Evidence: the first snapshot is taken at `walk.go:415` and the second at `walk.go:465`.
   - Case: `beam.local.yaml` is absent in `prior` and an operator writes it while `configsync.ReconcileAll` or `RenameWorktreeValues` runs. The second snapshot (`wrote`) then holds the operator's bytes, which differ from `prior`'s nil and still match the disk. `ownWrites` (`walk.go:736-749`) counts the file as the walk's own write, and `restoreConfig` deletes it.
   - Every failure before the second snapshot still calls `failRestoringConfig(prior, …)` on the whole of `prior`. That covers the `ReconcileAll` error, the `filepath.Rel` error, the `accountLettersForRename` error, the `RenameWorktreeValues` error and the second `snapshotConfig` error, so an override written since the first snapshot is removed on those paths too.
   - #378's loss therefore stays open for writes made during the walk's own write phase.
   - Fix: build the restore set from the files the walk itself wrote (the applied results and the renamed beam file), not from the difference between the two snapshots, and use that set on every failure path.
2. **MEDIUM, design.** `internal/driftengine/verify.go:599-611` together with `runJudgeSession` (`verify.go:970-978`): the new window restart on resume never reaches the halt path the issue reported, and is redundant everywhere else.
   - Evidence: whenever a step resumes an open session over a kept snapshot, `settleOpenSession` has already run (`verify.go:173-182`). Its check calls `recordGuardHalt` with `returned=false` and no changes, which already stamps `CheckedAt`, clears `EndedAt` and sets the halt to nil (`verify.go:786-787`). A lost snapshot was already restamped before the diff.
   - A re-step that still finds changes halts inside `settleOpenSession`, before `runJudgeSession` and so before the resume. That halt is still dated against the earlier window start.
   - This is the reported scenario: two halts sharing the 12:40:18Z start. So the issue's ask, that a re-step open a new window, is not delivered by this change.
   - The summary's line "A second halt then no longer dates its changes against a window that spans both attempts" is not borne out by the code. The same goes for the `Root-Cause` half "resumeJudgeSession restamped the window only for a lost snapshot".
   - Fix: decide what a re-step that still finds changes should date them against (for example, restamp the window start on each guard check that halts), or drop the claim.
3. **LOW, design.** `internal/gatecli/detachfront.go:286-311`, `frontDecision`: for a plain worktree under a strand name, the front still resolves the plain worktree, not the hub.
   - Evidence: the keep-warm resolver reads `fabricengine.ConfigDirs` of the plain worktree, which holds no hub config, so it falls back. `chooseCap` reads records from the plain worktree's wait dir (`detachfront.go:482`), while the run itself writes them to the hub's run-log dir through `runLogDirOf(hub, true)`.
   - `pool` is nil, so the check for a slot an enclosing gate run holds is skipped. Such a call can detach instead of running inside the slot it inherited.
   - Fix: resolve the hub through `hubOfRepository` here as `loadGate` does.
4. **LOW, design.** `internal/driftengine/judgesnapshot.go:405-416` and `doc.go:20-27`: the exemption's stated reason, that the kept ask copies "only mirror the live ask record", is wrong.
   - Evidence: `seedParentAsks` (`burlerengine/parentreview.go:308-326`) rebuilds the live record from the kept copy when the live record is missing, and `restoreParentReports` writes the kept report copies back to the live paths. So a judge write under `_lym/kept/asks` is read back on a fresh `.lym`.
   - The impact is bounded, since the live record is unguarded either way. The comment and doc should state this read-back rather than "only mirror".

No throwaway repositories were created.

**Tool calls**

1. `verify.go` callers of `settleOpenSession`, `runJudgeSession` and `judgeSessionChanged`, plus `detachfront.go` uses of `recordsDir` and `blobread.go` `FilesInDirAtRevision`: needed for the resume path, the front's record directory and listing parity.
2. `detachfront.go:465-505` and `verify.go:160-200`, `1315-1336`: how the front uses its records directory, and the step entry that runs `settleOpenSession` before `runJudgeSession`.
3. `prebuiltStore` uses and carry functions in gatecli: whether a plain worktree's build or results could reuse the hub worktree's.
4. `gaterun/prebuild.go` `PrebuildLym` keying, and the carry function locations: confirms the store keys binaries by content.
