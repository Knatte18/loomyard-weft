```yaml
lens: fix-consistency
outcome: reported
```

Two stale twins found.

Findings:

1. LOW — `plugins/ly/skills/board/SKILL.md:176` (changed text).
   - Summary: it says `--project root` keeps "the entries under no project".
   - Evidence: that wording is now narrower than the code (`board.go` `isMember` for `RootSubject`), `cli.go:1093`, `boardcli/doc.go:28-29` and `boardengine/doc.go:37`. All four were widened to include an entry whose project names no project on the board.

2. LOW — `internal/boardcli/verbs_test.go` `stepProjectMembers` doc comment.
   - Summary: it still describes `remove` as the only refusal, though kind-change refusals are now part of the rule.
   - Evidence: the comment is "remove refuses the project while a member is open". That is accurate for `remove`, so this is a nit and not a contradiction.
   - Not raised as a finding.

3. LOW — `internal/boardengine/project.go:74` refusal text.
   - Summary: the message now ends "then remove the project or change its kind", which also reads oddly for a `remove`.
   - Evidence: it is shown on a `remove` attempt, where "change its kind" is a no-op way forward, but the reviewer's F1 fix prescribed exactly this wording. Not raised as a finding.

4. Reaching: `lym board upsert` help in `cli.go` was not checked.
   - Its payload `kind` key text may need a refusal note.
   - The grep matched no phrase that does.
   - Not raised as a finding.

Only finding 1 is raised.

Calls:
1. `grep` over `.go` and `.md` files for the rule phrases, to find twins of the changed wording that my context did not show.
