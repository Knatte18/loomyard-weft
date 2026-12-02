---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: "internal/heddleengine/target.go#BoardPolicySkillFile"
    summary: "The project-skills folder `.claude/skills` is declared twice in this diff, which breaks PATTERN-code-conventions (Named constants). heddleengine writes it as the literal `.claude/skills/` in BoardPolicySkillFile, and codexengine declares it again as projectClaudeDirName plus skillsDirName in skillload.go. Heddle writes the path and Codex reads it, so a change to one copy silently breaks Codex's skill load."
    fix: "Declare the folder once, as `const ProjectSkillsDir = \".claude/skills\"` with a doc comment, in internal/agentconfig/reinterpret.go beside BoardPolicySkill. agentconfig is a leaf that imports only the standard library, configengine and yaml.v3, and heddleengine (agentdefaults.go), codexengine (subagents.go) and claudeengine (command.go) already import it. In internal/heddleengine/target.go, write BoardPolicySkillFile as `agentconfig.ProjectSkillsDir + \"/\" + agentconfig.BoardPolicySkill + \"/SKILL.md\"`. In internal/shuttleengine/codexengine/skillload.go, have projectSkillPath join `filepath.FromSlash(agentconfig.ProjectSkillsDir)`, name and skillFileName under anchor, and delete projectClaudeDirName. claudeengine/usersetup.go:30,34 declares the same folder (pre-existing; read by the code-affected-set lens, not by me); point it at the new constant in the same edit."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: "internal/shuttleengine/claudeengine/scope.go#resolveSessionScope"
    summary: "As a ly plugin skill, the board policy was hidden from every Claude session that preloads no ly skill, which is every role but the orch and the board agent. As a project skill rendered into every worktree, `board-policy` is now listed in every session of every role, such as writers, reviewers and fixers, and nothing turns it off."
    fix: "In resolveSessionScope, after the cfg.SkillsOff loop, also set overrides[agentconfig.BoardPolicySkill] = skillOff when loaded[agentconfig.BoardPolicySkill] is false. claudeengine already imports agentconfig in command.go; add the import to scope.go. Put this in code, not in the template's skills_off, because skills_off is the operator's own list, which a hub's file replaces whole. Add a row to the scope test that already covers SkillsOff: a session that does not preload board-policy gets it off, and one that preloads it does not. Unverified: that Claude Code honours a skillOverrides entry for a project skill. The template comment at claudeengine/template.yaml:23 implies it is ignored only for a plugin's skill. Also unverified: whether Codex's skill listing (claudeengine/usersetup.go:286-293, read by the lens only) applies the scope."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: "internal/fabricengine/reinterpret.go#AddTemplateExcludePaths"
    summary: "A hub fabric.yaml that holds `warp_exclude:` with no value, or `~`, is a null scalar node. The rewrite sets its Value but keeps Tag !!null. yaml.v3's encoder keeps a tag that differs from the resolved one (encode.go:446-454), so it writes `warp_exclude: !!null <paths>`, a file fabric's strict load refuses. The reinterpretation's marker then stops any later run from repairing it."
    fix: "Next to `list.Value = strings.Join(...)` in AddTemplateExcludePaths, also set `list.Tag = \"!!str\"` and `list.Style = 0`. Add a row to TestAddTemplateExcludePaths whose input is the line `warp_exclude:` alone. It expects `warp_exclude: ` followed by the four template paths, space-separated, as the OwnListLacksPaths row spells them, and a rewrote line naming them."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: "internal/heddleengine/target.go#boardPolicySkillTarget"
    summary: "The amended board entry asks that the motif rule be the first repository entry. The diff does not land it. The change description defers it to a `lym heddle set motif-threshold` after deploy, which is the writer's own call, and no Added after Discussion entry records it."
    fix: "Leave the code as it is and defer this finding to the run's parent, which has two choices. It can accept the post-deploy `lym heddle set motif-threshold --order 10 --targets board-policy-skill` as the way the rule lands, filing it as a board note for after the deploy. Or it can rule that the rule must land with this task by some other route. The rule is Bolt data in heddle.json, written only through `lym heddle`, so the code diff cannot carry it, and a deployed binary without the target refuses it."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: "internal/fabricengine/reinterpret_test.go#TestAddTemplateExcludePaths"
    summary: "AddTemplateExcludePaths re-encodes the hub's whole committed fabric.yaml, but every test row is a one-key document with no comment. No test catches the rewrite dropping or mangling the hub's other keys or its comments, which would lose tracked hub config."
    fix: "Change the OwnListLacksPaths row's input to a document with a header comment line, a `pathspec: _lym-extra` key, the `warp_exclude: CLAUDE.local.md mine.txt` key with a trailing comment, and `push_interval_s: 30`. Assert the exact rewritten bytes: every other line kept, and only the warp_exclude value extended. The expected bytes are a literal. Unverified: exactly how yaml.v3 re-emits a line comment with SetIndent(2), so write the expectation from one run of the test, check that it keeps each comment and key, and pin it."
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: "internal/agentconfig/reinterpret.go#RenameBoardPolicySkill"
    summary: "The reed reinterpretation rewrites only the board's default reed.yaml. A worktree's own tracked `_lym/config/reed.yaml` stacks above it and can replace buttons.prime whole, since it is an open map. If that file names `ly:board-policy`, it keeps the retired name, and the board button then opens a session that loads a skill that no longer ships. The change description says the rename covers a hub's reed.yaml."
    fix: "Give reed its own Rewrite in internal/reedengine/reinterpret.go. It wraps agentconfig.RenameBoardPolicySkill for the base file, then reads `<Anchor>/_lym/config/reed.yaml` for each configengine.HubWorktree it is handed (fields Name, Anchor, Main). It returns one flagged line per worktree file that still holds agentconfig.RetiredBoardPolicySkill, naming the file and the way forward: replace it with board-policy and commit. Build the path with configengine.ConfigFile(worktree.Anchor, \"reed\"). Set RunsWithoutFile on the reed row in internal/configreg/configreg.go so the flag runs when the board has no reed.yaml. Register the new function in place of agentconfig.RenameBoardPolicySkill on that row."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: "internal/shuttleengine/codexengine/skillload.go#projectSkillPath"
    summary: "Codex's skill listing names project skills found in any `.claude/skills` from the work directory up to the repository root (claudeengine/usersetup.go:286-293). The new resolver looks only under the anchor, so a listed project skill from a parent directory, named in --skill, is reported unknown and left out of the load line."
    fix: "site not found — make projectSkillPath walk the same directories as the listing that claudeengine/usersetup.go:286-293 builds, from anchor up to the repository root, and take the first `<dir>/.claude/skills/<name>/SKILL.md` that is a regular file. Reuse the listing's walk-up rather than writing a second one. The fixer must find and read that listing's walk, which I did not read."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: "pattern/PATTERN-lym-files.md:45"
    summary: "The background still says heddle's rendered files are `CLAUDE.local.md` and `AGENTS.override.md`. Heddle now also renders `.claude/skills/board-policy/SKILL.md` at the anchor, beside `.claude/settings.local.json`."
    fix: "Rewrite line 45 of pattern/PATTERN-lym-files.md so it names heddle's file targets as the source of the list rather than enumerating them. For example: `The rendered files are the paths of heddle's file targets, such as CLAUDE.local.md and AGENTS.override.md.`"
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md:71"
    summary: "The change description's blast radius `heddle` names less than the diff can break. The diff ships one-way config reinterpretations that rewrite every hub's fabric.yaml, agents.yaml and reed.yaml, and it changes how Codex resolves skills. A wrong fabric rewrite (see F3) makes every fabric load on the hub fail."
    fix: "Change the line to `**Blast radius:** hub`."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: "internal/shuttleengine/codexengine/skillload_test.go:127"
    summary: "The new TestSkillPath row for `ly:board-policy` covers the same case as the existing row for `scribe:absent`: a plugin skill that no root holds."
    fix: "Delete the row for `ly:board-policy`, leaving the row for `board-policy` (project) in place."
  - id: F11
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: "internal/agentconfig/reinterpret.go#RenameBoardPolicySkill"
    summary: "The rename is a raw substring replace, so a skill whose name starts with `ly:board-policy`, such as `ly:board-policy-extra`, is renamed too."
    fix: "Replace only the occurrences of RetiredBoardPolicySkill that are not followed by a letter, a digit or `-`. Use regexp.MustCompile(regexp.QuoteMeta(RetiredBoardPolicySkill) + `([^A-Za-z0-9-]|$)`) with ReplaceAll and `BoardPolicySkill + \"$1\"`, and count the matches the same way. Add a row to TestRenameBoardPolicySkill whose input names `ly:board-policy-extra` and is left unchanged."
