---
round: 2
focus:
  - "In contracts/stencils/burler/burler-cluster-fan.md and contracts/stencils/burler/burler-fix-self-check.md, compare the fork briefs' bans on writing files and changing repositories with the base text and with the throwaway-repository allowance: what may a fork now write, where may it run git worktree add from, and does either brief drop or weaken a rule the board entry did not ask to change?"
  - "Compare the same two briefs' list of what makes a later push count with the triggers in internal/burlerengine/cluster.go, including ln, redirecting git config keys and a git remote change whose directory the audit cannot resolve: can a fork that obeys the brief still halt the run?"
  - "In internal/burlerengine/cluster.go, check each fork-audit halt message on both the review and the fix paths against what the audit can observe and against what the fork may have changed (working tree, HEAD, branches, tags): is every claim true, and does the way forward name no step that agents' settings deny?"
  - "In internal/burlerengine/cluster.go, check which rule a halt names for each push destination form, including an scp-style location, and for a command with several counted git invocations; check that internal/burlerengine/cluster_test.go pins each behaviour with an expected value independent of the code."
  - "Check that the doc comments in internal/burlerengine/cluster.go, internal/burlerengine/doc.go and internal/burlerengine/cluster_test.go, and the claims in _lym/landing/summary.md, match the code as the commits f1c8af153, e68076935 and ecebf3aa1 leave it."
---
