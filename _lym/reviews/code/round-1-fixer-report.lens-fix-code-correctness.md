```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

no findings

- Read `internal/lock/lock.go` (`AcquireWriteLockContext`) and `Repo.callContext` in `internal/gitrepo/gitrepo.go`. My context lacked both, and I needed them to confirm that the wrapper reads `ctx.Err` nowhere before `oslock` does, and that a handle from `NewContext` carries the context to the round-lock wait.