---

### [BLOCKING] The project-skills folder is declared twice

**Location:** `internal/heddleengine/target.go#BoardPolicySkillFile`, together with `internal/shuttleengine/codexengine/skillload.go#projectClaudeDirName`.

**Issue:** Heddle writes the skill under `.claude/skills/` as a literal, and Codex finds it through its own `projectClaudeDirName` and `skillsDirName` constants.
Two declarations of one path break PATTERN-code-conventions' Named constants rule.
The writer and the reader only agree while both copies match.

### [MEDIUM] Every session now lists the board-policy skill

**Location:** `internal/shuttleengine/claudeengine/scope.go#resolveSessionScope`

**Issue:** The ly plugin is off in a session that preloads none of its skills, which used to hide `ly:board-policy` from writers, reviewers and fixers.
The rendered project skill is not a plugin skill, so nothing hides it now, and every role sees it.

### [MEDIUM] A null `warp_exclude` is rewritten into a file that will not load

**Location:** `internal/fabricengine/reinterpret.go#AddTemplateExcludePaths`

**Issue:** The rewrite sets only the node's Value.
For a null node the `!!null` tag stays, and yaml.v3 then emits it explicitly, so the hub's strict fabric load fails.
The reinterpretation's marker blocks any repair.

### [MEDIUM] The motif rule is not landed

