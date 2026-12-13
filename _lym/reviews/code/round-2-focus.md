---
round: 2
focus:
  - "internal/burlerengine/cluster.go, gitConfigKeys and cloneConfigValues: for each spelling git accepts for the options of git config and for git clone's config option (abbreviated long options, bundled short options, joined and separate values, the rename-section forms), does the audit still inspect the word git takes as the key or section name?"
  - "internal/burlerengine/cluster.go, gitConfigKeys, the config case of gitInvocationMutates and parseGitInvocation (-C and every other option that consumes a value): can an unresolved unquoted value split into several words and carry a config key or a global -c while the audit passes a later push, and does one method cover every such position?"
  - "internal/burlerengine/cluster_test.go, TestFirstMutatingGitCommandScopesToForkRepositories: does each added or changed row still check what its name says, and do ordinary calls that redirect nothing still pass?"
  - "contracts/stencils/burler/burler-fix-self-check.md, contracts/stencils/burler/burler-cluster-fan.md, internal/burlerengine/doc.go, the mutatingGitCommands comment in internal/burlerengine/cluster.go and _lym/landing/summary.md: does each state the rule for unresolved words, and name tests, as the code has them?"
---

The entries aim at whether the audit reads the same words git receives, and whether the prose around it matches the code.
