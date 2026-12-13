```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, walking each branch `hubWriteRefusal` adds or changes, plus the new test row.

**Branches walked**
- **New branch** (`hubwide.go:85-88`). Case: strand `ly-task-a-loom`-style slug name, `sandboxWrite` returns `(false, nil)`, module `creel`. It returns the prime-worktree-only refusal, with no `creel.sandbox_hubs` clause. Correct: a listed hub would still hit `hubwide.go:92-95` and be refused, so leaving the clause out is right.
- **Not-permitted branch, other modules** (`hubwide.go:89-90`). Case: module `loom`, and separately module `""` (the reconcile write of every module), with `(false, nil)`. It keeps the sandbox suggestion. Correct: for both, `permitted=true` falls through to the prime check, so listing the hub would let the write through.
- **Permitted creel branch** (`hubwide.go:92-95`), unchanged. Case: `creel` with `(true, nil)`. Refused, and it names only the prime worktree. Correct.
- **Error branch** (`hubwide.go:82-84`), unchanged but reachable by a creel write. Case: `creel`, `sandboxWrite` returns `(false, errors.New("read creel.yaml: permission denied"))`. It refuses with the way forward "resolve the cause above and re-run". For `creel` that re-run can never pass: whatever `sandboxWrite` returns, the write is refused (line 87 or line 93). So for a creel write this way forward is futile, the same flaw the task removes from the not-permitted branch. The doc comment at line 72 holds for this branch only literally: the branch suggests no listing, but it implies that settling the sandbox question would help.
- **Empty strand name.** Case: `strandName = ""`. `TaskSlug` returns `""`, so it skips straight to the prime check. Correct, and unchanged.
- **New test row** (`configcli_test.go:1655-1664`). Case: `taskSessionGuard(false)`, module `creel`, `prime: true`. The guard calls `hubWriteRefusal` with module `creel`, which reaches the new branch. Without the change, the general message carries `creel.sandbox_hubs` (rendered by `KeyName`; the row at line 1647 asserts that same string), so the check at line 1660 would fail. The row reaches the changed branch and would fail without the change. `wantErr: "from the prime worktree"` is a weak substring, but `wantErr` is checked first, so `out` is not empty and the `strings.Contains` negative check is not vacuous. Correct.

**Findings**

1. **LOW · design** · `internal/configcli/hubwide.go:81-84`
   - **Summary:** When `sandboxWrite` fails, a creel write is refused with the way forward "resolve the cause above and re-run". A re-run can never let a creel write through, since lines 86-87 or 92-93 refuse it whatever `sandboxWrite` answers.
   - **Fix:** For `module == creelconfig.Module`, refuse with the prime-worktree-only way forward before calling `sandboxWrite`, or leave the re-run clause out of that branch.
   - **Evidence:** `hubwide.go:81-95`.
   - This branch is not a changed line, but it is the one remaining path where a creel refusal names a way forward that cannot succeed, which is what the goal asks to remove.

Tool calls: none. Everything was in the inherited context. I created no throwaway repositories.
