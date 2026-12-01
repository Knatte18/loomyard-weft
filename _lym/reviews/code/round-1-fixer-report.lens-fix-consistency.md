```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fixer's change set against its surroundings.

1. **MEDIUM**. Changed text: `_lym/landing/summary.md`, the sentence after the table, "The cut stops at -277: the check below found no further whole test or row that another test at the same or a lower tier holds."
   - It contradicts the same file's `fabriccore/reconcile_test.go` bullet: "Some direct rows of `TestReconcileVerdicts` are also passed through by sweep rows; they stay as the rule's own statement, and cutting them would not close the gap."
   - F1 asks for the shortfall to be stated so the parent can rule on it, and the headline sentence overstates what the check found.
   - Either qualify the sentence (apart from those direct rule rows) or drop the claim of overlap in the bullet.

2. **LOW**. Changed text: `_lym/landing/summary.md`, "Given up still, with no guard at any tier", third sub-bullet, "no engine test drops a lone conflicting seed commit and checks HEAD at upstream."
   - Its sibling sub-bullets name the behaviour given up ("a healthy pair keeping…", "no pair result carrying…").
   - This one is phrased as "no engine test…", which under that lead-in reads as a double negative and claims only the engine level, while the lead-in says any tier.
   - Reword it as the behaviour, for example "HEAD at upstream after dropping a lone conflicting seed commit".

No other disagreement found:
- The table figures and derived sums (-277, -115, +47) agree with the final `git diff --numstat`.
- The edited file headers and doc comments agree with the tests left in them.
- The per-file list covers the remaining reconcile subtests.

Tool calls: none; the context held everything this lens needed.
