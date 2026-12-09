---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:564
    summary: The overview still names only the orch and the prime's board session as sessions that follow the board-policy skill, though triage, board-tidy and raddle now load it too.
    fix: "In docs/overview.md, replace the line `the orch, and the board agent the prime's `board` status-bar button opens for a short talk about one or a few entries.` (line 565, after `A session keeping it for the operator follows the `board-policy` skill:`) with a line that names the group instead of its members, such as `every role that picks an entry's recipe, profile or bundle, the orch among them, and the board agent the prime's `board` status-bar button opens for a short talk about one or a few entries.` Keep the following line on heddle rendering unchanged."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/darn/darn-template-write.md:100
    summary: The new depends_on sentence sits right before `When the board entry or the decision record asks for such a step, leave it out`, so `such a step` now reads first as the set-deps write the writer is told to make.
    fix: "Move the line `A note that waits on another entry, this task included, names that wait in its `depends_on`, set with `lym board set-deps`, never in its body.` from line 100 to just after line 99's follow-up sentence's paragraph ends, that is after the line `your parent records it as a ruling with `lym loom decision rule`, and the omission stays named in the design decisions.` (line 105), so line 101's `such a step` again follows the no-own-entry and no-promote rules it refers to. Change no wording."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The blast radius `stencils` names less than the diff can break: the diff also changes the default skill lists in internal/agentconfig/template.yaml, which every triage, board-tidy and raddle session launch reads."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the line `**Blast radius:** stencils` to `**Blast radius:** agents`, the one word that covers both the stencil edits and the role skill lists every launch of those roles reads. Keep `**Door:** two-way`."
  - id: F4
    severity: NIT
    class: consistency
    origin: handler
    location: internal/shuttleparity/seats_test.go:213
    summary: "The addSkills doc comment still opens `makes each skill of names, written `<plugin>:<name>`, resolve for both engines`, which the new bare-name branch contradicts."
    fix: "In internal/shuttleparity/seats_test.go, change the first line of the addSkills doc comment to `// addSkills makes each skill of names resolve for both engines.` and open the next line with `// A skill written `<plugin>:<name>` is a plugin skill:` followed by the existing Codex location, keeping the Claude line and the bare-name line as they are."
---

### [LOW] Overview lists too few sessions that follow the board policy

**Location:** `docs/overview.md:564`
**Issue:** The board module's overview says a session keeping the board follows the `board-policy` skill and names the orch and the prime's board session as those sessions.
After `internal/agentconfig/template.yaml` adds the skill to `triage`, `board-tidy` and `raddle`, the list is incomplete.
Naming the group rather than its members also keeps the line true when another role starts loading it.

### [LOW] The darn writer's depends_on line splits a rule from its back-reference

**Location:** `contracts/stencils/darn/darn-template-write.md:100`
**Issue:** Line 101 opens `When the board entry or the decision record asks for such a step, leave it out from the start`, where `such a step` means a step changing the task's own entry or creating or promoting a task.
The inserted line now stands between that sentence and its antecedents, and it describes a write the writer is told to make, so a writer can read line 101 as telling it to leave the `set-deps` write out and ask its parent to record the drop.
The plan stencil's matching line ends its paragraph and has no such problem.

### [LOW] Merge danger blast radius names only stencils

**Location:** `_lym/landing/summary.md#Merge danger`
**Issue:** The change description's `**Blast radius:**` is `stencils`, but the diff also changes three roles' default skill lists in the agents config template.
Every launch of a triage, board-tidy or raddle session reads those lists, so a wrong entry there breaks the launches, not only the prose.
The door `two-way` holds: the diff changes defaults and no setting's meaning, deletes nothing and pushes nothing.

### [NIT] addSkills doc comment opening contradicts its bare-name case

**Location:** `internal/shuttleparity/seats_test.go:213`
**Issue:** The comment's first line still says every name is written `<plugin>:<name>`, while its last line and the new branch accept a bare project skill name.

## Rejected

- Roles left out of the change (`agent`, `intake`, `discussion`, `plan`): none of them picks an entry's recipe, profile or bundle. Intake files notes from issues, the discussion, plan and parts stencils set no recipe or profile, and the operator agent acts only on the operator's word. The prime's board session already loads the policy through reed's shortcut.
- Retired name `ly:board-policy`: no live prompt, stencil, role text or doc names it after the diff. The remaining uses are the rename handling in `internal/agentconfig/reinterpret.go`, `internal/reedengine` and their tests, arbitrary skill strings in `claudeengine/command_test.go` and `shuttlecli/cli_test.go`, and dated research reports.
- `addSkills` with an empty skill name now writes a project skill instead of failing: no such input reaches it, since agentconfig refuses an empty skill entry at load and the other skills come from production spec literals.
- The new stencil lines restate the policy's own `depends_on` rule: the amended board entry asks for exactly these lines, so they are not raised against the placement rules' one-place rule.
- `board-tidy` picks no recipe, profile or bundle yet gets the skill: the board entry names board-tidy among the roles that lack the policy, so the change is licensed.
- No `Root-Cause:` trailer on `e6fc7890c`: the task asks for no bug fix, and that commit only adapts the parity fixture to the new role lists.
