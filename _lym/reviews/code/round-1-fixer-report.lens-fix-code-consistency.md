```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F4 change set against its siblings.

Sets left unchecked: none. F4 has no set beyond its own header. F1's set (render tests with done-entry fixtures) holds no other case that can no longer fail.

1. **LOW** — the changed `ViewEntry.Section` comment has an unchanged twin.
   - `internal/boardengine/view.go` on `sectionOf` still reads "Done for a done entry, else its README section."
   - An open task or note in a done project (T10 in `viewFixture`) has no README section. That is the gap F2 closed on the field comment.

2. **LOW** — the changed `BoardView` comment now disagrees with the `Owner` field comments.
   - It says an open entry's owner is the one "the markdown board files show", and that an entry in a done project is left out of the README.
   - `ViewEntry.Owner` in `view.go` still reads "the effective owner the README shows". So does `ViewProject.Owner`, though open projects do all appear in the README, so only the entry's is wrong.

3. **LOW** — F3's twin is in the same file.
   - `internal/boardengine/layer.go:187` still says `kindRank` "orders the kinds in README order: tasks, then projects, then notes."
   - It serves `RenderOrder`, the order F3 stopped calling README order, including the done bucket the README does not list.

Calls made:
- grep for comments and docs citing README order or placement: my context held only the parts of the files the fixer read.
- grep for tests mentioning done entries: the other test files were not in my context.
- grep for done-status fixtures in the tests that render: needed to confirm F1's set, which my context did not cover.
