---
round: 1
ledger:
  - key: gitexec-run-tokens-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger exists to carry forward.

- `gitexec-run-tokens-unpinned` (F1, round 1): when the tier-0 purity guard moved to whole-name matching, the single prefix token `gitexec.Run` became five listed tokens in `bannedTokens` (`cmd/lym/tierpurity_test.go`).
  Nothing checks that list against the `Run*` functions `internal/gitexec` exports, so a new run function would slip past the guard.
  The finding spells out the fix: inside `TestTierPurity_UntaggedTestsSpawnNothing`, parse the gitexec package and fail for every exported `Run*` function that has no token.
  That makes the fix `mechanical`.
