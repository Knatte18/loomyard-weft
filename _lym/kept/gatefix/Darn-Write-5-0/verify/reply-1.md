# Gate fix reply

Both failures in `TestConfigTemplate_DecodesAndIsSelfConsistent` are fixed in commit `edf903371`.
Commit `492ad0530` dropped `code-tests` from the review-code fans, but the test still had old expectations in two places.

- `fan "review-code" has 3 entries; want 4`: the expected count for review-code is now 3.
  This matches the decision to remove `code-tests` from the Code perch.
- `lens "code-tests" text does not end with the emphasis line`: `code-tests` is a procedure lens that ends with its list.
  It was exempt from the emphasis line only because a review fan named it.
  It stays defined so a hub fan that names it still loads,
  so the test now exempts it explicitly, the same way it exempts `board-scope`.
  The lens text is unchanged.

Results: `lym gate test --gate darn-write` passed (tier1: 2667 passed, 0 failed; guard tier0: 207 passed).
`lym loom lint-comments` found no comment problems.
The worktree is clean.
No failure was left.
