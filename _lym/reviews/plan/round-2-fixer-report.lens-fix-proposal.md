```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposal for F6, the covering-test deletion rule, as carried into cards 9, 14, 20 and the overview.

1. **MEDIUM. New step 2 sentence "A listed candidate goes only when every test its `Covering tests` column names stays after the cut … otherwise it stays, or its case becomes a row" (cards 9, 14, 20; the overview's Deletion by report bullet).**
   It narrows the parent's recorded decision, which says "the coder deletes every listed test whose rule a kept row or flow holds" (`_lym/discussion/decision-record.md:203`).
   The column is only one greedy cover, not the only one. `coveringTests` (`internal/testcover/verdict.go:127`) takes the largest overlap first. For a non-removable candidate the pool is every judged test (`verdict.go:100-103`).
   So a candidate can name a narrow test K that the cut deletes, although a kept flow plus other staying tests reach the same blocks. The new rule then keeps the candidate, even when a kept row holds its rule.
   A possible remedy is to let such a candidate go under the same test as an unlisted deletion: name the staying test or row that reaches the same branch, read in the code.
   The fixer-report should at least name this departure from the recorded decision.

2. **LOW. The same sentence against the line before it, "Delete too each test that re-checks a lower package's own answer, pins the static wording … or exists for one past finding".**
   "A listed candidate goes only when…" also covers a listed wording pin, lower-package re-check or past-finding test.
   If its covering test is deleted, one sentence says delete it and the other says it stays.
   The next sentence's "or why it guards nothing" applies only to deletions "the table does not list", so a listed guard-nothing test has no such way out.

Nothing else: I found no case where the rule passes a deletion that loses a package block, since the named covering tests together cover all of the candidate's blocks. The step 5 `grep` check agrees with step 2.

Tool calls: none.
