```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal point that asks for it.

**Decisions** (from a decision record alone: the board entry's `## Goal`; the record has no `Added after Discussion` entries)
- G1: lym sets each launched role's cache lifetime in the `env` block of the per-launch settings file, for every role it launches.
- G2: the run checks once, from a live launch's transcript, that a user settings value of `5m` no longer wins.
- G3: the orch's and webster's subagents take the same lifetime as their main session.

**Per change**
- C1 `claudeengine.go` `Prepare`: `scope.Env = promptCacheTTLEnv(...)` plus `maps.Copy` of the effort. Traces to G1 (run launch and resume, which share one `settingsPath`) and G3 (subagent variable).
- C2 `command.go` `OpenLaunch` with a board: `scope.Env = ttlEnv`. Traces to G1 and G3 (opened sessions, the orch's path).
- C3 `command.go` `OpenLaunch` without a board: settings are now always written, with `writeStatusLineSettings` replaced by `writeStandaloneOpenSettings`. Traces to G1: an opened session outside a hub must carry the env too.
- C4 `command.go` `promptCacheTTLEnv` with its doc, the `promptCacheTTLEnvKey` comment, the `OpenLaunch` doc, and `doc.go`. Forced by C1 to C3, since the old comments went stale.
- C5 `command_test.go` and `subagents_test.go` assertions on the env map. Forced by C1 to C3.
- C6 `smoke_cachettl_test.go` plus the `modelpin_test.go` count 15→16. Traces to G2; the count bump is forced by the new spawn site.
- C7 `docs/research/README.md` and the cache-ttl `report.md` preamble (`status: acted-on`, outcome). Forced by `PATTERN-research-preamble`: a change that acts on a study updates its preamble and index entry.

**Per decision**
- G1: built by C1, C2, C3.
- G2: built by C6, through a stand-in layer (finding 1).
- G3: built by C1, C2, C3, since `promptCacheTTLEnv` sets `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` to the main TTL.

No change traces to nothing, and every decision has a change that builds it.

**Findings**

1. LOW · scope · `internal/shuttlecli/smoke_cachettl_test.go:46-53`
   G2 asks that a user settings value of `5m` no longer wins, but the check writes `5m` into the worktree's project settings instead.
   - It claims the user case only by the transitive argument that Claude Code ranks project above user.
   - That argument is stated in the test's doc comment (lines 37-42) and the summary's design decisions, not in the fasit.
   - The check is made, but on a stand-in layer.
   - Evidence: decision-record.md line 16; smoke_cachettl_test.go lines 39-41, 46-52.

2. LOW · scope · `internal/shuttlecli/smoke_cachettl_test.go:43`
   G2 asks the run to check once. The diff instead adds a permanent tier-3 live smoke test that starts a real `claude` on every smoke-tier run, with the spawn-site count raised to match.
   - It goes beyond a one-time check the run reports.
   - The test-economy side of this belongs to another lens.
   - Evidence: decision-record.md line 16; modelpin_test.go line 33 (`wantSpawnSiteCount = 16`).

Out of my lens, noted only: `operatorStatusLineArgs` (`statusline.go:168-186`) passes a `--settings` without the TTL env. The operator's own session is no role lym gives a TTL, and lym never exported one on that line, so I don't count it as a G1 gap.

I made no tool calls and created no throwaway repositories.
