```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals as the fixer carried them out. I found no breaking case, only two LOW points.

1. **LOW** — the new sentences in `pattern/PATTERN-landing.md` ("A run gets the outcome `failed` before its own fixer or fix review runs") and `internal/landingshed/doc.go` ("A run gets the failed outcome before its own fixer or fix review runs…").
   - They state this unconditionally, but `keepOutOfBatches` returns early when `entry.Outcome != ""` or no entry stands.
   - A `conflict` run whose gate fails keeps `conflict` through its fixer, and a run that wrote no entry gets none.
   - The `Call` doc comment in `finalize.go` has it right: "an entry with no outcome gets the failed one".

2. **LOW** (edge case, from reading the code, not reproduced) — `originTargets` in `internal/fabricengine/originreconcile.go`, the new `markedWorktree` call for detached entries (F9).
   - Every detached, non-prunable worktree in the code repository's list is now resolved before the `wanted` filter, including ones unrelated to the run scope.
   - `markedWorktree` returns an error when `lymcwd.ResolveWorktree` fails, and `originTargets` passes it on, so the whole reconcile and `DropLocal` fail. Before, such an entry was skipped silently.
   - The case I can name is a locked detached worktree whose directory is missing: git does not report it as prunable, so `entry.Prunable` would not filter it out. I did not check how `dotgit` sets `Prunable` for a locked entry.

F1, F2, F4, F6–F8 and F10–F14 gave me no concrete case worth reporting.

Tool calls:
1. Grep of `lymcwd.ResolveWorktree`/`resolveCore` and `RequireWarpWorktree`: my context did not show what they do with a foreign or missing worktree.
