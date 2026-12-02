```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Per critical behaviour, the test that pins it**

1. **A skill file opens with its frontmatter, then the marker, then lym's policy, then the hub's rule.** A wrong order would ship an invalid skill or the wrong precedence.
   - Pinned by `TestRender/SkillTargetOpensWithItsFrontmatterAndKeepsTheHubsRulesLast` (`internal/heddleengine/render_test.go:652-661`).
2. **`renderedByHeddle` sees a skill file behind its frontmatter as heddle's own.** If it broke, every re-render would refuse the file and the skill would go stale.
   - Pinned by the same subtest's re-render with no warning (`render_test.go:663-668`).
3. **An unmarked `SKILL.md` is left alone and reported unwritten.** If it broke, the operator's file would be overwritten or removed.
   - Pinned by `render_test.go:670-674`.
4. **The skill file is written and excluded at the anchor, with no untracked file left.**
   - Pinned by `TestRender_WritesAtTheAnchorAndLeavesNoUntrackedFile` (`render_integration_test.go:54`), the written lists in `TestRender` (`render_test.go:346`, `:459`) and the fixture's excluded list (`:639`).
5. **`RenameBoardPolicySkill` rewrites only the retired name in the hub's `agents.yaml` and `reed.yaml`.**
   - Pinned by `TestRenameBoardPolicySkill` (`internal/agentconfig/reinterpret_test.go:115-159`).
6. **`AddTemplateExcludePaths` appends the missing template paths after the hub's own list.**
   - Pinned by `TestAddTemplateExcludePaths` (`internal/fabricengine/reinterpret_test.go:315-358`).
7. **`AddTemplateExcludePaths` keeps the hub's other keys and comments when it re-encodes the committed `fabric.yaml`.**
   - None. Every row's input is a single-key document with no comment.
8. **Codex resolves a project skill from `<anchor>/.claude/skills/<name>/SKILL.md`** for the load line and the manifest.
   - Pinned by `TestSkillPath` rows `{"board-policy", project}` (`internal/shuttleengine/codexengine/skillload_test.go:126`).
9. **Codex's load check classifies a skill named with no plugin as loaded.** The `skillFileTail` change: before it, `skillFileTail("board-policy")` gave `skills/SKILL.md`, so a read of the project skill's path never matched.
   - None. `TestClassifySkillLoad` (`skillload_test.go:198`) has no row for a skill named with no plugin.
10. **The three reinterpretations are registered in `configreg.Modules`.**
    - None, but this is no finding. A dropped registration loses no data and corrupts no record: it leaves the retired skill name in the hub's file, so sessions miss the skill.

**Findings**

- **MEDIUM — design — `internal/fabricengine/reinterpret_test.go:324-335`**
  - Summary: no test catches `AddTemplateExcludePaths` dropping or mangling the other keys and comments of a hub's committed `fabric.yaml` when it re-encodes the whole document. The function rewrites the operator's tracked config file, so such a break loses hub config.
  - Fix: give the `OwnListLacksPaths` row a multi-key input with a header comment and a line comment, for example a `pathspec` key and a `push_interval_s` key beside `warp_exclude`. Assert the exact rewritten bytes.
  - Evidence: `reinterpret_test.go:326`, input `"warp_exclude: CLAUDE.local.md mine.txt\n"`; the re-encode is at `internal/fabricengine/reinterpret.go:283-291`.
- **MEDIUM — design — `internal/shuttleengine/codexengine/skillload_test.go:198`**
  - Summary: the `skillFileTail` fix for skills named with no plugin has no test that would catch it breaking. `TestClassifySkillLoad` has no project-skill row, so a Codex orch whose load check misreports `board-policy` as missing goes uncaught.
  - Fix: add a row to `TestClassifySkillLoad` where the rollout reads `<anchor>/.claude/skills/board-policy/SKILL.md` and the skill `board-policy` is expected loaded.
  - Evidence: `skillload.go:244-250` (the diff's change to `skillFileTail`) and `skillload.go:76-80` (`namesPath(skillFileTail(skill))`).
- **LOW — consistency — `internal/shuttleengine/codexengine/skillload_test.go:127`**
  - Summary: the row `{"ly:board-policy", ""}` covers the same case as the existing row `{"scribe:absent", ""}` at `skillload_test.go:124`: a plugin skill that no root holds.
  - Fix: drop the row.

Tool calls:
1. I grepped the Codex skill-load tests, the `configreg_test.go` registration tests, and every other test that names the new reinterpretations. My context did not show whether `ClassifySkillLoad` and the reinterpretation registrations have tests.

I created no throwaway repositories.
