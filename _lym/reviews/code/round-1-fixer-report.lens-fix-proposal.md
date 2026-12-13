```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check, challenging the reviewer's proposals that the fix carried out (F1–F7).

**1. MEDIUM: the F1 bare-directory match (`internal/autorunfiles/autorunfiles.go#isAutorun`) still misses a gitlink named `.vscode`.**
- The proposal assumes git always lists a gitlinked directory by its own path. A committed `.gitmodules` with `ignore = all` for that path breaks this.
- In a throwaway repo, a commit adding that `.gitmodules` and a `160000` entry at `.vscode` gave `git diff --name-only --no-renames HEAD~1 HEAD` = `.gitmodules` only. `.vscode` was in `ls-tree` but not in the diff.
- With `--ignore-submodules=none` added, the diff listed both.
- The review says `ChangedPaths` runs that diff without the flag. So `Touched` never sees `.vscode`, and Finalize lands it with no halt.
- The same blind spot hides a later gitlink pointer change from the approval's `since` comparison.
- The exposure needs the operator to populate the submodule before VS Code finds a `tasks.json` in it.
- The likely fix is to pass the flag in the `gitrepo` diff behind `ChangedPaths`. Check its other callers first; I did not read them.

**2. MEDIUM: the F3 dirty check (`internal/loomcli/autorunapprove.go`, `verifytree.DirtyPaths`) can be blinded.**
- F3's premise is that the working copy the operator reviews can differ from the approved HEAD.
- `git status --porcelain` reports nothing for an edit to a file marked `git update-index --assume-unchanged`; I confirmed this in the throwaway repo.
- An agent that writes the worktree can commit a malicious `.envrc`, mark it, and leave a benign working copy. The verb then approves HEAD while the operator reviews other content. `--skip-worktree` behaves the same way by git's design, though I did not run it.
- A check that does not trust index flags would compare each touched file's working content with its blob at HEAD, for example with `git hash-object` against `rev-parse HEAD:<path>`.

I found no other breakage in the F2, F4, F5, F6 or F7 proposals.

Throwaway repository created and removed: `.scratch/gitcheck-fix-proposal`.

Extra tool calls:
- Git test of the gitlink under `ignore = all`: my context had no evidence of how diff treats it.
- Git test of the diff flag and `--assume-unchanged`, then removal of the repo: my context did not show either behaviour.
