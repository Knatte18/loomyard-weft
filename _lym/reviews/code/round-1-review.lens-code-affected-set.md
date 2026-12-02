```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced every caller, reader, doc and rule that each changed surface reaches.

**Per change, the affected set and whether the diff covers it**

1. **`outputGetTask` signature (new `members` parameter).** It has two callers, at `internal/boardcli/cli.go:1058` and `:1060`, and both were updated. Covered.
2. **`BriefTask.Project` JSON key, absent when empty.**
   - The `list` JSON is covered by `stepProjectMembers`.
   - The `find` JSON and `find --text` go through `writeListing` at `cli.go:1370-1379`, and `RenderCompact` gains the column there too. `summary.md` names this. The `find` help text and `boardcli/doc.go` do not mention it, which is a minor gap and no finding.
   - Covered.
3. **Project column in `RenderCompact`.** It has two callers: `list` at `cli.go:1135` and `writeListing` at `cli.go:1375`. Both inherit the column, and it is omitted when no entry has a project. The `list` help, `RenderCompact`'s doc and `boardcli/doc.go` are updated. `docs/reference/claude-accounts.md:110` describes the account column only and is still correct. Covered.
4. **`list --project` flag and `get` members.**
   - The `list`/`get` help text and `boardcli/doc.go` are updated.
   - The agent-facing board manual, `plugins/ly/skills/board/SKILL.md:170-182`, still lists the `--text` columns and the `list`/`get` examples without `--project`, the project column or `members`. Not covered.
5. **Refusal to remove a project with open members (`checkProjectRules`/`checkRemovedProject`).**
   - Production removal paths: `boardcli remove` (`cli.go:958`), `MergeTasks` (`store.go:1399`, which already ran `checkRemovedProjectsUnnamed`), and `fronttask` `RemoveEntry` (`fronttask/hub.go:49`, front tasks only, never a project). No production caller relies on removing a project with open members.
   - The `remove` help and `boardengine/doc.go` are updated. The `boardengine/doc.go` wording misdescribes merge; see finding 2.
6. **PATTERN declared changes.** The directive declares none. Covered.
7. **Commit messages.** Neither commit carries a trailer, and none is needed. Covered.

**Findings**

1. **LOW, consistency.** `plugins/ly/skills/board/SKILL.md:170-182`: the board skill agents read still lacks `list --project &lt;slug&gt;`, the `project` column of `list --text` and `get`'s `members`.
   - This is the exact gap the task's Seen section blames for the orch's wrong "empty project" call.
   - No repository rule forces the skill to track the CLI, so it is not BLOCKING.
   - Evidence: `SKILL.md` lines 170-182, read in tool call 3.
2. **LOW, consistency.** `internal/boardengine/doc.go:33-34` (diff `002`, lines 48-49) and `_lym/landing/summary.md` "What changes": both say a project removal is refused only for members that are not done, and the summary says a merge "meets it".
   - A merge's `remove_slugs` is first refused by the older `checkRemovedProjectsUnnamed` (`store.go:1257-1273`), which refuses done members too.
   - So "any other write … not done" misdescribes merge.
   - Evidence: `store.go:1257-1274` and `board.go:182`.

No throwaway repositories created.

Tool calls:
- Grep for `outputGetTask`/`RenderCompact` callers, and for docs naming the board verbs: the manifest lacked the callers outside the diff.
- Read the board `SKILL.md` sections, the `writeListing` caller of `RenderCompact`, and the docs/overview references: the manifest lacked the agent-facing doc and the second caller.
- Grep for production callers of `RemoveTask`/`MergeTasks`: needed to check whether any flow removes a project with open members.
- Grep for other entry-removal paths and `RemoveCommand` uses: same purpose, one hop further.
- Grep for repository rules naming `plugins/ly/skills`: needed to settle whether a rule requires the skill update.
