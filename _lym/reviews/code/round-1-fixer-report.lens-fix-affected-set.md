```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of this round's change set, rerunning each set-based finding's search.

Unchecked findings: none. F1, F3, F4 and F5 were searched again. F2 and F7 were checked against output already in context. F6 concerns a single site, not a set.

Findings:

1. **LOW**: F5, the changed teardown-lock bullet in `internal/fabricengine/doc.go` ("Work that tears down, rebuilds, archives, hands over or takes over the pair takes it exclusive").
   - The list leaves out making a pair. `runAdd` takes the lock exclusive on every add (`internal/fabricengine/add.go:180`, `t.lockPairTeardown(...)`, "re-run the command that made the pair"), including a plain first add that rebuilds nothing.
   - The review's `fix` said to name Add if "removes or rebuilds" did not fit. Adding "makes" to the list covers it.
   - The other exclusive takers found fit the list: remove, cleanup, remote-warp cleanup, discard, settle, teardown child, owner archive, hand-over and takeover.

2. **LOW**: F3, the added exception sentence in `doc.go` `# Guards` ("may do so itself under a reasoned allowlist entry of the destructive guard").
   - One removal outside `destroy.go` has no such entry: `internal/fabricengine/hubworkspace_write.go:87` calls `root.Remove(name)` on stale marked workspace files and records `KindPathRemoved`.
   - None of the banned tokens matches `root.Remove(`, so the guard never asks that file for an entry. The "destroy.go is the one file" claim plus this exception therefore still does not cover it.
   - These are files fabric generates itself, so widening the sentence to cover a rooted removal of fabric's own generated files would close it.

The other sets are covered:
- **F1:** `git grep` finds no other allowlist keyed on the engine's `doc.go`. The remaining reference at `cmd/lym/destructiveguard_test.go:249` is still true.
- **F4:** the claim that there is one caller of `gitrepo.New` is gone, and no `pattern` or `docs` text repeats it as a current rule.
- **F2 and F7:** nothing further found.

I created no throwaway repositories.

Tool calls:
1. `git grep` for references to the engine's `doc.go`: context only had a truncated search output.
2. `git grep` for `gitrepo.New` and "one caller of" across the engine, `pattern` and `docs`: context lacked the docs side.
3. `git grep` for teardown-lock takers, shared and exclusive: context lacked the shared takers and the full `holdTeardown` caller set together.
4. `git grep` for other removal spellings outside `destroy.go`: context had only the `os.Remove` and `os.RemoveAll` sites.
5. `grep` of `hubworkspace_write.go` around `root.Remove` and of `add.go` around its lock take: context had neither body.
