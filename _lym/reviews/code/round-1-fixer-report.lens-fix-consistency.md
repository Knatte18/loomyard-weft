```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set against its surroundings (the fix-consistency lens).

Findings:

1. **LOW** — `internal/runprofile/reinterpret_test.go:200-202`, the doc comment on `TestReinterpretFlatProfiles`. It says "A flat profile the template names takes the template's profile; any other flat profile is flagged and kept. A profile already holding one block per recipe ... come[s] back unchanged." The fix added a row where a mixed profile is flagged and kept, so the comment now misdescribes that row. The row is a per-recipe-shaped profile that comes back unchanged but with one flagged line. The comment's "unchanged" clause is also no longer true of that row's flag. The twin text in `reinterpret.go` was updated (the `ReinterpretFlatProfiles` doc and the `flatProfile` doc), and this comment was left as it was.

2. **LOW** — `internal/runprofile/reinterpret.go:127-130`, the `flatProfile` doc comment. It begins "reports whether value ... holds the old flat shape." The signature is now `(flat, mixed bool)`, and the opening sentence describes only the first result. The mixed case is explained in the lines after it, so a reader can follow it. The opening still reads as a single-result contract.

Checked and consistent:
- `flatProfile` has one caller, at `reinterpret.go:78`. It uses both results and matches the new signature.
- The file header comment of `reinterpret.go` ("the move from one flat block per profile to one block per recipe") is unaffected.
- The `fabric.go` comment now names the old layout, and the refusal text it describes matches `RefuseHubWithoutBolt`. The same file has no other comment naming only the killed-clone cause.
- The test's `cause` strings and the "1 commit(s) ... that origin lacks" assertion are unchanged, so they still agree with the fix.
- The `TestCommand_HubWithoutItsBoltNamesTheResetClone` doc comment still says "Its reset counts a local tag as work unless origin holds a tag of that name whose commit records the same tree." That remains accurate.

Tool calls: 1.
- `grep` for `flatProfile(` and "old flat shape" across the repo's `.go` and `.md` files, to find other callers and sibling text. My context holds only the files the fixer read, not a repo-wide search.

Throwaway repositories created: none.
