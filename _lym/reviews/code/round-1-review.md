---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/scope.go:127
    summary: The git-status and agent-type cuts reach every non-orch session, opened hub sessions such as the board session included, while the goal names every run session only, and no record entry licenses the wider reach.
    fix: "Leave the code in place and defer to the run's parent, who picks one of two choices. (a) Accept the wider reach as a ruling in the record's Rulings section, since the change description already states it as a design decision. (b) Confine the cuts to run sessions: give resolveSessionScope (scope.go:92) a second input that the OpenLaunch path (command.go:535, via sessionScopeFor) sets false, so an opened session keeps auto-memory off but gets neither includeGitInstructions nor permissions; then update the OpenLaunch row of TestSessionScope_ReachesWrittenSettings (scope_test.go), the OpenedSessionWithoutSkills and BoardSession rows of TestSessionScope_WrittenSettingsPerRole, doc.go:554-556, docs/overview.md:801, the template.yaml enabled comment and the summary's Design decisions bullet."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/settings_test.go:44
    summary: The doc comment of TestBuildSettings_LeavesWorktreeSettingsOut says a session's document holds none of the worktree-wide keys, permissions among them, in every run mode; since this diff, every non-orch session with the shipped scope carries its own permissions object, and the test passes only because it builds with an empty sessionScope.
    fix: "Keep \"permissions\" in worktreeKeys, since with no scope the test still pins that the hooks and denies part of the document adds no permissions key. Reword the doc comment at settings_test.go:44-46 to say the document built with no session scope holds none of the worktree-wide keys, and that a session scope may add its own per-session permissions.deny. Unverified: that the test still fails once buildSettings itself writes a permissions key; the assertion is unchanged, so it should."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/settings.go:8
    summary: "The settings.go file header still says the one Agent-tool deny is the worktree-isolation hook and every other Agent call runs; every non-orch session's document now also denies Agent(<type>) for each type of claude.session_scope.agents_off."
    fix: "Rewrite settings.go:8-9 to say: the one Agent-tool hook deny refuses a subagent a git worktree of its own, so a subagent works in its session's worktree; beyond the agent types the session scope denies, every other Agent call runs, since a subagent or fork runs inside the session and shows in its own pane."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/doc.go:558
    summary: "doc.go now says the non-orch scope denies each type of claude.session_scope.agents_off and, on the next line, that the scope denies no tool; docs/overview.md:802 says no document denies a tool to one role; scope.go:145 still lists only skills and memory as what the scope keeps on a plugins read failure."
    fix: "Replace doc.go:558 with \"The Agent tool itself stays in every session, so every agent keeps the same tool set.\" Replace the docs/overview.md:802 sentence with \"Every agent keeps the same tool set: the Agent tool stays in every session, though its listing drops the denied agent types.\" Change scope.go:145 to end \"so the scope still turns off cfg's skills, and the memory, git status block and agent types of a session that is not the orch.\""
---

### [LOW] The cuts reach opened sessions, beyond the goal's run sessions

**Location:** `internal/shuttleengine/claudeengine/scope.go:127`

**Issue:** The goal asks that every run session's settings deny the unused agent types and set `includeGitInstructions` to false.
The `!orch` branch of `resolveSessionScope` also runs for every session `OpenLaunch` opens in a hub (`command.go:535` → `sessionScopeFor` → `writeOpenFiles`), so the board session and any other opened non-orch session get both cuts, as the `OpenLaunch` row of `TestSessionScope_ReachesWrittenSettings` asserts.
The orch exemption sits within the goal, since the orch is not a run session.
The change description names the wider reach as a design decision, but the record has no ruling or added entry that licenses it.
None of the denied types is named by any stencil or Go code (stencils name only `general-purpose` and `fork`), so the reach is likely harmless; the choice is the parent's.

### [LOW] TestBuildSettings_LeavesWorktreeSettingsOut states an invariant the diff breaks

**Location:** `internal/shuttleengine/claudeengine/settings_test.go:44`

**Issue:** The test's comment says a session's document holds none of the worktree-wide keys in every run mode, and `worktreeKeys` includes `permissions`.
A non-orch session's document now carries `permissions.deny` from its scope.
The test still passes because it calls `buildSettings` with `sessionScope{}`, so its stated rule no longer matches real runs.

### [LOW] settings.go's file header calls the worktree-isolation hook the only Agent deny

**Location:** `internal/shuttleengine/claudeengine/settings.go:8`

**Issue:** The header says every other Agent call runs.
The scope now writes `Agent(<type>)` permission rules into the same document for every non-orch session, so the header is stale.

### [NIT] The package doc, overview and sessionScopeFor doc lag the new scope keys

**Location:** `internal/shuttleengine/claudeengine/doc.go:558`

**Issue:** `doc.go` says the scope denies agent types, then that it denies no tool.
`docs/overview.md:802` says no document denies a tool to one role.
`scope.go:145` lists only skills and memory as what a plugins read failure keeps.
Each reads as contradictory or incomplete next to the changed lines around it.

## Rejected

- Blast radius `claudeengine` too narrow: every effect of a wrong change is a Claude session the module launches, so the word covers what can break; the door `two-way` holds, since the settings document is rewritten at each launch and a revert restores it.
- Rank 3 and 9 risk cells and the Not covered line still read "untested" (`report.md:254`, `260`, `290`): the body records the study's run and falls under the measurement-report exception; the preamble and README entry, which `PATTERN-research-preamble` asks to update, are updated.
- An existing hub without `agents_off` denies nothing: a hub base is sparse over the template (`configengine/doc.go:57`), and `_bolt/_lym/config/claude.yaml` holds no `session_scope`, so the template's list reaches it.
- Empty `agents_off` writing an empty deny array: `Permissions` is set only when the list is non-empty and is `omitempty`, pinned by the `WriterWithNoAgentTypeOff` row.
- Denying `claude` breaking `fork` or `general-purpose` launches: a rule `Agent(claude)` names one type; the stencils use `fork` and `general-purpose` only.
- `WriterWithNoAgentTypeOff` under test economy: it is a row of the existing table and pins the empty-list branch, which no other row reaches.
- The doc comment of `TestSessionScope_ReachesWrittenSettings` matches its assertions: it claims nothing about `includeGitInstructions`, and the permissions lines it adds are what the rows assert.
