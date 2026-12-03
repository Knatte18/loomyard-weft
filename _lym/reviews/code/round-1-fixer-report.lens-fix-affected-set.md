```yaml
lens: fix-affected-set
outcome: reported
```

**Task:** fix-affected-set check, rerunning each finding's set search to see whether the fix covers every member.

**Unchecked findings:** none. F1 and F2 were both checked.

**Findings**

- **LOW**, concerning the removal of the "since a farm run ships the tree of a worktree of the hub" clause (`internal/gatecli/farmroute.go:128`, F1). The same claim still stands at `internal/gatecli/run.go:198`: "A farm run ships the tree of the hub's worktree, so a plain worktree's tiers run on this machine."
  - Evidence: `runFarm` builds `worktreeTree{root: e.request.root, ...}` (`farmroute.go:246-248`), and in a plain worktree `request.root = plainRoot` (`run.go:76-77`, `:109`). The claim F1 judged false therefore remains one file over.
  - Scope caveat: the fix did not touch that line. The review's `fix` key says to leave it alone unless a true reason is found, so under the rubric's untouched-text rule the parent may reasonably decline it.
  - The search turned up no other site giving this reason. `doc.go:506`, the bar string at `farmroute.go:144` and the test comments state only the rule.

- **F2:** the set is covered. `plain:` is set only at `run.go:171`. The other `&execution{` in non-test `gatecli` code (`run.go:103`) is the lint-only path and runs no tier. `farmBar` and `placeTier` are called only from `runGreenAware`, and `rungate.go:33` reaches it through `runTest`. The extended flow test drives that one wiring site, and the fixer saw it fail with the line removed.

**Tool calls**
1. `git grep` for the "ships the tree" and "plain worktree's tiers" wording: my context lacked a repo-wide list of sites giving F1's reason.
2. `git grep` for `plainRoot`, `plain:` and `.plain`: my context lacked the wiring sites outside the files already read.
3. `git grep` for `&execution{`, `placeTier(`, `farmBar(` and `runTest(`: my context lacked the full list of constructors and callers.

I created no throwaway repositories.
