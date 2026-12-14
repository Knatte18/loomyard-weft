```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with a concrete input.

**List**
- `parseGitInvocation` with `--git-dir=$a reset` (the `=` form): sets `repositoryApart` and `dirKnown=false` and does not skip a word, so the subcommand is `reset`. Correct.
- `parseGitInvocation` with `--git-dir x commit` (separate word): skips `x`, subcommand is `commit`. Correct.
- `parseGitInvocation` with `--git-dir` as the last word and no value: `i` passes the end, there is no subcommand, and nothing counts. Correct.
- `parseGitInvocation` with `-C /tmp/r --git-dir=/target/.git` and with `--git-dir=x -C y`: `repositoryApart` is set either way, and `-C` never sets `dirKnown` back. Correct.
- `describeGitDirectory` with `repositoryApart` set: returns the new wording. Correct.
- `describeGitDirectory` with `!dirKnown` and no repository option: in `runsMutatingGit` this state comes only from a bare `cd`, `cd -`, or a relative `cd` after one, so "after a bare cd or cd -" is true. Correct.
- `describeGitDirectory` with both a bare `cd` and `--git-dir`: the `repositoryApart` case wins and the bare `cd` goes unnamed. The `git -C <dir>` advice is incomplete here, because a relative `git -C` after a bare `cd` still counts. Finding 2.
- `forkViolation` message composition for the new test row: `counted as <rule>, run in <new wording> — a fork must never…` matches `errSubstr`. `targetUntouched` is false, so the way forward is `revertWayForward`. Correct.
- The new test row's data flow: `d=` is set, `git init $d` records `.scratch/gitcheck-fix-claims`, `git -C $d commit` passes, and `git --git-dir=$a reset` is counted under `ruleOutsideCreated` with the new wording. Correct.
- `pushMutates` reached under `--git-dir`: it never calls `describeGitDirectory`, so the error names no repository option and no `git -C`, and the rule it states is false. Finding 1.
- `recordRemote` under `--git-dir`: a later push is counted as `rulePushAfterUnknownRemoteChange`, worded as "a directory the audit cannot resolve". That wording no longer matches how the audit now describes `--git-dir`. Covered by finding 1.

**Findings**

1. MEDIUM, design. Location: `internal/burlerengine/cluster.go:359-397` (`pushMutates`) and `cluster.go:255-257`.
   Summary: a push under `--git-dir` or `--work-tree` from a repository the fork created gets an error that misstates the reason and does not name `git -C`.
   Example: `git init /tmp/r; git init /tmp/s; git -C /tmp/r remote add o /tmp/s; git --git-dir=/tmp/r/.git push o main`.
   - `rootOf` returns `""` because `dirKnown` is false.
   - `repos.remotes[""]` has no `o`, and `o` is neither a URL nor a path, so the push is counted as `rulePushToRemoteOutside`: "a push to a remote the fork did not point into a repository it created".
   - That is false: the fork did point `o` there. The real cause is `--git-dir`.
   - `found.directory` is set only for `ruleOutsideCreated`, so the error never names `git -C`.

   The same gap follows a `git remote` change under `--git-dir`. The push that comes after it is worded "a git remote change in a directory the audit cannot resolve" (`cluster.go:115`, `cluster.go:446-447`), with no `git -C`.
   The decision record asks for the allowed form in "the audit's error". The diff reaches only the `ruleOutsideCreated` path.
   Evidence: `cluster.go:255-257`, `cluster.go:360`, `cluster.go:378-391`, `cluster.go:446-447`.

2. LOW, design. Location: `internal/burlerengine/cluster.go:273-277` (`describeGitDirectory`).
   Summary: for an invocation that has both a bare `cd` or `cd -` and `--git-dir` or `--work-tree`, the error mentions only the repository option.
   Its advice, "a fork reaches a repository it created only through git -C <dir>", leaves out that a relative `git -C` after the bare `cd` would still count. A fork that follows the advice can be halted again.
   Evidence: `cluster.go:240-243`, where a bare `cd` clears `dirKnown`; `cluster.go:273-277`.

I made no tool calls and created no throwaway repositories.
