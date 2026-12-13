```yaml
lens: fix-proposal
outcome: reported
```

Task: check, through the fix-proposal lens, whether the reviewer's proposals that the fixer carried out are wrong or break something.

**LOW:** card 5 (`05-strandbroker-git-rules.md`), the rewritten `RuleGitRequest` non-commit-target bullet (F12).
- **Summary:** the claim that only a hand-made `Client.Git` request reaches this refusal is false.
- **Case:** `GIT_ALTERNATE_OBJECT_DIRECTORIES=<other repo>/objects git reset --hard <id only there>`.
  - The variable is not among the five the shim refuses (D4, card 7).
  - `gitexec`'s `childEnv` drops only `GIT_DIR`, `GIT_WORK_TREE` and `GIT_OPTIONAL_LOCKS`, so the shim's `rev-parse --verify <rev>^{commit}` resolves the foreign commit and forwards its id.
  - The code store lacks that commit, so a shim call reaches this refusal.
- **Impact:** the refusal and its way forward still behave correctly; only the stated reachability ("since the shim resolves its target to a commit of that store") is wrong.
- **Source:** the premise came from the review's proposed fix.

I built no breaking case for the other carried-out proposals (F1, F3–F6, F8–F11, F13, and F7's as-proposed parts). For F5, a grep of the test files found none that asserts the frozen `-- git` line or calls `gitCommandLine`.

Throwaway repositories created: none.

Tool calls:
1. Grep of `internal` and `cmd` test files for the freeze line and `gitCommandLine`: my context did not show whether an existing test depends on the literal `git` program that F5's change replaces.
