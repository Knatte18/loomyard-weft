```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the F1 proposal (restore the dropped scenarios as flow steps) and the F2 proposal (take the measurements again and reword them) that the fixer carried out.

Findings:

1. **LOW**: `_lym/landing/summary.md`, Measurements: "the load was 19 to 20 during both".
   The load figure in the reworded text is wrong.
   The fixer's `uptime` readings were 18.47 before the first after call, 19.52 after it and 18.96 after the second, so the 1-minute load ran from 18.5 to 19.5, not 19 to 20.
   Evidence: the fixer's three `uptime` outputs earlier in this session.

2. **LOW**: `_lym/landing/summary.md`, Measurements: "after is the branch's final commit, `51ac32cfe`".
   Following the proposal, the text calls a fixed hash "the branch's final commit".
   Any later commit this round, such as a self-check fix to the test file, makes that claim false while the figures still describe `51ac32cfe`.
   Evidence: the self-check step can still add commits, and only `51ac32cfe` was measured.
   Either drop "final" and keep the hash, or measure again after any further commit to test code.

Checked and held:
- F1's restored steps match the c771b88ee bodies; the only changes are run names and the flow's own target.
- Each restored step runs alone from the template's start state, so the slugs added (`dropped`, `newer`, `later`, `retaken`, `moved`) collide with nothing.
- The summary's claim that `TestDecideParentPush` pins all three remaining dropped scenarios holds.
  Its rows are `ALandingCommitRemovedFromTheParentIsNotPushedAndNamesAMerge`, `ABeamParentIsHeldBackWholeByARunOwnedElsewhere` and `AnOlderTipIsPushedWhileANewerRunOwnedElsewhereIsHeldBackOnThePrime`.
- One clause is outside this lens and belongs to the correctness lens: the red check broke only the `rebase` text for step (a).
  So the "removed pair is not recorded again" assertion was never seen failing; the code it rests on is `prepareParent`'s `entry.Dropped[run] != ""` skip.

Throwaway repositories created: none.

Tool calls:
- `sed -n 199,250p internal/runpusher/parent.go` plus a grep of `parent_decide_test.go` row names. My context did not hold `prepareParent`'s lost-landing path, `refreshTips`, or the rows of the decide test.
