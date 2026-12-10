---
round: 1
focus:
  - "Coverage of 'every role it launches': do Prepare and OpenLaunch account for every claudeengine path that writes a --settings file (run launch, resume, open with board, open without board)? Is there any launch path that still sets the TTL only through the pane line?"
  - "claudeengine.go Prepare: scope.Env is now promptCacheTTLEnv merged with subagentEffortEnv by maps.Copy. Settle whether buildSettings or anything after it writes or replaces the env block in a way that could drop or clobber the TTL keys, and whether the merge order is right."
  - "command.go OpenLaunch without a hub board: a settings file is now always written, including when the lym binary does not resolve. Settle whether both the fresh and resume lines name it in every case, and whether the cleanup-on-failure behaviour and the updated doc comment on the open function match the code."
  - "smoke_cachettl_test.go: the record asks for proof that a user settings value of 5m no longer wins, but the test puts 5m in the worktree's project settings and argues project ranks above user. Settle whether that proxy proves the claim, whether the run actually reads .claude/settings.json under hub.prime as its project settings, and whether the transcript check can pass vacuously (for example no promptCacheRequested lines, or the wrong transcript)."
  - "Comment accuracy: the promptCacheTTLEnvKey comment now says a settings env block outranks the pane line, yet the variable still rides the pane line. Is the remaining reason for the pane export stated, and do the doc.go, Prepare and buildOpenCmd comments agree with each other and with the code?"
  - "Docs outcome claims: README.md and the cache-ttl report say the orch and webster run on one hour and every other role stays on five minutes. Check that against the shipped template and the claude.prompt_cache_ttl default, and whether status acted-on is justified before the live check was run."
  - "Tests: command_test.go and subagents_test.go now assert the env map with maps.Equal; check that the changed status-line key count (1 to 2) and the new assertions still test what their names and comments say. Also check the modelpin_test.go wantSpawnSiteCount bump and the 'fix:' prefix of its commit against the repo's commit-message conventions."
---

Each entry names a place to look and a question to settle. None of them is a verdict.
