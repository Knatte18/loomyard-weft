```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches for the F1, F6, F7 and F8 premises and check that each fix covers every member.

**Findings**
- LOW, `internal/fabricengine/template.yaml:3`. The template's `warp_exclude` default still spells `.claude/skills/board-policy/SKILL.md` as a literal. That is a second copy of the path `BoardPolicySkillFile` builds, so renaming `ProjectSkillsDir` or the skill would leave it stale. It is YAML data and cannot import a Go constant, so it is probably unavoidable. The fixer's `OwnListHoldsEveryPath` and `OwnListLacksPaths` rows cover it only through hardcoded literals, not through `BoardPolicySkillFile`.

**Set searches that found nothing further**
- F1, project-skills folder: after the fix, the Go sources hold `.claude/skills` only as `agentconfig.ProjectSkillsDir`, and `target.go`, `usersetup.go` and `skillload.go` all derive it from that constant. `.claude` still appears at `scope.go:44` (`claudeConfigDirName`, Claude's config directory) and `render.go:321` (a `.claude/CLAUDE.md` existence check). Neither is the skills folder, so both are out of scope.
- F8, rendered-file lists: `PATTERN-lym-files.md:45` is fixed. The other docs that name the rendered files are `PATTERN-engine-parity.md:21`, `docs/overview.md:779`, and research and report docs. These name `AGENTS.override.md` for its own behaviour and do not claim to list every rendered file, so none is stale.
- F6 and F7, the retired skill name `ly:board-policy`: non-test code holds it only as the `RetiredBoardPolicySkill` constant. The one other hit is a dated research report (`docs/research/tokens/startup-context-2026-11-05/report.md:74`), which records a past measurement and is not a live claim.
- F2, F3, F5, F9, F10 and F11: not searched, because none has a set premise beyond the files the fixer already changed.

**Tool calls**
1. A grep across `internal`, `pattern`, `contracts` and `docs` for `.claude/skills`, `".claude"` and `ly:board-policy`. My context had no repository-wide listing of those literals.
2. A grep over the markdown docs for `AGENTS.override.md`. My context did not show which docs list the rendered files.

I created no throwaway repositories.
