---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: LOW
    class: design
    location: internal/fabricengine/reinterpret.go#AddTemplateExcludePaths
    summary: "The round-1 fix makes a null warp_exclude rewrite as a string the strict load accepts, but only the empty form comes out right. yaml.v3 keeps a null scalar's source text in Node.Value, so `warp_exclude: ~` (or `null`) yields held = [\"~\"] and the rewrite writes `warp_exclude: ~ CLAUDE.local.md ...`. fabric then treats `~` as an exclude path and seeds a `/~` line into info/exclude. The test covers only the bare `warp_exclude:` form."
    fix: "In AddTemplateExcludePaths, after the `list.Kind != yaml.ScalarNode` check, start held empty when the list is null: `held := strings.Fields(list.Value)` becomes `var held []string` followed by `if list.ShortTag() != \"!!null\" { held = strings.Fields(list.Value) }`. Keep the `list.Tag = \"!!str\"` and `list.Style = 0` lines. Add a row to TestAddTemplateExcludePaths named OwnListIsTilde with input `warp_exclude: ~\\n`, the same want and wantRewrote as the OwnListIsNull row. Unverified: I did not run the encoder on a `~` input, so check the row's output once against the OwnListIsNull row's literal before pinning it."
  - id: F2
    carries: F4
    severity: MEDIUM
    class: decision
    location: internal/heddleengine/target.go#boardPolicySkillTarget
    summary: The amended board entry asks that the motif rule be the first repository entry. The diff does not land it; the change description defers it to a `lym heddle set motif-threshold` after deploy, and no Added after Discussion entry records that call.
    fix: "Leave the code as it is and defer this finding to the run's parent, which has two choices. It can accept the post-deploy `lym heddle set motif-threshold --order 10 --targets board-policy-skill` as the way the rule lands, filing it as a board note for after the deploy. Or it can rule that the rule must land with this task by some other route. The rule is Bolt data in heddle.json, written only through `lym heddle`, so the code diff cannot carry it, and a deployed binary without the target refuses it."
prior:
  - id: F1
    status: resolved
    answer: agentconfig.ProjectSkillsDir is the one declaration; heddleengine's BoardPolicySkillFile, codexengine's projectSkillPath and claudeengine's skillListing all build on it, and projectClaudeDirName is gone. The remaining skillsDirName constants name other layouts (Claude's config dir, the plugin cache).
  - id: F2
    status: resolved
    answer: resolveSessionScope turns board-policy off when the session does not preload it; scope_test's OpenedSessionWithoutSkills and DarnWriter rows expect it off, and the Orch and BoardSession rows expect no override.
  - id: F3
    status: open
    answer: The `warp_exclude:` form is fixed and pinned; the `~` form the finding also named still keeps `~` as a path. Carried as F1 at LOW, since the file now loads.
  - id: F4
    status: open
    answer: No added entry settles it; carried as F2.
  - id: F5
    status: resolved
    answer: The OwnListLacksPaths row now holds a header comment, pathspec, warp_exclude with a trailing comment and push_interval_s, and pins the exact rewritten bytes.
  - id: F6
    status: resolved
    answer: reedengine.RenameBoardPolicySkill renames the base file and flags each worktree reed.yaml still naming the retired skill; the reed row sets RunsWithoutFile.
  - id: F7
    status: resolved
    answer: projectSkillPath walks from the anchor up to the first directory holding .git, and TestSkillPath_ProjectSkillAboveTheAnchor pins both the walk and the stop.
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
    answer: The pattern now needs a word boundary before and a non-name character or end after; the LongerNameWithTheRetiredPrefix and LongerNameEndingWithTheRetiredName rows pin both sides.
---

### [LOW] A `~` warp_exclude keeps `~` as an exclude path

**Location:** `internal/fabricengine/reinterpret.go#AddTemplateExcludePaths`

**Issue:** Carries round-1 F3.
Setting the tag to `!!str` fixes the strict-load refusal, and the `warp_exclude:` row pins it.
For `warp_exclude: ~`, yaml.v3 leaves `~` in `Node.Value`, so `strings.Fields` reads it as a held path and the rewrite appends the template's paths after it.
The file loads, but `WarpExcludePaths` returns `~` as well, and fabric seeds a `/~` line into the repository's `info/exclude`.

### [MEDIUM] The motif rule is not landed as the first repository entry

**Location:** `internal/heddleengine/target.go#boardPolicySkillTarget`

**Issue:** Carries round-1 F4, held by the run's parent.
The diff still does not land the rule, and the record holds no added entry that rules on the post-deploy route.

## Focus verdicts

- One `.claude/skills` declaration: yes, `agentconfig.ProjectSkillsDir`, used by heddle's target, Codex's resolver and Claude's skill listing.
- `board-policy` hidden in a session that does not preload it: yes, when `claude.session_scope.enabled` is on.
- A null `warp_exclude`: the empty form comes out as a loadable string, and the `~` form loads but keeps `~` as a path (F1).
- The test now keeps the hub file's other keys, its header comment and the list's trailing comment, all pinned as literal bytes.

## Rejected

These are observations that fall outside an incremental round's rule, since none is BLOCKING on a changed hunk.
They are listed for the parent, not raised:

- `AddTemplateExcludePaths` appends every template path the hub's own list lacks, not only the path this release added.
  So a hub that deliberately dropped, say, `AGENTS.override.md` gets it back.
  That is more than "keeps the meaning each hub gave the value".
- Existing live worktrees get `.claude/skills/board-policy/SKILL.md` only on their next take-in, worktree creation, `lym heddle` write or hand render.
  The hub reconcile renders only `HEDDLE.md`.
  So after a deploy, an orch in an existing worktree preloads `board-policy` before anything has rendered it, and the plugin skill is gone.
- `_lym/landing/summary.md` names the test `TestAddTemplateWarpExcludePaths`, but the test is `TestAddTemplateExcludePaths`.
  It also claims a TestSkillPath row for the old plugin name, which F10's fix removed.
  It does not mention the session-scope override or the reed worktree flag.
- `ProjectSkillsDir` lives in `agentconfig/reinterpret.go`, but that file's header names only the board policy's skill and the rename.
