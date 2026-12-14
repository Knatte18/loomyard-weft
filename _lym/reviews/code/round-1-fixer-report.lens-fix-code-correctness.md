```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed.

One finding.

- **LOW** — the doc comment on `readCommitAhead` (`internal/gitshim/run.go`) says "nothing is staged ... by a commit -a in a worktree that takes no commit", which is wider than the code.
  With HEAD on another branch than the own one, the broker refuses the commit, but `checkCommitState` passes (it checks only unfinished operations and a detached HEAD), so the stage is sent first.
  `checkCommitState`'s own comment says that case is left to the broker.
  Naming the two refused states in the `readCommitAhead` comment would fix it.

I found no wrong result or broken caller elsewhere in the changed code:

- **Forwarding and preflight:** `readCommitAhead`, `checkCommitState`, `requestFor` and `forwardOperations` behave as intended.
- **Reading:** the `stage` alias, the tracking-checkout refusal, the pathspec variables and `-q` behave as intended.
- **Smaller fixes:** the ENOTDIR hook case, `ReadUnfinishedOperations`, `RefuseUnfinishedOperation` and the ENOENT skip behave as intended.
- **PATH prefix:** `PathPrefix`, `LineWithEnv`, `Unwrap` and `sessionPath`/`codeRunPath` behave as intended.
  My search found no other Go consumer of the literal session PATH form.
- **Tests:** the parent's red checks show the added rows failing with their code broken.

Tool calls:
- One grep over `internal` and `cmd` for other consumers of the session PATH form. My context had not searched for them after the change.
