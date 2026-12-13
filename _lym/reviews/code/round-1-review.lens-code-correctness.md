```yaml
lens: code-correctness
outcome: reported
```

The lens: check that every function and branch the diff adds or changes behaves correctly.

**Each function or branch, the case I ran, and whether it is correct**

- `autorunfiles.Touched` and `isAutorun`:
  - Empty or nil input returns nil. Correct.
  - `web/.vscode/tasks.json` matches through the suffix check. Correct.
  - `.idea` given as a bare path (a symlink or gitlink) matches through `containsRun`. Correct.
  - `.vscode` given as a bare path, when it is a symlink to a directory that holds `tasks.json`: the diff lists `.vscode` and `evil/tasks.json`, and neither matches. **Wrong** (finding 1).
  - A `.vscode` gitlink is the same shape and does not match either. **Wrong** (finding 1).
  - An empty path, or one with a trailing slash such as `a/`: no false match. Correct.
- `containsRun` and `equalFold`: zero-length want never occurs, since every pattern has a segment. Case-folding is correct.
- `AutorunFilesChanged`:
  - `changed` error: wrapped and returned. Correct.
  - Path absent on disk: dropped as a deletion. Correct in Finalize, where the tree was checked clean just before.
  - Path absent only in the working copy while HEAD holds it: dropped. **Wrong** when the verb calls it on a dirty worktree (finding 2).
  - Lstat failure other than not-exist: returned as an error. Correct.
- `autorunStop`:
  - A nil seam returns nil. That matches the doc; production fills every seam, and `TestLandingDeps_EveryFieldPopulated` walks the fields.
  - `TaskHead`, `BranchPoint` or `ChangedPaths` error: `fail`. Correct.
  - Nothing touched: nil. Correct.
  - `parentHoldsWork` error: owner halt. Correct.
  - Approval found, nothing changed since: lands. Correct.
  - Approval found, compare errors: logged, then the halt claims the operator has not approved. Misreported cause (finding 4).
  - Approval with an empty `TaskHead`: halts. Correct.
  - Approval head whose listed files match but whose own range did not hold the touched file: lands (finding 3).
- `Finalize.Call` placement: the check runs after `mergeUnlocked` and the loop re-runs it after each fixer pass that frees the lock. But a conflict resolved under the lock is gated and landed with no second check (finding 5).
- `autorunApproveVerb`:
  - Tented: refused before anything is read. Correct.
  - Head, branch point or changed-paths error: error envelope with a way forward. Correct.
  - Nothing touched: Ok, nothing recorded. Correct.
  - `record` or write error: error envelope. Correct.
  - Dirty worktree: approves HEAD while the operator reviewed the working copy (finding 2).
- `autorunApprovalRecord`: `UserStateDir` or `Hash8` errors propagate. Correct.
- `autorunApprovalReader`: resolves the record on each call. Correct.

**Findings**

1. **BLOCKING, design**, `internal/autorunfiles/autorunfiles.go:79-93` (`isAutorun`). A symlink or gitlink named `.vscode` slips past the check.
   - A throwaway repository confirms it: `git diff --name-only -z --no-renames` lists only `.vscode` and `evil/tasks.json` for a `.vscode` symlink pointing at `evil/`.
   - Neither path matches `.vscode/tasks.json` or `.vscode/settings.json`, because a file pattern needs its full segment run. `autorunStop` returns nil, and VS Code follows the link and runs `evil/tasks.json`.
   - The same holds for a `.vscode` gitlink.
   - A related gap: a symlinked `.envrc` pointing at another tracked file. After an approval, an edit to the target changes no listed path, so `ChangedPaths(approval.TaskHead, head)` shows no autorun file and the approval still holds (`autorun.go:104-108`).
   - Fix: also count a path whose segments equal a listed file's leading directory (such as `.vscode`), and treat a non-regular entry (symlink or gitlink) at or above a listed path as listed.

2. **BLOCKING, design**, `internal/landingshed/autorun.go:244-259` (`AutorunFilesChanged`) and `internal/loomcli/autorunapprove.go:598-634`. The verb approves the committed task head but reads presence and content from the working copy.
   - Concrete case: HEAD holds a malicious `.envrc`, and the working copy has an uncommitted deletion or a benign edit of it. Lstat drops the deleted file, so it is neither listed nor stored in `Paths`.
   - The verb still writes `TaskHead=HEAD`, and Finalize honours that approval for every listed file at HEAD (`autorun.go:104-108`).
   - The operator thus approves content they never saw or were never shown.
   - Fix: refuse when the worktree has uncommitted changes, and read presence from the head's tree with git's `--diff-filter` excluding deletions, never from the working copy.

3. **MEDIUM, design**, `internal/landingshed/autorun.go:103-108`. The approval holds whenever no listed file differs between `approval.TaskHead` and head. It never checks that the files now touched are the files that approval covered.
   - The record's `Paths` is written but never read.
   - Case: the approval was recorded at an unrelated head, such as a stale record from an earlier task in the same anchor, which no teardown deletes. If that head's tree holds `.envrc` identical to the new head's, the new change's `.envrc` lands with no review in this task.
   - The operator approved that content once, but for another change, and the claim at `pattern/PATTERN-lym-files.md:106` that the stale record grants nothing rests on this.
   - Fix: require every touched path to appear in `approval.Paths`, or compare per-path blob ids.

4. **LOW, design**, `internal/landingshed/autorun.go:109-317`. When `ChangedPaths(approval.TaskHead, head)` errors, for example because the approved head was garbage-collected or is invalid, the error is only logged at Warn. The halt reason then says the operator has not approved the files.
   - The way forward is misreported: the operator did approve, and re-running the verb succeeds only by chance.
   - Fix: when the compare fails, put the failed comparison in the halt reason.

5. **BLOCKING, design**, `internal/landingshed/finalize.go:377-401` with `679` and `1476`. `autorunStop` runs only after `mergeUnlocked`.
   - `landUnderLock` → `mergeAndGate` → `mergeParent` merges the parent again under the lock through `fz.resolver.Resolve`, which runs the conflict session on a conflict.
   - That happens for a run outside the queue (`action == queueOff`, as with a pull-request landing or no queue), and on the merge-in-required retry at `finalize.go:745-747`.
   - The conflict session is an agent that can commit an autorun file in the merge. The pass then gates it and lands it, through the parent-side merge or `mergeOnGitHub` after `pushTask`, with no autorun check on that head.
   - Fix: run `autorunStop` again after `mergeAndGate` and before `mergeOnGitHub` and the parent-side merge, or whenever `mergeParent` made a merge commit under the lock.

Tool calls:
- Created a throwaway repository at `.scratch/gitcheck-code-correctness`, committed a symlinked `.vscode` directory, read the diff git lists for it, then removed the repository. My context showed the diff code but not git's output for a symlinked directory.
