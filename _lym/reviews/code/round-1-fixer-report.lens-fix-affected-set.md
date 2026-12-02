```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of the sets in F1 (sites that take a project off the board), F3 (texts describing `--project root`) and F5 (agent-facing docs).

**Findings**

1. **LOW** — `plugins/ly/skills/board/SKILL.md:176`, the line the fixer wrote for F5.
   - The line says `--project root` keeps "the entries under no project".
   - F3 widened `root` to also keep an entry whose project names no project on the board, and updated `internal/boardcli/cli.go` (help and flag text), `internal/boardcli/doc.go` and `internal/boardengine/doc.go` to say so.
   - Of the sites the grep matched that describe `root` membership, only this one still carries the narrower wording.
   - The F5 text was written after F3's wording was settled, so agents reading the skill get a definition that omits the orphaned-member case F3 was meant to make reachable.

**Sets checked**

- **F1:** `checkProjectRules` (`internal/boardengine/board.go:182`) is the only caller on the write path.
  `checkRemovedProjectsUnnamed` (`internal/boardengine/store.go:1257`, run from line 1386) is the separate, stricter merge-only check.
  Both are covered, and no other writer of `kind` bypasses `checkProjectRules`.
- **F3:** a grep for `under no project` and `no project on the board` over non-test `.go` and `.md` files found no other stale site beyond finding 1.
  The `ListMembersBrief` callers are `internal/boardcli/cli.go:1053` (`get`'s members, a named project, unaffected by the root change) and `cli.go:1110` (`list`).
- **F4:** no other `.md` file outside `_lym` describes merge's removal refusal.

**Not checked:** F2 and F6 premises are not sets, so I ran no search for them.

**Calls**
1. `grep` of `.go` and `.md` files for `under no project` and `no project on the board`. My context lacked the post-edit state of those texts repo-wide.
2. `grep` for `checkProjectRules`, `checkRemovedProject` and `ListMembersBrief` callers. My context lacked the full caller set of the write rule and the read.

No throwaway repositories were created.
