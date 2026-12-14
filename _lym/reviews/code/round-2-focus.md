---
round: 2
focus:
  - "In internal/burlerengine/cluster.go (pushMutates, recordRemote, runsMutatingGit): for a git push, and for a push after a git remote change, where either call uses --git-dir or --work-tree, does the audit's error state a true reason and name git -C <dir> as the allowed form, and do tests in internal/burlerengine/cluster_test.go pin both orders of the two calls?"
  - "In contracts/stencils/burler/burler-fix-self-check.md, contracts/stencils/burler/burler-cluster-fan.md, the mutatingGitCommands doc comment in internal/burlerengine/cluster.go and internal/burlerengine/doc.go: is the reason given for counting a write under --git-dir or --work-tree true for each option used alone, do the four places agree, and do the push sentences match what the code counts?"
  - "In internal/burlerengine/cluster.go (describeGitDirectory and its callers): for a git call after a bare cd or cd - that also carries --git-dir or --work-tree, does following the advice in the error lead to a call the audit accepts?"
---
