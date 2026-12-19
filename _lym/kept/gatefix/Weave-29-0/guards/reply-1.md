# Guard fix: reply 1

## Fixed

- `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`, which flagged `internal/boardengine.judgeHoldWrite`.
  No main reaches `WriteHold`, which is already allowlisted as test-only code for other packages' tests.
  That means its only production caller is unreachable, so the guard flags its pure helper `judgeHoldWrite` too.
  D3 of the decision record and card 1 require that helper, so I didn't inline it back.
  An inline was the fix used for `planHoldWrite` in `f1296515a`, but here it would undo the card's move and drop `TestJudgeHoldWrite`.
  Commit `3e0da49e9` adds an allowlist entry for `internal/boardengine.judgeHoldWrite` in `cmd/lym/testonlycode_linux_test.go`.
  It follows the precedent of `internal/proc.memoryCapCoversTreePlatform`, the helper of an allowlisted function, kept "for the same tests".
  No product code changed.
  `lym gate test --gate darn-guards` now passes: guard tier0 111/111, guard tier1 3/3.

## Left

None.
