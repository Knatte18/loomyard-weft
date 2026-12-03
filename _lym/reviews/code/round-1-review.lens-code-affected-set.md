```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change in the diff, check what else it forces outside the lines it touches.

**Per change, the affected set and whether it is covered**

1. **New PreToolUse(Agent) deny on `isolation: "worktree"`** (`claudeengine/settings.go` `claudeDenies`, `steerAgentWorktreeDeny`, `agentWorktreeIsolationPattern`).
   - `buildSettings` is the only caller (`claudeengine.go:301`), and orch sessions launch through it as well. Covered.
   - The golden, the deny-count matrix (10→11) and `TestBuildSettings_AgentWorktreeGuardAndForkGuard` are all updated. Covered.
   - `init` checks every steer for forbidden characters, and the new steer holds no quote or backslash. Covered.
   - The `settings.go` file header, the `claudeengine/doc.go` paragraph and the `docs/overview.md` guardrail paragraph are all updated. Covered.
   - `config.go`'s retired `deny_agent_tool` comment and way-forward now read "as a whole". Covered. A grep found no test asserting the old wording; `config_test.go:128` sets the key but does not quote the message.
   - The `shuttleengine/spec.go:96-98` `Interactive` doc is **not covered**: it says "The Agent tool and AskUserQuestion denies are toggleable via the claude engine's own config". The Agent deny the diff adds has no switch, and the toggle key is retired.
   - `orchengine/doc.go:55` ("allows the Agent tool and forks") still holds, since a plain Agent call and a fork are allowed. Covered.
   - Transcript and audit readers of the Agent tool (`background.go:258,280`, `audit.go:321,418`) read only the name and are unaffected.
2. **Manifest guard item `agent-worktree-deny` keyed to the Claude engine** (`claudeengine/manifest.go`).
   - `shuttleengine.MissingItems` skips any item with a non-empty Engine, so neither the parity tests nor `lym shuttle manifest` ask Codex for it. Covered.
   - `codexengine/manifest.go:257` needs no change. Covered.
   - `TestPrepare_WritesTheManifest` is updated. Covered.
   - `pattern/PATTERN-engine-parity.md` gains the bullet, which sits beside the `webster-fork-deny` bullet and fits the "keyed to one engine" rule already in that file. Covered.
   - Declared PATTERN changes: the directive declares none, so there is nothing to land. `PATTERN.md` itself is unchanged; its engine-parity one-liner stays accurate.
3. **Orphan scan skips worktrees under `.claude/worktrees/`** (`battencli/leftoverpairs.go`).
   - `DobbyOrphans`' doc comment, `dobbyengine/doc.go` and `docs/overview.md:756` are updated. Covered.
   - The integration test is updated. Covered.
   - No other doc describes the orphan scan; a grep of `docs/` found only overview line 756. Covered.
4. **Commit messages and departures.** Both code commits carry `Root-Cause:` trailers that name the defect each one removes. No `Pattern-Departure:` or `Loosened-Check:` trailer appears. Changing the test's Agent assertion from "none" to "exactly one" updates an expectation and loosens nothing. Covered.
5. **Stencil wording.** The diff changes no stencil, so this does not apply.

**Findings**

- **LOW, consistency.** `internal/shuttleengine/spec.go:96-98`: the `Interactive` field's doc still says the Agent tool deny is "toggleable via the claude engine's own config".
  - The diff now installs an Agent deny in every run with no switch, and the toggle key `deny_agent_tool` is retired. That leaves the comment wrong about the behaviour the diff adds.
  - Evidence: `spec.go:96-98`, which I read, against `settings.go`'s new entry with `installed: func(denyInputs) bool { return true }` and `claudeengine/config.go:61-65`.
  - Fix: say the Agent worktree deny is installed in every run with no switch, and that only the AskUserQuestion deny is toggled by the claude engine's config.

No throwaway repositories were created.

Tool calls:
1. Grep across the repo for stale "no hook denies the Agent tool" wording, guard-key docs and `.claude/worktrees` references. The manifest covered only the files around the diff, not a repo-wide search.
2. Grep of `shuttleengine/config.go` and `docs/` for the retired `claude_deny_agent_tool` key's wording, orphan-scan docs and Agent-hook docs. These sit outside the files read so far.
3. Grep of `docs/overview.md` for the dobby's pair and teardown description, to check whether a dedicated orphan section needed updating.
