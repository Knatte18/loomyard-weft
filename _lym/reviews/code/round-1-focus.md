---
round: 1
focus:
  - "internal/burlerengine/cluster.go describeGitDirectory with parseGitInvocation: walk every way a git invocation reaches the new repositoryApart wording (with -C before or after --git-dir or --work-tree, after a bare cd or cd -, --work-tree alone, a push or remote change under either option, an unresolvable value) and settle whether each error reads correctly inside the sentence that embeds it and states the true reason and the way forward the decision record asks for."
  - "contracts/stencils/burler/burler-cluster-fan.md and burler-fix-self-check.md: read the new 'Reach a throwaway repository only through git -C' sentence against the rest of each prompt (the push clause naming `git remote` changes run under --git-dir or --work-tree, the git clone and git worktree add allowances, the literal-path and variable rules) and against what the audit counts, and settle whether the two prompts agree with each other and with the code."
  - "The stated reason for still counting these calls (under --git-dir alone git takes the directory it runs in as the working tree), in cluster.go comments, internal/burlerengine/doc.go, both stencils and the commit message: settle whether it holds for every case it is offered for, including --work-tree and both options together."
  - "internal/burlerengine/cluster_test.go and the commit's Root-Cause line: settle whether the added case exercises the changed wording on every path that reaches it (--work-tree, push rules) and whether the named cause matches the failure in the decision record."
---

Seed for round 1. The diff is one commit and takes the decision record's second option: keep counting --git-dir and --work-tree calls, and name `git -C <dir>` in both fork prompts and in the audit's error.
The entries point at where that choice has to be consistent: the error wording, the two prompts, the stated rationale and the test.
