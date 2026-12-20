---
round: 1
focus:
  - "References to the five removed test names outside the diff, starting at pattern/PATTERN-tent-git-writes.md line 132, which names TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore: does the change leave any document or comment pointing at a test that no longer exists, and what should it name instead?"
  - "The Measure section of the decision record against _lym/landing/summary.md: do the Before and After figures measure the same case, given the summary says the after run was on a kernel without the Landlock ABI where the flow skips? Do the figures, the clear-drop claim and the extra run on this machine hold under the record's measuring rule?"
  - "internal/tenting/agentpolicy_hub_linux_test.go, the four steps of TestAgentPolicy_ATaskSessionInAHub: can state left by an earlier step (the committed and unstaged tracked file, files in the worktree and account directory, the language row now set for every step, the .bashrc and environment changes) change what a later or earlier assertion checks, so that it passes or fails for another reason than the deleted test did?"
  - "The same file, old against new, assertion by assertion: is every rule, failure condition and explanatory comment of the five deleted tests kept in a step, including what each test's own fixture (no sibling pair, no language row) let it show?"
---

The diff is one test file, so the weight is on whether the fold preserves what each test proved, on references the rename leaves behind, and on the figures the change description quotes.
