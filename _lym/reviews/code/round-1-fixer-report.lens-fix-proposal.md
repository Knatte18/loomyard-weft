```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out as proposed (F1 and F2; F3 was fixed differently).

1. **LOW**: the new `rulePushUnderRepositoryOption` text in `internal/burlerengine/cluster.go` gives the same incomplete `git -C` advice that F3 removed from `describeGitDirectory`.
   - Case: `git init /tmp/r; git init /tmp/s; git -C /tmp/r remote add o /tmp/s; cd; git --git-dir=/tmp/r/.git push o main` is counted as that rule, which says only "through git -C <dir>".
   - A fork that follows it with `cd; git -C /tmp/r push o main` is counted again. `dirKnown` stays false after `-C`, so `from` is "", the remote `o` is not found, and the error is `rulePushToRemoteOutside`, which is false here.
   - The `startUnknown` suffix is appended only for `ruleOutsideCreated`, since push rules carry no `directory`. `rulePushAfterRepositoryOptionRemoteChange` has the same gap.

2. **LOW**: F2's added sentence does not support the conclusion it sits under, in `cluster.go` (the `mutatingGitCommands` doc comment) and `internal/burlerengine/doc.go`.
   - `cluster.go` says "Their target is not the resolved directory:" and then "Under --work-tree alone it finds the repository from that directory." The second sentence says the repository is in the resolved directory.
   - `doc.go` draws "So the audit never places such a call" from that same sentence.
   - The missing fact is that the files are read from or written to the named tree while the repository comes from the directory, so one call spans two places. For example, `git -C /tmp/r --work-tree=/target checkout -f` writes `/target`.
   - A wording that holds: "Under --work-tree alone it finds the repository from that directory but works on the files of the named tree." The two stencils carry the same half-reason ("under `--work-tree` alone it finds the repository from that directory") and would take the same ending.

I built no other breaking case. Counting every push under `--git-dir` or `--work-tree`, including one to a path inside a created repository, agrees with both fork prompts and the doc comment's "Any invocation with --git-dir or --work-tree counts".

Tool calls: none. I created no throwaway repository.
