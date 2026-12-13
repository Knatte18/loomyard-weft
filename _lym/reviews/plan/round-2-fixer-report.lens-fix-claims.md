```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens, checking the sentences the fix added or rewrote against the code at HEAD. Three findings.

1. **MEDIUM**: card 12, records push, "Bound: the push's other reads still follow the records HEAD, so a HEAD switched after the check can skip or repeat the push or misname its failed-push record; it never changes the branch sent."
   - The bound leaves out that a switched HEAD can also push a branch the flow would otherwise hold back, so the list of effects is wrong.
   - `pushJob.readSide` reads the upstream through `j.repo.UpstreamSHA()`, which is HEAD's, and `PushSide` pushes a branch with no upstream without reading origin (`internal/fabriccore/pushside.go:355`; test row `BranchWithNoUpstreamIsPushedWithNoOriginRead`).
   - The records-side origin view is `branchGoneOnOrigin`, which looks up `CurrentBranch()` (`internal/fabricengine/pushclassified.go`, `observeOrigin`).
   - So a HEAD switched after the check can make the push recreate the pair's records branch after origin dropped it.

2. **MEDIUM**: card 12, "Bound: the records sync's commit and the records push run git, and open their own files in the records worktree and its git dir, as outside a host run, so their reflog appends and file writes follow a link planted there."
   - For the commit this contradicts the same card's sync step ("the records lock, the merge record read and the correspondence index follow no link") and card 8's "Records-side files" section, which opens those files without following a link under `hostRecords`.
   - The reading that holds is narrower: git's own writes, plus the push's own lock, exclude and bookkeeping files.

3. **LOW**: card 5, test sentence, "the admin dir with its `commondir` and `HEAD` files, which `dotgit.Read` reads as files".
   - `dotgit.Read` reads the `.git` entry and `commondir` and never reads `HEAD` (`internal/dotgit/dotgit.go`, `Read`). Only `IsRepository` stats `HEAD`.
   - The clause came from the review's proposed fix.

Checked and holding:
- The only `TakeoverError`/`TakeoversError` sources on a pair push are inside `retryWeftPush`, so "with no replay, no takeover entry is read" is true.
- go-git opens a common dir as a bare repository, so `RefSHA` on the store handle works.
- `PushBranch("", branch, ns)` takes the same path as `PushRebaseFree`.
- `RunRequest` carries `Kind`, and I found no code that removes broker run directories.

Tool calls (3); no throwaway repository created:
- `goGit` in `gogit.go`, plus a grep for takeover sources: my context lacked how go-git opens a common dir and where takeover errors are raised.
- Greps of `fabriccore/pushside*.go`, broker run-directory removal and `RunRequest`: my context lacked the push rule's upstream branch and run-directory retention.
- Grep of the commit path's code-worktree reads: my context lacked `readForeignProbes` and `commitWeftLocked`.
