```yaml
lens: fix-claims
outcome: reported
```

Checked the claims the fix added or rewrote in cards 2, 3 and 5 against the code at HEAD.

**MEDIUM: card 3's step rule for the task worktree is missing today's condition.**
- **Changed text:** `_lym/plan/03-remove-rule.md`, Action list, the sentence on `RemovalResult`: "the task worktree's step when its path is gone".
- **Summary:** today the task worktree step is added only when the pair had a registered task worktree. The new sentence adds it whenever the path is gone, so it would add the step for a pair with no task worktree, or one removed by hand. That breaks the sentence's "as today".
- **Evidence:** `internal/fabricengine/remove.go` puts `if !pathPresent(target) { steps = append(steps, fabriclayout.RemoveStepTaskWorktree) }` inside `if pair.taskWorktree { … }`, which opens at about line 257. The `else` branch, for a worktree removed by hand, only runs `worktree prune` and adds no step. The sibling clauses in the same sentence keep their "when the pair had one" condition; the task worktree clause lost it.

**Claims that hold:**
- **Fetch text:** `fetch task branch &lt;branch&gt; from origin: &lt;err&gt;` matches `remove.go`: `fmt.Sprintf("fetch task branch %s from %s: %v", …)` leaves origin unquoted.
- **Lookup failure:** `remoteHeadTip`'s error is its own `look up branch %q on %q: %w`, and `originNamespaceAt` reads only local state before the ls-remote. The task-tip failure therefore comes from the ls-remote against the directory with no repository, and that is a refusal.
- **Listing text:** the quoting `"&lt;slug&gt;"` and `"origin"` matches `archive.go`'s `%q`. `ReadFailure.Detail` is `fieldErr.Err.Error()` (`executor.go:85`), so it carries the reader's whole wrapped text. The `read archive_tags of …` prefix is `fieldReadError.Error`'s `read %s of the %s store`.
- **Hook timing:** `afterEnumerate` runs after the origin reads and before the apply loop. `deleteLeftoverUnderLock` does nothing on origin before `pushLocalArchiveTags` lists origin's tags; the lock and `checkedOutBranches` are local.
- **Code repository:** "the code repository" is right. `h.PrimeWorktree()` is `h.Location.WorktreePath()` (`hubforge/hub.go:238`), which is the `repoDir` that `deleteLeftoverUnderLock` uses.
- **Job key:** `delete_task_on_origin` exists in the job's JSON (`remoteteardown.go:72`).
- **Post-removal reads:** removing the sibling reads `os.Stat` of the sibling worktree, `pathPresent` and `weftBranchExists`, and the sibling-branch step needs `pair.siblingBranch`. Both match the new text. Going on to the branch delete after a failed sibling removal whose worktree is gone also matches today's code.

Further tool calls:
1. Read `remoteHeadTip`, searched for `FailedTeardownSteps`, `delete_task_on_origin` and `PrimeWorktree`, and read `remove.go:240-258`. My context lacked the lookup's error text, the job's JSON key, the helper's path and how the task worktree step is guarded.
2. Searched for `FailedTeardownSteps` in the plan and read `originNamespaceAt`. My context lacked where the step-failure function is defined and whether the lookup reads origin before its ls-remote.
