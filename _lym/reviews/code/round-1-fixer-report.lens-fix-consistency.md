```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set.

1. **MEDIUM** — `internal/gatecli/green.go#stillOnTree` (new `DirtyPaths` read); twin left unchanged at `internal/gatecli/starttree.go:24`.
   The comment says a detached run whose front tree matches HEAD "runs no `git status` of its own".
   `recordPass` now calls `verifytree.DirtyPaths` through `stillOnTree` after each passing run, so that call does run `git status`.
   The claim holds only for the start-tree read.

2. **LOW** — `internal/gatecli/cli.go:99-100`, the `test` Long text as shortened in `ae0d42006`.
   "run the same command again …; it then prints the result" is followed only by "A run still going is joined even after an edit; --restart starts over instead."
   It no longer says that a call after an edit to an ended run starts a fresh run instead of printing that result. It also no longer says that a joined run's result is for the earlier tree.
   Its twin in `cardverify.go` Long, `docs/overview.md` and `internal/gatecli/doc.go` states these, and F1's `fix` asked for the help of both verbs to say it.
   The `--restart` flag text covers only "joins that run while it goes on". The 2000-byte Long cap limits the room.

3. **LOW** — `internal/gatecli/doc.go` "Green record": "A dirty worktree, judged by `verifytree.DirtyPaths` once per call, neither reads nor writes the record."
   The worktree is now judged again at each pass, and a dirty one is not written. The changed paragraph below it says so, which leaves "once per call" stale for the write half.

Tool calls:
- Read `starttree.go` and grepped `git status`/`during the run` in the gate packages, plus the help lines of `cli.go`: my context did not hold `starttree.go`.

No throwaway repository was created.
