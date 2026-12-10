---
round: 1
focus:
  - "cmd/lym/tierpurity_test.go bannedTokens: the issue asks that gitexec.RunGit be 'judged on its own', and the diff answers by banning RunGit as its own token, so a tier-0 test referencing RunGit is still flagged. Settle whether that meets the goal (a reference that spawns no git should pass) or merely relabels the same false positive."
  - "cmd/lym/tierpurity_test.go bannedTokens: whole-name matching replaced a prefix match that banned every gitexec.Run* function by construction with a hand-kept list (Run, RunGit, RunStdin, RunWithin, RunWithEnv). Settle whether the explicit enumeration is a loosened check: a future gitexec.Run* export now passes the guard silently, and nothing pins the list against internal/gitexec's exports."
  - "cmd/lym/tierpurity_test.go containsWholeName and isIdentifierByte: check the scan loop's correctness (restart at end, a match at end of content, the trailing-dot rule for 'lymbin.') and whether a name the token only suffixes (e.g. fooexec.Command, xDeltaGit) still matches, since only the right boundary is checked; settle whether that asymmetry is intended and documented."
  - "cmd/lym/tierpurity_test.go DeltaGit and hubforge tokens: whole-name matching also narrows these from prefix to whole name. Settle whether that narrowing was intended and is covered by the comments and the PATTERN text, not only the gitexec and exec cases the issue names."
  - "pattern/PATTERN-test-speed.md and the file-head and bannedTokens comments: check that the rewritten wording matches the implementation (whole name on the right only, trailing-dot tokens ban a whole package) and that the PATTERN change is the declared one."
  - "Tests: check that the new cases in TestTierPurityFailures and TestFirstBannedToken_MatchesWholeNames each test what their name says (e.g. Tier0FileCallingRunGitIsJudgedByItsOwnToken expecting the RunGit token), that the renamed test's testtiming:keep note still holds, and test economy of the added rows."
---

The decision record waives red-first because the matcher lives in a _test.go file; that ruling is not to be raised again.
The rest of the diff is two files: the matcher change in cmd/lym/tierpurity_test.go and one bullet in pattern/PATTERN-test-speed.md.
A grep at seed time found DeltaGitStats only in the new test row and exec.CommandContext in 90 places, so the newly separate exec.CommandContext token is load-bearing.
