```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F6 fix reaches every site of the deletion rule it was raised against.

Unchecked findings: none. F6 is the only finding, and the new rule reaches steps 1, 2 and 5 of cards 9, 14 and 20 and the overview's "Deletion by report" bullet. I found no leftover "proof" or "restore" wording about the after run.

- **MEDIUM**: the new step 5 check in cards 9, 14 and 20 ("Check with `grep` that every covering test named for a deleted candidate still exists") can fail on a deletion that step 2 allows.
  - Step 2 says a candidate with a covering test that is deleted "stays, or its case becomes a row of a test that stays". The older "otherwise the case becomes a row of the kept test" also removes the candidate.
  - A candidate deleted that way is a "deleted candidate" whose covering test is gone, so the grep fails although its case is kept.
  - The same happens when a covering test is itself folded into a kept test as a row (card 9 step 3).
  - Limiting step 5 to candidates deleted without their case becoming a row would resolve it.

Tool calls:
1. `grep` for proof, report, candidate and covering wording across the plan cards: my context showed only the parent's narrower search of them.
