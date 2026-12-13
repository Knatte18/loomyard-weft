```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims: I checked every claim the fix added or rewrote against the code at HEAD and against git 2.53.0.

**[BLOCKING] D10, first bullet: the host would merge the wrong branch.**
- **Text concerned:** "`merge-in` takes no branch from the caller: the host merges the parent branch the worktree's origin record names."
- **Summary:** The merge task's worktree is a task forked from the beam, so its own origin record names the beam as its parent branch. Following this sentence, the host would merge the beam into the task instead of bringing the beam's parent branch into the beam. The F1 premise stays unresolved for every merge task.
- **Evidence:**
  - `internal/beamcli/mergeparent.go:40-44,86-91` takes the merge source from `deps.OriginRecord(slug)` of the beam, then `origin.ParentBranch`.
  - The task body says "This task's branch forks from the beam".
  - `internal/fabriclayout/readtypes.go:222-228`: `Origin.ParentBranch` is "the warp branch the pair was forked from". `ParentWorktree` is "the worktree the pair was added from".
  - The source the host should read is the origin record's `ParentBranch` of the beam that the task's own origin record names (through its `ParentWorktree` or parent branch). It is not the `ParentBranch` of the task's own origin record.

**Claims that hold:**
- **No code-store variable exists today.** No `LYM_*` variable names the code store; a grep of `internal` and `cmd` for every `"LYM_…"` string shows none. `LYM_CODE_STORE` would be new.
- **The push path holds the remote-refs lock.** Pushes and fetches take it through `withRemoteRefs`: `internal/gitrepo/push.go:105,230,259`, `pull.go:38,63`, `pushdestination.go:108`. `HoldRemoteRefs` is in `internal/gitrepo/remoterefslock.go:47`.
- **Gated kinds run on a detached host runner.** The runner reports through `result.json` (`internal/strandbroker/doc.go:47-62`), so "the verb waits for that run and prints its result" can be built.
- **The reset flags exist.** `lym webster reset` has `--to` and `--batch`, and report-head takes `--batch` (`internal/webstercli/reset.go:252-253`).
- **Hook environment, observed on git 2.53.0 in a linked worktree:**
  - `pre-commit`, `prepare-commit-msg` and `commit-msg` all ran with `GIT_DIR=<common>/worktrees/<name>` and `GIT_INDEX_FILE=<that>/index`.
  - `prepare-commit-msg` got `<admin>/COMMIT_EDITMSG message`, and `commit-msg` got `<admin>/COMMIT_EDITMSG`.
- **Path-form reset needs no common-dir write.** With the common dir's `objects`, `refs` and `logs` read-only, `git reset -q HEAD -- f` exited 0. An attached `git reset --hard` with no commit failed on `refs/heads/t.lock`, which matches D4 forwarding the reset.
- **The Turn 4 search result matches the search output:** loomcli has eight files, and `cmd/lym` is listed.

**Throwaway repository:** I created `.scratch/gitcheck-fix-claims` and removed it with `rm -r`.

**Tool calls:**
1. A grep of `LYM_*` names, the reset flags, `HoldRemoteRefs` users and the gated-kind runner doc. My context did not hold the env names repo-wide or the push lock users.
2. `internal/gitrepo/remoterefslock.go` and the `withRemoteRefs` callers, to confirm pushes hold the lock.
3. A throwaway git probe of the hook environment and of the reset forms with a read-only common dir.
4. The origin record type, `readRecordedParentBranch`, and `mergeparent.go`'s source of the merge branch, to check the D10 merge-source claim. This call also removed the throwaway repository.
