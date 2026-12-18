```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced every existing path that writes, reapplies or reads the state D4, D5, D6, D10 and D13 change.

**Paths traced**

- **D4, cache creation at start resolution** (`forAgent` in `internal/tenting/tenting.go`, reached by session launch, revival `reviveLine`, code run `codeRunConfinement`): survives. Every path goes through `tentConfinement` → `AgentConfinement` → `forAgent`.
- **D4, ahead creation** (`createGoCachesAhead`, called from `prepareLaunch` `tenter.go:607`, `open.go:207` and `relaunch.go:66`): breaks. It runs a host-side `MkdirAll` before the start's link refusal and only logs failures (F-A).
- **D4, Codex roots** (`readyHome`, called from Prepare `codexengine.go:211` and `OpenLaunch` `codexengine.go:358`): survives. `createGoCachesAhead` runs ahead of both calls, and `spec.Confined` is set on both the launch and the open path.
- **D4 and D13, an old `_tenter` copy**: survives. Under the new source, ahead creation comes from the row and makes the cache, then `forAgent` refuses the copy. The refusal leaves only an empty directory behind.
- **D5, session settings** (`hubgeom.sessionEnv` `hubgeom.go:164-178`, which merges `Session.Settings` into the env entries): breaks. Host-started tented code runs read it through `languageconfig.RenameCheckRunnerWithEnv(hubgeom.EnvEntries(...), hubgeom.CodeRunConfiner(...))` (`loomcli/wiring.go:860`, `webstercli/wiring.go:260`) and then `renamecheck.go:70` `LineWithEnv(..., set)` (F-B).
- **D5, `env.keep` mirrored by `sandboxhub`** (`agentPolicyEnvNames` `sandboxhub/runner.go:38`, pinned by `judge_test.go:206-223`): survives in effect. The list must grow with `env.keep`, but the child's environment is the host runner's, so no agent-cache value reaches it.
- **D6, session and revival `PATH`** (`sessionPath`, used by `checkTenterStart` `tenter.go:758` and `reviveLine` `tenter.go:567`; `PathPrefix` set at `tentaccount.go:251`): survives as the record names it. Both callers take `sessionPath`'s new value.
- **D6, `Unwrap` of a stored pane line** (`paneline.go:118` trims `outerPathTail` and then skips quoted words): survives. An old line with `"$PATH"` and a new single-quoted literal both parse.
- **D6, code-run `PATH`** (`codeRunPath`, and the `LineWithEnv` callers in gaterun, cardverify, driftengine and sourceformat through `codeRunConfinement`): survives.
- **D10, `refusedStart`** (callers: `checkStart`, used by session start, revival and code run): survives. The socket-probe refusal at `tenterreach.go:190` is a separate mark and does not carry tenter's `required` line.

**Findings**

- **F-A**
  - Severity: MEDIUM. Class: design.
  - Location: `_lym/discussion/decision-record.md:80` (D4, the `createGoCachesAhead` sentence and the link refusal).
  - Summary: D4 puts the link refusal in "the start's resolution", but `createGoCachesAhead` runs before it on launch, open and relaunch. It runs `os.MkdirAll` on the host, unconfined, and only logs a failure. If a session replaces a subdirectory of the cache with a link to another host directory, lym's next ahead creation makes the `{agent_cache}` value's directories at the link target, outside the cache and outside every tent, before any refusal runs. D4's bound says such a link takes "the tool's writes there, where the tent's grants still bound them". That holds for the tool, not for lym's own host-side creation, and the record says nothing about it.
  - Evidence: `internal/shuttleengine/tenter.go:652-666` (ahead creation, failure logged only); `tenter.go:607`, `open.go:207`, `relaunch.go:66` (it runs before Prepare); `internal/tenting/grantssections.go:97-121` (`MkdirAll` follows links).
  - Fix direction: D4 says the ahead creation applies the same link and beneath-the-cache check before it creates anything, and skips the creation on a failed check. Otherwise D4's bound names the host-side creation at a link's target.
- **F-B**
  - Severity: MEDIUM. Class: design.
  - Location: `_lym/discussion/decision-record.md:103` and `:119` (D5's precedence rule and its rationale).
  - Summary: D5's rationale says code runs "never read the session settings", but `hubgeom.sessionEnv` merges the row's `Session.Settings` into `hubgeom.EnvEntries`. The rename-check code run passes those entries as `LineWithEnv`'s `env` list. `LineWithEnv` writes the `Confinement.Env` assignments first and the `NAME="$NAME"` entries of `env` after them, and `env` applies assignments left to right. So if the tent settings land in `Confinement.Env`, the natural field, a session setting of the same name overrides the tent value. For example, `npm_config_cache=~/.npm/agent-sessions` beats the agent-cache value in a tented TypeScript rename check, which breaks D5's rule that the tent setting wins. The record names no site where the precedence is enforced.
  - Evidence: `internal/hubgeom/hubgeom.go:178`; `internal/loomcli/wiring.go:860`; `internal/webstercli/wiring.go:260`; `internal/languageconfig/renamecheck.go:70`; `internal/tenting/paneline.go:43-66` (order: `c.Env` assignments, then `PATH`, then the `env` names).
  - Fix direction: D5 names where the tent setting wins. Either the env list a tented start passes drops every name a tent setting sets, or `LineWithEnv` writes tent settings after the passed-through names. The rationale's claim about code runs is corrected.

**Tool calls**

1. Grepped `lym-agent` in heddleengine, `AgentPolicyEnvNames` in sandboxhub, and session-settings readers, to find other readers of the changed state, which the manifest lacked.
2. Read `sandboxhub/runner.go:25-75` and found the `npm_config_cache` setting, to see how `env.keep` is mirrored; not in the manifest.
3. Read `languages.yaml:255-268` and grepped the `Session` field, to find the session-settings key and its Go field.
4. Grepped `.Session.Settings` readers, to find who applies session settings.
5. Read `hubgeom.go:160-180` and grepped `EnvEntries` users, to trace session settings into code runs.
6. Grepped `sessionEnv` and `EnvEntries` callers again, to confirm the code-run consumers.

No throwaway repositories were created.
