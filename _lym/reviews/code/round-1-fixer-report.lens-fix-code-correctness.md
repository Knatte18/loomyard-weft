```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

no findings

The fix changed no code, function, signature or test, only two sentences of `_lym/landing/summary.md`. Both match the code:

- `relaunchAfterExit` takes `slug` as a parameter (`internal/orchcli/watch.go:197`).
- The `exited` closure reads the slug at each relaunch (`internal/orchcli/watch.go:311-316`).

No further tool calls made.
