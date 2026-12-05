Fixed all three listed failures with one commit, `fix: treat a zero grant round as no grant when comparing it to the escalated round`.

- `TestRuleBudget` (both spent-continue rows): `RuleBudget` compared `GrantRound != Round`, so a zero grant round (no grant) matched a zero round and left the continue open. It now closes the continue when `GrantRound` is 0.
- `TestLoomArbiterSeam_AwaitsOperator/a_marked_round_with_no_decision`: `AwaitsOperator` had the same comparison and read no grant as a grant at round 0. It now needs a nonzero `GrantRound`.
- The same comparison in `extraRoundReading` in `internal/shedarbiter/rulings.go` got the same guard, so it no longer reads no grant as "granted at round 0".

`lym gate test --gate darn-write` passes: tier1 6451 passed, 0 failed; tier0 guard 180 passed, 0 failed. I did not run `lym loom lint-comments`; the edits touch no comments. Nothing left unfixed, and the worktree is clean.
