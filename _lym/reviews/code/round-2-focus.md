---
round: 2
focus:
  - "cmd/lym/tierpurity_test.go, TestTierPurity_UntaggedTestsSpawnNothing and bannedTokens: whole-name matching replaced the prefix token gitexec.Run with an explicit list of gitexec run functions (Run, RunGit, RunStdin, RunWithin, RunWithEnv in internal/gitexec/gitexec.go). Settle whether the guard now checks that list against every way internal/gitexec can expose a git-spawning Run entry point: exported top-level Run* functions, Run* package-level variables or hooks, and any such names declared in its _test.go files. Also settle whether that check fails when a token is removed from bannedTokens, and whether it stays inside the existing guard under its //lym:only marker rather than adding a new top-level test."
  - "Commit messages for the commits after 7606aaea2 on this branch: settle whether each one states what it changes, and whether the narrowing from the prefix ban to whole names carries a Loosened-Check: trailer or a recorded reason where it loosens what the guard covers."
---

The one gating question from round 1 is whether the hand-kept list of gitexec run tokens is now pinned against the package.
Later commits on the branch say they address it, and that work is new text no fresh reviewer has seen.