**Location:** `internal/heddleengine/target.go#boardPolicySkillTarget`

**Issue:** The board entry makes the motif rule the first repository entry.
The diff cannot carry it, since it is Bolt data written through `lym heddle`, and the writer deferred it to after the deploy on their own call.
The parent rules on the deferral.

### [MEDIUM] No test pins that the fabric rewrite keeps the rest of the file

**Location:** `internal/fabricengine/reinterpret_test.go#TestAddTemplateExcludePaths`

**Issue:** The rewrite re-encodes the operator's committed fabric.yaml, but every row is a one-line document.
A regression that drops other keys or comments would pass.

### [LOW] A worktree's own reed.yaml keeps the retired skill name

**Location:** `internal/agentconfig/reinterpret.go#RenameBoardPolicySkill`

**Issue:** Only the board's base file is rewritten.
A worktree file that replaces `buttons.prime` whole still opens the board agent with `ly:board-policy`, and nothing tells the operator.

### [LOW] Codex resolves project skills only at the anchor

**Location:** `internal/shuttleengine/codexengine/skillload.go#projectSkillPath`

**Issue:** The listing both engines get walks up to the repository root, but the resolver does not.
A project skill the session is shown can therefore be reported unknown when loaded.

### [LOW] PATTERN-lym-files lists stale rendered files

**Location:** `pattern/PATTERN-lym-files.md:45`

**Issue:** The list of heddle's rendered files leaves out the new skill file, and it already left out the settings file.

### [LOW] The blast radius understates the change

**Location:** `_lym/landing/summary.md:71`

**Issue:** `heddle` leaves out the config reinterpretations across modules and Codex's skill loading, both of which this diff changes.

### [LOW] A redundant TestSkillPath row

**Location:** `internal/shuttleengine/codexengine/skillload_test.go:127`

**Issue:** The row repeats the absent-plugin-skill case that the `scribe:absent` row already covers.

### [NIT] The substring rename over-matches

**Location:** `internal/agentconfig/reinterpret.go#RenameBoardPolicySkill`

**Issue:** A skill name that starts with `ly:board-policy` is rewritten too.

## Rejected

- code-tests: no TestClassifySkillLoad row for a project skill. A misclassified load corrupts no record and lands no wrong code, and `printedFile` still counts the read, so it is not a critical behaviour under the test-economy rule.
- code-scope: AddTemplateExcludePaths appends every template path a hub lacks, not only the new one. Any template path a hub's list lacks leaves that file unwritten, PATTERN-heddle-instructions asks hubs to gain such paths through a reinterpretation, and limiting the rewrite to one path would need a hard-coded list.
- code-affected-set: test fixtures in claudeengine and shuttlecli still name `ly:board-policy`. They use it as an arbitrary plugin-qualified skill name, which stays valid input to the code under test.
- code-affected-set: the three declarations of the project-skills folder are merged into F1.
