```yaml
lens: code-affected-set
outcome: reported
```

Per change, the set found, and whether the diff covers it:

1. **`ly:board-policy` renamed to `board-policy`.**
   Covered: the agents template, both reed templates, the reed config test, the orch-role contract and `docs/overview.md`.
   Not updated, as test fixtures only: `claudeengine/scope_test.go:91,103`, `claudeengine/command_test.go:571,573` and `shuttlecli/cli_test.go:981-982` still name the retired skill (NIT below).
   The `docs/research/*` hits are measurement reports, so they are exempt.
2. **Plugin skill removed** (`plugins/ly/skills/board-policy/SKILL.md` and its INDEX row).
   No Go code reads INDEX.md.
   `plugins/ly/.claude-plugin/plugin.json` stays at 1.0.0; earlier skill deletions (d49d930f8, 379721bb8) did not bump it either, so it is consistent.
3. **New file target `board-policy-skill` rendered at `.claude/skills/board-policy/SKILL.md`.**
   Covered: the fabric template's `warp_exclude`, the `heddlecli` file_targets test, both render tests' written lists, the `heddlecli` and `heddleengine` doc.go files, the verbs help, the overview's `placeReach`, `PATTERN-heddle-instructions` and `docs/overview.md:371`.
   Not covered: `pattern/PATTERN-lym-files.md:44-45` still lists heddle's rendered files as only `CLAUDE.local.md` and `AGENTS.override.md` (LOW below).
   Not covered: `claude.session_scope.skills_off` in `claudeengine/template.yaml`. The skill now appears in every session's skill listing, both Claude's native one and the Codex listing that `claudeengine/usersetup.go:286-293` scans (MEDIUM below).
4. **Codex resolves a bare skill name at `<anchor>/.claude/skills/<name>/SKILL.md`.**
   Covered: `SkillLoadMessage`, `ClassifySkillLoad`, `Prepare` and `manifestCandidates`, plus the codexengine doc.go and `TestSkillPath`.
   Two members are left wrong:
   - The project-skill folder name is declared a second time. `claudeengine/usersetup.go:30,34` already declares `skillsDirName` and `projectClaudeDirName = ".claude"`, and `heddleengine/target.go` writes the literal `".claude/skills/"`.
   - The listing that `claudeengine/usersetup.go:286-293` builds for both engines scans `.claude/skills` from the work directory up to the repository root. Codex's resolver looks only at the anchor, so a project skill listed from a parent directory resolves as unknown on load.
5. **Shipped markdown entry `lym-board-policy` and the generalised `withMarkdownEntries`.**
   Covered: `heddleengine/doc.go`, the `store_test` shipped-order row, and `PATTERN-heddle-instructions` through the new skill bullet.
   `PATTERN-heddle-instructions.md:13` still names only the glossary as embedded markdown, but it does not claim to be the only one, so I left it alone.
6. **`renderedByHeddle` now accepts frontmatter before Marker.**
   Its one caller is `Render`; the Marker doc comment was updated.
   Covered.
7. **Three reinterpretations.**
   Covered: all three are registered in configreg, and the doc.go lines in agentconfig and fabricengine are written.
   The PATTERN-config-layers background has a generic rule, so no entry is forced.
   Nothing else names their IDs.
   No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer appears in the range, and none is needed: no test loosened.
   The directive declares no PATTERN changes, so nothing is owed there.

Findings:

- **MEDIUM, design.**
  Location: `internal/shuttleengine/claudeengine/template.yaml:23`, the `skills_off` list, which the diff leaves unchanged.
  Summary: the board policy used to be a ly plugin skill, which the session scope hides from any session that does not preload a ly skill. As a project skill at the anchor, `board-policy` is now listed in every Claude session and every Codex session of every role in every worktree, such as writers, reviewers and fixers. No `skills_off` entry hides it.
  Evidence: `claudeengine/scope.go:66-93` (`EnabledPlugins` gates only plugins; `SkillsOff` gates other skills), `claudeengine/usersetup.go:286-293` (the listing scans `<workDir>/.claude/skills`), and `heddleengine/target.go`'s new row (the skill renders into every worktree).
  Fix: add `board-policy` to the template's `skills_off`. Since `skills_off` is the operator's list, a hub that sets its own also needs the name, through a reinterpretation or a flag.
- **MEDIUM, consistency (PATTERN-code-conventions, Named constants).**
  Location: `internal/shuttleengine/codexengine/skillload.go:32` (`projectClaudeDirName`) and `internal/heddleengine/target.go:43` (the literal `".claude/skills/"`).
  Summary: the project-skills folder `.claude/skills` is declared three times: claudeengine's `projectClaudeDirName` and `skillsDirName` (`usersetup.go:30,34`), codexengine's new copy, and heddleengine's literal. Heddle writes the folder and both engines read it, so a change to one copy silently breaks loading.
  Fix: declare it once in a package all three may import (codexengine already imports `agentconfig`) and build each path from that.
- **LOW, design.**
  Location: `internal/shuttleengine/codexengine/skillload.go`, `projectSkillPath`.
  Summary: Codex's skill listing (`claudeengine/usersetup.go:286-293`) names project skills found in any `.claude/skills` from the work directory up to the repository root. The new resolver checks only `<anchor>/.claude/skills`, so a listed skill from a parent directory, named in `--skill`, is reported unknown and left out of the load line.
  Evidence: `usersetup.go:286-293`, and `skillload.go` `projectSkillPath` in the diff.
- **LOW, consistency.**
  Location: `pattern/PATTERN-lym-files.md:45`.
  Summary: "The rendered files are `CLAUDE.local.md` and `AGENTS.override.md`." It is left incomplete now that heddle renders `.claude/skills/board-policy/SKILL.md` at the anchor too; `.claude/settings.local.json` was already missing.
  Evidence: `PATTERN-lym-files.md:44-47`.
- **NIT, consistency.**
  Location: `internal/shuttleengine/claudeengine/scope_test.go:91,103`, `claudeengine/command_test.go:571,573` and `internal/shuttlecli/cli_test.go:981-982`.
  Summary: test fixtures still name the retired `ly:board-policy` as a live skill. The rename leaves them describing a skill that no longer ships.
  Evidence: the grep hits at those lines.

No throwaway repositories were created.

Tool calls:
1. Grep for every remaining `board-policy`, `claude-settings` and `glossary.md` reference outside the changed packages, which the manifest's grep did not filter by package.
2. Listed `plugins/ly`, searched for `INDEX.md` consumers, and grepped the heddle lines of `docs/overview.md` and `PATTERN-lym-files`, which the manifest had not read.
3. Read `PATTERN-lym-files.md:40-50` and searched for the skill-listing channel, to see the rendered-file list and where skills get listed.
4. Read `claudeengine/usersetup.go`'s `skillListing`, the listing both engines share, which the manifest lacked.
5. Read `plugin.json`, the history of past skill deletions, and claudeengine's skill-folder constants, to judge the version bump and the duplicate declaration.
