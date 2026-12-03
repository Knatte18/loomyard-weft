---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/spec.go:98
    summary: The Interactive field's doc still says the Agent tool deny is toggleable via the claude engine's config, though the diff's Agent worktree deny is installed in every run with no switch.
    fix: "In internal/shuttleengine/spec.go, replace the line `// The Agent tool and AskUserQuestion denies are toggleable via the claude engine's own config.` with `// The AskUserQuestion deny is toggleable via the claude engine's own config; the Agent tool deny has no switch.` Leave line 96, which already says the Agent tool deny is included in both modes."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/hookcmd_integration_test.go#TestAgentWorktreeDeny_RefusesOnlyACallAskingForItsOwnWorktree
    summary: The new Agent hook test is a narrow test of the same shape as TestShellGuardDenies_RenderedCommandsGrepThePayload, which runs a rendered PreToolUse deny under sh against a payload and asserts denyJSON(steer) or nothing with exit 0.
    fix: "In internal/shuttleengine/claudeengine/hookcmd_integration_test.go, fold the three Agent cases into TestShellGuardDenies_RenderedCommandsGrepThePayload and delete TestAgentWorktreeDeny_RefusesOnlyACallAskingForItsOwnWorktree. Give each row of the broad test a tool name, a tool input map and the deny it runs, as a standingDeny: the shell rows take renderShellGuard(shellRow(t, name), testLymPath), and the Agent rows take the claudeDenies() entry whose steer is steerAgentWorktreeDeny. Marshal {\"tool_name\": tt.tool, \"tool_input\": tt.input} with SetEscapeHTML(false) as the broad test does now, run deny.command, and want denyJSON(deny.steer)+\"\\n\" on a denied row. Keep the three Agent inputs: isolation worktree denied, no isolation allowed, a prompt quoting the field allowed. Installation of the Agent entry stays pinned by TestBuildSettings_AgentWorktreeGuardAndForkGuard. Unverified: that the merged rows still fail once the Agent command is broken; run the gate with the command's pattern altered to confirm."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius `claude` names less than the diff can break: the diff also changes the dobby's orphan scan in internal/battencli, whose fault would keep a real pair from teardown or list a subagent worktree as an orphan."
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line `**Blast radius:** claude` to `**Blast radius:** hub`, one word covering both the Claude sessions' settings and the dobby's orphan scan. Leave the door line `two-way`."
---

### [LOW] The Interactive doc still calls the Agent tool deny toggleable

**Location:** `internal/shuttleengine/spec.go:98`
**Issue:** The diff adds an Agent deny that `claudeDenies` installs with `installed: func(denyInputs) bool { return true }` (`internal/shuttleengine/claudeengine/settings.go:352-358`), and the old toggle key `deny_agent_tool` is retired (`internal/shuttleengine/claudeengine/config.go:61-65`).
The `Interactive` field's doc says that deny is toggleable via the claude engine's own config, which the diff makes a claim about a real deny that is now wrong.

### [LOW] The new Agent hook test duplicates the shape of the broad deny-command test

**Location:** `internal/shuttleengine/claudeengine/hookcmd_integration_test.go:507`
**Issue:** `TestShellGuardDenies_RenderedCommandsGrepThePayload` (`hookcmd_integration_test.go:463-503`) and the new test (`507-546`) both run a rendered PreToolUse deny command under `sh` against a JSON payload, and assert the same pair of outcomes.
The repository keeps few broad tests, so the Agent cases belong as rows of the existing test.

### [LOW] The blast radius names only the Claude engine

**Location:** `_lym/landing/summary.md`
**Issue:** The change description's `## Merge danger` names `claude` as the blast radius, but the diff also changes `battencli.DobbyOrphans` (`internal/battencli/leftoverpairs.go:66`), which decides which pairs the dobby tears down.
A fault there breaks the dobby's teardown, which `claude` does not cover.
The door call `two-way` holds: the diff changes no record format another binary reads, since the manifest's `engine` field already exists (`internal/shuttleengine/manifest.go:101`), and the diff deletes no data and pushes nothing outward.

## Rejected

- The `.claude/worktrees` path in `internal/battencli/leftoverpairs.go` as a provider specific outside `internal/shuttleengine/<engine>`: `PATTERN-shuttle-provider-seam` governs touching a provider or a shuttle run, and its background binds shuttle, reed and concrete-engine imports; the orphan scan touches none of them, imports no engine and chooses no engine, and the decision record names the directory for the scan to skip.
- The `.claude` literal in `claudeAgentWorktreesDir` as a repeat of `claudeengine`'s `claudeConfigDirName`: that constant names Claude Code's config directory under the home directory, an unexported name in another package, and the new constant names the project-level directory Claude Code makes worktrees in; the new path is one named constant.
- The focus question on the `PATTERN.md` change: the diff changes no `PATTERN.md`, and its one rule-document change, the `pattern/PATTERN-engine-parity.md` bullet, sits beside the `webster-fork-deny` bullet and follows that file's existing rule that an item keyed to one engine is listed and never compared; the directive declares no PATTERN changes, so none is owed.
