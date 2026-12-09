Fixed all three failures, in two commits; `lym gate test --gate darn-write` now passes.

- `TestPrepare_AppendSystemPromptMatchesDenyNotice` and `TestPrepare_AppendsStandingPassages`: the append-system-prompt file now carries the gate rule passage whenever the role's cache lifetime is under an hour.
  The tests' expected text lacked it.
  They now expect the passage after the creel trust sentence, and not for the `orch` role, whose one-hour lifetime leaves it out.
- `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch` (`settings_test.go`) failed the same way, though the report did not list it.
  Its expected text now includes the gate rule passage.

No product code changed and no failure was left.
