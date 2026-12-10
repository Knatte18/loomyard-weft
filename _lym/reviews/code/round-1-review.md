---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/orchengine/watcher_test.go:1615
    summary: The diff drops withSkills() from both compaction hook-delivered-pointer tests, so no test drives the production path where the skills turn runs between the hook's delivery and the pointer step's mark check.
    fix: "In TestWatcher_HookDeliveredPointerIsSkippedAndAnythingElseIsTyped (internal/orchengine/watcher_test.go, the subtest body after e := newWatchEnv(t)) restore e.withSkills() before the setState/newWatcher lines; after e.tick() add e.endTurn(\"skills loaded\"); start wantCalls as []string{reloadPluginsCall, reloadSkillsCall}. In TestCompact_HookDeliveredPointerIsSkippedAndAStaleMarkIsTyped (internal/orchengine/watcher_compact_test.go, after e := newCompactEnv(t)) restore e.withSkills(); after the second e.tick() add e.endTurn(\"skills loaded\") and assert e.s.count(reloadSkillsCall) == 1 beside the existing pointer count. withSkills, reloadSkillsCall and endTurn are package-level test helpers in watcher_test.go, visible to both files. Unverified: that each test still fails once hookDelivered is broken; check it by breaking the mark comparison locally and running the package through lym gate test."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/orchengine/watcher.go#settleSkillTurn
    summary: The goal asks lym to verify the reply `ok` followed by the skill names in order, but the reused check, shared with every other agent, classifies only the Skill tool calls and never reads the reply text.
    fix: "Leave the code in place and defer to the run's parent, who chooses one: accept that the shared per-skill check (ClassifySkillLoad in internal/shuttleengine/claudeengine/skillload.go, used by both settleSkillTurn and shuttle's settleLoadTurn in internal/shuttleengine/run.go) meets the goal's 'as it does for other agents', or record the reply-text check as new work for every agent's load turn, outside this diff."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:13
    summary: The new header comments in orch-role.md and orch-template-reload.md say the skills load before the pointer, which is false when the session-start hook delivers the pointer after a compaction.
    fix: "In contracts/orchrole/orch-role.md line 13 replace 'After `/clear` or a compaction lym loads the orch's skills before the pointer arrives. -->' with 'After `/clear` or a compaction lym loads the orch's skills in their own turn; after a compaction the session-start hook may deliver the pointer before that turn. -->'. In contracts/stencils/orch/orch-template-reload.md line 3 replace 'The orch's skills are loaded in their own turn before it.' with 'The orch's skills are loaded in their own turn; it is typed after that turn unless the session-start hook already delivered it.'"
---

Review of commit b5c23bb over 0db4cff..HEAD.
The commit removes the skip that left out the skills step after a compaction, so every reload now runs plugins, then skills, then the pointer.
Judged against the board entry's `## Goal`.
The record has no `Added after Discussion` entries and no rulings.

### [MEDIUM] Hook-delivered-pointer tests no longer run with a skill list

**Location:** `internal/orchengine/watcher_test.go:1615`, `internal/orchengine/watcher_compact_test.go:570`

**Issue:** Before the diff, both tests ran with `reloadSkills` set, and the compaction skip kept the skills step out.
The diff makes every compaction run the skills step, and then removes the skill list from these tests so they still pass.
They now run with an empty list, which a real orch never has.
In production the sequence is: the hook writes the resume mark, then the plugins step, the skills turn and `settleSkillTurn` run, and only then does `typeReloadStep` call `hookDelivered`.
No test drives that sequence.
If it broke, the pointer would be typed a second time, or resuming would stall until `resume timed out` with the creel hold taken.
The test names still describe what the tests check, so this is a coverage loss rather than a loosened assertion.
The change description says the tests "pin the pointer's delivery mark and not the skills step", but the interaction between the mark and the skills step is new in this diff.

### [MEDIUM] The goal's reply check (`ok` plus the skill names) exists for no agent

**Location:** `internal/orchengine/watcher.go#settleSkillTurn`

**Issue:** The skills step is the same turn other agents get.
It is creel's `load-skills` command, sent through `Runner.LoadSkills` → `sendVerified(SkillLoadMessage(skills))`, and settled through the engine's `ClassifySkillLoad`, with one retry for missing skills.
Shuttle's `settleLoadTurn` follows the same pattern.
So "as it does for other agents" holds.
The goal also spells that check out as "the reply `ok` followed by the skill names in order".
Neither path reads the reply text: `ClassifySkillLoad` looks only at Skill `tool_use` and `tool_result` entries.
The goal contradicts itself here, and only the parent can settle it.

### [LOW] Stencil comments claim the skills always precede the pointer

**Location:** `contracts/orchrole/orch-role.md:13`, `contracts/stencils/orch/orch-template-reload.md:3`

**Issue:** After a compaction, `ResumeContext` (the session-start hook) can deliver the pointer and write the mark before the watcher has even read the boundary.
The skills turn then runs after the pointer, and the pointer step injects nothing.
`doc.go`'s reload-sequence section already describes the hook path correctly, so it is these two comments that disagree with it.

## Rejected

- Correctness of the changed functions: the code-correctness lens traced `startReload`, `reloadStep`, `tickResuming` (typed and timeout branches), `toIdle`, `ResetForFreshLaunch` and the three entry points with concrete states, and found no defect. I agree.
- Upgrade safety of the removed `reload_skips_skills` key: `LoadState` reads through `state.ReadJSON` and `encoding/json`, which ignores unknown keys, per PATTERN-tolerant-records. An old state at the plugins step now advances to skills, the wanted behaviour; at the pointer step it stays there. No stall. Not a defect.
- Skill-list source: the watcher's `c.orchSkills` comes from `shuttleCfg.Agents.Skills(agentconfig.RoleOrch, nil)` (`internal/orchcli/cli.go:260`), the resolver the launch uses. No second list was added. The launch passes `spec.Skills` as extras where the watcher passes nil; that difference predates this diff and no orch spec that adds extras was found. Not raised.
- The operator-typed `/compact` claim in `doc.go`: `boundarySince` (`internal/shuttleengine/claudeengine/usage.go`) takes any main-chain `compact_boundary` with positive `postTokens`, whatever its trigger, so the idle path reaches `startAutoReload`, which now runs the skills step. The reload starts at the first turn end after the boundary, which is what "if lym can see it" allows. The local transcripts sampled held only `trigger: auto` boundaries, so the provider's manual-boundary shape is not confirmed here. The rubric makes a missing test for a single case no finding. Not raised.
- Stale "a compaction keeps the skills" wording in `docs/research/codex/stencil-engine-audit-2026-10-24/report.md`: a dated audit record that quotes the old comment at a point in time. Not a defect.
- Merge danger `two-way` / blast radius `orch`: the removed JSON key is read tolerantly in both directions; an older binary reading a new state sees the flag false and runs the skills step, which is harmless. No config meaning, data deletion or outward push. The call holds.
- Commit message and `Root-Cause:` trailer: the trailer names the defect the diff removes, the `skipsSkills` flag that sent both compaction entry points from plugins straight to the pointer. The message, `doc.go`, and the summary agree with the code. No finding.
