```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens review of the round-1 diff.

**Per change: the affected set and whether the diff covers it**

- **`coveringCategory` → `CoveringCategory` (configengine/layers.go).** Callers are `ValidateLocal`, `ValidateWorktree`, `ValidateMachine` and sandboxhub's `judgeKey`. The repo-wide grep finds no reference to the old name left. Covered.
- **New `lym sandbox` module (cmd/lym/main.go).**
  - "Available modules" list: covered.
  - `newRoot` registration: covered.
  - sandbox-suite allowlist in `cmd/lym/sandbox_coverage_test.go`: covered.
  - PATTERN-cli-cobra deviation line: covered.
  - docs/overview.md module tree: covered.
  - The stencil-seed annotation test has no all-commands rule, so it is not affected. Covered.
- **sandboxhub package doc moved to doc.go.** The overview line 436 entry is updated. Overview line 1248 still describes only the permit and stays true. The tendercli doc reference still holds. Covered.
- **`spawnDetachedDrive` environment (loomcli).** The Go driver section of loomcli doc.go is updated and the test is added. Covered.
- **`ConfigModule.LaunchPreparedKeys` field and codexengine `LaunchPreparedKeys()`.** Its only reader is sandboxhub. The codex entry fills it and the claude entry leaves it empty. Covered for codex. Whether claude has a launch-prepared key was not checked.
- **New help, refusal and Long texts naming config keys (sandboxcli/cli.go, sandboxhub).** Measured against PATTERN-config-key-names, the Long text in sandboxcli/cli.go is not covered (finding 1).
- **New `.lym` subdirectory names in records.go.** Measured against PATTERN-code-conventions and the existing owners of those names, not covered (finding 2).
- **Agent policy env list in runner.go.** Measured against PATTERN-code-conventions, not covered (finding 3).
- **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. None is required: no existing test is loosened and nothing is framed as a bug fix. Covered.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.
- **Stencil wording.** No stencil is changed.
- **sandboxhub test harness.** The existing `testmain_test.go` already runs `tmuxkit.Main` for the new judge_test.go. Covered.

**Findings**

1. **BLOCKING, consistency.** Location: `internal/sandboxcli/cli.go` (Command's `Long`, diff 005 lines 32–40).
   - The help text names config keys as Go string literals: `creel.sandbox_hubs`, `codex.home` and `codex.operator_home`.
   - PATTERN-code-conventions-adjacent entry PATTERN-config-key-names (PATTERN.md:24) requires a key named in a message or doc to be rendered in Go by configengine's key-name helper from named constants.
   - Those constants exist: `creelconfig.KeyName(creelconfig.SandboxHubsKey)` and `launchPreparedNames()` in sandboxhub/configrules.go. The rest of the diff uses them.
   - Fix: build the `Long` text with `fmt.Sprintf` from those helpers. Alternatively, drop the key names from `Long`, since `HelpText` already renders the rules.
   - Evidence: diff 005 lines 32–40; PATTERN.md:24. I found no enforcing test, so no gate already decides this.
2. **LOW, consistency.** Location: `internal/sandboxhub/records.go:20-25` (`dotLymLogsDir`, `dotLymLoomDir`, `dotLymShedDir`).
   - These redeclare the `.lym` subdirectory names `logs`, `loom` and `shed` as new literals.
   - The names already have owners: `internal/loomengine/config.go:60` `loomDirName`, `internal/shedrun/paths.go:30` `shedDirName`, and `internal/logger/sink.go:32` (`"logs"`).
   - PATTERN-code-conventions says "one named constant, declared once and referenced everywhere". A rename in an owner would leave the records row reading a stale root.
   - Fix: export the owners' names, or name them in `lymdirs`, and reference them here.
3. **LOW, consistency.** Location: `internal/sandboxhub/runner.go:37-43` (`agentPolicyEnvNames`).
   - This hand-copies `env.keep` from `internal/tenting/agentpolicy/grants.yaml` (lines `keep: [...]`), a second source of truth.
   - Only a sync test, `TestAgentPolicyEnvNamesFollowTheShippedPolicy`, holds them together.
   - PATTERN-code-conventions asks for a name that can go stale to be declared once. Deriving the list from the shipped policy would remove both the copy and the sync test.

**Tool calls**

1. Grep for `coveringCategory`, gitshim registry sites and sandboxhub docs, to find stale references and the module registries the context lacked.
2. Read `cmd/lym/stencilseedgate_test.go` cases and the gitshim mentions, to see whether a new command must be listed there.
3. Read `docs/overview.md:1240-1255` and the shuttleengines registry `ConfigModule` users, to check the overview's sandbox paragraph and other engines' entries.
4. Listed `internal/sandboxhub/` and its TestMain, to check the test-isolation harness for the new tests.
5. Grep for the PATTERN-config-key-names enforcing test and background, to tell whether a gate already decides finding 1.

No throwaway repositories created.
