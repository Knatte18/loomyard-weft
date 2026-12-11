```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced each decision's new or changed state against the code that already writes or reads it.

**Paths traced, per decision:**
- **D1**
  - The policy's `GIT_CONFIG_COUNT` meets host-side git's `-c` pins and survives.
  - It meets `gitkit`'s hermetic handling of an inherited `GIT_CONFIG_COUNT`, which drops only `protocol.*` keys. It survives there, but leaks into test git (finding 6).
  - It meets the unconfined pusher, whose environment lacks the variable. It survives, and the pusher uses the host credential helper.
- **D2**
  - A session launch, relaunch and tenting restart each rebuild the line. Survives.
  - A nested code run inside a session gets `CLAUDE_CONFIG_DIR` re-set inside the tent by name. Survives.
  - A code run started by the driver or a host shell goes through the account pick. Survives.
- **D3:** reed scrubs `CLAUDE_CODE_*` from the server environment, so the variable must ride the pane line, as the record says. Survives.
- **D4**
  - `hubgeom/slackgeom.go` reads `slack.json` through `githubclient.CredentialDir`. Survives if it moves with the directory.
  - areaengine's area token files: breaks (finding 2).
  - Another lym binary on the machine writing the old place: breaks (finding 3).
- **D5 and D9:** these rely on the tent mark, which code-run starts never set (finding 1).
- **D6:** only the prime dobby writes the dobby state field, and a policy-path change resets the offset. Survives.
- **D7:** the orch's turn-end `replyHook` posts through creel, so it is counted. Its refusal path is unhandled (finding 4).
- **D8:** a run agent's `--parent` asks to its orch break under a mixed switch (finding 5).

**Findings**

1. MEDIUM — D5 and D9 assume the tent mark marks every tent, but it marks session starts only.
   - Evidence: `internal/tenting/tenting.go` sets `InsideEnv` only for a `Session` start (the comment near line 220, set near 402 and 518).
   - A code run the driver starts (gate tiers, Verify lines, Drift) runs agent-written code without `LYM_TENTED`. A `lym` verb inside that code takes the "outside a tent" branch of D5, and `lym selfreport create` does not refuse (D9).
   - D4's read check probably still fails the attempt closed, but the record claims the mark covers "a lym process inside a tent".
   - Fix: say code runs carry the mark too, or state that D5 and D9 rest on D4 alone there.

2. MEDIUM — D4 says githubclient's credential directory holds the area token files, but areaengine owns them.
   - Evidence: `internal/areaengine/file.go` (`tokenDirPrefix = "area-token-"`) and `areaengine.UserConfigDir` (`internal/areaengine/area.go:58`) place them. `hubregistry` and `areacli/hub.go` resolve that directory too.
   - Moving them under githubclient's resolve leaves areaengine's writer (`lym config area`) and the area's grant of the token file pointing at the old place.
   - The record is silent on areaengine. Fix: name areaengine's writer and the area rules as following the move, or leave area tokens in place and keep them out of D4's check.

3. MEDIUM — D4's move on resolve can flip-flop with another lym binary on the same machine.
   - Evidence: the credential directory is per user, shared by every hub on the machine. An older lym that has not been redeployed (`lym-test`, `tenter-LYMHUB`'s `loomyard-frozen` copy) misses the cache, runs `gh auth token`, and writes `credentials.json` back at the old place.
   - D4's check then refuses every tented launch until some new-binary host process moves it again. Concurrent movers (dobby, creel daemon, Slack relay) also race on the same files.
   - Fix: state the bound for an old binary, for example: the check names the old file and the way forward is to deploy lym to every hub. Make the move idempotent under a lock.

4. LOW/MEDIUM — D7's refusal reaches the orch's Stop hook every turn.
   - Evidence: `internal/slackcli/hook.go`'s `replyHook` posts each turn-end reply to `<shortname>:SLACK` from inside the orch's tent, and returns `warnHookFailure` on a post error.
   - Once the day's budget is spent, every orch turn ends with a failed hook and its warning.
   - Fix: say what the hook does with a budget refusal, such as one warning a day with the rest skipped silently.

5. MEDIUM — D8 breaks a run's mail to its parent when the switch is mixed.
   - Evidence: `shuttle.tenting` is layered. A beam or worktree layer can turn it on under a prime orch that has it off.
   - Every `lym creel post --parent` and `--reply` from a tented run agent to its untented orch is then refused, so runs stall on their first question.
   - The record exempts only lym's programs and `EXTERNAL`, and is silent on parent mail.
   - Fix: state the bound, either refusing the mixed layering itself or exempting a run's own parent with the residual risk named.

6. LOW — D1's `GIT_CONFIG_COUNT` reaches every gate tier under the same policy, including hermetic git tests.
   - Evidence: `internal/gitkit/hermetic.go` treats an inherited `GIT_CONFIG_COUNT` list as command-scope config and strips only `protocol.*` entries.
   - The `url.….insteadOf` entry survives into test git, so a test that uses an `https://github.com/` URL gets rewritten to the proxy route.
   - Fix: note it, or have gitkit drop `url.*` entries too.

Tool calls:
- A grep for every `CredentialDir()` and `UserConfigDir()` caller and the area token prefix, to find other writers and readers of D4's directory. My context had only `cache.go`.
- A grep for `InsideEnv` setters and `CLAUDE_CONFIG_DIR` in the code-run path, to check whether code runs carry the tent mark and account (D2, D5, D9). My context had only the constant.
