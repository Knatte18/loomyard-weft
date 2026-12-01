```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (fix-proposal lens).

Proposals checked: F1 (carried out in part, stopping with the shortfall documented), F2, F4, F5, F6, F7 and F8. F3 was fixed differently, so it is outside this lens. I built no case where an F5, F6, F7 or F8 proposal is wrong. The retry case F6 did not name also carries a board commit beside its seed (`boltpullfirst_integration_test.go:744-745`), so the "no engine test drops a lone conflicting seed" bullet holds.

1. **LOW** — `_lym/landing/summary.md`, "Reconcile tests and core tables checked", the `fabriccore/reconcile_test.go` bullet against the paragraph under the line-count table (F1/F2).
   - The paragraph says the check "found no further whole test or row that another test at the same or a lower tier holds".
   - The bullet says some direct `TestReconcileVerdicts` rows are also passed through by sweep rows, and are kept partly because "cutting them would not close the gap".
   - If those rows are held by the sweep rows, the first sentence is false, and F1's rule says to cut them. A shortfall is not a reason to keep a duplicate.
   - If they are not held (a pass-through that does not assert the rule), the bullet should say that and drop the gap argument.

2. **LOW** — `_lym/landing/summary.md`, the bullet "Reconcile on an unbound hub writing no binding file" (the F4 section).
   - The cited `TestCommand_ReconcileLeavesAMissingWarpBindingUnrecorded` checks only `git ls-files` (`internal/fabriccli/cli_test.go:383-384`).
   - A reconcile that wrote the binding file and left it uncommitted would pass, so "writing no binding file" is not guarded.
   - The bullet's wording, "stays untracked", is accurate. Its heading claim should stay listed as given up for the write itself.

Tool calls:
- `grep -A60` of `TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict`: my context held only its header region, not its subtests, which F6's "lone seed" claim depends on.
