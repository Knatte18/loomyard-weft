```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens over the diff's tests. I found nothing to flag.

**Per behaviour, the test that pins it:**

- **Each entry shows once in the overview.** Pinned by `TestRenderOverview` (`internal/heddleengine/overview_test.go`, diff lines 289–293). It counts literal markers and requires each exactly once: `#### \`shared-rules\``, `| \`shared-rules\` |`, and the shipped slug's `&lt;code&gt;` and table row. The overview is human-read output, so this is not a critical behaviour in the rubric's sense, but it is pinned anyway.
- **Combined row and section titles.** Pinned by literal strings in `TestRenderOverview` (diff lines 258, 264, 272, 279–281): `` `CLAUDE.local.md` and `AGENTS.override.md` `` and "System prompt of every claude session and every codex session". No expected value is built by the code under test, so none is tautological.
- **A file's own section comes just before its shared section.** Pinned by one concatenated literal running from `CLAUDE.local.md`'s own section into the shared section header (diff lines 265–273).
- **A place only shared entries reach, or none reaches, is left out.** Pinned by the `absent` loop (diff lines 294–297): no separate `## \`AGENTS.override.md\`\n` section and no `## System prompt of every claude session\n` section.
- **What renders into each worktree file does not change.** This is the only critical behaviour, since a break would land wrong instructions in an agent file. The diff leaves `render.go` alone, and the existing `AgentsFileRendersIntoBothFiles` subtest (`internal/heddleengine/render_test.go:371`) already covers it.

**Loosened checks:** none.
- The old check was that no text matched `System prompt of every claude session`. The new check is that no text matches `## System prompt of every claude session\n`. The new `prompt-notes` entry's title legitimately contains the old substring, and the new form still pins the behaviour: a `claude-prompt`-only place that no entry reaches is left out.
- The old `## \`AGENTS.override.md\`` section assertion moved into the combined-section literal. It is not dropped.

**Test economy:** no new top-level test or subtest. The diff adds rows and assertions to the existing broad `TestRenderOverview`, so nothing is redundant or narrow.

**Findings:** none.

I made no tool calls and created no throwaway repository.
