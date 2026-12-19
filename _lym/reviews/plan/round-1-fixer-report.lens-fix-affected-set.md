```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the plan edits, rerunning each set-shaped finding's search.

Unchecked findings: none of the set-shaped ones (F1, F2, F3, F7, F9, F10). F4, F5, F6, F8, F11 and F12 are not about a set.

no findings

- F1 and F7: card 12 now places every `CallerCoverageTyped` and `TestEncloseAt` subtest. The seven `TestRealGitDelta` subtests are also covered.
- F2: every `fix_test.go` and `review_test.go` helper used outside those files is in card 27's move list.
- F3: card 15's silent-case rule covers the silent subtests by rule, not by enumeration.
- F9: both unplaced helpers now have a home.
- F10: both named helpers are placed. The constants `tapestryBeforeMotifFile` (`blockrecipes_test.go`) and `hardenReviewSegment` (`hardenerrecipe_test.go`) are also unplaced, but no other file uses them and the coder can redeclare or inline them, so I don't count this as a finding.

Tool calls:
1. Listed the `fix_test.go` and `review_test.go` declarations and their outside users, because my context held only part of those files.
2. Listed the silent-case subtests in `validate_test.go`, because my context held only some of its tests.
3. Searched the users of the deleted `loomrecipe` files' declarations, because my context had only the two helpers F10 names.
4. Read the constants those files declare and their uses, because the earlier search showed names only.
5. Listed the `TestRealGitDelta` subtests, because my context did not hold that function.
