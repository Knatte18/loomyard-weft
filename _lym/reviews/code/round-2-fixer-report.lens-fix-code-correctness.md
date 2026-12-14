```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the F4 fix, three doc-comment rewrites in `internal/fabricengine/destroy.go`.

no findings

The fix changes no code, signature or test. Each new claim holds for the callers shown:

- `removeMergeState` and `writeDetachedHead` get only the host's `gitDir` (`h.gitDir` or `f.host.gitDir`). Both write through the no-follow helpers below it.
- `resetIndexAndWorktree` gets only `h.confined`, whose git runs start through the confinement wrapper.

I made no further tool calls.
