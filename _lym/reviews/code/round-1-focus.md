---
round: 1
focus:
  - "internal/heddlecli/cli_integration_test.go, flow RendersAcrossWorktreesAndAnchors: for each assertion in RenderSeedsAndWritesThePrime and RenderChoosesAnExistingWorktree, settle whether it can still fail for the rule its deleted subtest checked, given what earlier steps left in the shared exclude file (anchor-prefixed lines against the substring match on excludedPaths), in the worktrees, and in the override setting, override file and pair anchor record."
  - "All three flows: match each deleted subtest's assertions and preconditions (fresh hub, absent heddle.json or rendered file, override setting off, clean status, zero recorder counts) against its step, and settle whether any assertion now passes because of leftover state rather than the behaviour under test."
  - "RenderWritesFileTargetsAtTheAnchor moved from a hub anchored at backend to a reanchored pair, rendered from the pair's anchor: settle whether every rule the backend-anchored hub shape exercised, including how the prime's own anchor differs from its worktree root, is still checked."
  - "runFlow and its steps: steps are not subtests. Settle whether a failure inside a step, by Errorf or Fatalf, can be traced to its step, whether t.Cleanup registered in a step (held lock, renamed Bolt checkout) may safely outlive it until the flow ends, and whether the helper repeats or departs from one the repository or the pilot fold already has."
  - "Comments and commit messages against the code: check the file header, the flow and step comments (including what each step is said to set up for itself) and the claim that every rule the subtests checked is a step of a flow."
  - "Decision record Measure section and its added ruling: settle whether the change description, wherever this run carries it, is due at this stage and states processes, git calls and top-level tests before and after as asked."
---

Seed focus from the two commits in range, which change one test file. No finding has been judged yet.
