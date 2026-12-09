```yaml
lens: code-correctness
outcome: reported
```

Task: review the code-correctness of the diff's changed functions and branches.

**The list:**

1. `internal/shuttleparity/seats_test.go` `addSkills`, bare-name branch (`!ok`).
   - Case run: input `board-policy`. It writes `<base>/worktree/.claude/skills/board-policy/SKILL.md` with `name: board-policy`.
   - Codex: `skillPath` calls `projectSkillPath(anchor, "board-policy")`, which stats `<anchor>/.claude/skills/board-policy/SKILL.md` and finds it. The fixture puts `.git/HEAD` at the anchor (`seats_test.go:107-109`), so the walk stops at the anchor and never leaves it.
   - Claude: the listing scan walks from the work dir up to the repo root and reads `.claude/skills` at each level (`usersetup.go:295-302`), so it lists `board-policy` from the same file.
   - Result: correct, both engines resolve the one fixture file.
2. `addSkills`, bare-name branch with an empty string.
   - Case run: input `""`. `strings.Cut` returns `ok=false`, so the branch would write `.claude/skills/SKILL.md` instead of refusing.
   - That input can't happen. `agentconfig`'s `stringList` refuses an empty entry when the config loads (`config.go:191-203`), and every other skill comes from a production spec literal.
   - Result: correct for every input that can reach it.
3. `addSkills`, malformed qualified names.
   - Case run: `:board` gives plugin `""`, and `ly:` gives name `""`. Both have `ok=true`, so both reach the `plugin == "" || name == ""` guard and fail with `t.Fatalf`.
   - Result: correct. The guard still rejects them, and the way-forward text now names both valid forms.
4. `addSkills`, qualified name `ly:board`.
   - Case run: the path is unchanged from the review base. It writes the skill-root file and the installed-plugin file.
   - Result: correct.
5. `internal/agentconfig/template.yaml`, the `board-tidy`, `raddle` and `triage` lists.
   - Case run: `Skills(RoleRaddle, nil)` returns `[scribe:prose scribe:conversation board-policy]` with no duplicates, because the merge loop skips repeats (`config.go:251-262`).
   - Claude: `resolveSessionScope` marks `board-policy` as loaded, so it skips the `skillOff` override (`scope.go:97-98`).
   - Codex: the bare name resolves through `projectSkillPath` at the worktree anchor. Heddle renders the policy there as `BoardPolicySkillFile` (`target.go:43`, `shipped.go:69`).
   - Result: correct.

**Findings:** none from this lens.

**Tool calls:**
1. Read `internal/agentconfig/config.go` (skill-entry validation) and `seats_test.go:90-130` (fixture anchor and `.git` placement), to see whether an empty or bare name can reach `addSkills` and where the project-skill walk stops. The manifest held neither span.

No throwaway repository was created.
